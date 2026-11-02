<p align="center"><sub>DYLANOS CRIMSON · WIKI GENERAL</sub></p>
<h1 align="center">Problemas de aplicaciones</h1>

## No abre desde el menú

Ejecuta el comando desde Console para obtener el error. Confirma que la entrada `.desktop` apunta al binario instalado y que el binario tiene permisos de ejecución.

## Ventana negra o incompleta

Anota la aplicación, GPU, tema y mensajes QML/Qt. Prueba otra aplicación Qt. No cambies variables globales de Qt sin registrar el valor anterior.

## Explorer no abre una ruta

Comprueba que exista, sea una carpeta, esté montada y tengas permisos. Para red, confirma el protocolo KIO y conectividad.

## Store no carga

Revisa red, hora, PackageKit, AppStream y fuentes Flatpak. Una fuente sin metadatos puede dejar búsquedas vacías.

## Configuration no cambia un ajuste

Identifica el servicio: NetworkManager, BlueZ, PipeWire Pulse, PowerDevil o el KCM abierto. Revisa el mensaje y si polkit solicitó autorización.

## Spotlight no encuentra algo

Para aplicaciones, valida la entrada `.desktop`. Para proyectos, usa una de las carpetas indexadas. Para archivos, usa Explorer porque Spotlight no es un índice global.

## Restablecer configuración de una app

Primero localiza y respalda su configuración. Renómbrala temporalmente y prueba un perfil limpio solo si conoces el archivo responsable. No borres toda `~/.config` o `~/.local/share`.

## Crear un informe útil

Incluye comando, salida, pasos, resultado esperado, versión, captura y si ocurre con un usuario nuevo. Sigue [[Reportar un problema|Reportar-un-problema]].

[[← Audio y vídeo|Problemas-de-audio-y-video]] · [[Siguiente: Recuperación →|Recuperacion-y-mantenimiento]]
