# Arquitectura del proyecto

## Estructura de carpetas

```
VaquitaApp/
├── client/                           # Frontend (React + Vite)
│   ├── src/
│   │   ├── api/                      # Módulos de comunicación con el backend
│   │   │   ├── axios.js              # Instancia Axios con interceptor JWT
│   │   │   ├── auth.js, funds.js, participants.js, contributions.js
│   │   ├── components/
│   │   │   ├── funds/                # FundCard, FundForm, CommentSection, ContributionForm, etc.
│   │   │   ├── layout/               # Navbar, ProtectedRoute
│   │   │   └── ui/                   # Badge, ProgressBar, ConfirmModal, PasswordInput
│   │   ├── contexts/AuthContext.jsx  # Estado de autenticación global
│   │   ├── pages/                    # Páginas: Login, Register, Funds, FundDetail, Create, Edit, etc.
│   │   └── utils/format.js           # Formateo de montos CLP
│   └── vite.config.js
│
├── server/                           # Backend (Express + MongoDB)
│   ├── src/
│   │   ├── config/db.js              # Conexión MongoDB
│   │   ├── middleware/auth.js        # Middleware JWT
│   │   ├── models/                   # User, Fund, Contribution
│   │   ├── routes/                   # auth, funds, participants, contributions, invitations, fundAccess, joinRequests
│   │   ├── services/                 # emailService, paymentService, notificationService, quotaService
│   │   ├── jobs/reminderJob.js       # Cron de recordatorios automáticos
│   │   ├── app.js                    # Express app (sin listen)
│   │   └── server.js                 # Entry point (app.listen)
│   └── tests/
│       ├── helpers/                  # db.js (MongoDB en memoria), factories.js
│       ├── unit/                     # Tests de modelos y servicios
│       └── integration/              # Tests de API por HU y por ruta
│           ├── HU06/, HU08/, HU09/, HU10/  # Tests organizados por Historia de Usuario
│           └── routes/               # Tests por ruta (auth, funds, participants, etc.)
│
├── docs/                             # Documentación interna
└── docker-compose.yml                # Orquestación de servicios
```

---

## Modelo de datos

```
┌──────────────┐     ┌──────────────────┐     ┌─────────────────┐
│    User      │     │      Fund        │     │  Contribution   │
├──────────────┤     ├──────────────────┤     ├─────────────────┤
│ name         │◄────│ organizer (ref)  │     │ fund (ref)      │
│ email        │     │ name             │◄────│ user (ref)      │
│ passwordHash │     │ description      │     │ amount          │
│ userType     │     │ goal             │     │ method          │
│ rut          │     │ type (quota/free)│     │ status          │
│ isEmailVer.  │     │ targetAmount     │     │ transactionId   │
│ prefAccount  │     │ quotaAmount      │     │ date            │
└──────────────┘     │ frequency        │     └─────────────────┘
                     │ deadline         │
                     │ recipientAccount │
                     │ visibility       │
                     │ status           │
                     │ participants[]   │
                     │ messages[]       │
                     │ updateLogs[]     │
                     │ accessRequests[] │
                     └──────────────────┘
```
## Estados del fondo

| Estado     | Descripción                                      | Transiciones                          |
|------------|--------------------------------------------------|---------------------------------------|
| active     | Recaudando aportes normalmente                   | → completed, closed, paused           |
| paused     | Temporalmente detenido (nadie aporta)            | → active                              |
| completed  | Meta alcanzada y pago ejecutado                  | Estado final                          |
| closed     | Terminado manualmente por el organizador         | Estado final                          |

## API REST — endpoints principales

| Método | Ruta                              | Auth        | Descripción                              |
|--------|-----------------------------------|-------------|------------------------------------------|
| POST   | /api/auth/register                | No          | Registro de usuario                      |
| POST   | /api/auth/login                   | No          | Inicio de sesión                         |
| GET    | /api/auth/me                     | Sí          | Obtener usuario autenticado              |
| GET    | /api/funds                        | Sí          | Listar fondos del usuario                |
| POST   | /api/funds                        | Sí          | Crear fondo                              |
| GET    | /api/funds/:id                    | Sí          | Ver detalle del fondo                    |
| PATCH  | /api/funds/:id                    | Sí (org)    | Editar fondo                             |
| DELETE | /api/funds/:id                    | Sí (org)    | Eliminar fondo                           |
| POST   | /api/funds/:id/close              | Sí (org)    | Cerrar fondo                             |
| POST   | /api/funds/:id/pause              | Sí (org)    | Pausar fondo                             |
| POST   | /api/funds/:id/resume             | Sí (org)    | Reanudar fondo                           |
| POST   | /api/funds/:id/messages           | Sí (miembro)| Publicar mensaje                         |
| POST   | /api/funds/:id/invitations        | Sí (org)    | Invitar participante                     |
| POST   | /api/funds/:id/contributions      | Sí (miembro)| Registrar aporte                         |
| POST   | /api/funds/:id/access-requests    | Sí          | Solicitar acceso a fondo público         |
| GET    | /api/funds/public                 | Sí          | Directorio de fondos públicos            |

## Infraestructura y CI/CD (Entrega 2)

Sección obligatoria del Anexo A: dónde corre la aplicación, dónde corre el CI y cómo se conectan.

### Dónde corre la aplicación

- En desarrollo, la aplicación se ejecuta de forma local: el backend (Express) y el frontend
  (Vite/React) se levantan con scripts del proyecto, y la base de datos MongoDB corre localmente
  o mediante Docker Compose (`docker-compose.yml`).
- En esta entrega no hay un despliegue en producción; el alojamiento en la nube queda planificado
  para la Entrega 3.

### Dónde corre el CI

- El pipeline se ejecuta en **runners gestionados por GitHub** (`ubuntu-latest`), máquinas
  virtuales efímeras que GitHub levanta y destruye en cada ejecución.
- No hay un servidor de CI propio que instalar o mantener (a diferencia de un Jenkins local con
  ngrok), lo que reduce la infraestructura a cargo del equipo.

### Cómo se conectan

- GitHub Actions está integrado de forma nativa al repositorio: los eventos `push` y
  `pull_request` sobre `develop` y `main` disparan el workflow automáticamente, sin webhooks
  externos.
- El resultado del pipeline vuelve a GitHub como *status check* asociado al commit/PR, y la
  branch protection impide integrar si está en rojo.
- La notificación de resultado se envía a Slack mediante un webhook entrante (secreto
  `SLACK_WEBHOOK_URL`).

### Relación con las pruebas

- Las pruebas usan `mongodb-memory-server` (MongoDB en memoria), por lo que el runner no
  necesita una base de datos externa para ejecutarlas.

Detalle completo del pipeline en [GitHub Actions](Github-Actions).
