# DESK RESEARCH: ÓRBITA

Antes de diseñar nada, he querido ver qué existe ya, cómo lo hace y de qué se quejan los usuarios. Órbita es un gestor de tareas colaborativo con tableros, columnas y tarjetas, y este documento recoge lo que he encontrado.

## 1. ¿Para quién es Órbita?

Pienso en tres tipos de usuario:

- **Personas que se organizan por su cuenta**, con tareas personales o de estudio.
- **Grupos de clase** que tienen que repartirse un trabajo.
- **Pequeños equipos**, incluidos los que trabajan con Scrum.

Lo que me gustaría es que una misma persona pueda usar Órbita para lo personal y para lo profesional sin cambiar de herramienta ni de cuenta.

## 2. Patrones de diseño

### 2.1. La Ley de Jakob

Jakob Nielsen dice que los usuarios pasan casi todo su tiempo en otras webs, así que prefieren que la tuya funcione como las que ya conocen. Para Órbita, esto quiere decir que no tiene sentido reinventar lo que ya funciona en los gestores de tareas. Mejor copiar las convenciones y dejar la originalidad para donde de verdad aporte algo.

### 2.2. Patrones típicos de un tablero kanban

| Patrón | Dónde se ve | Qué haré en Órbita |
|---|---|---|
| Columnas por estado, con contador de tarjetas | Trello, Jira, Asana y Planka muestran el trabajo como tarjetas en columnas que representan estados | Usarlo: columnas editables con el número de tarjetas a la vista |
| Arrastrar y soltar | Las tarjetas se mueven entre columnas o dentro de una para reordenarlas, y las columnas también se pueden reordenar | Usarlo, con una alternativa con botones para quien use teclado |
| Respuesta visual al arrastrar | La tarjeta se levanta y sigue al cursor, las columnas válidas se resaltan y un hueco marca dónde va a caer | Usarlo, porque es el principio de retroalimentación en acción |
| Estructura general | Barra lateral con los tableros, buscador arriba y perfil arriba a la derecha (lo vi en mi análisis de Trello y Jira) | Usarlo, por la Ley de Jakob |

## 3. Benchmarking

He comparado cuatro aplicaciones: Trello y Jira, de Atlassian, Asana, y Planka, una alternativa de código abierto que se instala en tu propio servidor.

### 3.1. Trello

**Lo que hace bien.** Es fácil de usar. Los usuarios dicen que gente nueva o sin perfil técnico lo entiende enseguida, y que mantiene todo organizado sin que gestionarlo lleve más tiempo que hacer las tareas.

**Lo que hace mal.** Se queda corto para proyectos grandes (Muchas menciones en G2), muchas funciones avanzadas son de pago (Múltiples menciones) y los tableros se llenan y se hacen difíciles de manejar cuando crecen las tarjetas. En Trustpilot se quejan sobre todo del soporte, de las cancelaciones y de los cobros, y alguna reseña habla de lentitud con muchas tareas.

### 3.2. Jira

**Lo que hace bien.** Es muy potente y configurable, aunque esa misma potencia es lo que más se le critica. Está pensada para equipos que trabajan con metodologías ágiles.

**Lo que hace mal.** La gente la describe como compleja y difícil de aprender, con una interfaz saturada y lenta en proyectos grandes. Alguien analizó en Reddit 111 reseñas negativas y vio que el 70 % decía que la interfaz era demasiado complicada y el 15 % mencionaba lentitud o poca capacidad de respuesta.

### 3.3. Asana

**Lo que hace bien.** Se valora que sea versátil y que ayude a colaborar en equipo.

**Lo que hace mal.** En G2 se dice que al principio resulta confusa, que tiene tantas funciones que abruma, que las notificaciones son excesivas y que es cara para equipos pequeños. En Trustpilot predominan las quejas por cobros de suscripción inesperados y por un soporte poco útil.

### 3.4. Planka

**Lo que hace bien.** Su edición Community es gratuita y está bastante completa: tableros, listas, tarjetas, comentarios, adjuntos, sincronización en tiempo real y despliegue con Docker. Es lo más parecido a lo que quiero construir.

**Lo que hace mal.** Lo que tiene que ver con móviles y tablets, las vistas de calendario y cronograma, las tarjetas recurrentes y las plantillas solo están en la edición de pago. En r/selfhosted, algunos usuarios critican el precio de la edición Pro y que se quitara el inicio de sesión con OIDC en una versión.

### 3.5. En resumen

| Aplicación | Lo mejor | Lo peor |
|---|---|---|
| Trello | Es sencilla | Se queda corta en proyectos grandes y el plan gratuito es limitado |
| Jira | Es potente y configurable | Es compleja y lenta |
| Asana | Es versátil | Tiene demasiadas funciones y notificaciones |
| Planka | Es gratuita y se aloja en tu servidor | Móvil y vistas avanzadas son de pago |

## 4. Review mining

He recogido opiniones de usuarios en G2, Capterra, Trustpilot y Reddit, y además he leído directamente en Google Play las reseñas de las aplicaciones de Trello y Jira. Las he agrupado por temas para ver qué se repite:

| Tema | Dónde aparece | De dónde sale |
|---|---|---|
| Complejidad y curva de aprendizaje | Jira, Asana | G2 y el análisis de r/scrum |
| Lentitud con muchos elementos | Jira, Trello | G2, Capterra y Trustpilot |
| Tableros que se saturan | Trello | G2 |
| Demasiadas notificaciones | Asana | G2 y Capterra |
| Funciones importantes de pago | Trello, Asana, Planka | G2, GitHub de Planka y r/selfhosted |
| Soporte y facturación | Trello, Asana | Trustpilot |
| Funciones que echan en falta: recordatorios y tareas periódicas, vista de calendario, diagrama de Gantt, barra de progreso, modo concentración y widget para el móvil | Trello, Jira | Reseñas de Google Play |

Estas últimas carencias son las que más me interesan, porque son las que Órbita podría cubrir en el futuro.

## 5. Conclusiones

- **Lo que voy a copiar.** Columnas, tarjetas, arrastrar y soltar con respuesta visual y la estructura general de la aplicación, para no desorientar a nadie.
- **Dónde veo hueco.** Una herramienta sencilla pero no limitada, que sirva igual para lo personal y para el equipo, sin obligar a tener cuentas separadas.
- **Notificaciones.** Las quejas dejan claro que menos es más. Por eso en Órbita los avisos se limitan a invitaciones y asignaciones de tarjetas.
- **Rendimiento.** Que tantas reseñas hablen de lentitud con muchos elementos conecta directamente con el estudio de rendimiento del TFG.
- **Lo que queda para más adelante.** Las carencias que aparecen en las reseñas de Google Play quedan fuera del alcance inicial y las dejo como mejoras futuras.

## Fuentes

- Asana. Reseñas en [Capterra](https://www.capterra.com/p/184581/Asana-PM/reviews/), [G2](https://www.g2.com/products/asana/reviews?qs=pros-and-cons) y [Trustpilot](https://www.trustpilot.com/review/www.asana.com).
- Jira. Reseñas en [Capterra](https://www.capterra.com/p/19319/JIRA/reviews/?page=3) y [G2](https://www.g2.com/products/jira/reviews?qs=pros-and-cons). Análisis en [r/scrum](https://www.reddit.com/r/scrum/comments/1apv9wa/analysis_of_jira_reviews_from_popular_review/).
- Trello. Reseñas en [G2](https://www.g2.com/products/trello/reviews?qs=pros-and-cons) y [Trustpilot](https://www.trustpilot.com/review/trello.com).
- Trello y Jira. Reseñas leídas directamente en Google Play.
- Planka. [Edición Community](https://planka.app/community), [repositorio](https://github.com/plankanban/planka) y [discusión en r/selfhosted](https://www.reddit.com/r/selfhosted/comments/1sqot26/planka_now_has_pro_options_and_they_aint_cheap/).
- Patrones. [Nielsen (2000), End of Web Design](https://www.nngroup.com/articles/end-of-web-design/), [Laws of UX, Ley de Jakob](https://lawsofux.com/es/ley-de-jakob/), [SaaSUI, patrones de tableros kanban](https://www.saasui.design/blog/saas-kanban-board-ux-patterns) y [ReUI, tablero kanban](https://reui.io/blocks/application/kanban-board).
