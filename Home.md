# VaquitaApp

Bienvenido a la documentación oficial de **VaquitaApp**, plataforma desarrollada para la asignatura INF331 Pruebas de Software (Entrega 1).

## Resumen del Proyecto

**VaquitaApp** es una plataforma web orientada a la gestión transparente y eficiente de fondos colectivos digitales (comúnmente conocidos como "juntas", "cuotas" o "vaquitas").

El propósito principal del sistema es resolver el problema de la trazabilidad y la cobranza en la organización de eventos financieros grupales. Para ello, el sistema define dos roles principales:

- **Organizador:** Encargado de crear el fondo, definir el objetivo, monto meta, fecha límite y frecuencia de aportes. Gestiona a los participantes y tiene la facultad de cerrar el fondo o solicitar el desembolso una vez cumplida la meta.
- **Participante:** Usuario invitado a un fondo que puede aceptar o rechazar la invitación. Una vez dentro, realiza aportes y el sistema lleva el registro de su estado (al día, pendiente o en mora).

Al centralizar esta información, VaquitaApp elimina la ambigüedad en los pagos informales y provee métricas visuales del progreso de recolección.

## Descripción del Trabajo Realizado

Durante esta **Entrega 1**, se estableció el Minimum Viable Product (MVP) funcional y estable, integrando el flujo completo de vida de un fondo:

- **Autenticación y Seguridad:** Registro e inicio de sesión con JWT. Flujo estricto de verificación de correo electrónico mediante tokens UUID sin expiración.
- **Gestión de Usuarios:** Perfil de usuario con soporte para cuenta bancaria de destino. Flujo seguro de eliminación de cuenta mediante token de confirmación.
- **CRUD de Fondos y Directorio:** Creación, edición, visualización y eliminación de fondos con restricciones de negocio. Directorio público de fondos.
- **Motor de Aportes y Cuotas:** Sistema bimodal para fondos (`free` o `quota`). Para fondos por cuotas, validación lógica que calcula cuotas pendientes y restringe pagos al monto exacto adeudado.
- **Simulación de Pagos:** Proveedor de pagos simulado con transacciones tipo `sim_`.
- **Recordatorios y Notificaciones:** Envío de correos de invitación, notificaciones de cambios de estado del fondo y un cron job para morosidades.

## Evidencia del Trabajo Realizado

A la fecha, el sistema cuenta con un respaldo robusto sustentado por **89 tests automatizados** (Unitarios, Integración y E2E).

### Interfaces del Sistema

- ![Pantalla de Inicio de Sesión y Registro](placeholder_login.png)
- ![Dashboard y Directorio Público de Fondos](placeholder_dashboard.png)
- ![Detalle de Fondo y Panel de Aportes](placeholder_detalle_fondo.png)

### Ejemplos de Implementación

**Validación Estricta de Cuotas:**

```javascript
// Cálculo de cuotas pendiente a pagar según el tiempo transcurrido
const periodsElapsed = calculatePeriodsElapsed(
  fund.createdAt,
  new Date(),
  fund.frequency,
);
const pendingQuotas = Math.max(0, periodsElapsed - paidPeriods);

if (fund.type === "quota" && amount !== pendingQuotas * fund.quotaAmount) {
  throw new Error(
    `Monto inválido. Debes pagar el equivalente a las cuotas pendientes (${pendingQuotas}) por un total de ${pendingQuotas * fund.quotaAmount}`,
  );
}
```
