# Transcriptor médico

Transcribe el audio de una pestaña compartida (inglés y español). No usa micrófono, no usa claves ni cuentas.
El modelo de voz (Whisper) corre dentro del navegador; se descarga la primera vez (~80 MB) y queda en caché.

## Subir a GitHub
1. Crea un repositorio nuevo en github.com.
2. Sube estos archivos: `index.html`, `render.yaml`, `README.md`.

## Publicar en Render
1. En render.com: New + > Static Site > conecta el repositorio.
2. Build Command: vacío (o `echo ok`). Publish Directory: `.`
3. Create Static Site. Render te da un enlace https.

## Uso
Abrir el enlace en Chrome o Edge (computadora) > Compartir pestaña > marcar "Compartir audio de la pestaña".
