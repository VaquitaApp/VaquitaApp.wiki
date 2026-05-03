# Stack Tecnológico y Arquitectura

Esta página describe las tecnologías utilizadas para construir **VaquitaApp**.

## Tecnologías de Aplicación

A continuación, se detalla el stack tecnológico principal que da vida al proyecto:

### 🎨 Frontend
* **Core:** React 18
* **Bundler & Build Tool:** Vite
* **Estilos:** Tailwind CSS 4
* **Propósito:** Proporcionar una experiencia de usuario fluida (SPA), hot-reloading rápido en desarrollo y un empaquetado optimizado para producción.

### ⚙️ Backend
* **Entorno de Ejecución:** Node.js 20
* **Framework Web:** Express
* **Autenticación:** JWT (JSON Web Tokens)
* **Propósito:** Manejar la concurrencia eficientemente, exponer las rutas REST y aislar la lógica de servicios (como validación de aportes o envío de correos).

### 🗄️ Base de Datos
* **Motor:** MongoDB 7
* **ODM (Object Data Modeling):** Mongoose
* **Propósito:** Almacenar la información de las entidades del sistema (usuarios, fondos, aportes) de manera estructurada y flexible, garantizando la integridad condicional de los datos mediante una fuerte validación de esquemas (Schemas) por parte del servidor.

### 🛠️ Herramientas de Testing y QA
* **Framework y Assertions:** Jest
* **Testing de Integración HTTP:** Supertest
* **Base de Datos Efímera:** mongodb-memory-server
* **Propósito:** Garantizar que los flujos (unitarios, integración y E2E) no tengan regresiones, permitiendo ejecutar pruebas rápidamente en memoria sin depender de servicios externos levantados.

## Jest
Framework principal para todas las pruebas (unitarias e integración).

- Soporta mocks (`jest.mock()`)
- Assertions ricas
- Ejecución serial con `--runInBand`
- Se ejecuta con:

```bash
npm test
```

---

## Supertest
Permite realizar peticiones HTTP contra Express sin levantar un servidor real.

- Prueba el flujo completo:

```
request → middleware → route → model → response
```

---

## mongodb-memory-server
Crea instancias MongoDB efímeras en memoria por suite de tests.

- Aislamiento total entre tests
- Limpieza después de cada test:

```js
afterEach(async () => {
  await db.clear();
});
```

- Configuración recomendada:

```bash
MONGOMS_VERSION=7.0.3
```

---

## Mongoose
Las validaciones de esquema se prueban automáticamente en tests unitarios.

- Validaciones:
  - `required`
  - `enum`
  - `min`

- Hooks verificados:
  - `pre-save` (bcrypt)
  - Normalización (`lowercase email`)

- Ejemplos:
  - `User.test.js`
  - `Fund.test.js`

---

## Nodemailer + Mailpit

### En tests
El envío de emails se mockea:

```js
jest.mock('nodemailer');
```

### En desarrollo
Se utiliza Mailpit para capturar emails:

- URL: http://localhost:8025
- Permite verificación manual

---

## Express
Arquitectura separada para facilitar testing:

- `app.js`: define la app (sin `listen`)
- `server.js`: inicia el servidor (`listen`)

Esto permite que Supertest importe la app sin conflictos de puertos.

### ✉️ Servicios Auxiliares
* **Correos y Notificaciones (Desarrollo):** Mailpit (SMTP localhost:1025)
* **Tareas Programadas:** node-cron (para alertas y recordatorios de morosidad)
* **Propósito:** Proveer a los usuarios de alertas transaccionales reales, con un entorno de desarrollo 100% aislable y seguro.

### Herramientas de apoyo

* **Git + GitHub:** Control de versiones y colaboración
* **GitFlow:** Estrategia de branching (main, develop, feature/*, release)
* **Nodemon:** Hot-reload del servidor de desarrollo
* **Docker Compose:** Orquestación de contenedores (MongoDB, Mailpit, Server, Client)