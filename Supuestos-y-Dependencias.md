# 📌 Supuestos y Dependencias — VaquitaApp
Este documento centraliza las decisiones arquitectónicas, herramientas requeridas y las reglas de negocio asumidas durante el desarrollo de la entrega 1 del proyecto de VaquitaApp.

# Supuestos del Sistema

Para delimitar el alcance del desarrollo, evitar sobreingeniería y cumplir con los plazos del MVP, el equipo de ingeniería ha establecido los siguientes supuestos estructurales.

Se dividen en:
- Supuestos técnicos
- Supuestos de calidad (QA)
- Reglas de negocio

**1. Supuestos Técnicos y de Arquitectura**

Definen el entorno operativo y restricciones de despliegue.

| ID  | Supuesto | Justificación Arquitectónica |
|-----|----------|-----------------------------|
| S11 | Despliegue E1 100% Local: La aplicación opera en `localhost` | Se evita Cloud (AWS, VPC, LB) para enfocarse en lógica CRUD |
| S12 | Aislamiento MongoDB: ejecución local o Docker en puerto 27017 | Garantiza persistencia sin depender de MongoDB Atlas |
| S13 | Tests secuenciales (`--runInBand`) | Evita conflictos de puertos y deadlocks con MongoDB Memory Server |
| S14 | Compatibilidad estricta MongoDB (`MONGOMS_VERSION=7.0.3`) | Asegura que aggregations funcionen igual en prod |
| S15 | Mock SMTP con Mailpit | Permite validar emails sin servicios externos |
| S16 | Autenticación Stateless (JWT 7 días) | Reduce complejidad al no usar refresh tokens |

# 2. Supuestos de Aseguramiento de Calidad (QA)

Decisiones sobre testing automatizado.

| ID  | Supuesto | Justificación |
|-----|----------|--------------|
| S17 | Tolerancia a timeouts MMS (>200s) | Limitación del entorno, no del código |
| S18 | Testing Frontend manual (E1) | Cypress/Playwright se difieren a E2 |
| S19 | Datos únicos con `Date.now()` | Evita colisiones de índices únicos |

# 3. Supuestos Funcionales y Reglas de Negocio

Definen la lógica del sistema para el MVP.

## A. Gestión de Identidad y Usuario

- **RUT único (Chile)**  
  Formato: `XX.XXX.XXX-X` con validación módulo 11  
  → No se permiten duplicados (RUT o email)

- **Tipo de cuenta (Persona / Organización)**  
  → Solo informativo (no afecta permisos)

- **Bloqueo de sesión inicial**  
  → Usuario no puede loguearse hasta verificar email (HTTP 403)

- **Eliminación de cuenta restringida**  
  → No permitido si:
  - Es organizador
  - Es participante activo en fondos

## B. Ciclo de Vida de Fondos

- **Duración máxima**  
  → 365 días desde creación

- **Punto de no retorno**  
  → Si hay ≥ 1 aporte:
  - No se puede modificar:
    - Monto objetivo
    - Fecha límite
    - Frecuencia
    - Cuotas
  - Respuesta: `HTTP 422`

- **Eliminación segura**
  → Requiere confirmación explícita:
  - `"ELIMINAR"` o contraseña

- **Sobrefinanciamiento permitido**
  → Puede superar 100% del objetivo

- **Validación matemática de cuotas**
  → Se rechaza si es inviable  
  Ejemplo:
  ```
  Meta: 100.000
  Tiempo: 1 mes
  Cuota semanal: 10
  → Rechazado (imposible alcanzar meta)
  ```

## C. Transacciones y Estados

- **Pagos simulados**
  → No hay transferencia real
  → El sistema:
  - Registra egreso
  - Lleva saldo a 0
  - Marca estado `Completado`

- **Listado de fondos (privacidad)**
  → Solo muestra:
  - Fondos públicos
  - Donde el usuario NO participa

## D. Motor de Notificaciones (Cronjobs)

- **Fire-and-forget**
  → Fallas de email:
  - Solo log en consola
  - No afectan la request principal

- **Modo sostenido en mora**
  → Comportamiento:
  - Primer aviso según frecuencia
  - Luego: envío diario

- **Control anti-spam**
  → Máximo:
  - 1 email por participante/fondo/día

# 2. Dependencias del Proyecto y Riesgo (tecnologías)

La arquitectura de VaquitaApp se basa en un ecosistema **MERN adaptado (JavaScript/TypeScript)**.

Esta sección documenta las dependencias críticas, su justificación y el nivel de riesgo asociado (Vendor Lock-in, estabilidad y operación) para la Entrega 1.

---

# 2.1 Infraestructura Base y Entorno de Ejecución

Cimientos del sistema. Sin ellos, la aplicación no puede compilar ni ejecutarse.

| Dependencia | Requerido para | Justificación Arquitectónica | Alternativa / Mitigación |
|------------|---------------|-----------------------------|--------------------------|
| Node.js 20+ | Runtime del sistema | Versión LTS estable con APIs modernas de V8 y mejor Event Loop | `nvm` (Node Version Manager) |
| MongoDB 7+ | Motor NoSQL | Aggregation Framework crítico para recálculo de fondos | Docker (`mongo:7`) |
| Mailpit | Servidor SMTP de desarrollo | Captura correos sin enviarlos a producción | Docker si falla instalación local |

---

# 2.2 Backend (Node.js)

Librerías core del servidor.

| Paquete | Propósito | Riesgo | Justificación |
|--------|----------|--------|--------------|
| express ^4 | Framework HTTP | Bajo | Estándar REST APIs, middlewares, routing |
| mongoose ^8 | ODM MongoDB | Bajo | Validación de esquemas y reglas de negocio |
| jsonwebtoken ^9 | Auth (JWT) | Bajo | Autenticación stateless |
| bcryptjs ^2 | Hash passwords | Bajo | Evita dependencias nativas en C++ |
| nodemailer ^6 | Envío de emails | Bajo | Integración con Mailpit vía SMTP local |
| uuid ^9 | IDs únicos | Bajo | Tokens únicos para invitaciones |
| node-cron ^3 | Tareas programadas | Bajo | Motor de notificaciones y morosidad |

---

# 2.3 Frontend (React)

Librerías de UI y estado del cliente.

| Paquete | Propósito | Riesgo | Justificación |
|--------|----------|--------|--------------|
| react ^18 | UI core | Bajo | SPA con Concurrent Mode |
| react-router-dom ^6 | Routing | Bajo | Navegación sin recarga de página |
| axios ^1 | HTTP client | Bajo | Interceptors para JWT automático |
| recharts ^2 | Data visualization | Bajo | Gráficos de progreso de fondos |

---

# 2.4 Herramientas de Testing & QA

Dependencias de desarrollo (no van a producción).

| Paquete | Propósito | Riesgo | Observación |
|--------|----------|--------|-------------|
| jest | Testing framework | Bajo | Mocks, coverage, assertions |
| supertest | HTTP testing | Bajo | Test E2E sin servidor real |
| mongodb-memory-server | DB en memoria | Medio | Alto consumo RAM y riesgo de timeout |

---

## ⚠️ Nota de Riesgo Arquitectónico

`mongodb-memory-server` presenta un **riesgo medio** debido a:

- Consumo elevado de memoria RAM
- Descarga de binarios MongoDB en runtime
- Posibles timeouts en suites grandes

Mitigación:
- Ejecución serial (`--runInBand`)
- Limpieza de DB entre tests
- Segmentación de suites

# 3. Limitaciones Identificadas y Mitigación (Deuda Técnica)

El desarrollo del MVP para la Entrega 1 priorizó el núcleo funcional (CRUD + reglas de negocio críticas) por sobre infraestructura avanzada y seguridad perimetral.

Esta sección documenta las limitaciones técnicas aceptadas y su plan de mitigación.

---

# 3.1 Restricciones de Infraestructura y Testing

| ID | Limitación Técnica | Impacto en el Sistema | Estrategia de Mitigación y Roadmap |
|----|-------------------|----------------------|-------------------------------------|
| L1 | Degradación de MongoDB Memory Server (MMS) | Tras ~200s de ejecución, consume memoria excesiva y provoca timeouts en suites de integración | **E1:** ejecución secuencial (`--runInBand`)  **E2:** refactor de hooks Jest (`beforeAll/afterAll`) para reutilizar conexión DB |
| L2 | Falta de Testing E2E en Frontend | Flujos UI (ej. barra de progreso) dependen de testing manual → riesgo de regresiones | **E1:** pruebas manuales documentadas  **E2:** integración de Cypress o Playwright en CI |
| L5 | SMTP local (Mailpit) | No permite envío de emails reales a internet | **Mitigación permanente:** nodemailer es agnóstico → cambiar variables `SMTP_*` a SendGrid/AWS SES sin tocar lógica |

---

# 3.2 Restricciones de Funcionalidad y Negocio

| ID | Limitación Técnica | Impacto en el Sistema | Estrategia de Mitigación y Roadmap |
|----|-------------------|----------------------|-------------------------------------|
| L3 | Pagos completamente simulados | No existe integración con pasarelas reales (Stripe, Webpay, Mach) | Se implementó patrón **Adapter** en `paymentService` → permite reemplazar mock por SDK real sin romper controladores |

---

# 3.3 Riesgos de Seguridad y Gestión de Sesión

| ID | Limitación Técnica | Impacto en el Sistema | Estrategia de Mitigación y Roadmap |
|----|-------------------|----------------------|-------------------------------------|
| L4 | No existen Refresh Tokens | JWT expira en 7 días → cierre de sesión abrupto | **E2:** implementar Silent Auth con refresh tokens en cookies HttpOnly |
| L6 | Sin Rate Limiting | APIs vulnerables a brute force y abuso (login/funds) | **E2:** agregar `express-rate-limit` con políticas por endpoint (ej. 5 req/min en auth) |

---

La arquitectura fue diseñada para permitir evolución sin refactor destructivo en E2.