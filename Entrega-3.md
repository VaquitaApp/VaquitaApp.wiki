# Entrega 3 — Pruebas de interfaz E2E con Puppeteer

Informe de experiencia de la Entrega 3 de VaquitaApp. El objetivo de esta entrega es
incorporar un conjunto de pruebas de interfaz (E2E/UI) sobre el MVP construido en la
Entrega 1 e integrado al pipeline CI/CD en la Entrega 2.

## Objetivo de la Entrega 3

- Cubrir escenarios críticos de usuario final con pruebas automatizadas de extremo a extremo.
- Integrar la ejecución de E2E al pipeline existente (GitHub Actions), de modo que cada push
  o PR a `develop` / `main` ejecute las pruebas automáticamente.
- Marcar el build como fallido si cualquier prueba E2E falla.
- Guardar evidencia (reportes, screenshots) y notificar el resultado a Slack.

## Herramienta E2E elegida

**Puppeteer** (v22) con **Jest** como test runner.

La pauta indica Selenium como opción por defecto, pero permite usar alternativas. Se eligió
Puppeteer porque:

- Ya se usa Node.js en todo el stack (server y client), por lo que no requiere un entorno
  adicional.
- Integración directa con Chromium headless, sin driver externo (ChromeDriver, geckodriver).
- API moderna basada en Promises / async-await, compatible con el History API de React Router
  (crítico para una SPA — ver sección de problemas).
- Configuración mínima para CI: un único `npm install` en `e2e/` instala Chromium
  automáticamente.

## Set de pruebas E2E

Se implementaron **16 tests** distribuidos en tres suites.

### Suite `auth.e2e.test.js` — Autenticación (5 tests)

| ID | Descripción | Qué valida |
|----|-------------|------------|
| TC-E2E-AUTH-01 | Login válido redirige a /fondos | `btn-nuevo-fondo` visible + URL contiene `/fondos` |
| TC-E2E-AUTH-02 | Contraseña incorrecta muestra error | `login-error` visible con texto de error |
| TC-E2E-AUTH-03 | Submit deshabilitado con < 6 chars | `button.disabled === true` con contraseña "123" |
| TC-E2E-AUTH-04 | Logout redirige a /login | `login-form` visible tras hacer logout |
| TC-E2E-AUTH-05 | Ruta protegida sin sesión redirige | URL contiene `/login` al navegar a `/fondos` sin sesión |

### Suite `funds.e2e.test.js` — Gestión de fondos (7 tests)

| ID | Descripción | Qué valida |
|----|-------------|------------|
| TC-E2E-FUND-01 | Crear fondo libre | URL del detalle coincide con `/fondos/:id` |
| TC-E2E-FUND-02 | Campo nombre required | `validity.valid === false` cuando está vacío |
| TC-E2E-FUND-03 | Fondo creado aparece en listado | Nombre visible en los `fund-card` del listado |
| TC-E2E-FUND-04 | Detalle muestra nombre correcto | `fund-detail-name` contiene el nombre exacto |
| TC-E2E-FUND-05 | Editar nombre del fondo | `fund-detail-name` muestra el nombre editado tras guardar |
| TC-E2E-FUND-06 | Filtrar por texto | Los cards filtrados contienen el texto buscado |
| TC-E2E-FUND-07 | Eliminar fondo | Fondo no aparece en el listado tras confirmar eliminación |

### Suite `navigation.e2e.test.js` — Navegación y directorio (4 tests)

| ID | Descripción | Qué valida |
|----|-------------|------------|
| TC-E2E-NAV-01 | Navbar muestra links principales | `nav[aria-label="Principal"]` contiene "Mis fondos" y "Directorio público" |
| TC-E2E-NAV-02 | /directorio accesible sin login | URL permanece en `/directorio` (ruta pública) |
| TC-E2E-NAV-03 | Directorio no muestra error de carga | Body no contiene "No se pudo cargar el directorio" |
| TC-E2E-NAV-04 | /perfil carga la vista de perfil | URL contiene `/perfil` + contenido del perfil visible |

### Escenarios críticos cubiertos

- **Autenticación completa:** login válido, credenciales incorrectas, logout, rutas protegidas.
- **CRUD de fondos:** crear → listar → ver detalle → editar → eliminar.
- **Validaciones client-side:** campo requerido, botón deshabilitado por longitud mínima.
- **Búsqueda / filtro:** debounce y filtrado por texto en el listado.
- **Navegación:** acceso a vistas principales, rutas públicas vs. protegidas.

## Cómo ejecutar localmente

### Prerrequisitos — servicios activos

Los tres servicios deben estar corriendo antes de ejecutar los tests.

```bash
# Opción A — Docker Compose (recomendado)
docker compose up -d mongodb mailpit server
cd client && npm run dev   # frontend con Vite dev server

# Opción B — todo manual
mongod                     # MongoDB en localhost:27017
cd server && npm run dev   # backend en localhost:3001
cd client && npm run dev   # frontend en localhost:5173
```

> **`VITE_API_URL`:** El Vite dev server necesita saber dónde está el backend.
> Si no existe `client/.env`, todas las llamadas API van al puerto equivocado y el login falla.
>
> ```bash
> # client/.env  (crear si no existe — no se commitea)
> VITE_API_URL=http://localhost:3001/api
> ```
>
> Reiniciar el dev server después de crear el archivo.

### Ejecutar los tests

```bash
# Primera vez — instalar dependencias de Puppeteer
cd e2e && npm install

# Crear el usuario E2E en MongoDB (repetir cada vez que se limpie la DB)
cd e2e && node seed.js

# Correr los 16 tests
cd e2e && npm test

# Con reporte guardado en e2e/reports/e2e-result.txt
cd e2e && npm run test:report
```

### Resultado esperado

```
PASS tests/auth.e2e.test.js       (5 tests)
PASS tests/funds.e2e.test.js      (7 tests)
PASS tests/navigation.e2e.test.js (4 tests)

Test Suites: 3 passed, 3 total
Tests:       16 passed, 16 total
```

### Atajos con Makefile

```bash
make e2e          # instala deps + seed + corre tests
make e2e-report   # igual pero guarda reporte en e2e/reports/
make e2e-seed     # solo ejecuta el seed
make e2e-install  # solo instala dependencias
```

## Integración con CI/CD

### Dónde está el job E2E

El pipeline completo está en `.github/workflows/node.js.yml`. El job E2E se llama `e2e` y
depende del job `build-and-test`: solo se ejecuta si las pruebas unitarias y el build del
cliente pasan primero.

```
push / PR a develop o main
    │
    ▼
[Job 1: build-and-test]
  • Tests unitarios e integración del servidor
  • Lint del cliente
  • Build del cliente
    │
    │ solo si Job 1 pasa
    ▼
[Job 2: e2e]
  • Levanta MongoDB 7 como service container
  • Inicia el servidor Express en background
  • Buildea el cliente con Vite → lo sirve con `serve` en puerto 5173
  • Verifica con curl que ambos servicios responden
  • Instala dependencias E2E y ejecuta el seed
  • Corre los 16 tests E2E con Puppeteer
  • Sube screenshots como artifacts (retención 7 días)
  • Notifica resultado a Slack
```

### Qué gatilla el pipeline

```yaml
on:
  push:
    branches: [ develop, main ]
  pull_request:
    branches: [ develop, main ]
```

Cualquier push o PR a `develop` o `main` dispara el pipeline completo.

### Variables de entorno críticas

| Variable | Valor en CI | Por qué |
|----------|-------------|---------|
| `VITE_API_URL` | `http://localhost:3001/api` | Se bake en el build de Vite. Sin esta variable el login falla |
| `BASE_URL` | `http://localhost:5173` | URL base que usan los tests de Puppeteer |
| `MONGO_URI` | `mongodb://localhost:27017/vaquitaapp_e2e` | DB aislada para E2E, no contamina la de tests unitarios |
| `E2E_EMAIL` / `E2E_PASSWORD` | `e2e@vaquitaapp.test` / `E2ePassword1!` | Credenciales del usuario creado por el seed |

## Contenido del informe

| Sección | Página |
|---|---|
| Documentación técnica completa (arquitectura E2E, data-testids, tests, CI) | [E2E — Cambios Entrega 3](E2E-Cambios-Entrega3) |
| Evidencia del trabajo | [Evidencia del trabajo — Entrega 3](Evidencia-del-trabajo-entrega-3) |
| Problemas encontrados y soluciones | [Problemas y soluciones — Entrega 3](Problemas-y-soluciones-entrega-3) |

## Evidencias

Las evidencias de ejecución están en la página [Evidencia del trabajo — Entrega 3](Evidencia-del-trabajo-entrega-3) e incluyen:

- Capturas de los jobs CI pasando en GitHub Actions.
- Log completo de la ejecución de los 16 tests E2E.
- Screenshots capturados automáticamente por el helper en caso de fallo.
- Notificaciones Slack con el resultado del pipeline.

## Problemas encontrados y soluciones

Los problemas técnicos con mayor impacto se documentan en detalle en
[Problemas y soluciones — Entrega 3](Problemas-y-soluciones-entrega-3). Resumen:

| Problema | Solución |
|----------|----------|
| `waitForNavigation` produce timeout en la SPA (React Router usa History API, no HTTP) | Reemplazar por `waitForSelector` del elemento destino |
| `page.waitForURL` no disponible en Puppeteer v22 | Implementar `waitForURL` propio con `page.waitForFunction` |
| `page.waitForTimeout` deprecado en Puppeteer v22 | Reemplazar por `await new Promise(r => setTimeout(r, ms))` |
| `ConfirmModal` React vs `window.confirm` nativo | Agregar `data-testid` al modal e interactuar con el DOM |
| `seed.js` importando modelo desde `server/` causa timeout (instancias de mongoose distintas) | Definir schema inline en `seed.js` usando la conexión local |
| Ubuntu 24.04: `libasound2` renombrado a `libasound2t64` | Actualizar el nombre del paquete en el workflow |
| Inputs `type="date"` controlados por React ignoran `page.type()` | Usar `nativeInputValueSetter` vía `page.evaluate()` |

## Cápsula de video

El video de la Entrega 3 está disponible en: *(enlace pendiente)*

La cápsula cubre: herramienta E2E utilizada, set de pruebas implementado, integración con el
pipeline, problemas encontrados y cómo se resolvieron.
