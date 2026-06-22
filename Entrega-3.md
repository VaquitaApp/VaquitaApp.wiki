# Entrega 3 — Pruebas de interfaz E2E con Puppeteer

Informe de la Entrega 3 de VaquitaApp. El objetivo es incorporar pruebas de interfaz (E2E/UI) sobre el MVP de la Entrega 1, integradas al pipeline de CI/CD de la Entrega 2.

## Objetivo de la Entrega 3

- Cubrir escenarios críticos de usuario final con pruebas de extremo a extremo.
- Integrar la ejecución de E2E al pipeline (GitHub Actions): cada push o PR a `develop` / `main` corre las pruebas.
- Marcar el build como fallido si cualquier prueba E2E falla.
- Guardar evidencia (reportes, screenshots) y notificar el resultado a Slack.

## Herramienta E2E elegida

**Puppeteer** (v22) con **Jest** como test runner. Se eligió porque:

- El stack ya usa Node.js (server y client), sin entorno adicional.
- Integración directa con Chromium headless, sin driver externo.
- API basada en Promises / async-await, compatible con el History API de React Router (clave para una SPA).
- Configuración mínima para CI: un `npm install` en `e2e/` instala Chromium.

## Set de pruebas E2E

Son **12 tests** en tres suites.

### `auth.e2e.test.js` — Autenticación (4)

| ID | Descripción | Qué valida |
|----|-------------|------------|
| TC-E2E-AUTH-01 | Login válido | Redirige a `/fondos` |
| TC-E2E-AUTH-02 | Contraseña incorrecta | Error visible, sigue en `/login` |
| TC-E2E-AUTH-03 | Logout | Vuelve a `/login` |
| TC-E2E-AUTH-04 | Ruta protegida sin sesión | Redirige a `/login` |

### `funds.e2e.test.js` — Gestión de fondos (6)

| ID | Descripción | Qué valida |
|----|-------------|------------|
| TC-E2E-FUND-01 | Crear fondo libre | URL del detalle `/fondos/:id` |
| TC-E2E-FUND-02 | Aparece en "Mis Fondos" | El nombre figura en los cards |
| TC-E2E-FUND-03 | Detalle correcto | Muestra el nombre exacto |
| TC-E2E-FUND-04 | Editar nombre | El cambio persiste |
| TC-E2E-FUND-05 | Filtro por nombre | Incluye el buscado y excluye el resto |
| TC-E2E-FUND-06 | Eliminar fondo | Desaparece tras confirmar en el ConfirmModal |

### `navigation.e2e.test.js` — Navegación (2)

| ID | Descripción | Qué valida |
|----|-------------|------------|
| TC-E2E-NAV-01 | Directorio público | Carga sin error (cards o estado vacío) |
| TC-E2E-NAV-02 | Perfil | Muestra los datos del usuario logueado |

### Escenarios críticos cubiertos

- Autenticación: login válido, credenciales incorrectas, logout, rutas protegidas.
- CRUD de fondos: crear → listar → ver detalle → editar → eliminar.
- Búsqueda / filtro por nombre (inclusión y exclusión).
- Navegación: directorio público y perfil.

## Cómo ejecutar localmente

Forma recomendada, un comando desde la raíz:

```bash
make e2e
```

Levanta el stack (MongoDB + backend + frontend) o reutiliza el que ya esté corriendo, espera a que respondan, prepara el usuario de prueba (seed), corre los 12 tests y al terminar detiene lo que haya levantado.

> Requiere **Node 20** (Puppeteer 22 no corre en Node >= 23). El repo trae `.nvmrc`; con nvm/fnm basta `nvm use`.

Resultado esperado:

```
Test Suites: 3 passed, 3 total
Tests:       12 passed, 12 total
```

Atajos: `make e2e-install` (dependencias de `e2e/`) y `make e2e-seed` (solo el seed).

## Integración con CI/CD

El pipeline (`.github/workflows/node.js.yml`) tiene tres jobs encadenados. La Entrega 3 sumó dos:

- **`e2e`** (agregado en E3): corre los 12 tests de Puppeteer; depende de `build-and-test`.
- **`deploy-staging`** (agregado en E3): despliega el backend a staging al integrar a `develop`.

```
push / PR a develop o main
        │
        ▼
[build-and-test]  unitarias/integración + lint + build
        │  (si pasa)
        ▼
[e2e]  levanta el stack, corre los 12 tests, sube reporte + screenshots, notifica a Slack
        │  (si pasa, y solo en push a develop)
        ▼
[deploy-staging]  imagen a ECR + actualiza ECS + health check
```

Variables del job E2E: `BASE_URL` (URL del frontend que abre Puppeteer) y `VITE_API_URL` (URL del backend que el frontend inyecta en su build). La base de datos del job es aislada (`vaquitaapp_e2e`). Detalle completo en [Pipeline CI/CD (GitHub Actions)](Github-Actions).

## Despliegue en la nube

La aplicación quedó desplegada en AWS (frontend en Amplify, backend en ECS, base en MongoDB Atlas), con correo real vía Brevo y deploy automático del backend a staging. Detalle en [Despliegue en AWS](Despliegue-en-AWS).

- App en vivo: https://develop.d2vrjru2oltydg.amplifyapp.com/

## Evidencias

Ejecución de la suite E2E completa, 12 tests en 3 suites, en verde:

![Suite E2E en consola, 12 tests passed en 3 suites](e2e-tests.png)

Reporte HTML que genera cada corrida (jest-html-reporters): 12 tests, 0 fallos.

![Dashboard del reporte HTML de la suite E2E](e2e-report-dashboard.png)

![Detalle del reporte E2E por caso, todos Passed](e2e-report-detail.png)

En CI, de cada ejecución del job `e2e` quedan el log de los 12 tests y el reporte HTML (artifact `e2e-reports`). Si un test falla, se captura un screenshot de la página en el mismo artifact, (en las corridas en verde no hay screenshots). Disponible en la pestaña [Actions](https://github.com/VaquitaApp/VaquitaApp/actions) del repositorio; ejemplo de corrida en verde: [run del pipeline](https://github.com/VaquitaApp/VaquitaApp/actions/runs/27896721039).

## Problemas encontrados y soluciones

| Problema | Solución |
|----------|----------|
| `waitForNavigation` da timeout en la SPA (React Router usa History API) | Esperar el elemento destino con `waitForSelector` |
| `page.waitForURL` no está en Puppeteer v22 | Utilidad `waitForURL` propia con `page.waitForFunction` |
| `page.waitForTimeout` deprecado en v22 | `await new Promise(r => setTimeout(r, ms))` |
| `ConfirmModal` de React vs `window.confirm` nativo | `data-testid` en el modal e interacción por DOM |
| `seed.js` con timeout, instancias de mongoose distintas | Schema inline en `seed.js` con la conexión local |
| Ubuntu 24.04: `libasound2` renombrado | Usar `libasound2t64` en el workflow |
| Inputs `type="date"` controlados por React ignoran `page.type()` | `nativeInputValueSetter` vía `page.evaluate()` |
| Puppeteer 22 no corre en Node >= 23 | `make e2e` usa Node 20 automáticamente |

## Pendientes / mejoras futuras

- **Producción:** levantar el ambiente desde `main` (segundo servicio ECS y base de datos de producción) y automatizar su deploy; hoy el deploy automático llega solo a staging.
- **Endurecimiento para producción:** CORS acotado al dominio del frontend, acceso de red de Atlas restringido, secretos en un gestor como Secrets Manager o SSM, y dominio propio con DKIM para mejorar la entrega de correos.
- **Cobertura E2E:** sumar flujos como aportes e invitaciones, y opcionalmente correr la suite contra el ambiente desplegado.

## Cápsula de video

- **Video:** https://www.youtube.com/watch?v=36sDp_9hETw
- **Presentación:** https://docs.google.com/presentation/d/15Gfcy3x4-Hck1BUPRlNcQ94y_jzNkZ-AxxSBsghIg0s/edit?usp=sharing
