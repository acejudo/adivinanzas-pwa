# Adivinanzas

El gato te dice adivinanzas y tú eliges la respuesta. Ocho mundos, desde frutas y animales hasta adivinanzas para mayores. Sin anuncios. Se instala como app (PWA) y funciona sin conexión.

Juega en: https://acejudo.github.io/adivinanzas-pwa/

## Cómo se juega

Elige un mundo y escucha la adivinanza del gato: la recita a maullidos, y con el altavoz la lee en voz alta. Toca la respuesta entre las cuatro opciones: si fallas, el gato te da una pista; si aciertas a la primera, ganas una ⭐. Al terminar un mundo se abre el siguiente.

Hay 104 adivinanzas en ocho mundos: Frutas, La granja, Animales, En casa, El cielo, Cuerpo y ropa, Números y letras y Para mayores.

## Instalar en el móvil

- **iPhone / iPad**: abre la página en Safari → Compartir → Añadir a pantalla de inicio.
- **Android**: abre la página en Chrome → ⋮ → Instalar app.

## Detalles

- El progreso se guarda en el navegador. No hay anuncios, analítica ni peticiones a terceros.
- La lectura en voz alta usa la voz del propio móvil. En iPhone, con el modo silencio activado puede no oírse.
- Fuente: [Baloo 2](https://fonts.google.com/specimen/Baloo+2) (SIL Open Font License, ver `OFL-Baloo2.txt`), alojada en el repositorio.
- Las adivinanzas son populares (tradicionales) o escritas para el juego.

## Actualizar

Antes de cada publicación ejecuta `node herramientas/preparar-publicacion.mjs`: recalcula la Content-Security-Policy (que autoriza el script y el CSS de `index.html` por hash) y sube la versión de `CACHE` en `sw.js` para que los móviles descarguen la nueva versión. Mientras desarrollas, tras cambiar el script o el CSS de `index.html` basta con `node herramientas/actualizar-csp.mjs`.

## Añadir adivinanzas

Están en `adivinanzas.json`. Cada una tiene esta forma (`\n` separa los versos; `explicacion` es opcional):

```json
{
  "texto": "Blanca por dentro,\nverde por fuera.\nSi no lo adivinas,\nespera.",
  "respuesta": "pera",
  "otras": "manzana platano uvas",
  "pista": "Escucha la última palabra: ¡la respuesta está dentro!",
  "explicacion": "Es-PERA: ¡la pera estaba escondida!"
}
```

`respuesta` y `otras` son claves de `respuestas`, al principio del archivo, donde cada una tiene su emoji y su nombre (`"pera": ["🍐", "la pera"]`). Si usas una respuesta nueva, añádela ahí. Los números (`n0` a `n20`) y las letras (`lA` a `lZ`) ya existen. Mejor añadir adivinanzas al final de cada mundo: así no cambia por cuál va quien esté jugando.

Si el archivo tiene algún error, el gato lo dice al abrir el juego. Editar el JSON no obliga a recalcular la CSP; para publicarlo, `node herramientas/preparar-publicacion.mjs` como siempre.

El juego no se abre con doble clic en `index.html`: desde un archivo local el navegador no deja leer el JSON. Pruébalo publicado en GitHub o con Live Server.
