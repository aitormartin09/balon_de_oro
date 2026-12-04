# Predicción Balón de Oro

Web de [Aitor Martín, Mario Herrero y Sergio Ortega] para [TIC]. Predicción del Balón de Oro 2026.

- Web publicada: [https://github.com/aitormartin09/balon_de_oro.git]
- Trello: [https://trello.com/invite/b/6abcce9bb85b346df87a3079/ATTI656c988ab86e99a669fefb04982b4917DF4E0512/proyecto-html]

## Adaptación a móviles

### Qué hemos investigado
- Un móvil no adapta la web si no se lo indicas con `<meta name="viewport">`.
  Sin él, el navegador la dibuja como si fuera de escritorio y la reduce.
- Las media queries permiten aplicar CSS distinto según el ancho de pantalla.
- Conviene usar unidades relativas (rem, %) en vez de px fijos, e imágenes fluidas.
- Flexbox con `flex-wrap` permite que las cajas pasen de varias columnas a una.

### Cambios que hemos hecho
- Añadido el meta viewport en todas las páginas.
- Galería con Flexbox y `flex-wrap: wrap`: se reorganiza sola según el ancho.
- Imágenes con `width: 100%` y `height: auto`.
- Vídeo con `aspect-ratio` para que mantenga proporción.
- Tablas dentro de un contenedor con `overflow-x: auto`.
- Media query a 640px: menos tamaño de letra y márgenes, galería en 1 columna
  y botones a todo el ancho.

### Fuentes consultadas
https://developer.mozilla.org/en-US/docs/Web/HTML/Viewport_meta_tag?utm_source=chatgpt.com
https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_media_queries/Using_media_queries?utm_source=chatgpt.com
https://web.dev/learn/design?utm_source=chatgpt.com
https://css-tricks.com/snippets/css/a-guide-to-flexbox/?utm_source=chatgpt.com


### Fuente tipográfica
- Barlow y Barlow Condensed, de Jeremy Tribby.
- Descargada de Google Fonts: https://fonts.google.com/specimen/Barlow
- Licencia: SIL Open Font License 1.1

### Imágenes
| LAMINEYAMAL.JPEG | https://commons.wikimedia.org/wiki/User:Berlination | https://creativecommons.org/licenses/by-sa/4.0 |
| Ousmane_Dembele_France_v_Norway_26_June_26-085.jpg | https://commons.wikimedia.org/wiki/User:Berlination | https://creativecommons.org/licenses/by-sa/4.0 |
| Kylian_Mbappe_France_v_Sweden_6.30.26-225.jpg | https://commons.wikimedia.org/wiki/User:Berlination | https://creativecommons.org/licenses/by-sa/4.0 |
| Harry_Kane_England_v_Ghana_23_June_2026-220.jpg | https://commons.wikimedia.org/wiki/User:Berlination | https://creativecommons.org/licenses/by-sa/4.0 |
| Raphinha_Brazil_V_Morocco_13_June_2026-133.jpg | https://commons.wikimedia.org/wiki/User:Berlination | https://creativecommons.org/licenses/by-sa/4.0 |
| LAMINEYAMAL.JPEG | https://commons.wikimedia.org/w/index.php?title=User:Pepephon&action=edit&redlink=1 | https://creativecommons.org/licenses/by/4.0 |
