# Despliegue en AWS

VaquitaApp corre desplegada en la nube sobre AWS (ambiente de staging, rama `develop`). Esta página describe la arquitectura, cómo se despliega y la decisión de proveedor de correo.

- App en vivo: https://develop.d2vrjru2oltydg.amplifyapp.com/
- API (health check): https://va-e3512a79ac0e46b3b080c1c914857691.ecs.us-east-1.on.aws/api/health

## Arquitectura

```
Navegador
   │  HTTPS
   ▼
AWS Amplify Hosting (frontend React/Vite, CDN)   ← rama develop = staging
   │  llamadas API (VITE_API_URL)
   ▼
AWS ECS Express Mode (backend Express, Fargate)  ← imagen desde ECR
   │  Mongoose
   ▼
MongoDB Atlas M0                                  ← fuera de AWS
   ▲
   └── Correo saliente: Brevo (SMTP)
```

| Capa | Servicio | Rol |
|---|---|---|
| Frontend | AWS Amplify Hosting | Hosting del SPA con HTTPS y CDN; auto-build al integrar a `develop`. |
| Backend | AWS ECS Express Mode | Corre el contenedor del backend (Fargate + balanceador, HTTPS). |
| Registro de imágenes | AWS ECR | Almacena la imagen Docker del backend que ECS ejecuta. |
| Base de datos | MongoDB Atlas M0 | Base gestionada (fuera de AWS), conectada vía Mongoose. |
| Correo | Brevo (SMTP) | Envío de correos transaccionales reales. |

## Despliegue del frontend (Amplify)

- `amplify.yml` en la raíz define el build (monorepo, raíz `client`, artefactos de `client/dist`).
- La rama `develop` está conectada como rama de producción de la app: cada integración dispara un build y publica automáticamente.
- Regla de rewrite SPA (200) para que recargar rutas de React Router no dé 404.

![Historial de deployments del frontend en AWS Amplify (rama develop)](aws-amplify.png)

## Despliegue del backend (ECR + ECS)

La imagen del backend se construye en modo producción (Dockerfile multi-etapa) y se sube a ECR; ECS Express Mode corre esa imagen.

- **Automático (recomendado):** el job `deploy-staging` despliega al integrar a `develop`. Detalle en [Pipeline CI/CD (GitHub Actions)](Github-Actions).
- **Manual (respaldo):** `docker build --platform linux/amd64 --target prod` → push a ECR (tag por commit) → `aws ecs update-express-gateway-service`.

En ambos casos el despliegue solo cambia la imagen: lee el contenedor actual y reemplaza únicamente la imagen, conservando las variables de entorno (MONGO_URI, JWT_SECRET, SMTP). Los secretos viven en la configuración del servicio ECS, nunca en el repositorio.

![Servicio del backend en AWS ECS Express, activo y con una task corriendo](aws-ecs.png)

![Imágenes del backend en AWS ECR](aws-ecr.png)

El deploy automático lo realiza el job `deploy-staging` del workflow:

![Job deploy-staging definido en el workflow de GitHub Actions](deploy-staging.png)

## Base de datos (MongoDB Atlas)

La base vive en un clúster MongoDB Atlas M0 (fuera de AWS). El ambiente de staging usa la base `vaquitaapp_staging`, con las colecciones de la aplicación.

![Base vaquitaapp_staging en MongoDB Atlas con las colecciones contributions, funds y users](atlas.png)

## Correo: Brevo (frente a AWS SES)

En desarrollo se usa Mailpit (captura local). En la nube se necesitaba un proveedor que entregue de verdad:

- **Problema:** con `SMTP_HOST=localhost` los correos se perdían en silencio, lo que bloqueaba el registro de usuarios.
- **Decisión:** se eligió Brevo sobre AWS SES porque entrega a cualquier destinatario desde el primer envío; SES arranca en sandbox y exige un trámite de aprobación de varios días.
- **Código:** la autenticación SMTP es condicional (usa `SMTP_USER`/`SMTP_PASS` solo si están definidas), así el proveedor es intercambiable por variables de entorno sin tocar código. Mailpit local y CI siguen igual.

![Configuración SMTP de Brevo, con la clave activa para staging](brevo.png)
