# Adivinanzas: contexto del proyecto

Un gato dice adivinanzas y el jugador elige la respuesta entre cuatro opciones (emojis, números o letras), en ocho mundos que se desbloquean. Pensado para toda la familia, pero sobre todo para niños. Proyecto personal **sin anuncios, sin dependencias y sin paso de compilación**. Se publica en GitHub Pages y se instala como PWA.

## Principios (no romperlos)

- **Simple**: HTML + CSS + JS plano en `index.html` y las adivinanzas como datos en `adivinanzas.json`. Sin frameworks, sin npm, sin bundler.
- **Táctil primero**: móvil, vertical, una sola pantalla sin scroll, áreas táctiles de 44 px.
- **Excepción a la skill**: este juego **no** funciona abriendo `index.html` con doble clic, porque desde `file://` el navegador no deja leer el JSON (el gato lo dice en su bocadillo). El usuario lo aceptó (2026-12-13): lo prueba en GitHub Pages; en local, con Live Server o un servidor.
- **Sin anuncios, analítica ni peticiones a terceros.** La voz es la del sistema (`speechSynthesis`), sin servicios externos.
- Textos de la interfaz en **español**.
- Niveles deterministas: las adivinanzas de cada mundo van siempre en el mismo orden y sus opciones se barajan con `mulberry32` con semilla fija por mundo y adivinanza.
- **Muchas adivinanzas sencillas para niños** (lo pidió el usuario): siete mundos infantiles y solo el último, «Para mayores», con adivinanzas clásicas de juego de palabras.

## Reglas del juego

- Mapa de mundos → mundo → una adivinanza tras otra. Cuatro opciones: la respuesta y tres de la misma categoría.
- Fallo: la opción queda tachada y el gato da la pista (la repite al segundo fallo; al tercero dice «¡Ya solo queda una!»). Siempre se acaba acertando: no hay forma de perder.
- Acertar a la primera da una ⭐. Al acertar se ve la respuesta en grande, la explicación (si la hay) y «Siguiente».
- Un mundo se abre al completar el anterior (con las estrellas que sea). En Ajustes, «Todos los mundos abiertos» (desactivado por defecto) los abre todos para los mayores.
- Al terminar un mundo se guarda el récord de estrellas (`best`) y el mundo queda listo para rejugarlo desde el principio.
- Si se sale al mapa, cada mundo recuerda por qué adivinanza iba. Si había una acertada sin pulsar «Siguiente» y se entra en otro mundo, se da por pasada.

## Adivinanzas (`adivinanzas.json`)

Se separaron del HTML a petición del usuario: así se editan sin tocar código y **cambiarlas no cambia el hash del script** (no hace falta recalcular la CSP; sí publicar con `preparar-publicacion.mjs`, que sube `CACHE` al ver el JSON cambiado). Se cargan con `fetch` (`connect-src 'self'`) y no con `<script src>`: un JSON no se ejecuta, y un script externo obligaría a abrir `script-src` a todo `acejudo.github.io`.

- `respuestas`: clave (minúsculas y números, sin tildes) → `[emoji, nombre con artículo]`. Los números (`n0`…`n20`) y las letras (`lA`…`lZ`) los genera el script; en el botón se ven con la fuente del juego.
- `mundos`: `{nombre, emoji, adivinanzas}`; cada adivinanza es `{texto (\n entre versos), respuesta, otras (tres claves separadas por espacios), pista, explicacion (opcional)}`.
- En el script quedan como `ITEMS` y `W` (`{n, e, r:[[texto, respuesta, otras, pista, explicación]]}`). `parseData()` valida todo el JSON antes de jugar y, si algo falla, el gato dice dónde («Frutas», adivinanza 12: «pinia» no está en «respuestas»). Hasta que carga, `busy` está a `true` y `S` es `null`.
- Emojis hasta Emoji 12 (2019) como mucho, para móviles algo antiguos.
- Comprobación en Node: extraer de `index.html` desde `/* ---------- adivinanzas` hasta `/* ---------- reglas`, ejecutar `parseData` con el JSON y avisar de versos de más de 34 caracteres, más de 5 versos, pistas de más de 60 y opciones con el mismo dibujo.
- 104 adivinanzas: Frutas 13, La granja 12, Animales 14, En casa 12, El cielo 13, Cuerpo y ropa 12, Números y letras 14, Para mayores 14.
- Añadir mundos o adivinanzas cambia `LEN`: `check()` sigue validando con los tamaños nuevos. Si se quita una adivinanza de un mundo en curso, `pos` puede quedar fuera de rango y se descarta la partida guardada; mejor añadir al final.

## Archivos

| Archivo | Qué es |
|---|---|
| `index.html` | El juego: CSP, estilos, marcado y lógica. Carga `adivinanzas.json` al arrancar y al final registra el service worker. |
| `adivinanzas.json` | Las adivinanzas y las respuestas posibles (ver arriba). |
| `sw.js` | Service worker: caché para jugar sin conexión. Constante `CACHE` con la versión. |
| `manifest.webmanifest` | Manifiesto PWA. |
| `icon.svg`, `icon-192.png`, `icon-512.png` | Iconos (cabeza del gato con bocadillo «?»). Los PNG se generan desde el SVG con `scripts/iconos.mjs` de la skill. |
| `baloo2-latin.woff2`, `OFL-Baloo2.txt` | Fuente Baloo 2 alojada y su licencia (la misma que Zarpitas). |
| `herramientas/actualizar-csp.mjs` | Recalcula la CSP de `index.html`. |
| `herramientas/preparar-publicacion.mjs` | Antes de publicar: LF, CSP, `FILES` y subida de `CACHE` si hace falta. |
| `.gitattributes`, `.gitignore` | LF obligatorio (hashes de la CSP) y archivos locales ignorados. |

**Antes de publicar: `node herramientas/preparar-publicacion.mjs`** (sube `CACHE` en `sw.js` solo si hace falta; no editarla a mano). Si se añade un archivo, inclúyelo en `FILES`. La instalación usa `cache: 'reload'`; no quitarlo. Al activarse borra solo las cachés con su prefijo `adivinanzas-`: el almacén de cachés lo comparten todos los juegos de `usuario.github.io`.

## Seguridad: Content-Security-Policy por hash

- **Después de cualquier cambio en el `<script>` o el `<style>`: `node herramientas/actualizar-csp.mjs`** (y `--comprobar` antes de un commit). Si no, el juego sale en blanco. Editar `adivinanzas.json` no lo necesita.
- Solo un `<script>` y un `<style>` en línea. Nada de `onclick=`, `style="…"` ni HTML como texto: `createElement`, `textContent` y `el.style` / `style.setProperty`.
- Saltos de línea LF siempre.
- Lo que se carga de `localStorage` (`adivinanzas-v1`) se valida en `check()`, incluida la coherencia (`w` igual a `last`, `miss` sin la respuesta correcta…), y se reconstruye.
- Todo lo que cambie `S` empieza con `if(busy)return;` (`lock()` además desactiva las respuestas durante la animación de acierto).
- Live Server: su recarga automática queda bloqueada por la CSP; recargar a mano.

## Estructura de `index.html`

- **Marcado**: cabecera (casa para volver al mapa, título y subtítulo, ayuda, ajustes), bocadillo grande `#bub` con la adivinanza (`#ridT`) y el altavoz `#bSpk`, escenario con el gato `#cat` (el SVG «sentado» de Zarpitas, con patitas delanteras quietas y un «?» flotante `.qm` que se ve con `.ask`) y su bocadillo de reacciones `#say`, zona de respuestas `#ctl`, tarjetas `#win`, `#help` y `#set`.
- **adivinanzas**: `parseData()` convierte y valida el JSON en `ITEMS`, `W`, `NW` y `LEN`.
- **reglas**: `mulberry32`, `optsOf(w,i)` (opciones barajadas con semilla), `ansIdx`, `isOpen`, `commit` (pasa a la siguiente y cierra el mundo si toca).
- **estado y guardado**: `S` = `{w, last, pos[], run[], best[], miss[], solved, seen, opts{tts, sound, vib, all}}`. `w` es el mundo en pantalla (-1 = mapa); `last`, el de la adivinanza en curso, a la que pertenecen `miss` (índices de opciones falladas) y `solved`.
- **dibujo**: `render()` (cabecera, bocadillo, «?») y `renderCtl()` (mapa de mundos `.wc`, opciones `.opt` o la respuesta `.rev` con «Siguiente»); `fit()` reduce la letra del título si no cabe.
- **gato**: `say(cara, frase, ms)`: la cara vuelve a `idle` tras `ms` y el bocadillo se queda `ms*2`. `place()` corre el bocadillo a la izquierda si se saldría de la pantalla. Se duerme a los 40 s; maúlla al tocarlo y bufa con 4 toques seguidos.
- **voz**: lo que el gato dice solo pasa por `recite(texto, n)`: con «Leer en voz alta» (`opts.tts`, **desactivado por defecto**: la voz del móvil sonaba muy robótica) lee con `speak`; si no, `mumble(n)` hace n maullidos cortitos (`sndMew`, tono algo distinto en cada uno) mientras mueve la boca. Pocos, para que no canse: 3 al decir la adivinanza, 2 al dar la pista y ninguno al acertar (ya suena `sndRight`). `speak(texto, auto)` usa `speechSynthesis` (prefiere una voz es-ES local; tono 1.25, velocidad .92); `auto` solo habla con `opts.tts`. El altavoz 🔊 lee siempre con la voz, esté o no activado el ajuste. Mientras habla o maúlla, el gato mueve la boca (`.talk`). El ajuste se guarda como `tts` (antes `voice`, que estaba activado por defecto): así las partidas antiguas empiezan también con la voz apagada. En iPhone solo habla si la primera lectura sale de un toque: `speak` se llama dentro del manejador del toque, sin esperas antes.
- **partida**: `enterWorld`, `home`, `choose` (acierto/fallo), `next`.
- **mundo completado**: `showWin` (estrellas, botón al siguiente mundo, gotas de colores).
- **ayuda y ajustes**, **vibración** (solo Android, tras un toque), **sonido** (Web Audio: blip al pasar, acierto que sube de tono según avanzas en el mundo, golpecito al fallar, arpegio al completar, maullido, bufido).

## Probar

- Local: Live Server o `python -m http.server` (con doble clic no carga el JSON). El service worker solo se registra en https.
- Caso más apretado: 360×640 con «Para mayores», adivinanza 5 (el coco: cuatro versos largos) y la pista a la vista; y el mapa con los ocho mundos. Ambos caben sin scroll.
- La voz no se puede oír en headless: hay que probarla en el móvil. En Chrome de escritorio (Windows) hay voces es-ES locales.

## Despliegue

Repositorio `adivinanzas-pwa` en GitHub, Pages desde `main` en la raíz: `https://acejudo.github.io/adivinanzas-pwa/`.

## Decisiones tomadas

- Público: toda la familia, pero lo usan sobre todo niños → muchas adivinanzas fáciles, opciones con emojis grandes, voz y ninguna forma de perder.
- Opciones con emojis (no dibujos SVG propios): hay muchísimos y añadir adivinanzas es fácil. Sin palabra debajo; el nombre sale al acertar y en el `aria-label`.
- Mundos que se desbloquean al completar el anterior, con interruptor para abrirlos todos.
- Voz del sistema con botón 🔊 y ajuste «Leer en voz alta» para la lectura automática, desactivado por defecto porque suena robótica; en su lugar el gato «recita» con unos pocos maullidos (lo pidió el usuario el 2026-12-13).
- El gato es el protagonista (como en Zarpitas): grande en el centro, sin interruptor «Mascota».
- Sin deshacer ni reiniciar: no hay nada que deshacer. Borrar el progreso está en Ajustes con doble toque.
- Adivinanzas en `adivinanzas.json` y no dentro del HTML (ver «Adivinanzas»), aceptando que no se abra con doble clic.

## Ideas pendientes

- Más mundos o más adivinanzas por mundo (las de los niños son las que más se juegan).
- Un modo «al azar» que mezcle adivinanzas de los mundos completados.
