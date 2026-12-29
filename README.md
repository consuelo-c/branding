# Banquetes Consuelo C — Marca

La marca de **Banquetes Consuelo C**, una empresa de Medellín que alquila menaje y mobiliario para eventos: bodas, quinceañeros, fiestas empresariales. Lo que comparte cualquier producto de la empresa, para que todos se lean como la misma empresa: el logo, los colores, las fuentes, la voz y la forma de los mensajes.

Este repositorio no sabe nada de los proyectos que lo usan. Cada proyecto copia los valores que necesita de [`tokens.json`](tokens.json) y los archivos de [`assets/`](assets/), y agrega sus propias reglas encima: las diagramaciones, los componentes, los tamaños y los espaciados son de cada proyecto.

**Un cambio de marca se hace primero aquí** y luego se copia a cada proyecto. Un proyecto nunca cambia un valor de marca por su cuenta.

## Contenido

- [`tokens.json`](tokens.json) — los colores, las dos familias tipográficas y sus pesos, y los radios y las sombras, cada uno con su uso
- [`assets/`](assets/) — los archivos del logo
- Este archivo — las reglas para usarlos

## Logo

- `assets/logo.svg` es el logotipo caligráfico «Banquetes Consuelo C», de 80×22 (3,6:1), totalmente trazado, con `fill=currentColor`. Es muy delgado, así que dale un tamaño mínimo y nunca lo pongas sobre amarillo.
- `assets/c-logo.svg` es la «C» ornamentada (14×17), con `fill=currentColor`. Representa la marca donde el logotipo no cabe, como en el ícono de una app: C blanca sobre `ink-deep` `#2E2620`, al 58 % de la altura, en `assets/app-icon.svg`.
- La caligrafía del logo es la fuente Flaemische Kanzleischrift (`flaemische-kanzleischrift-400-normal`, peso 400, estilo normal). Los SVG ya vienen trazados, así que no necesitas la fuente para usar el logo; sirve solo para rehacerlo o ampliarlo.
- Los `*-ink.svg` van rellenos de `#4A4038` y los `*-white.svg` de blanco, para donde no se puede usar `currentColor`.
- `assets/source/` guarda los SVG originales de la marca tal como se entregaron (`fill="black"`). Los demás archivos son los mismos trazos con otro color. No los redibujes.
- El logo nunca compone texto: la caligrafía es solo el logo.

## Color

- **Marca:** marfil y oro. Un fondo blanco cálido (`#FCFCFA`), tinta espresso (`#4A4038`) y bronce (`#7A5800`), con el amarillo `#FFD313` de la empresa. Un solo esquema claro.
- **El amarillo es una acción o una selección, y nada más.** Es un relleno, un borde o una línea: nunca texto sobre un fondo claro (1,5:1) y el logo nunca va sobre él. Al pasar el cursor es `#F0C000`, y al presionarlo `#DDAE00`. Un resaltado que deba recordar el amarillo usa el tinte `#FFF6D1`, que es el relleno de la fila bajo el cursor o el teclado; la tinta sobre él pasa AA.
- **Las tintas:** `ink` `#4A4038` para el texto, los bordes fuertes y lo seleccionado; `ink-soft` `#655A50` para el texto secundario, nunca más claro; `ink-deep` `#2E2620` es la única superficie oscura (un menú lateral o el menú de un celular). El blanco sobre `ink-deep` supera 14:1 y el amarillo supera 10:1.
- **Los fondos y las líneas:** `white` `#FFFFFF` para tarjetas y campos, `ivory` `#FCFCFA` para la página, `sand` `#ECE8E0` para bandas, encabezados de tabla y controles deshabilitados. `line` `#7E7366` es el borde de un control (3:1 o más), nunca texto. `line-soft` `#DAD4CA` es solo para divisiones y el contorno de una tarjeta, nunca el borde de un control. `placeholder` `#6E655B` es el texto de ayuda dentro de un campo.
- **Los enlaces y el acento** son `bronze` `#7A5800`: enlaces, texto de acento, títulos de sección y el anillo de foco. Nunca un relleno.
- **Los pares semánticos** son texto sobre un relleno del mismo tono: éxito, advertencia, error e información (ver [Mensajes](#mensajes)). El ámbar de advertencia es a propósito más apagado que el amarillo de la marca, para que una advertencia nunca se lea como la marca.
- **Los estados** que no son un mensaje usan tres pares más: cobre (`#8A3F12` sobre `#F8E8DC`), verde azulado (`#1D5E5A` sobre `#DFF0EC`) y ciruela (`#5E3A6E` sobre `#EEE6F2`). Son solo para un estado: nunca un mensaje ni un acento. La marca no nombra ningún estado de pedido.

## Tipografía

- **Fraunces**, peso 600, para los títulos y los títulos de sección.
- **Public Sans**, pesos 400, 500, 600 y 700, para todo lo demás: texto, etiquetas, campos, botones, insignias, tablas y todas las cifras, dinero incluido, con números alineados a la línea base y tabulares.
- Las dos son de licencia SIL Open Font License (OFL). Los documentos impresos usan el mismo par, en negro sobre blanco.
- Mayúscula inicial solo en la primera palabra para títulos, botones y etiquetas («Nuevo pedido», «Fecha del evento»); los títulos de documentos impresos van en MAYÚSCULAS («RECIBO DE CAJA»).

## Forma

Cada tipo de control tiene su propia forma, para distinguirlos sin depender del color. Todo control lleva un borde visible, la opacidad nunca muestra un estado, y el foco es un doble anillo: el color de la página y luego `bronze`. El contorno de una tarjeta depende de la superficie. En una aplicación es un borde de 1px `line-soft`. En un sitio web es una sombra suave (`0 1px 3px rgba(51, 51, 51, 0.12)`). Una sombra más marcada (`0 8px 24px rgba(46, 38, 32, 0.16)`, del espresso `ink-deep`) levanta lo que flota encima, como diálogos y menús. Las esquinas son redondeadas: 6px en controles, 10px en mensajes y superficies pequeñas, 16px en tarjetas y diálogos, con píldoras y círculos completos. Los valores son los radios y las sombras de `tokens.json`. Superficies planas: sin degradados ni texturas.

El relieve del botón, el pozo de un campo y el alto de 48px son de cada aplicación, no de la marca.

**Botones.** El botón principal es amarillo. Todo botón que no es el principal es de contorno: fondo blanco y borde `ink`. No hay botón de texto: «Cancelar» y «Volver» también son de contorno.

## Íconos

Un juego de íconos SVG en línea, de trazo, al estilo [Lucide](https://lucide.dev): retícula de 24, trazo de 2px, terminaciones y uniones redondeadas, `currentColor`. Sin fuentes de íconos, sin íconos PNG, sin emojis.

## Voz

- **Español colombiano.** Háblale de «tú» al lector («Puedes continuar igual»). Nunca «usted» ni «vos».
- **Sencilla y directa**, con las palabras que usa la empresa: *Separado, Recogida, Novedad, Menaje*. Sin relleno publicitario y **sin signos de exclamación**.
- **Los botones son verbo + objeto:** «Guardar pago», «Ver pedido».
- **Números:**
  - El dinero en COP, con punto de miles y sin decimales: $1.180.000. Los negativos usan un signo menos verdadero: −$104.000. Los precios ya incluyen todo; no hay línea de IVA.
  - Las horas «2:00 p.m.», nunca «2:00 p. m.».
  - Las fechas «vie 14 ago 2026», o «14 ago · 2:00 p.m.» con hora.
  - Los datos en una misma línea se unen con « · »: «Transferencia · 12 ago 2026».
- **Glifos, no emojis:** ✓ para hecho, ⚠ para una advertencia, × en «120 × Silla».

## Mensajes

Lo que un producto le responde a su usuario: una advertencia, un error, una confirmación, una nota.

### Los cuatro tipos

| Tipo | Cuándo | Texto sobre relleno |
| --- | --- | --- |
| Éxito | Algo se hizo | `#2C6A34` sobre `#E6F2E3` |
| Advertencia | Algo no parece estar bien, y el usuario aún puede continuar | `#7A4B00` sobre `#FFF0C7` |
| Error | Algo bloquea: no se puede hacer hasta corregirlo | `#A3281C` sobre `#FCE9E4` |
| Información | Algo se explica, sin nada que corregir | `#1F5A85` sobre `#E3EEF6` |

### Cómo se ven

- Texto sobre un relleno del mismo tono (`success-fg` sobre `success-bg`, y así con los demás): sin borde, sin sombra, esquinas `radius-md` (10px).
- Una advertencia puede empezar con ⚠. Ningún otro ícono ni emoji.
- El error de un campo va debajo del campo, en `error-fg`, y el borde del campo se vuelve `error-fg`.

### Cómo se escriben

- **Di qué pasó o qué hacer**, en una o dos frases cortas: «Revisa el número de celular», no «Error de validación».
- **Las advertencias aconsejan y lo dicen:** «⚠ Supera el inventario disponible. Puedes continuar igual.»
- **Las acciones irreversibles lo dicen sin rodeos:** «Los pagos no se pueden corregir después.»
- **Sin signos de exclamación**, ni siquiera en los de éxito: «Pedido guardado», no «¡Pedido guardado!».
- «Tú», como el resto de la voz.

<!-- vim: spelllang=es
-->
