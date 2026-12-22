# 06 · Imagen Docker y CI de la aplicación

**Hitos:** 3 · Imagen Docker, 4 · CI (en parte) y 5 · Publicación en GHCR
**Fecha:** 2026-12-22

## Objetivo

Que cada `git push` de la aplicación compruebe el código, construya la imagen, la escanee y,
si es la rama de desarrollo, la publique lista para desplegar.

```
push → lint, tipos y Gitleaks → (solo en dev) build → Trivy → GHCR
```

El código de la aplicación está en un repositorio privado; aquí queda lo aprendido.

## La imagen

Next.js con `output: "standalone"`: el build genera un `server.js` con solo los `node_modules`
que se usan. **No** incluye `public/` ni `.next/static/`: hay que copiarlos aparte.

Dockerfile *multi-stage*:

| Etapa | Qué hace |
|---|---|
| `base` | `node:22-slim`, común a todas |
| `deps` | Copia `package*.json` y hace `npm ci`. Va aparte para aprovechar la caché de capas |
| `builder` | Copia el código y compila |
| `runner` | La imagen final: solo el resultado, con el usuario `node` |

- **`.dockerignore` como lista blanca:** se ignora todo (`*`) y se permite solo lo necesario.
  Un `.env` nuevo no puede acabar en la imagen por descuido.
- **Las `NEXT_PUBLIC_*` se graban al compilar.** Van como `--build-arg`, así que hace falta
  **una imagen por entorno**. Si faltan, el build se para con un mensaje claro.
- **Los secretos entran al arrancar**, nunca en el build.

## El CI: de GitLab a GitHub Actions

| GitLab CI | GitHub Actions |
|---|---|
| `.gitlab-ci.yml` | `.github/workflows/*.yml` |
| `stages` | `needs` entre jobs |
| `include` / plantillas | `uses:` (acciones) |
| `CI_JOB_TOKEN` | `GITHUB_TOKEN` |
| Container Registry | GHCR |

El código no se clona solo: hace falta `actions/checkout` en cada job.

Los jobs (el que despliega está en [08](08-argocd.md)):

1. **`calidad`**: `npm ci`, lint, `next typegen` y `tsc`. El `typegen` es necesario porque en un
   clon limpio aún no existen los tipos de rutas.
2. **`secretos`**: Gitleaks sobre todo el historial (`fetch-depth: 0`), en paralelo con `calidad`.
3. **`imagen`** (espera a los dos, solo en `dev`): build, Trivy y publicación.

### Trivy en dos pasadas

| Vulnerabilidad `HIGH`/`CRITICAL` | Qué hace el pipeline |
|---|---|
| **Con** parche | **Se para** (`ignore-unfixed: true`, `exit-code: 1`) |
| **Sin** parche | Sale en el informe, no bloquea |

Bloquear lo que no tiene arreglo dejaría el pipeline en rojo sin nada que hacer, e impediría
publicar otros arreglos.

El primer escaneo encontró 45: 10 de Debian sin parche y 35 con parche. **Las 35 estaban dentro
de `npm`**, que viene en la imagen de Node y no hace falta para ejecutar `node server.js`.
Quitando `npm` y `yarn` de la etapa final quedaron 0 con parche.

### Gitleaks

- **Las reglas por defecto no veían una `sb_secret_…` escrita en código o en una nota**, solo en
  ficheros tipo `.env`. Probado con claves inventadas; resuelto con una regla propia en
  `.gitleaks.toml`.
- **El CI detecta tarde:** cuando avisa, la clave ya está en GitHub y hay que cambiarla. Lo que la
  para antes es el hook `pre-commit` de `.githooks/`, con el mismo Gitleaks.

### Publicación

- Solo desde `dev`: `if: github.ref == 'refs/heads/dev'`. En las ramas
  `feat/` solo corren lint, tipos y Gitleaks: construir la imagen es lo que más minutos gasta
  (2.000 al mes gratis en repositorios privados).
- Etiqueta = **hash del commit**. Dice exactamente qué código lleva y volver atrás es desplegar
  el hash anterior. Sin `latest`.
- Se publica **la misma imagen que ha pasado el escaneo**, sin reconstruirla.
- Autenticación con el `GITHUB_TOKEN` del job (`packages: write`): no hay claves que guardar.

## Problemas

- **El build fallaba con `exit code: 2`.** Una de las variables llegaba vacía: estaba creada
  como `SUPABASE_PUBLISHABLE_KEY`, sin el prefijo `NEXT_PUBLIC_`. GitHub no avisa: una variable
  que no existe es un texto vacío. Lo detectó la comprobación del Dockerfile.
- **La imagen publicada no salía en la pestaña *Packages*** del perfil ni del repositorio. El log
  mostraba su `digest`, y `docker pull` la descargó con el mismo. Causa de que no se liste: sin
  averiguar.

## Decisiones

- **`vars` para lo público, `secrets` para lo secreto.** La clave *publishable* de Supabase acaba
  en el navegador: lo que protege los datos son las políticas RLS.
- **Trivy fijado por commit, no por etiqueta.** En marzo de 2026 un ataque movió las etiquetas de
  esa acción a código malicioso. Una etiqueta se puede mover; un commit, no.

## Pendiente

- Pruebas automáticas en el CI (necesitan un Supabase levantado en el propio job).
- Escaneo de todas las dependencias, no solo las que acaban en la imagen.
- Fijar por commit el resto de acciones.
