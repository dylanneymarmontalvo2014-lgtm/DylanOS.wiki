<p align="center"><sub>DYLANOS CRIMSON · WIKI GENERAL</sub></p>
<h1 align="center">Problemas de audio y vídeo</h1>

## Audio

Lista dispositivos y valores:

```bash
pactl info
pactl list short sinks
pactl list short sources
```

Selecciona la salida adecuada en Configuration. HDMI, USB y Bluetooth pueden convertirse en predeterminados al conectarse. Revisa el volumen de la aplicación y del sistema.

## Micrófono

Confirma que no esté silenciado, selecciona la fuente correcta y revisa permisos de la aplicación. Los navegadores administran permisos de micrófono por sitio.

## Bluetooth de audio

Emparejar no garantiza que el perfil de audio correcto esté activo. Desconecta y vuelve a conectar, selecciona el dispositivo como salida y revisa el perfil compatible.

## Pantalla incorrecta

Abre Configuration → Pantalla. Confirma resolución nativa, escala y frecuencia. Con varias pantallas, identifica cada una antes de reordenar.

## Parpadeo, artefactos o pantalla negra

Recoge información:

```bash
lspci -nnk | grep -A3 -Ei 'vga|3d|display'
journalctl -b | grep -Ei 'drm|gpu|kwin'
```

Prueba una sesión live, otro cable y una sola pantalla. En VM, revisa el adaptador gráfico virtual y aceleración 3D.

## Vídeo sin reproducción

Prueba el archivo en VLC, revisa formato y salida, y confirma que el archivo no esté corrupto. Un navegador puede requerir códecs o aceleración distinta a VLC.

[[← Red|Problemas-de-red]] · [[Siguiente: Problemas de aplicaciones →|Problemas-de-aplicaciones]]
