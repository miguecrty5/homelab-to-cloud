# 05 · Traefik con Helm e Ingress

**Hito:** 2 · Primer servicio propio (la parte del Ingress)
**Fecha:** 2026-12-21

## Objetivo

Instalar Traefik como controlador de Ingress (K3s se instaló sin el suyo, ver
[03](03-k3s.md)) en puertos que no choquen con el Caddy del entorno de pruebas (80/443), y que
el nginx de [04](04-primer-servicio.md) entre por él con un nombre propio.

## Helm

Helm es el gestor de paquetes de Kubernetes:

| Concepto | Qué es |
|---|---|
| **Chart** | El paquete: plantillas de manifiestos y un `values.yaml` con los valores por defecto |
| **Values** | Mi configuración: solo lo que cambia |
| **Release** | Una instalación concreta de un chart, con nombre e historial de revisiones (guardado como Secrets en su namespace) |
| **Repositorio** | Donde se publican los charts |

```
chart (plantillas) + mis values  ──►  YAML final  ──►  clúster
```

Helm para lo de terceros (Traefik, cert-manager, Argo CD…) y Kustomize para lo propio:
Kustomize modifica YAML normal; Helm rellena plantillas.

Instalado como `kubectl`: binario oficial con la suma SHA-256 verificada (en un `.tar.gz`).
Helm usa el mismo `~/.kube/config` y contexto que `kubectl`.

## Configuración de Traefik

```bash
helm repo add traefik https://traefik.github.io/charts
helm repo update
helm search repo traefik/traefik --versions | head -5
helm show values traefik/traefik --version 43.3.1 > traefik-defecto.yaml
```

Versión del chart **fijada** (43.3.1, Traefik v3.8.2), igual que la imagen de nginx: reinstalar
dentro de meses da exactamente lo mismo.

En `ports:` hay dos campos que se confunden:

- **`port`** (8000 / 8443): donde escucha Traefik **dentro del contenedor**. No se toca.
- **`exposedPort`** (80 / 443 por defecto): el puerto del **Service** `LoadBalancer`, que
  ServiceLB pone en el servidor. **Este es el que choca con el Caddy.**

[`apps/traefik/values.yaml`](../apps/traefik/values.yaml) solo lleva lo que cambia:
`exposedPort` 8080 y 8443, y `resources` (el chart no pone límites por defecto). Lo demás, por
defecto: Service `LoadBalancer` e `IngressClass` `traefik` como **clase por defecto**.

Antes de instalar, ver lo que se generaría:

```bash
helm template traefik traefik/traefik --version 43.3.1 -n traefik -f apps/traefik/values.yaml \
  | grep -E '^kind:' | sort | uniq -c
```

8 recursos (Deployment, Service, ServiceAccount, IngressClass, Role, RoleBinding, ClusterRole,
ClusterRoleBinding) que no hay que escribir. Las CRDs de Traefik (`IngressRoute`,
`Middleware`…) van aparte en el chart: `helm template` no las muestra, `helm install` sí las
aplica.

## Instalación

```bash
helm upgrade --install traefik traefik/traefik --version 43.3.1 \
  --namespace traefik --create-namespace -f apps/traefik/values.yaml
```

`upgrade --install`: instala si no existe, actualiza si existe. El mismo comando sirve tras
cada cambio del `values.yaml`.

## Comprobaciones

```
$ helm list -A
gateway-api-crd   kube-system   deployed   gateway-api-crd-1.7.1
traefik           traefik       deployed   traefik-43.3.1          v3.8.2

$ kubectl get svc -n traefik
traefik   LoadBalancer   10.43.x.x   <servidor>   8080:32045/TCP,8443:31633/TCP

$ kubectl get pods -n kube-system | grep svclb
svclb-traefik-…   2/2   Running

$ curl -s -o /dev/null -w '%{http_code}\n' http://<servidor>:8080
404
```

- **`helm list` también ve los charts de K3s** (`gateway-api-crd`): su controlador de Helm usa
  el mismo formato. No se tocan con `helm`: los gestiona K3s y los devolvería a su estado.
- **`EXTERNAL-IP` = el servidor:** ServiceLB ha publicado los puertos en el nodo.
- **Un `LoadBalancer` es también un `NodePort`**: Kubernetes le asigna NodePorts al azar
  (32045, 31633) y ServiceLB añade encima el 8080 y el 8443.
- **`svclb` `2/2`**: el pod de ServiceLB tiene un contenedor por puerto. Usa `hostPort` (reglas
  DNAT): como el NodePort, **se salta ufw**.
- **`404`**: Traefik responde, pero aún no tiene rutas. Correcto.
- El 80 sigue siendo el Caddy: el entorno de pruebas no se ha tocado.

## Nombres sin dominio: sslip.io

`sslip.io` es un DNS público que responde con la IP que lleva el propio nombre:

```
$ getent hosts nginx.192-168-1-38.sslip.io
<servidor>      nginx.192-168-1-38.sslip.io
```

Permite inventar subdominios (`admin.…`, `ana.…`) sin comprar dominio. Algunos routers
bloquean las respuestas DNS con IPs privadas (protección contra *DNS rebinding*); el mío no.
Alternativa si falla: `curl -H 'Host: nginx.prueba' http://<servidor>:8080`.

## Ingress del nginx

[`apps/nginx-prueba/ingress.yaml`](../apps/nginx-prueba/ingress.yaml): host
`nginx.192-168-1-38.sslip.io`, ruta `/` (`pathType: Prefix`), backend el Service
`nginx-prueba`, puerto `http`. Sin `ingressClassName`: usa la clase por defecto (Traefik).

Y el Service de nginx pasa de `NodePort` a **`ClusterIP`**: ya no hace falta exponerlo, se entra
por Traefik. Es la arquitectura de producción: **una sola puerta (el Ingress), todo lo demás
interno.**

```bash
kubectl apply -k apps/nginx-prueba/ --dry-run=server   # el clúster valida sin aplicar
kubectl apply -k apps/nginx-prueba/
```

```
service/nginx-prueba configured        ← cambia de tipo
ingress.networking.k8s.io/nginx-prueba created

$ kubectl get ingress -n prueba
nginx-prueba   traefik   nginx.192-168-1-38.sslip.io   <servidor>     80

$ curl -s http://nginx.192-168-1-38.sslip.io:8080 | grep h1
<h1>Hola desde K3s</h1>

$ curl -s -m 5 http://<servidor>:30080 || echo "30080 cerrado"
30080 cerrado
```

- `CLASS traefik`: asignada por ser la clase por defecto.
- `ADDRESS`: Traefik ha adoptado el Ingress y publica su dirección.
- `PORTS 80`: indica un Ingress HTTP sin TLS, **no** el puerto de entrada (ese lo decide el
  Service de Traefik: 8080).

### Enrutado por nombre

```
navegador → nginx.192-168-1-38.sslip.io:8080
  → DNS (sslip.io) → servidor → ServiceLB :8080 → Traefik
  → Traefik mira el nombre pedido → Ingress → Service (ClusterIP) → pod
```

Misma IP y mismo puerto **sin** el nombre (`http://<servidor>:8080`) da 404: Traefik enruta por
el nombre (la cabecera `Host`). Así se servirán `admin.dominio` y los subdominios de cada
cliente por una sola puerta.

## Lo aprendido

- Helm: chart, values, release; fijar la versión del chart; `helm template` antes de instalar;
  `upgrade --install`.
- En un `values.yaml` propio, solo lo que cambia.
- `port` (contenedor) frente a `exposedPort` (Service).
- `LoadBalancer` = `NodePort` + ServiceLB; los dos se saltan ufw.
- Exponer solo el Ingress; los Services, `ClusterIP`.
- El Ingress enruta por nombre: muchos servicios detrás del mismo puerto.
