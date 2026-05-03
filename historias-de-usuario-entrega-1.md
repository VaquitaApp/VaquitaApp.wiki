# 📖 Backlog de Producto — Historias de Usuario (Entrega 1)

Este documento detalla las Historias de Usuario (HU) y sus respectivos Criterios de Aceptación que definen el alcance funcional de la plataforma. Este es el contrato de negocio exacto extraído de Jira.

---

### HU05-1: Inicio de Sesión
**Descripción:**
Como usuario, quiero iniciar sesión para crear fondos o visualizar aquellos en los que participo.

**Criterios de Aceptación:**
* El sistema debe permitir el ingreso mediante correo electrónico y contraseña.
* El sistema debe validar que ambos campos no estén vacíos antes de enviar la solicitud.
* La interfaz debe mostrar errores ante credenciales inválidas (correo, contraseña).
* El login exitoso debe generar un token de sesión y redirigir al dashboard.
* El token debe tener una expiración de 7 días.
* Si la contraseña tiene menos de 6 caracteres, el sistema no permite iniciar sesión.

---

### HU05-2: Registro de Usuario
**Descripción:**
Como usuario nuevo, quiero registrarme con mis datos personales, para acceder a la plataforma.

**Criterios de Aceptación:**
* El formulario valida campos obligatorios: nombre, RUT, correo electrónico y contraseña.
* El RUT debe tener formato chileno válido (XX.XXX.XXX-X) y superar la validación de dígito verificador con módulo 11. La validación ocurre en cliente y servidor.
* No se permite registrar un correo o RUT ya existente en el sistema.
* La contraseña debe tener mínimo 6 caracteres.
* El usuario elige su tipo: Persona natural u Organización. Este campo es informativo y no afecta permisos ni funcionalidades.
* Las contraseñas se almacenan encriptadas en la base de datos (bcrypt).
* Al completar el formulario correctamente, el sistema envía un email de verificación al correo registrado. El usuario debe hacer clic en el enlace del email para activar su cuenta.
* El login queda bloqueado hasta que el email sea verificado. El servidor retorna 403 si se intenta iniciar sesión sin verificar.
* La interfaz muestra mensajes de error descriptivos ante campos inválidos, RUT inválido, correo ya registrado o RUT ya registrado.
* El sistema no permite el registro si algún campo obligatorio está vacío.
* El sistema solo permite letras o espacios, para rellenar el campo del nombre.

---

### HU06: Crear Fondo Colectivo (Create)
**Descripción:**
Como organizador de un fondo quiero crear un fondo definiendo su nombre, descripción, objetivo, monto esperado, frecuencia de aporte y fecha límite, para iniciar una colecta formal.

**Criterios de Aceptación:**
* El sistema debe permitir ingresar los campos: nombre, objetivo, monto esperado, fecha de cierre, y tipo de fondo (Público o Privado), junto con la cuenta a la cual destinará el organizador el monto aportado por el participante al final del ciclo del fondo. 
* El sistema debe registrar quién es el organizador del fondo.
* El sistema debe validar que todos los campos obligatorios estén completos.
* El sistema debe validar que el monto esperado sea mayor a cero.
* El sistema debe validar que la fecha de cierre sea posterior a la fecha actual.
* El sistema debe registrar automáticamente al usuario creador como organizador del fondo.
* Al crear el fondo exitosamente, el sistema debe guardar la información en la base de datos.
* Tras la creación exitosa, el usuario debe ser redirigido a la vista de detalle del fondo.
* Si ocurre un error en la creación, la interfaz debe mostrar un mensaje de error claro.
* El fondo acepta montos libres, es decir, cada persona puede aportar el monto que quiera, tal que sea mayor a cero.
* El fondo debe tener una fecha de cierre menor a 1 año.
* El sistema debe permitir crear fondos con cuotas por participantes, tal que paguen cada cierto tiempo al fondo.
* Si el fondo creado es con cuota, entonces debe fijar el monto que paga cada participante y la frecuencia de pago.
* Si se agrega un participante al fondo con cuota, entonces este deberá pagar el monto definido por el organizador.
* El fondo con cuota debe permitir agregar más participantes.
* El sistema debe permitir subir o proporcionar una URL de una imagen de portada para el fondo, dando personalización.
* Para fondos libres, el organizador debe poder opcionalmente definir un monto mínimo de aporte.
* En la cuenta bancaria destinataria, permitir seleccionar opciones modernas como Tenpo, Mach o MercadoPago, no solo cuentas bancarias tradicionales.
* Para fondos con cuota, el sistema debe calcular y mostrar en el formulario el monto mínimo sugerido por cuota, calculado como la meta total dividida en la cantidad de periodos entre la creación del fondo y la fecha límite según la frecuencia de pago. El formulario debe ofrecer un acceso directo para usar el valor sugerido.
* El sistema debe rechazar la creación de un fondo con cuotas cuyo monto por cuota sea inferior al mínimo calculado según la duración y frecuencia del fondo. El mensaje de error debe indicar el monto mínimo requerido y el número de cuotas.

---

### HU07: Visualizar Mis Fondos (Read - Listar)
**Descripción:**
Como usuario autenticado, quiero ver mi perfil con el historial de fondos para acceder rápidamente a mis compromisos.

**Criterios de Aceptación:**
* Lista de fondos activos e históricos.
* Mostrar monto total aportado por fondo.
* Mostrar tarjetas con nombre, objetivo, fecha de cierre y estado del fondo.
* Barra de búsqueda para filtrar la lista en tiempo real.
* Si no hay fondos, mostrar mensaje informando.
* Si no hay coincidencias con la búsqueda, se debe mostrar un mensaje indicando que no se encontraron resultados.
* El sistema debe listar únicamente los fondos en los que el usuario participa o es organizador.
* El sistema debe manejar correctamente estados del fondo (por ejemplo: activo, cerrado, completado).

---

### HU08: Ver Detalle y Progreso del Fondo (Read - Detalle)
**Descripción:**
Como participante, quiero ver la meta recaudada, quiénes están al día y quiénes están pendientes para asegurar transparencia.

**Criterios de Aceptación:**
* Poder ver una barra de progreso visual funcional.
* Ver una lista de participantes que diferencie visualmente los estados de pago.
* El sistema no debe romperse ni generar errores si el monto recaudado supera el monto esperado. Debe reflejar porcentaje de aportes extras.
* Debe existir una lista que permita diferenciar los usuarios que están “al día” y los que están “pendientes”.
* El panel del fondo en particular, debe indicar la frecuencia, es decir, cada cuánto una persona aporta x monto al fondo.
* El detalle del fondo debe tener una sección donde los participantes puedan manejar mensajes o comentarios cortos (ej: transferido, saludos!).
* El organizador y participantes deben poder descargar un csv básico con la lista de participantes y estado de aportes.
* Botón rápido para copiar el enlace del fondo al portapapeles o compartir por WhatsApp.

---

### HU09: Editar Fondo
**Descripción:**
Como organizador de un fondo, quiero poder modificar los datos del fondo para corregir información sin tener que eliminarlo y recrearlo.

**Criterios de Aceptación:**
* Solo el organizador puede editar el fondo. Cualquier otro usuario recibe HTTP 403.
* No se puede editar un fondo en estado completado o cerrado. El sistema devuelve HTTP 422 con mensaje "El fondo no está activo".
* Mientras no existan aportes registrados, todos los campos son editables: nombre, descripción, objetivo, monto esperado, fecha límite, cuenta destinatario, frecuencia, monto de aporte por participante, visibilidad.
* Una vez que existe al menos un aporte, los campos `montoEsperado`, `fechaLimite`, `cuentaDestinatario`, `frecuencia` y `montoAportePorParticipante` quedan bloqueados. El sistema devuelve HTTP 422 con mensaje descriptivo si se intenta modificarlos.
* Los campos nombre, descripción, objetivo y visibilidad permanecen editables siempre (mientras el fondo esté activo).
* La UI deshabilita visualmente los campos bloqueados e indica el motivo al usuario.
* Al guardar, se aplican las mismas validaciones de formato que al crear el fondo (HU06).
* Los cambios se reflejan inmediatamente en la vista de detalle del fondo (HU08).
* Si el organizador edita campos sensibles (objetivo o descripción) después de haber invitado a gente al fondo, debe quedar registro visible para los participantes ("el organizador actualizó la descripción el 20 de mayo").
* Si se aplaza la fecha límite, el sistema debe notificar automáticamente por correo a participantes.
* La vista de edición muestra el botón de confirmación con el texto 'Guardar cambios'.
* Si no se detectan cambios en los campos editables al presionar 'Guardar cambios', el sistema retorna a la vista de detalle sin enviar petición al servidor.

**Notas Técnicas:**
* Endpoint: `PATCH /fondos/:id`
* Validar `fondo.estado === 'activo'` antes de cualquier cambio.
* Si `aportes.length > 0`, rechazar cambios en campos bloqueados con HTTP 422.

---

### HU10: Eliminar / Cancelar Fondo (Delete)
**Descripción:**
Como organizador, quiero cancelar un fondo si ya no es necesario.

**Criterios de Aceptación:**
* Confirmar obligatoriamente antes de eliminar.
* No perder el historial de movimientos.
* Restricción: No se puede eliminar si ya hay dinero recaudado.
* Si un fondo se elimina y ya tenía participantes invitados (sin dinero recaudado), el sistema debe enviar un correo automático notificando la cancelación para evitar confusiones.
* Para evitar accidentes graves, al intentar eliminar o cerrar un fondo, el usuario debe escribir la palabra ELIMINAR o ingresar su contraseña.
* Agregar capacidad de “pausa” para un fondo temporalmente (nadie puede aportar) sin eliminarlo.

---

### HU11: Invitar/Eliminar Participante
**Descripción:**
Como organizador de un fondo, quiero poder invitar y eliminar participantes para gestionar quiénes forman parte del fondo.

**Criterios de Aceptación:**
* Solo el organizador del fondo puede invitar y eliminar participantes.
* El organizador busca usuarios registrados por nombre o correo y los selecciona desde un listado. El sistema envía un email de invitación con links de Aceptar / Rechazar.
* Si el invitado acepta, aparece en la lista de participantes del fondo. Si rechaza, no queda en la lista.
* El sistema no permite invitar a un usuario que ya sea participante aceptado del fondo.
* Si ocurre un error al invitar, la interfaz muestra un mensaje de error claro.
* El organizador puede volver a invitar a un usuario que haya rechazado la invitación o que tenga una invitación pendiente, mientras el fondo esté activo. El sistema invalida el token anterior y emite uno nuevo.
* Una invitación no puede aceptarse ni rechazarse si el fondo está completado o cerrado, o si se ha superado la fecha límite. El sistema muestra un mensaje informativo al usuario.
* Se puede eliminar un participante que nunca haya realizado una transacción.
* Si se intenta eliminar un participante con una o más transacciones registradas, el sistema muestra un mensaje de error.
* Al re-invitar a un usuario con invitación pendiente o rechazada, el sistema emite un nuevo token e invalida el anterior. Solo existe una invitación válida por usuario en cada momento.
* Un token de invitación es invalidado automáticamente tras ser utilizado (aceptar o rechazar). Intentar reusar el mismo enlace devuelve un error de recurso no encontrado.
* El organizador recibe por correo la solicitud de acceso de un usuario no miembro de un fondo público activo, con opciones Aceptar / Rechazar.
* Al aceptar la solicitud de acceso, el usuario pasa a ser participante del fondo y recibe notificación por correo electrónico.
* Al rechazar la solicitud de acceso, el usuario no se agrega al fondo.

---

### HU12: Registrar Aporte (Create/Update)
**Descripción:**
Como participante/organizador, quiero registrar un aporte monetario al fondo para que el monto se sume al total recaudado.

**Criterios de Aceptación:**
* El sistema debe proveer un formulario con campos para ingresar el monto a aportar.
* Debe validar que el monto ingresado sea mayor a cero y no tenga caracteres inválidos.
* Procesar pago de forma exitosa, generar un registro exitoso detallado (quién pagó, qué fondo, cuánto y cuándo).
* El monto recaudado global del fondo debe incrementar y la barra de progreso debe recalcularse y reflejar el cambio.
* Si el aporte cubre o supera la cuota asociada, el estado del participante debe cambiar a “al día”. 

---

### HU13: Listado de Fondos Disponibles para Ingresar
**Descripción:**
Como usuario autenticado, quiero ver un listado de fondos públicos disponibles, para poder unirme a aquellos que me interesen.

**Criterios de Aceptación:**
* El sistema debe mostrar un listado de fondos públicos disponibles.
* El usuario debe estar autenticado para acceder a esta funcionalidad.
* Cada fondo debe mostrarse en formato de tarjeta con información básica: Nombre del fondo, Objetivo, Monto recaudado, Monto esperado, Fecha de cierre.
* El sistema no debe mostrar fondos en los que el usuario ya participa.
* El sistema debe permitir acceder al detalle del fondo desde el listado.
* Debe existir una barra de búsqueda para filtrar fondos por nombre.
* El sistema debe permitir aplicar filtros opcionales (ej: estado del fondo).
* Si no existen fondos disponibles, se debe mostrar un mensaje informativo claro.
* La información mostrada debe estar actualizada con los datos de la base de datos.
* Si ocurre un error al cargar los fondos, la interfaz debe mostrar un mensaje de error claro.

---

### HU14: Ver Detalle del Fondo
**Descripción:**
Como usuario participante u organizador, quiero ver el detalle de un fondo, para conocer su estado, participantes y avances.

**Criterios de Aceptación:**
* El sistema debe permitir acceder al detalle de un fondo desde la sección Listados de Fondos (si este es público), o desde la sección Visualizar mis Fondos.
* El usuario debe estar autenticado para acceder a esta vista.
* El sistema debe mostrar la siguiente información del fondo: Nombre del fondo, Descripción, Objetivo, Monto esperado, Monto recaudado, Fecha límite, Estado del fondo (activo, cerrado, completado), Tipo de fondo (cuotas/libre), Visibilidad (público/privado), Número de participantes (incluyendo al organizador), y Monto mínimo de aporte (solo para fondos de tipo libre con monto mínimo definido).
* El sistema debe mostrar una lista de participantes del fondo, incluyendo al organizador. El conteo total de participantes mostrado incluye al organizador.
* El sistema debe mostrar el historial de aportes realizados.
* El sistema debe mostrar el progreso del fondo (porcentaje recaudado).
* Si el fondo es privado, solo pueden acceder a su detalle: el organizador, los participantes con invitación aceptada, y los participantes con invitación pendiente. Los usuarios sin ninguna relación con el fondo reciben acceso denegado.
* Si el fondo es público, cualquier usuario autenticado puede acceder a su detalle.
* La información mostrada debe estar actualizada con los datos de la base de datos.
* Si ocurre un error al cargar la información, se debe mostrar un mensaje de error claro.
* Un usuario autenticado no miembro de un fondo público activo puede solicitar unirse al organizador desde la vista de detalle. El sistema envía un correo al organizador con opciones Aceptar / Rechazar.
* Tras enviar la solicitud de acceso, la interfaz reemplaza el botón "Solicitar unirse" por un mensaje de confirmación. El botón no vuelve a aparecer en la misma sesión.
* Un usuario que ya tiene una invitación pendiente del organizador no puede enviar una solicitud de acceso adicional desde la vista de detalle; el sistema muestra un mensaje informativo.
* Un participante con invitación pendiente visualiza un banner en la vista de detalle que le permite aceptar la invitación sin necesidad de usar el enlace del correo. Al confirmar, su estado pasa a aceptado y la vista se actualiza.

---

### HU15: Pago del monto recaudado al destinatario final
**Descripción:**
Como organizador del fondo, quiero ejecutar el pago del monto recaudado al destinatario final, para completar el ciclo del fondo y distribuir los fondos reunidos.

**Criterios de Aceptación:**
* Solo el organizador del fondo puede ejecutar la acción de pago.
* El sistema valida que el fondo tenga un saldo disponible mayor a cero antes de permitir el pago.
* El flujo de pago es simulado visualmente: la interfaz presenta un formulario de pago y el servidor registra la transacción como exitosa. Los datos quedan persistidos en el sistema.
* El sistema descuenta el monto del saldo disponible del fondo.
* El sistema registra el egreso en el historial de movimientos del fondo.
* Al completar el pago exitosamente, el fondo cambia automáticamente a estado completado.
* Si el pago es exitoso, la interfaz muestra un mensaje de confirmación.
* Si ocurre un error, la interfaz muestra un mensaje de error claro.

---

### HU16: Notificaciones y recordatorios de pago
**Descripción:**
Quiero recibir notificaciones sobre aportes pendientes y cambios importantes en el fondo, para mantenerme informado y no olvidar mis compromisos.

**Criterios de Aceptación:**

**Recordatorios automáticos de pago:**
* El sistema envía recordatorios automáticos a participantes con aportes pendientes mediante un proceso programado diario (cron).
* Las notificaciones incluyen: nombre del fondo, monto pendiente y fecha de cierre del fondo.
* Fondos con cuota: el umbral de aviso varía según la frecuencia — semanal: 2 días, quincenal: 3 días, mensual: 6 días antes del vencimiento del período actual.
* Fondos libres: el sistema notifica al participante si no ha depositado nada y queda menos del 20% de la duración total del fondo para su cierre.
* Para evitar envíos duplicados, el sistema registra la fecha del último recordatorio por participante-fondo y omite el envío si ya se notificó ese día.
* Una vez registrado el pago, el participante deja de recibir recordatorios automáticos por ese aporte.
* Modo sostenido: una vez enviado el primer recordatorio de mora, el sistema continúa enviando alertas diarias al participante hasta que regularice su situación.

**Alerta de mora manual:**
* El organizador puede enviar una alerta inmediata a los participantes en mora desde el panel del fondo activo. 
* Se considera en mora: en fondos por cuotas, el participante que tiene cuotas pendientes según los períodos transcurridos; en fondos libres, el participante que no ha realizado ningún aporte. 
* El botón "Alertar morosos" aparece únicamente cuando existe al menos un participante en mora, y aplica a cualquier tipo de fondo.

**Notificaciones de edición y estado:**
* Cuando el organizador edita cualquier campo del fondo, el sistema envía automáticamente un email informativo al organizador y a todos los participantes con estado aceptado.
* Cuando el fondo cambia a estado completado o cerrado, el sistema envía automáticamente un email informativo a todos los involucrados.
* El envío de estas notificaciones no bloquea la respuesta al usuario (fire-and-forget con manejo de errores silencioso en consola).

**Entrega:**
* Todas las notificaciones se envían por email (Mailpit en entorno local). No se implementa indicador de notificaciones en la interfaz en E1.
* Si ocurre un error al enviar, el sistema lo registra en consola y no interrumpe el flujo principal.

---

### HU17: Gestión de Perfil de Usuario
**Descripción:**
Se requiere que los usuarios autenticados puedan ver y gestionar su información personal y bancaria para mantener sus datos actualizados. Esto incluye la capacidad de pre-rellenar automáticamente el formulario de aportes.

**Criterios de Aceptación:**
* La página de perfil (`/perfil`) muestra en modo solo lectura: nombre completo, RUT (con formato XX.XXX.XXX-X) y correo electrónico.
* El usuario puede editar su cuenta bancaria preferida: banco (selección de lista), tipo de cuenta (corriente, vista, ahorro, chequera electrónica) y número de cuenta (solo dígitos).
* Al ingresar al formulario de aportes, los campos de cuenta bancaria de origen se pre-rellenan automáticamente desde la cuenta preferida guardada.
* Si el usuario modifica los datos bancarios pre-rellenados en el formulario de aportes, el sistema muestra sugerencia inline para actualizar la cuenta guardada.
* Si el usuario no tiene cuenta bancaria guardada y completa los campos en el formulario, el sistema sugiere guardar esa cuenta como preferida.
* Los cambios en la cuenta bancaria se guardan al confirmar. El sistema muestra confirmación visual.
* El campo de número de cuenta solo acepta dígitos (validado en cliente y servidor).

---

### HU18: Eliminación de Cuenta de Usuario
**Descripción:**
Como usuario autenticado, quiero poder eliminar mi cuenta de la plataforma. Esto es para ejercer mi derecho a borrar mis datos cuando ya no desee usar el servicio.

**Criterios de Aceptación:**
* En la página de perfil, existe una sección "Zona de peligro" con la opción de eliminar la cuenta.
* Al solicitar eliminación, el sistema verifica que el usuario no sea organizador de ningún fondo ni participante aceptado en ningún fondo. Si lo es, la solicitud se rechaza con mensaje explicativo.
* Mensaje de confirmar acción al solicitar la eliminación: “¿Seguro deseas eliminar tu cuenta?”.
* Si la verificación pasa, el sistema genera un token único y envía un email de confirmación al correo registrado del usuario.
* El email contiene un enlace hacia `/confirmar-eliminacion/:token` que no requiere autenticación para funcionar.
* Al acceder al enlace de confirmación, el sistema elimina permanentemente la cuenta y cierra la sesión del usuario.
* La eliminación es irreversible. La interfaz muestra advertencia clara antes de enviar la solicitud.
* Si el token es inválido o ya fue utilizado, el sistema muestra mensaje de error apropiado.