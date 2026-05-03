**📁 Estructura de carpetas:** 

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

**🧩 Modelo de Datos**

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
**📊 Estados del Fondo**

| Estado     | Descripción                                      | Transiciones                          |
|------------|--------------------------------------------------|---------------------------------------|
| active     | Recaudando aportes normalmente                   | → completed, closed, paused           |
| paused     | Temporalmente detenido (nadie aporta)            | → active                              |
| completed  | Meta alcanzada y pago ejecutado                  | Estado final                          |
| closed     | Terminado manualmente por el organizador         | Estado final                          |

**🔌 API REST — Endpoints Principales**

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
