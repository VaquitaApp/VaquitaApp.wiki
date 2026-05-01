# Stack Tecnológico y Arquitectura

Esta página describe las tecnologías utilizadas para construir **VaquitaApp** y la arquitectura sobre la que se sostiene el sistema.

## Arquitectura del Sistema

El proyecto sigue una arquitectura **Cliente/Servidor** con una API RESTful. La interacción entre las capas se diseña para mantener la lógica de negocio desacoplada de la interfaz de usuario, facilitando el despliegue y un testing estricto.

* **Capa de Presentación (Frontend):** Responsable de la UI/UX, validaciones inmediatas (fail-fast) y comunicación asíncrona con la API.
* **Capa de Aplicación (Backend):** Implementa el patrón de enrutadores, controladores y servicios. Procesa la lógica de negocio pesada, validación matemática de cuotas y roles.
* **Capa de Datos:** Base de datos NoSQL documental con validación estricta de esquemas.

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
* **Propósito:** Almacenar documentos de manera flexible pero garantizando la integridad de los datos mediante una fuerte validación de esquemas (Schemas).

### 🛠️ Herramientas de Testing y QA
* **Framework y Assertions:** Jest
* **Testing de Integración HTTP:** Supertest
* **Base de Datos Efímera:** mongodb-memory-server
* **Propósito:** Garantizar que los flujos (unitarios, integración y E2E) no tengan regresiones, permitiendo ejecutar pruebas rápidamente en memoria sin depender de servicios externos levantados.

### ✉️ Servicios Auxiliares
* **Correos y Notificaciones (Desarrollo):** Mailpit (SMTP localhost:1025)
* **Tareas Programadas:** node-cron (para alertas y recordatorios de morosidad)
* **Propósito:** Proveer a los usuarios de alertas transaccionales reales, con un entorno de desarrollo 100% aislable y seguro.