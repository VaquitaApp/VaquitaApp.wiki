# Mejoras y requerimientos — Entrega 2

Esta página documenta los dos requerimientos funcionales nuevos de la Entrega 2 y las
correcciones y mejoras comprometidas en la Entrega 1.

## Requerimientos funcionales nuevos

### Metas parciales (hitos)

- Qué hace: el organizador puede definir hitos (metas parciales) al crear o editar un fondo,
  sea de tipo libre o por cuotas, para motivar a los participantes a aportar.
- Reglas de negocio:
  - Un hito por monto: no se permite crear dos hitos con el mismo monto.
  - El monto de un hito debe ser menor a la meta total del fondo.
- Validación: en vivo (inline) en el formulario, con avisos "Monto repetido" y "Debe ser menor
  a la meta" y el botón de envío deshabilitado mientras haya un hito inválido; y en el servidor
  como fuente de verdad (modelo `Fund`).
- Dónde está en el código:
  - Cliente: `client/src/components/funds/FundForm.jsx`, `MilestonesTimeline.jsx`.
  - Servidor: `server/src/models/Fund.js` (validación en `pre('validate')`), rutas de fondos.
- Pruebas: `server/tests/HU20/integration/milestones.test.js`.

### Pago de múltiples cuotas

- Qué hace: en un fondo de tipo cuota, un participante puede pagar más de una cuota a la vez,
  e incluso pagar todas las cuotas necesarias para completar la meta del fondo.
- Por qué: si un fondo tiene menos participantes de los esperados, permite igualmente completar
  la meta.
- Dónde está en el código:
  - Servidor: `server/src/services/quotaService.js` (cuotas pendientes, cuotas pagadas y tope
    en la meta del fondo).
  - Cliente: formulario de aporte (`ContributionForm`).
- Pruebas: `server/tests/HU19/`.

## Correcciones y mejoras (compromisos de la Entrega 1)

- Mis fondos: pestaña para separar los fondos creados por el usuario de aquellos en los que fue
  invitado, de forma más sencilla.
- Tarjetas de fondo: badge que indica el rol (organizador o invitado) para diferenciarlos con
  mayor claridad.
- Botón "Limpiar filtros" que aparece al seleccionar al menos un filtro (en Mis fondos y en el
  Directorio).
- Navbar: se quitó el botón redundante con el nombre de usuario; queda uno solo que lleva al
  perfil.
- Creación de fondo por cuotas: en lugar de redondear internamente el valor de la cuota, se
  sugieren valores múltiplos de la cuota para evitar diferencias con el monto final; además se
  permite indicar un número estimado de participantes para ayudar a estimar el valor de la cuota.
- Indicador "Meta alcanzada" cuando el fondo llega a la meta antes de ejecutar el pago.
- Consolidación de versiones (Node 20 y MongoDB 7) en todos los entornos (local, Docker y CI).
