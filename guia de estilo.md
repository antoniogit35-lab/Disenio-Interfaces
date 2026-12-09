# Guía de estilo de Órbita

Aquí dejo definidos los colores, la tipografía y los espaciados de Órbita. La idea es que todas las pantallas se vean y se comporten igual, y que luego sea fácil pasarlo a código: cada valor de esta guía acabará siendo una variable CSS en el frontend de Vue.

## 1. Identidad

Órbita es un gestor de tareas colaborativo. El logo juega con el propio nombre: la **Ó** de «Órbita» es un planeta con su anillo, y la tilde se ha convertido en una estrella fugaz. Transmite la idea de que las tareas y las personas de un equipo giran en torno a un mismo punto, y el movimiento de la estrella recuerda al de las tarjetas cuando pasan de una columna a otra. Además, ningún gestor de tareas de los que he analizado en el desk research usa un recurso parecido.

<img src="img/logo-completo.png" alt="Logo completo de Órbita" width="360">

<img src="img/logo-icono.png" alt="Icono de Órbita" width="96">

Hay dos versiones, pensadas para tamaños distintos:

| Versión | Contenido | Dónde se usa |
|---|---|---|
| Completa | La palabra «Órbita» con la Ó convertida en planeta y la tilde en estrella fugaz | Cabecera de la aplicación, portada de la memoria y repositorio |
| Corta (icono) | El planeta con su anillo y la estrella, sobre fondo marino | Favicon, icono de la aplicación y espacios pequeños |

**Colores del logo.** El planeta y la estrella van en ámbar, el anillo en azul claro y la palabra en marino. Sobre fondo oscuro, la palabra pasa a blanco o crema.

**Reglas de uso:**

- **Espacio libre:** alrededor del logo dejo, como mínimo, el ancho de la O sin ningún otro elemento.
- **Tamaño mínimo:** la versión completa no baja de 120 px de ancho. Por debajo de eso uso el icono.
- **Fondos:** el logo va sobre crema, blanco o marino. No lo pongo sobre fondos con mucho contraste de color ni sobre fotos.
- **Sin deformar:** no se estira, no se gira ni se cambian los colores.
- **Blanco y negro:** debe seguir entendiéndose en una sola tinta, así que existe una versión monocroma para impresión.

## 2. Paleta de colores

Uso tres colores de marca, más unos neutros y los colores de estado. El ámbar es el protagonista y el marino y el azul claro lo acompañan.

| Rol | Nombre | Hex | Uso |
|---|---|---|---|
| Principal | Ámbar | `#F2A33A` | Botón de acción principal y elementos destacados |
| Complementario | Marino | `#14213D` | Texto, cabecera, bordes y texto sobre botones |
| Acento | Azul claro | `#4AA3DF` | Detalles, tarjetas destacadas y el satélite del logo |
| Fondo | Crema | `#FFF6E8` | Fondo de las páginas |
| Fondo de apoyo | Gris claro | `#F3F4F7` | Columnas del tablero y paneles |
| Texto secundario | Gris azulado | `#55607A` | Descripciones y textos de ayuda |
| Borde suave | Gris | `#8A93A6` | Bordes de campos y separadores |
| Error | Rojo | `#B42318` | Mensajes y campos con error |
| Éxito | Verde | `#1E7B4F` | Confirmaciones |

<img src="img/paleta.png" alt="Paleta de colores" width="360">

**Proporción.** La regla 60-30-10 propone repartir el color así: un 60 % dominante, un 30 % secundario y un 10 % de acento. En Órbita, casi toda la pantalla es fondo claro, el marino se queda para texto y cabeceras, y el ámbar lo reservo para lo que quiero que el usuario vea primero.

**Contraste.** Lo he comprobado con las pautas WCAG, que piden 4,5:1 para el texto normal y 3:1 para el texto grande y los componentes de la interfaz.

| Combinación | Contraste | ¿Cumple? |
|---|---|---|
| Marino sobre crema | 14,91 | Sí |
| Marino sobre ámbar | 7,66 | Sí |
| Marino sobre azul claro | 5,78 | Sí |
| Blanco sobre marino | 15,97 | Sí |
| Gris azulado sobre blanco | 6,29 | Sí |
| Blanco sobre rojo de error | 6,57 | Sí |
| Blanco sobre verde de éxito | 5,25 | Sí |
| Borde gris sobre blanco | 3,09 | Sí (componentes) |
| Blanco sobre ámbar | 2,08 | **No** |
| Blanco sobre azul claro | 2,76 | **No** |

**Reglas de uso:**

- Sobre ámbar y sobre azul claro, el texto es siempre marino, nunca blanco.
- Los bordes de botones y campos van en marino o en el gris de borde, no en ámbar ni en azul claro.
- Los enlaces van en marino y subrayados.
- Un error nunca se indica solo con el color: lo acompaño siempre de un icono y un texto.

## 3. Tipografía

**Familia: Inter.** Es una fuente sans-serif pensada para pantallas e interfaces, con muchos pesos que permiten crear jerarquía sin necesidad de mezclar otra familia. Es de código abierto, con licencia SIL Open Font License, y se puede usar gratis, incluso con fines comerciales. Eso me viene bien si algún día publico Órbita. La serviré desde mi propio servidor para no depender de servicios externos que puedan rastrear a los usuarios.

**Tamaño base.** El texto de párrafo parte de 16 px, con una altura de línea de 1,5, que entra en el rango recomendado de 1,5 a 1,7. Para los títulos uso una escala con proporción 1,25 a partir de ese tamaño, de forma que todos guarden relación entre sí.

| Estilo | Tamaño | Peso | Uso |
|---|---|---|---|
| Título 1 | 39 px (2,44 rem) | Negrita (700) | Título de una página |
| Título 2 | 31 px (1,94 rem) | Negrita (700) | Nombre del tablero |
| Título 3 | 25 px (1,56 rem) | Seminegrita (600) | Secciones |
| Título 4 | 20 px (1,25 rem) | Seminegrita (600) | Nombre de columna y ventanas |
| Texto base | 16 px (1 rem) | Normal (400) | Texto general y títulos de tarjeta |
| Texto pequeño | 14 px (0,875 rem) | Normal (400) | Ayudas, fechas y etiquetas |
| Botón | 16 px (1 rem) | Seminegrita (600) | Texto de los botones |

**Reglas:** defino los tamaños en rem para respetar la preferencia de tamaño de cada usuario, no bajo de 14 px en ningún texto y procuro que las líneas de un párrafo no pasen de unos 75 caracteres.

## 4. Espaciados

Todos los espacios se basan en múltiplos de 8 px: 8, 16, 24, 32, 48 y 64. Cuando hace falta algo más ajustado, por ejemplo entre un icono y su texto, uso 4 px. Con una base de 16 px, estos valores equivalen a múltiplos de 0,5 rem.

| Token | Valor | Uso |
|---|---|---|
| `--espacio-1` | 4 px | Icono y texto, detalles pequeños |
| `--espacio-2` | 8 px | Entre elementos muy relacionados y entre tarjetas |
| `--espacio-3` | 16 px | Dentro de componentes: botones y tarjetas |
| `--espacio-4` | 24 px | Entre grupos de elementos |
| `--espacio-5` | 32 px | Entre secciones |
| `--espacio-6` | 48 px | Entre bloques grandes |
| `--espacio-7` | 64 px | Separación de grandes áreas |

**Medidas de los componentes:**

| Componente | Medida |
|---|---|
| Botón | Alto 40 px, margen interior de 8 px arriba y abajo y 16 px a los lados |
| Campo de texto | Alto 40 px, borde de 1 px |
| Tarjeta | Margen interior de 16 px y separación de 8 px entre tarjetas |
| Columna del tablero | Ancho 288 px, separación de 16 px entre columnas y margen interior de 8 px |
| Ventana emergente | Ancho máximo 560 px y margen interior de 24 px |
| Barra lateral | Ancho 240 px |
| Cabecera | Alto 56 px |
| Esquinas redondeadas | 8 px en tarjetas y campos, 4 px en etiquetas pequeñas |

## 5. Estilo de los componentes

- **Botón principal:** relleno ámbar, texto marino en seminegrita y borde marino de 1 px. Solo hay uno por pantalla, para la acción más importante, como «+ Nuevo tablero».
- **Botón secundario:** relleno blanco, con borde y texto marino.
- **Botón de eliminar:** texto en rojo de error y borde del mismo color. Siempre pide confirmación.
- **Campo con foco:** contorno marino de 2 px.
- **Tarjeta:** fondo blanco, borde suave de 1 px y una sombra ligera. Al arrastrarla, la sombra crece para dar la sensación de que se levanta.
- **Columna:** fondo gris claro, con el nombre y el número de tarjetas en la parte superior.
- **Avisos:** el número de notificaciones sin leer va en un círculo ámbar con texto marino.

## 6. Cómo lo llevo al código

Estos valores se convertirán en variables CSS en el frontend de Vue, para poder cambiarlos en un solo sitio. Por ejemplo, `--color-principal: #F2A33A;` o `--espacio-3: 1rem;`. Las tres versiones de Órbita comparten el mismo frontend, así que la apariencia será idéntica en todas. Eso es justo lo que necesita la comparación de arquitecturas del TFG para ser justa.

## Fuentes

- [Nielsen Norman Group (2021). Using color to enhance your design](https://www.nngroup.com/articles/color-enhance-design/)
- [W3C (2026). Understanding success criterion 1.4.3: Contrast (minimum)](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html)
- [Deslove. Inter font: variable font for UI design](https://deslove.com/resources/inter)
- [Web Aloha (2026). Website typography guide](https://webaloha.co/website-typography-guide/)
- [Studio Ubique (2026). Typography in web design](https://www.studioubique.com/typography-in-web-design/)
- [UX Planet. Everything you should know about 8 point grid system in UX design](https://uxplanet.org/everything-you-should-know-about-8-point-grid-system-in-ux-design-b69cb945b18d)
