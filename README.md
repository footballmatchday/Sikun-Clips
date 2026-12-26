# SIKUN CLIPS

Aplicación web en desarrollo para preparar clips cortos a partir de vídeos largos.

## Estado actual
- Interfaz responsive con identidad visual azul marino y dorado.
- Previsualización local de vídeos MP4, MOV y WEBM.
- Opciones de duración, formato, estilo y plataforma.
- Comprobación básica de enlaces de YouTube.
- Diseño preparado para integrar análisis IA, subtítulos, encuadre y exportación.

## Publicar con GitHub Pages
1. Abre **Settings** del repositorio.
2. Entra en **Pages**.
3. En **Build and deployment**, elige **Deploy from a branch**.
4. Selecciona la rama `main` y la carpeta `/(root)`.
5. Pulsa **Save** y espera a que termine el despliegue.

## Importante
Esta primera versión es una interfaz frontend. La previsualización del archivo ocurre en el navegador y no se sube a ningún servidor. El análisis con IA, la creación real de clips, los subtítulos y la exportación todavía no están conectados. Para ello hará falta un backend seguro de procesamiento de vídeo (por ejemplo, FFmpeg) y los servicios correspondientes. La importación de enlaces de YouTube también requerirá una integración autorizada; la página no descarga vídeos desde enlaces.

## Desarrollo
El punto de entrada es `index.html`.