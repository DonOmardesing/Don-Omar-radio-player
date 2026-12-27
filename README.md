# Don Omar Radio Sessions — Player

Reproductor web sencillo para publicar en GitHub Pages.

## Archivos
- `index.html`: reproductor adaptable a celulares y computadores.
- `manifest.json`: permite instalarlo como aplicación web cuando el navegador lo admite.
- `sw.js`: guarda los archivos de la interfaz para que cargue más rápido.

## Importante: hace falta una señal de audio
GitHub Pages aloja la interfaz, pero no recibe ni retransmite audio en vivo.

La aplicación espera una dirección HLS segura (HTTPS), por ejemplo:

`https://TU-DOMINIO/live/index.m3u8`

El servidor de audio puede recibir RTMP de Prism y entregar HLS al reproductor. MediaMTX es una opción técnica para ese puente:
https://github.com/bluenviron/mediamtx

Documentación de protocolos de MediaMTX:
https://mediamtx.org/docs/features/publish-and-read

## Publicar en GitHub Pages
1. Crea un repositorio nuevo, por ejemplo `don-omar-radio-player`.
2. Sube los tres archivos de esta carpeta a la raíz del repositorio.
3. En GitHub abre Settings → Pages.
4. En Build and deployment selecciona Deploy from a branch.
5. Selecciona `main` y `/ (root)`, y guarda.
6. Abre la URL que GitHub Pages te entregue.

## Configurar el reproductor
1. Abre la web publicada.
2. Despliega “Configuración de transmisión”.
3. Pega la URL HLS HTTPS terminada en `.m3u8`.
4. Pulsa “Guardar dirección”.
5. Pulsa reproducir.

## Segundo plano
El reproductor usa el elemento de audio HTML y Media Session para ofrecer controles de reproducción del sistema. En Android, Chrome normalmente permite continuar audio iniciado por el usuario al bloquear la pantalla, pero el comportamiento depende del navegador, ahorro de batería y sistema operativo. Debe probarse en los teléfonos reales antes de darlo por garantizado.

## Seguridad y acceso
La URL de transmisión debe ser HTTPS y el servidor debe permitir solicitudes CORS desde el dominio de GitHub Pages. Si se comparte una URL pública sin autenticación, cualquiera que la conozca podría escucharla.
