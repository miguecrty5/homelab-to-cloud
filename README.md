# homelab-to-cloud

Infraestructura de una aplicación SaaS real (entrenamiento y nutrición, Next.js + Supabase),
montada y operada por mí: primero en un servidor de casa como laboratorio y después en
OVHcloud como producción, con Kubernetes (K3s), GitOps y CI/CD.

El objetivo es aprender haciéndolo: cada pieza se instala a mano, y cada problema que aparece
queda documentado con su causa y su solución.

## Estado

| Hito | Estado |
|---|---|
| 0 · Servidor preparado (SSH solo con clave, cortafuegos) | ✅ |
| 1 · K3s de un nodo, gestionado con `kubectl` desde fuera | ✅ |
| 2 · Primer servicio propio con YAML escrito a mano, Traefik e Ingress | ✅ |
| 3 · Imagen Docker de la aplicación | ✅ |
| 4 · CI en GitHub Actions (lint, tipos, Gitleaks y build; faltan las pruebas) | En curso |
| 5 · Imagen escaneada con Trivy y publicada en GHCR | ✅ |
| 6 · Supabase en el clúster | Pendiente |
| 7 · Aplicación en el clúster (funciona; faltan subdominios y correos) | En curso |
| 8 · GitOps con Argo CD: una fusión llega sola al clúster | ✅ |
| 9–11 · Copias, monitorización, nube | Pendiente |

Plan completo y arquitectura prevista: [OBJETIVOS.md](OBJETIVOS.md).

## Arquitectura actual

```
            Red de casa                      Tailscale (acceso remoto)
                 │                                     │
                 ▼                                     ▼
 ┌───────────────────────────────────────────────────────────────┐
 │  Servidor (Ubuntu Server)          ufw: deny incoming          │
 │                                                                │
 │  Docker Compose (entorno de pruebas actual, a migrar)          │
 │    Caddy :80/:443 · Supabase · aplicación                      │
 │                                                                │
 │  K3s (un nodo, SQLite)                                         │
 │    coredns · local-path-provisioner · metrics-server           │
 │    argocd (Helm): sigue a este repositorio                     │
 │    traefik (Helm) :8080/:8443 vía ServiceLB                    │
 │      ├─ Ingress nginx.<ip>.sslip.io → prueba: nginx (×2)       │
 │      └─ Ingress entrenamiento.<ip>.sslip.io → aplicación (×1)  │
 │           └─ usa el Supabase de Docker Compose                 │
 └───────────────────────────────────────────────────────────────┘
```

## Notas

1. [SSH solo con clave](docs/01-ssh-solo-clave.md): *drop-ins* de sshd y por qué gana el primer valor.
2. [Cortafuegos con ufw](docs/02-cortafuegos.md): lo que ufw no controla (Docker y Tailscale escriben sus propias reglas).
3. [K3s de un nodo](docs/03-k3s.md): convivir con Docker en el 80/443, configuración declarativa y `kubectl` remoto.
4. [Primer servicio](docs/04-primer-servicio.md): Deployment, Service y Kustomize; autorreparación y depuración.
5. [Traefik e Ingress](docs/05-traefik-ingress.md): Helm, puertos que no chocan con Docker y enrutado por nombre.
6. [Imagen y CI](docs/06-imagen-y-ci.md): Dockerfile multi-stage, GitHub Actions, Trivy y publicación en GHCR.
7. [La aplicación en K3s](docs/07-app-en-k3s.md): imagen privada, Secrets, sondas y lo que el dry-run no detecta.
8. [GitOps con Argo CD](docs/08-argocd.md): el CI cambia el tag, Argo CD despliega y git manda.

## Estructura

```
docs/        notas de cada paso: qué, por qué, problemas y cómo se comprobó
bootstrap/   configuración base del servidor y del clúster (k3s/config.yaml)
apps/        aplicaciones del clúster, una carpeta con su kustomization.yaml cada una
.githooks/   pre-commit con Gitleaks: cancela el commit si lleva una clave (necesita Docker)
```

Tras clonar, activar el hook: `git config core.hooksPath .githooks`

Sin secretos, IPs ni datos reales: los valores propios aparecen como `<marcadores>`.
