# 08 · GitOps con Argo CD

**Hito:** 8 · Fusionar despliega sin tocar el servidor
**Fecha:** 2026-12-22

## Objetivo

Que el clúster siga a este repositorio: lo que diga git es lo que corre, y una fusión en la
aplicación llega sola hasta el pod.

```
app-entrenamiento (privado)              homelab-to-cloud (público)
  fusión en dev                            commit del CI con el tag nuevo
    → CI → imagen en GHCR ─────────────►     → Argo CD lo ve → pod nuevo
```

Modelo ***pull***: Argo CD vive en el clúster y sale a mirar git. Nadie entra desde fuera, así
que funciona detrás del router de casa y el CI no tiene credenciales del clúster.

## Instalación

Con Helm, como Traefik: [`apps/argocd/values.yaml`](../apps/argocd/values.yaml).

```bash
helm repo add argo https://argoproj.github.io/argo-helm
helm upgrade --install argocd argo/argo-cd --version 10.20.12 \
  --namespace argocd --create-namespace -f apps/argocd/values.yaml
```

- `server.insecure: true`: sirve HTTP porque aún no hay certificado. Es **una sola clave** con un
  punto dentro, no `server:` con `insecure:` debajo.
- Sin `dex` (login externo), `notifications` ni `applicationSet`: no los uso.
- El chart no pone `resources`: añadidos. Recién instalado, sin aplicaciones, los cuatro pods
  gastaban unos 93 MB.

La contraseña inicial está en el Secret `argocd-initial-admin-secret`: entrar, cambiarla y borrar
el Secret.

## La Application

[`apps/argocd/entrenamiento.yaml`](../apps/argocd/entrenamiento.yaml): «lo que hay en esta carpeta
de git tiene que estar en este namespace». Se aplica a mano: a ella no la vigila nadie.

| Estado | Pregunta que responde |
|---|---|
| **Sync** | ¿El clúster es igual que git? |
| **Health** | ¿Funciona? |

Activado en tres pasos, para saber cuál falla si algo falla:

1. **Solo mirar**, con *Sync* a mano.
2. **El CI cambia el tag** en este repositorio.
3. **Automático:** `prune` (borra lo que se quita de git) y `selfHeal` (deshace lo hecho a mano).

## El CI escribe el tag

Publicar una imagen no despliega nada: Argo CD compara manifiestos, no mira GHCR. El último job
del CI cambia el hash en `deployment.yaml` y hace commit aquí.

El `GITHUB_TOKEN` solo puede escribir en su propio repositorio, así que usa una ***deploy key***:
clave SSH que solo vale para este.

| Mitad | Dónde |
|---|---|
| Privada | Secret del repositorio de la aplicación (el que entra) |
| Pública | *Deploy keys* de este, con escritura (el que deja entrar) |

Va en un job aparte para que la clave no conviva con el build ni con Trivy: quien escribe en este
repositorio decide qué corre en el clúster.

## Comprobaciones

**Despliegue sin corte:** el pod viejo no se para hasta que el nuevo está `1/1`.

```
entrenamiento-569fdb6b-68kpn     0/1   Running       2s
entrenamiento-569fdb6b-68kpn     1/1   Running       8s
entrenamiento-796cd5855d-vc74r   1/1   Terminating   71m
entrenamiento-796cd5855d-vc74r   0/1   Error         71m
```

Ese `Error` no es un fallo: al recibir SIGTERM, Next sale con el código 143 (128 + 15), y
`kubectl` pinta así cualquier salida distinta de 0.

**`selfHeal`:** `kubectl scale --replicas=3` con 1 réplica en git. Los dos pods de más pasaron a
`Terminating` en menos de un segundo.

**De punta a punta:** fusión en `dev` y, sin tocar nada más, pod nuevo con el hash de esa fusión.

## Problemas

- **`Permission to … denied to github-actions[bot]` (403) al subir el tag.** El secreto con la clave
  no existía. GitHub no avisa: lo deja vacío, y `checkout` usa entonces el token normal. La pista
  era la URL `https://` en vez de `git@github.com`. Clonar sí funcionaba, porque este repositorio
  es público.
- **`OutOfSync` nada más crear la Application**, con los ficheros iguales: los recursos aún no
  llevaban la marca de Argo CD. Se quita con el primer *Sync*, sin reiniciar pods.

## Lo aprendido

- **Git manda, pero solo en lo que está en git.** Los Secrets creados a mano ni los mira: si se
  borra el namespace, Argo CD recrea todo menos eso.
- También aplica los errores: volver atrás es un `git revert`, no un `kubectl rollout undo`.
- Borrar la Application desde la web borra también lo que gestiona, incluido el namespace.
- El CI también hace commits aquí: `git pull` antes de trabajar.

## Pendiente

- Secretos cifrados en git (Sealed Secrets o SOPS).
- Traefik, el nginx de prueba y el propio Argo CD siguen aplicándose a mano.
