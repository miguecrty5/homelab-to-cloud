# 07 · La aplicación en K3s

**Hito:** 7 · Aplicación en el clúster (primera parte)
**Fecha:** 2026-12-22

## Objetivo

Desplegar la imagen de [06](06-imagen-y-ci.md) en el clúster, entrando por Traefik.

Cambio de orden respecto al plan: la aplicación **antes** que Supabase. De momento usa el
Supabase del entorno de pruebas (Docker Compose). Así, si algo falla, solo hay una pieza nueva.

Antes de empezar, comprobar que un pod llega a ese Supabase:

```bash
kubectl -n prueba exec deploy/nginx-prueba -- \
  wget -T 5 -S -O /dev/null http://<servidor>:8000/auth/v1/health
```

Un `401` es buena señal: hay conexión y solo falta la clave.

## Secretos

Creados a mano en el clúster: este repositorio es público.

```bash
read -rs TOKEN      # token classic, solo read:packages; no queda en el historial
kubectl -n entrenamiento create secret docker-registry ghcr \
  --docker-server=ghcr.io --docker-username=<usuario> --docker-password="$TOKEN"
unset TOKEN

kubectl -n entrenamiento create secret generic app-secretos \
  --from-literal=SUPABASE_SECRET_KEY="$(ssh <usuario>@<servidor> "grep '^SUPABASE_SECRET_KEY=' <ruta>/.env | cut -d= -f2-")"

kubectl -n entrenamiento describe secrets     # nombres y tamaños, no valores
```

| Secret | Quién lo usa | Campo del Deployment |
|---|---|---|
| `ghcr` | K3s, para **descargar** la imagen privada | `imagePullSecrets` (del pod) |
| `app-secretos` | La aplicación, ya **en marcha** | `envFrom` (del contenedor) |

Un Secret va en base64, que **no es cifrado**. Para tenerlos en git harán falta Sealed Secrets o
SOPS.

## Manifiestos

En [`apps/entrenamiento/`](../apps/entrenamiento/), partiendo de los de
[04](04-primer-servicio.md). Lo que cambia en el Deployment:

- **`containerPort: 3000`**, el puerto en el que escucha la app. El campo no abre nada: le pone
  el nombre `http`, que usan el Service y las sondas. Por eso tiene que ser el de verdad.
- **Readiness con `httpGet` a `/acceso`; liveness con `tcpSocket`.** Si falla la liveness,
  Kubernetes **reinicia** el pod: no debe depender de una página que use Supabase, o una caída de
  la base de datos reiniciaría la app en bucle.
- **`securityContext`** con `runAsNonRoot` y `runAsUser: 1000`. El número hace falta porque la
  imagen dice `USER node` y Kubernetes no puede saber si ese nombre es root.

## Problemas

Todos en el `deployment.yaml`, encontrados con `kubectl apply -k … --dry-run=server` y una
revisión antes de aplicar:

| Problema | Causa |
|---|---|
| `unknown field "…livenessProbe.tcpSocket.path"` | `tcpSocket` solo comprueba el puerto: no tiene `path` |
| `unknown field "spec.template.spec.envFrom"` | Estaba al nivel del pod; es un campo del contenedor |
| `mapping values are not allowed in this context` | Indentación: los campos hermanos van en la misma columna |
| `imagePullSecrets` apuntaba a `app-secretos` | Secret equivocado. El dry-run **no** lo detecta |
| `containerPort: 80` | Copiado de nginx. El dry-run **tampoco** lo detecta |

El dry-run valida la forma, no que las piezas encajen: un puerto o un Secret equivocados son YAML
correcto.

## Comprobaciones

```
$ kubectl -n entrenamiento get pods
entrenamiento-796cd5855d-…   1/1   Running   0

$ kubectl -n entrenamiento top pod
entrenamiento-796cd5855d-…   17m   58Mi

$ curl -s -o /dev/null -w '%{http_code}\n' http://entrenamiento.192-168-1-38.sslip.io:8080/acceso
200
```

- Imagen descargada en 10 s: la credencial de GHCR funciona.
- Inicio de sesión correcto en el navegador: la app habla con Supabase.

```
navegador :8080 → Traefik → Service :80 → pod :3000 → Supabase (Docker Compose) :8000
```

## Pendiente

- Supabase dentro del clúster; después, subdominios y correos.
- Cada versión obliga a cambiar el hash y aplicar a mano: resuelto en [08](08-argocd.md).
- Sin HTTPS no hay micrófono en el navegador (audios del chat): llegará con el dominio.

## Lo aprendido

- La ruta de un error de Kubernetes (`spec.template.spec.envFrom`) dice dónde está mal puesto el
  campo; `kubectl explain` dice dónde va.
- Pod o contenedor: `imagePullSecrets` es del pod; `envFrom`, del contenedor.
- Los Secrets leídos como variables no se actualizan solos: `kubectl rollout restart`.
