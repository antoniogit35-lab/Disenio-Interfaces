# Labelling

| Tarea | Nombre del botón | Qué hace | Acción condicional |
|---|---|---|---|
| Crear una cuenta | Botón «Registrarse» | Abre el formulario de registro y crea la cuenta con email y contraseña. | Si el email ya existe o los datos no son válidos, muestra error y no crea la cuenta. Si es correcto, inicia sesión y lleva a «Mis tablones». |
| Iniciar sesión | Botón «Iniciar sesión» | Valida credenciales y abre la sesión. | Si son correctas, redirige a «Mis tablones». Si no, muestra «Credenciales incorrectas». |
| Ver mi perfil | Botón/icono «Mi perfil» | Muestra los datos de la cuenta y el plan actual. | Solo visible con sesión iniciada. |
| Editar Perfil y ajustes | Botón «Editar perfil» | Permite modificar nombre, foto y ajustes. | Si hay cambios sin guardar al salir, pide confirmación. |
| Cambiar idioma | Selector «Idioma» | Cambia el idioma de la interfaz. | Se aplica al instante y se guarda como preferencia. |
| Cambiar modo oscuro o claro | Interruptor «Modo oscuro/claro» | Alterna el tema visual. | Si está en claro pasa a oscuro y viceversa; se recuerda en la siguiente sesión. |
| Pagar para acceder al plan Premium | Botón «Hazte Premium» | Abre la pasarela de pago del plan Premium. | Si el pago es correcto, activa Premium. Si falla, muestra error y mantiene el plan actual. Se oculta si ya es Premium. |
| Crear un nuevo tablón | Botón «+ Nuevo tablón» | Crea un tablón vacío con el nombre indicado. | Si el nombre está vacío, no lo crea. Si se alcanza el límite del plan, sugiere pasar a Premium. |
| Editar un tablón | Botón «Editar tablón» | Cambia nombre, color o ajustes del tablón. | Solo si el usuario es propietario o tiene permiso de edición. |
| Borrar un tablón | Botón «Eliminar tablón» | Elimina el tablón y sus Post-its. | Pide confirmación. Solo el propietario puede hacerlo. |
| Ver mis tablones | Pestaña «Mis tablones» | Lista todos los tablones del usuario. | Si no hay ninguno, muestra mensaje vacío con botón «+ Nuevo tablón». |
| Buscar entre mis tablones | Barra «Buscar» | Filtra tablones por nombre. | Si no hay coincidencias, muestra «Sin resultados». |
| Añadir un Post-it a un tablero | Botón «+ Post-it» | Crea un Post-it en el tablero abierto. | Requiere permiso de edición en el tablero. |
| Editar un Post-it | Botón «Editar» (lápiz) | Modifica el texto y color del Post-it. | Si el tablero es compartido y otro lo está editando, avisa del conflicto. |
| Subir una imagen a un Post-it | Botón «Adjuntar imagen» | Sube y asocia una imagen al Post-it. | Si el formato o tamaño no es válido, muestra error. Puede tener límite de tamaño según el plan. |
| Añadir recordatorios para un Post-it | Botón «Recordatorio» (campana) | Programa una notificación en la fecha y hora elegidas. | Si la fecha ya pasó, no permite guardarlo. Al llegar la hora, envía la notificación. |
| Implementar planificación Scrum | Botón «Scrum» | Activa columnas (Por hacer, En curso, Hecho) y estados en el tablero/Post-it. | Al mover un Post-it de columna, actualiza su estado. |
| Añadir/quitar amigos | Botón «Añadir amigo» / «Eliminar amigo» | Envía una solicitud o elimina la amistad. | Si ya es amigo, muestra «Eliminar»; si no, «Añadir». La solicitud debe ser aceptada. |
| Añadir/quitar amigos a un tablero existente | Botón «Invitar» / «Quitar del tablero» | Da o retira acceso de un amigo al tablero. | Solo el propietario; el invitado debe ser amigo. |
| Crear un tablero conjunto | Botón «Tablero conjunto» | Crea un tablero compartido con amigos elegidos. | Requiere al menos un amigo seleccionado. |
| Crear un grupo de trabajo | Botón «Nuevo grupo» | Crea un grupo con nombre y miembros. | Si no hay nombre o miembros, no se crea. |
| Chatear con amigos | Botón «Chat» | Abre la conversación con un amigo. | Si el amigo está desconectado, el mensaje se entrega al conectarse. |
| Ponerse en contacto con soporte | Botón «Soporte» | Abre formulario de contacto con el equipo. | Al enviar, confirma el envío; si falta el asunto o mensaje, muestra error. |
| Recuperar la contraseña | Enlace «¿Olvidaste tu contraseña?» | Envía un email con enlace para restablecerla. | Si el email no existe, muestra mensaje genérico. El enlace caduca. |
| Ver el perfil de los amigos | Botón «Ver perfil» | Muestra el perfil público de un amigo. | Solo si son amigos o el perfil es público. |
| Reportar a otro usuario | Botón «Reportar» | Envía un reporte con motivo a moderación. | Pide elegir motivo y confirmar; no se puede reportar dos veces seguidas. |
| Cerrar Sesión | Botón «Cerrar sesión» | Termina la sesión y vuelve al login. | Si hay cambios sin guardar, avisa antes. |
| Eliminar la cuenta | Botón «Eliminar cuenta» | Borra la cuenta y sus datos de forma permanente. | Pide contraseña y confirmación; tras borrar, cierra sesión. |
