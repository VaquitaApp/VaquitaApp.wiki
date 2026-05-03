# 📁 Estructura del Proyecto: VaquitaApp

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

# 🧩 Modelo de Datos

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

**Estructura de Carpetas**:

**Estados del fondo**:
1. Activo: recaudando aportes normalmente. Sus transiciones posibles son completado, cerrado o pausado.
2. Pausado: temporalmente detenido (nadie aporta). Las transiciones posibles son activo.
3. Completado: meta alcanzada y pago ejecutado. Estado final.
4. Cerrado: terminado manualmente por el organizador. Estado final

**API REST - endpoints principales**

