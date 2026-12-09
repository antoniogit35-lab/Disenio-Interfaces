# Priorización de funcionalidades de Órbita

Para decidir qué entra en la primera versión y qué se queda fuera he usado el método **MoSCoW**, que clasifica cada funcionalidad en cuatro grupos: *Must* (imprescindible), *Should* (importante, pero hay alternativa), *Could* (deseable, solo si hay tiempo) y *Won't* (fuera de esta versión, pero anotada para más adelante). La pregunta que me hago con cada función es: ¿qué se rompe si la quito?.

Para decidir tengo en cuenta tres cosas: lo importante que es para el uso de la aplicación (la frecuencia de la task matrix), el esfuerzo que supone repetirla en las tres versiones del TFG y si aporta algo a la comparación entre arquitecturas.

## Tabla de priorización

| Funcionalidad | Prioridad | Versión | Motivo | Requisito |
|---|---|---|---|---|
| Registrarse, iniciar y cerrar sesión | Must | TFG | Sin cuenta no hay tableros ni equipos propios | RF-1.1 a 1.3 |
| Crear, listar y ver tableros | Must | TFG | Es el núcleo de la aplicación | RF-2.1 a 2.3 |
| Gestionar columnas | Must | TFG | Sin columnas no se pueden organizar las tarjetas | RF-3.1 |
| Crear, editar y eliminar tarjetas | Must | TFG | Son las tareas, el contenido principal | RF-3.2 |
| Mover tarjetas entre columnas | Must | TFG | Es la acción más repetida y la que más pesa en las mediciones de rendimiento | RF-3.3 |
| Recuperar la contraseña | Should | TFG | Hay una alternativa incómoda (crear otra cuenta), pero es básico en cualquier aplicación | RF-1.4 |
| Editar perfil (nombre y avatar) | Should | TFG | Útil para identificar a las personas en equipos | RF-1.5 |
| Editar y eliminar tableros | Should | TFG | Se puede vivir sin ello al principio, pero se echa de menos enseguida | RF-2.4, 2.5 |
| Crear y gestionar equipos | Should | TFG | Es lo que hace colaborativa a la aplicación | RF-4.1 |
| Invitar a una persona y responder a la invitación | Should | TFG | Sin invitaciones no hay colaboración real | RF-4.2, 4.3 |
| Asignar un tablero a un equipo | Should | TFG | Conecta tableros y equipos | RF-2.6 |
| Asignar personas a una tarjeta | Should | TFG | Reparte el trabajo dentro del equipo | RF-3.4 |
| Comentar tarjetas | Should | TFG | Permite hablar de la tarea sin salir de ella | RF-3.5 |
| Notificaciones de invitación y de asignación | Should | TFG | Avisa sin que haga falta entrar a mirar; se limita a lo esencial | RF-5.1 a 5.3 |
| Roles en el tablero (propietario, editor, lector) | Could | TFG si hay tiempo | Afina los permisos, pero sin él todos los miembros pueden editar | RF-2.7 |
| Historial básico de actividad | Could | TFG si hay tiempo | Deseable, no cambia lo que se compara entre arquitecturas | RF-3.6 |
| Aviso de comentarios en tarjetas donde participo | Could | TFG si hay tiempo | Mejora el uso, pero añade tráfico de notificaciones | RF-5.4 |
| Buscar entre mis tableros | Won't | Futuro | Con pocos tableros no hace falta; llegará con más uso | — |
| Subir imágenes a una tarjeta | Won't | Futuro | Añade almacenamiento de archivos y complica las tres versiones | — |
| Recordatorios y tareas periódicas | Won't | Futuro | Es la carencia más citada en las reseñas de Google Play | — |
| Vista de calendario y diagrama de Gantt | Won't | Futuro | Alto coste de desarrollo; la competencia lo deja para planes de pago | — |
| Barra de progreso y modo concentración | Won't | Futuro | Valor diferencial, pero fuera del alcance del TFG | — |
| Plantilla Scrum para tableros | Won't | Futuro | Se puede conseguir creando las columnas a mano | — |
| Cambiar idioma y modo oscuro | Won't | Futuro | Mejoras de comodidad sin impacto en el estudio | — |
| Eliminar la cuenta | Won't | Futuro | Se resuelve borrando los datos de prueba al terminar el proyecto | — |
| Amigos, chat y reportar usuarios | Won't | Futuro | Requieren moderación y un servicio nuevo en tiempo real | — |
| Soporte dentro de la aplicación | Won't | Futuro | No tiene sentido sin usuarios reales | — |
| Plan Premium y pagos | Won't | Futuro | Solo tiene sentido si Órbita se publica | — |
| Widget para el móvil | Won't | Futuro | Necesita una aplicación móvil | — |

## Resumen

| Prioridad | Funcionalidades | Qué significa |
|---|---|---|
| Must | 5 | Sin ellas la primera versión no se puede usar |
| Should | 9 | Importantes, entran en el TFG |
| Could | 3 | Solo si sobra tiempo (plan de contingencia de la memoria) |
| Won't | 12 | Quedan para la evolución de la versión de microservicios |

Las funciones *Must* y *Should* son los requisitos de prioridad alta y media de la memoria. Las *Could* coinciden con los de prioridad baja, y las *Won't* forman la visión de futuro de Órbita, que seguiré desarrollando en la versión de microservicios si el proyecto se publica.

## Fuentes

- [Agile Business Consortium (2026). What is MoSCoW prioritization?](https://www.agilebusiness.org/resource/what-is-moscow-prioritization/)
- [Taskade. MoSCoW method: Must, Should, Could, Won't explained](https://www.taskade.com/wiki/project-management/moscow-method)
