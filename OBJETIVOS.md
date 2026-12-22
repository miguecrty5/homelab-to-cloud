# Objetivos

## Idea principal

Montar y operar yo mismo, de principio a fin, la infraestructura de una aplicación SaaS real
(entrenamiento y nutrición, Next.js + Supabase), sustituyendo los servicios gestionados
(Vercel y Supabase en la nube) por una plataforma propia sobre Kubernetes.

El camino tiene dos etapas:

1. **Homelab:** un servidor en casa como entorno de pruebas, donde aprendo, rompo y arreglo.
2. **Nube:** llevar lo aprendido a una máquina de OVHcloud como entorno de producción.

El objetivo es aprender instalando cada pieza y enfrentándome a los problemas, no copiar una
solución hecha. Cada problema importante y cómo se resolvió queda documentado en `docs/`.

## Por qué

- **Coste:** un solo VPS sale mucho más barato que los planes de pago de Vercel y Supabase
  necesarios para un uso comercial.
- **Control:** datos, copias de seguridad y versiones bajo mi control.
- **Aprendizaje y perfil DevOps:** Kubernetes, GitOps, CI/CD y operación real de un servicio
  con usuarios.

## Arquitectura prevista

- **Clúster:** K3s de un nodo (Traefik como ingress).
- **Certificados:** cert-manager con Let's Encrypt; certificado comodín por DNS-01 para los
  subdominios de cada cliente (`cliente.dominio`, `admin.dominio`).
- **Base de datos y autenticación:** Supabase autoalojado (Postgres, Auth, Storage, PostgREST,
  Studio), sin los servicios que la app no usa (Realtime, Edge Functions, analítica).
- **Aplicación:** imagen Docker de Next.js (`standalone`) construida en CI.
- **Despliegue:** GitOps con Argo CD leyendo este repositorio.
- **Secretos:** cifrados en git con Sealed Secrets o SOPS. Nunca en claro.
- **Copias de seguridad:** `pg_dump` y ficheros de Storage fuera del servidor, con restauración
  probada.
- **Monitorización:** ligera (Grafana Cloud gratuito o VictoriaMetrics + Grafana).
- **Configuración del servidor:** Ansible, a partir de lo hecho a mano en el homelab
  ([01](docs/01-ssh-solo-clave.md), [02](docs/02-cortafuegos.md) y [03](docs/03-k3s.md)).
- **Por decidir:** Terraform para el DNS y el VPS, con el proveedor oficial de OVHcloud.

## CI/CD de la aplicación

El código de la aplicación vive en un repositorio privado. Su pipeline (GitHub Actions):

1. **Calidad:** instalación, lint, comprobación de tipos y pruebas.
2. **Escaneo de código y dependencias:** `npm audit`/Trivy y Gitleaks.
3. **Build** de la imagen (multi-stage, usuario no root).
4. **Escaneo de la imagen** con Trivy.
5. **Publicación** en GHCR, etiquetada con el commit.
6. **Despliegue:** rama de desarrollo → homelab; rama principal → producción.
   Modelo *pull* con Argo CD: el CI cambia el tag en este repositorio y el clúster lo sigue.

Este repositorio tiene su propio CI: validación de manifiestos (kubeconform, yamllint) y
búsqueda de secretos (Gitleaks).

## Hitos

- [x] **0. Servidor preparado:** usuario sin root, SSH solo con clave, cortafuegos.
- [x] **1. K3s instalado** sin romper el entorno de pruebas actual (Docker Compose + Caddy en
      80/443) y gestionado con `kubectl` desde mi máquina.
- [x] **2. Primer servicio propio** (nginx) con Deployment, Service e Ingress escritos a mano.
- [x] **3. Imagen Docker de la aplicación** funcionando en local.
- [ ] **4. CI de la aplicación:** calidad y escaneos en cada push.
- [x] **5. Imagen publicada en GHCR** en cada fusión, escaneada con Trivy.
- [ ] **6. Supabase en el clúster** con las migraciones aplicadas.
- [ ] **7. Aplicación en el clúster** con subdominios, acceso y correos funcionando.
- [x] **8. GitOps con Argo CD:** fusionar despliega sin tocar el servidor.
- [ ] **9. Copias de seguridad** con una restauración probada.
- [ ] **10. Monitorización** básica.
- [ ] **11. Migración a OVHcloud:** dominio propio, certificado comodín y producción. El servidor
      se configura con Ansible (SSH, cortafuegos y K3s), no a mano.

## Reglas del repositorio

- Público en algún momento: nada de secretos, IPs, dominios privados ni datos reales.
- Commits pequeños y con mensaje claro.
- Cada problema gordo, una nota en `docs/`.
