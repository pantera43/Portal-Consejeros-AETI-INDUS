# Portal de herramientas para el alumno · Industrial FRC

Sitio estático (sin build) pensado para publicarse en Vercel desde GitHub.

## Estructura

```
portal-estudiantes/
├── index.html              ← portada con las tarjetas de cada herramienta
├── img/                    ← logos de la portada
├── excepcion-30hs/         ← calculadora de la excepción de 30 hs
│   ├── index.html
│   └── img/                ← logos de la calculadora
└── simulador-horarios/     ← simulador de horarios (ya incluido)
    ├── index.html
    ├── logo-industrial.png
    └── logo-aeti.jpg
```

Cada herramienta vive en su propia carpeta con todo lo que necesita (HTML e imágenes), así que se puede sumar, mover o borrar sin romper las demás.

## Antes de subir: completar la calculadora

La carpeta `excepcion-30hs/` viene vacía. Copiá ahí tu `index.html` de la calculadora y su carpeta `img` (los dos archivos de logos), tal como los tenés funcionando.

Opcional: para que la calculadora tenga un link de vuelta al portal, agregá esta línea dentro del `<footer class="foot">`:

```html
<p><a href="../">← Más herramientas</a></p>
```

## Cómo sumar una herramienta nueva

1. Creá una carpeta con nombre simple (minúsculas, sin tildes ni espacios) y poné adentro su `index.html` y sus imágenes.
2. En `index.html` de la portada, agregá una línea a la lista `HERRAMIENTAS`:
   ```js
   {tipo:"Calculadora", nombre:"Nombre", desc:"Qué hace en una o dos frases.", url:"mi-carpeta/"},
   ```
3. Subí los cambios a GitHub. Vercel republica solo en uno o dos minutos.

## Detalles a tener en cuenta

- Los nombres de archivos y carpetas distinguen mayúsculas en Vercel: tienen que coincidir exactamente con lo que dice el HTML.
- Los horarios del simulador están escritos dentro de `simulador-horarios/index.html` (lista `RAW`). Hay que actualizarla cada cuatrimestre.
- Para probar en la compu, el botón "Guardar imagen" del simulador no funciona abriendo el archivo con doble clic (el navegador lo bloquea). Sí funciona ya publicado, o con un servidor local (`python -m http.server` dentro de la carpeta).
