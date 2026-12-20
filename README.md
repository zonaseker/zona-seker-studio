# Zona Seker Studio — landing portfolio

Web estática: `index.html` + carpetas `videos/` y `posters/`.

## Publicar en GitHub Pages (gratis)
1. Crea un repositorio en GitHub (p. ej. `zona-seker-studio`).
2. Sube el contenido de esta carpeta (`index.html`, `videos/`, `posters/`).
3. En el repositorio: Settings → Pages → Source: "Deploy from a branch" → rama `main`, carpeta `/ (root)` → Save.
4. En un minuto o dos estará en `https://TU-USUARIO.github.io/zona-seker-studio/`.
5. Dominio propio (opcional): Settings → Pages → Custom domain.

## Añadir vídeos
Edita el bloque `VIDEOS` al principio del `<script>` de `index.html`.

- **YouTube o Vimeo (recomendado):** súbelos allí (puedes dejarlos "no listados") y pon `type:"youtube"` / `"vimeo"` con su `id`.
- **Archivo propio:** copia el mp4 a `videos/` y pon `type:"file", src:"videos/nombre.mp4"`. Exporta en H.264 + AAC y comprímelo (HandBrake). GitHub rechaza archivos de más de 100 MB y conviene que el repositorio no pase de ~1 GB.
- Miniatura opcional: imagen en `posters/` y `poster:"posters/nombre.jpg"`.

## Probar en local (importante)
YouTube no reproduce vídeos incrustados si abres `index.html` con doble clic (error 153), porque la página no tiene dirección web. Para probar antes de publicar, desde esta carpeta ejecuta:

    python3 -m http.server 8000

y abre http://localhost:8000. Una vez subida a GitHub Pages (https) funciona sin más.

## Añadir fotos
Copia las imágenes a la carpeta `fotos/` (JPG o WebP, unos 1600 px de ancho y menos de 400 KB cada una) y lístalas en el bloque `PHOTOS` del `<script>` de `index.html`. Se muestran en vertical (3:4), de tres en tres. Antes de subirlas, quita los metadatos EXIF (llevan la ubicación GPS); las que ya van en `fotos/` están limpias. Mientras `PHOTOS` esté vacío, la sección no se muestra.
