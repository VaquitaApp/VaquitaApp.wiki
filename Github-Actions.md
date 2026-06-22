# Pipeline CI/CD (GitHub Actions)

Para automatizar el ciclo de validación del proyecto se configuró un workflow nativo en
GitHub Actions (`node.js.yml`), diseñado para el monorepositorio: gestiona las carpetas
`./client` y `./server` de forma independiente.

El pipeline tiene **tres jobs encadenados**, cada uno corre solo si el anterior pasa: `build-and-test` (unitarias/integración + lint + build), `e2e` (pruebas de interfaz) y `deploy-staging` (despliegue del backend a staging). Los dos últimos se agregaron en la Entrega 3.

## Triggers

El pipeline reacciona automáticamente ante eventos de Git:

- `pull_request`: se activa al proponer cambios mediante un PR hacia las ramas `develop` o
  `main`. Valida el código de forma preventiva antes de permitir la fusión.
- `push`: se activa al hacer merge o subida directa a las ramas `develop` y `main`.

No se ejecuta en otras ramas (por ejemplo `feature/*` o `fix/*`); el pipeline corre cuando se
abre el PR contra `develop`/`main` y en cada push posterior a esas ramas.

## Etapas del pipeline

El job `build-and-test` se ejecuta sobre una máquina virtual limpia (`ubuntu-latest`).

| # | Etapa / comando | Descripción |
|---|---|---|
| 1 | Checkout (`actions/checkout@v4`) | Clona el código del repositorio en el entorno de Ubuntu. |
| 2 | Setup Node.js (`actions/setup-node@v4`) | Inicializa Node.js v20 y cachea dependencias usando `./server/package-lock.json`. |
| 3 | Backend: instalar (`npm ci` en `./server`) | Instalación limpia de dependencias del servidor. |
| 4 | Backend: pruebas (`npm test` en `./server`) | Ejecuta la suite con Jest (`--runInBand`), inyectando variables de entorno (`MONGO_URI`, `JWT_SECRET`, SMTP, etc.) de forma volátil. |
| 5 | Frontend: instalar (`npm ci` en `./client`) | Instala las dependencias del cliente. |
| 6 | Frontend: lint (`npm run lint` en `./client`) | Ejecuta ESLint sobre el cliente. |
| 7 | Frontend: build (`npm run build` en `./client`) | Compila el empaquetado de Vite/React para verificar que el cliente construye sin errores. |
| 8 | Notificación a Slack (`rtCamp/action-slack-notify@v2`) | Bajo `if: always()`, envía el resultado (verde/rojo) al canal del equipo. |

## Pruebas en CI

- La suite tiene **283 pruebas** (unitarias e integración) y corre con Jest en modo
  `--runInBand` (secuencial), lo que evita problemas de memoria en agentes pequeños.
- Las pruebas usan **`mongodb-memory-server`**: cada suite levanta una instancia de MongoDB
  en memoria y la destruye al terminar. No requieren una base de datos externa.
- Resultado esperado: verde si todas las pruebas, el lint y el build pasan; rojo si algo falla.

> Observación: el workflow declara además un servicio `mongo:7` como contenedor, pero la suite
> de pruebas no lo utiliza (usa `mongodb-memory-server`). Es un remanente de configuración;
> queda anotado como limpieza opcional del `node.js.yml`, fuera del alcance de esta entrega.

## Job `e2e` (pruebas de interfaz con Puppeteer)

Depende de `build-and-test` y corre solo si este pasa. Sus pasos:

1. Levanta MongoDB 7 como service container.
2. Inicia el backend Express en segundo plano.
3. Construye el frontend con Vite y lo sirve en el puerto 5173.
4. Verifica con `curl` que backend y frontend respondan.
5. Instala las dependencias E2E y ejecuta el seed del usuario de prueba.
6. Corre los 12 tests E2E (Puppeteer).
7. Sube el reporte HTML y los screenshots de fallos como artifacts (retención 7 días).
8. Notifica el resultado a Slack.

Variables clave: `BASE_URL` y `VITE_API_URL`; la base de datos del job es aislada (`vaquitaapp_e2e`). El detalle de los casos está en [Entrega 3](Entrega-3).

## Job `deploy-staging` (despliegue del backend a staging)

Depende de `build-and-test` y `e2e`, y corre solo en push a `develop` (no en pull requests). Sus pasos:

1. Autentica con AWS usando las credenciales del usuario IAM `vaquita-deploy-cli` (GitHub Secrets).
2. Construye la imagen del backend y la sube a ECR, etiquetada con el SHA del commit.
3. Actualiza el servicio ECS apuntándolo a la nueva imagen: lee el contenedor actual y reemplaza solo la imagen, conservando las variables de entorno.
4. Verifica `/api/health` hasta confirmar el despliegue.
5. Notifica el resultado a Slack.

La infraestructura se describe en [Despliegue en AWS](Despliegue-en-AWS).

## Integración con GitHub

- El resultado del pipeline queda asociado al commit y al PR como *status check* (verde/rojo),
  visible directamente en GitHub.
- Las ramas `develop` y `main` están protegidas: un PR no se puede integrar si el pipeline
  está en rojo. (Ejemplo real: un PR reciente quedó bloqueado hasta que el pipeline pasó.)

## Integración con Slack

- Mediante `rtCamp/action-slack-notify@v2`, el pipeline envía una notificación al canal del
  equipo (`#git-ci`) tanto cuando pasa (`success`) como cuando falla (`failure`).
- El paso usa `if: always()` para notificar siempre, incluso si una etapa anterior falló.
- El color del mensaje refleja el estado del job (`${{ job.status }}`).

## Gestión de credenciales (GitHub Secrets)

Para no exponer credenciales en el repositorio, la URL del webhook de Slack se almacena como
secreto cifrado:

1. Ruta: `Settings` → `Secrets and variables` → `Actions`.
2. Secreto: `SLACK_WEBHOOK_URL` (URL del webhook entrante de Slack).
3. Se invoca de forma protegida en el YAML:

   ```yaml
   ${{ secrets.SLACK_WEBHOOK_URL }}
   ```

El job `deploy-staging` usa además las credenciales de AWS como secretos: `AWS_ACCESS_KEY_ID` y `AWS_SECRET_ACCESS_KEY`, del usuario IAM `vaquita-deploy-cli` con permisos mínimos de ECR + ECS.
