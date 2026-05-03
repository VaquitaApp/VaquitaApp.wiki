**🧪 Tipos de Pruebas**

El objetivo de las pruebas en esta primera entrega, era corroborar que se cumple en totalidad los requisitos y criterios de aceptación definidos por el equipo, de forma tal, que todo el tipo de pruebas diseñadas y ejecutadas, fueron realizadas con base en las HU establecidas.

A continuación un resumen.

## 1. Pruebas Unitarias (Backend)
Validan lógica aislada de modelos y servicios sin dependencias HTTP.

| Suite | Qué prueba | Tests |
|------|-----------|-------|
| Fund.test.js | Esquema, pre-validate, campos condicionales | 9 |
| User.test.js | Email lowercase, bcrypt, comparePassword | 6 |
| paymentService.test.js | processPayment retorna sim_* | 4 |
| emailService.test.js | HTML emails mora: cuotas, libre, minAmount | 6 |
| notificationService.test.js | shouldSendReminder: umbrales, modo sostenido | 9 |

---

## 2. Pruebas de Integración (Backend)
Flujo completo:

```
request → middleware → route → model → response
```

Ejecutadas contra MongoDB en memoria.

### Organización de tests

- **Por HU** (`tests/integration/HUxx/`)
  - IDs `TC-HUxx-yy`
  - Mapeados a criterios de aceptación

- **Por ruta** (`tests/integration/routes/`)
  - Cobertura exhaustiva por endpoint

### Suites

| Suite | Tests |
|------|------|
| auth.test.js | 16 |
| funds.test.js | 39 |
| fund-detail.test.js | 43 |
| contributions.test.js | 24 |
| participants.test.js | 43 |
| fundAccess.test.js | 6 |
| notificationService (integ.) | 5 |
| HU05-1 a HU18 (por HU) | 103 |

---

## 3. Pruebas E2E (Backend)

- `happyPath.test.js`:

```
Registro → Login → Crear → Invitar → Aceptar → Aportar → Pagar → completed
```

---

## 4. Pruebas de Frontend (Manual)

| Flujo | Verificación |
|------|-------------|
| Registro + verificación email | Formulario, validación RUT, email en Mailpit |
| Login + redirección | JWT, redirect a /fondos |
| Crear fondo | Campos condicionales cuota/libre |
| Detalle del fondo | Barra de progreso, participantes, mensajes |
| Editar fondo | Campos bloqueados visualmente |
| Eliminar fondo | Modal "ELIMINAR" |
| Invitar participante | Búsqueda, reenvío |
| Pago simulado | MockPaymentForm, animación |

---

## 5. Pruebas de Backend (Manual — Mailpit)

| Flujo | Verificación |
|------|-------------|
| Email de verificación | Link funcional en Mailpit |
| Invitación | Links Aceptar/Rechazar |
| Alerta de mora | Contenido cuota vs libre |
| Notificación de cambios | Email al editar |
| Cancelación | Email a participantes |

## 6. Comandos de ejecución de pruebas:
## Suite completa (modo serial)

```bash
cd server && MONGOMS_VERSION=7.0.3 npx jest --runInBand --verbose
```

- Ejecuta toda la suite
- Aproximadamente ~228s
- `--runInBand` evita conflictos con MongoDB en memoria

---

## Ejecutar una sola HU

```bash
MONGOMS_VERSION=7.0.3 npx jest tests/integration/HU06 --verbose
```

- Útil para desarrollo enfocado
- Ejecuta solo los tests de una historia de usuario

---

## Ejecutar múltiples HU específicas

```bash
MONGOMS_VERSION=7.0.3 npx jest tests/integration/HU06 tests/integration/HU08 tests/integration/HU09 tests/integration/HU10 --verbose
```

- Corre un subconjunto de HUs
- Aproximadamente ~15s
- Ideal para validar cambios rápidos

Para más detalles sobre las pruebas realizadas, se deja a continuación el enlace al archivo csv. con todas las pruebas documentadas.
- enlace: https://docs.google.com/spreadsheets/d/18ffjbcJOvSHrjEsE70MRz3dxS_sY5UMG/edit?usp=sharing&ouid=106604279233608179190&rtpof=true&sd=true