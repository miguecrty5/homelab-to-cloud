# 04 · Primer servicio: nginx con YAML escrito a mano

**Hito:** 2 · Primer servicio propio
**Fecha:** 2026-12-21

## Objetivo

Un nginx con 2 réplicas que sirve una página propia, declarado en ficheros del repositorio y
aplicado desde mi máquina con `kubectl`. Sin Ingress todavía: llega con Traefik (siguiente paso).

## Los recursos

Manifiestos en [`apps/nginx-prueba/`](../apps/nginx-prueba/):

| Fichero | Recurso | Qué hace |
|---|---|---|
| `namespace.yaml` | Namespace `prueba` | Aísla las pruebas; `kubectl delete namespace prueba` borra todo |
| `configmap.yaml` | ConfigMap | El `index.html`, montado como fichero en el contenedor |
| `deployment.yaml` | Deployment | 2 réplicas de `nginx:1.29-alpine`, con `resources` y *probes* |
| `service.yaml` | Service `NodePort` | Dirección estable hacia los pods, expuesta en el 30080 del nodo |
| `kustomization.yaml` | Kustomization | Lista de recursos; se aplica con `kubectl apply -k` |

### El hilo que lo une todo: las etiquetas

`app: nginx-prueba` aparece en tres sitios:

- `Deployment.spec.selector.matchLabels`: qué pods son del Deployment.
- `Deployment.spec.template.metadata.labels`: la etiqueta que llevan los pods que crea.
- `Service.spec.selector`: a qué pods envía el tráfico el Service.

Si no coinciden, no hay error: el Service simplemente no encuentra a nadie.

### Puertos

- `containerPort: 80` (con nombre `http`): donde escucha nginx dentro del contenedor.
- `Service.port: 80`: el puerto del Service dentro del clúster.
- `Service.targetPort: http`: a qué puerto de los pods redirige (por nombre, no por número).
- `nodePort: 30080`: el puerto en el servidor (rango 30000-32767).

### Buenas prácticas incluidas

- Imagen con versión fija, nunca `latest`.
- `resources`: `requests` (lo que reserva) y `limits` (lo máximo). Sin límites, un pod puede
  comerse el nodo.
- `readinessProbe`: solo recibe tráfico cuando responde. `livenessProbe`: si se cuelga, se
  reinicia aunque el proceso siga vivo.

Para descubrir los campos de cada recurso: `kubectl explain deployment.spec.template.spec.containers`.

## Problema 1: `apply -f` aplica en orden alfabético

```
$ kubectl apply -f apps/nginx-prueba/
namespace/prueba created
service/nginx-prueba created
Error from server (NotFound): error when creating "configmap.yaml": namespaces "prueba" not found
Error from server (NotFound): error when creating "deployment.yaml": namespaces "prueba" not found
```

`configmap` y `deployment` van antes que `namespace` en orden alfabético.

- Arreglo inmediato: volver a aplicar. `apply` es **idempotente**: lo que existe y no cambia
  queda `unchanged`, y se crea lo que falta.
- Arreglo de verdad: un `kustomization.yaml` y `kubectl apply -k`. Kustomize **ordena por
  tipo** (Namespace → ConfigMap → Service → Deployment) y solo aplica lo que está en
  `resources:`.

`apply -k` equivale a `kubectl kustomize carpeta/ | kubectl apply -f -`. `kubectl kustomize`
enseña el YAML final sin tocar el clúster. Kustomize también permite transformar (namespace,
etiquetas, versión de imagen) y variantes por entorno (*overlays*), y es lo que leerá Argo CD.

## Deployment → ReplicaSet → Pod

```
$ kubectl get deploy,rs,pods -n prueba
deployment.apps/nginx-prueba            2/2   2   2
replicaset.apps/nginx-prueba-94bbfdf78  2     2   2
pod/nginx-prueba-94bbfdf78-9gg4w        1/1   Running
pod/nginx-prueba-94bbfdf78-sxmht        1/1   Running
```

- El Deployment no crea pods: crea un **ReplicaSet por versión de la plantilla**
  (`94bbfdf78` es un *hash* de la plantilla, también en la etiqueta `pod-template-hash`).
- Al cambiar la plantilla (por ejemplo, la imagen), se crea otro ReplicaSet y los pods pasan
  de uno a otro poco a poco (*rolling update*). El antiguo queda con 0 réplicas para poder
  volver atrás con `kubectl rollout undo`.

## Acceso

### `port-forward` (túnel de depuración)

```bash
kubectl port-forward -n prueba svc/nginx-prueba 8080:80     # http://localhost:8080
```

Solo funciona mientras el comando está abierto y solo desde mi máquina.

**Problema 2: en `localhost:8080` salía otra aplicación.** En mi máquina ya había un contenedor
de Docker en `127.0.0.1:8080`. `kubectl port-forward` solo consiguió `[::1]:8080` (IPv6) y el
navegador fue por IPv4. Lecciones:

- Antes de culpar a Kubernetes, comprobar quién escucha en el puerto: `ss -ltnp | grep :8080`.
- Sin `sudo`, `ss` no muestra el proceso de puertos que son de otro usuario (como
  `docker-proxy`, que es de root): sale la línea, pero sin proceso.
- Con un puerto local libre (`8081:80`) no hay ambigüedad.

### NodePort

```bash
curl -s http://<servidor>:30080 | grep h1
```

**Problema 3: el NodePort responde sin regla en ufw.** Igual que Docker: kube-proxy crea
reglas DNAT (`iptables -t nat -L KUBE-NODEPORTS`) que redirigen el tráfico a la IP de un pod;
el paquete va por `FORWARD`, donde las reglas de Kubernetes y Flannel lo aceptan antes que ufw.

Consecuencia: **todo Service `NodePort` o `LoadBalancer` queda abierto a la red, diga lo que
diga ufw.** En casa es aceptable; en la nube, se expone solo el Ingress y lo demás es
`ClusterIP`, con el filtrado en el cortafuegos del proveedor.

Es la tercera vez (Docker, Tailscale, Kubernetes): **ufw solo protege lo que va a `INPUT`.**

## Autorreparación

### Borrar un pod: lo repone el ReplicaSet

```
nginx-prueba-…-9gg4w   1/1   Terminating          ← kubectl delete pod
nginx-prueba-…-b548x   0/1   Pending          0s  ← el ReplicaSet ve 1 de 2 y crea otro
nginx-prueba-…-b548x   0/1   ContainerCreating 0s
nginx-prueba-…-9gg4w   0/1   Completed            ← nginx se apaga limpiamente
nginx-prueba-…-b548x   0/1   Running           2s ← arrancado, pero sin tráfico todavía
nginx-prueba-…-b548x   1/1   Running           8s ← pasa la readinessProbe
```

Entre los segundos 2 y 8 el contenedor ya corría, pero `READY 0/1`: la `readinessProbe`
(retraso 2 s, cada 5 s) impide que reciba tráfico antes de estar listo. El otro pod atendió
todo, sin corte.

### Matar el proceso: lo reinicia el kubelet

```bash
kubectl exec -n prueba <pod> -- kill 1
```

| | Borrar el pod | Matar el proceso |
|---|---|---|
| Quién lo arregla | El ReplicaSet (crea otro pod) | El kubelet (reinicia el contenedor, `restartPolicy: Always`) |
| Nombre del pod | Cambia | El mismo |
| Se ve en | Pod nuevo | `RESTARTS` sube a 1 |

Si se repite seguido, el kubelet espera cada vez más (10 s, 20 s, 40 s… hasta 5 min):
**`CrashLoopBackOff`**.

`kubectl describe pod` tras el reinicio:

```
Last State:     Terminated
  Reason:       Completed
  Exit Code:    0
Restart Count:  1
```

- `kill 1` envía `SIGTERM` → nginx sale limpiamente → código 0.
- Con `kill -9` (`SIGKILL`) sería código 137 (128 + 9). Con límite de memoria superado:
  `OOMKilled`, también 137.

`kubectl logs --previous` muestra los logs del contenedor **anterior**: el maestro (PID 1)
recibe `SIGTERM`, avisa a sus trabajadores, recibe un `SIGCHLD` por cada uno que sale y sale
el último con código 0. Kubernetes da 30 s (`terminationGracePeriodSeconds`) antes del
`SIGKILL`: la aplicación tendrá que apagarse igual de bien.

### Otros detalles del `describe`

- `IP: 10.42.0.x`: dentro de la red de pods.
- `Controlled By: ReplicaSet/…`: su dueño.
- `Image ID: …@sha256:…`: la huella exacta; la etiqueta puede cambiar, la huella no.
- `QoS Class: Burstable` (`requests` < `limits`). Si falta memoria, Kubernetes expulsa antes
  `BestEffort` (sin `resources`), luego `Burstable` y por último `Guaranteed`.
- Se monta un token de la API en todos los pods por defecto; nginx no lo necesita
  (mejora pendiente: `automountServiceAccountToken: false`).
- Los logs del contenedor van en UTC; `kubectl` muestra la hora local.

## Trampa: los procesos ven el nodo entero

nginx arrancó **8 trabajadores** (`worker_processes auto` = uno por núcleo) con un límite de
`100m` (una décima de núcleo): desde el contenedor ve los 8 núcleos del servidor, no su límite.
Muchos programas se dimensionan así; en aplicaciones que gastan memoria por proceso o hilo
puede acabar en `OOMKilled`. Mejora pendiente: `worker_processes 1`.

## Lo aprendido

- Las **etiquetas** unen Deployment, pods y Service.
- `kubectl apply -k` con Kustomize en vez de `-f` con orden alfabético.
- Deployment → ReplicaSet → Pod, y por qué existe el ReplicaSet (actualizaciones y vuelta atrás).
- `readiness` decide el tráfico; `liveness`, el reinicio.
- El ReplicaSet repone pods; el kubelet reinicia contenedores.
- Depurar: `get -w`, `describe` (`State`, `Last State`, `Events`) y `logs --previous`.
- Kubernetes, como Docker, se salta ufw con sus Services expuestos.
