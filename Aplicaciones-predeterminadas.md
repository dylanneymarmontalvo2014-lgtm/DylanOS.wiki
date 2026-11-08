<p align="center"><sub>DYLANOS CRIMSON · WIKI GENERAL</sub></p>
<h1 align="center">Aplicaciones predeterminadas</h1>

DylanOS asocia tipos de contenido y tareas con una aplicación principal.

| Función | Predeterminada |
|---|---|
| Navegador | Firefox ESR |
| Archivos y carpetas | DylanOS Explorer |
| Terminal | DylanOS Console sobre Kitty |
| Texto | Kate |
| Vídeo | VLC |
| Imágenes | Gwenview |
| Comprimidos | Ark |
| PDF y documentos similares | Okular |
| Cálculo | DylanOS Calculator |
| Configuración | DylanOS Configuration |

## Cambiar una asociación

Abre DylanOS Configuration → Aplicaciones o usa “Abrir con” desde Explorer y marca la opción para recordar, cuando esté disponible. Plasma guarda asociaciones MIME en archivos XDG del usuario.

## Carpetas

Las carpetas deben abrirse con `org.dylanos.explorer`. Si otra aplicación toma la asociación, restaura `inode/directory` a DylanOS Explorer desde las aplicaciones predeterminadas.

## Enlaces web

El navegador predeterminado abre búsquedas de Spotlight y enlaces de otras apps. Cambiarlo afecta todo el escritorio; prueba un enlace HTTPS después.

DylanOS Browser tiene identidad, lanzador e icono propios, pero todavía no es el navegador predeterminado de la imagen: Firefox ESR conserva esa función mientras termina la integración del paquete.

## Terminal

El comando visible es `dylanos-console`. Aunque Kitty sea el motor, usa el lanzador DylanOS para obtener nombre, icono y configuración correctos.

## Reparar una asociación

1. Confirma que la app esté instalada.
2. Abre un archivo de ejemplo con “Abrir con”.
3. Revisa la selección en Configuration.
4. Cierra y vuelve a abrir Explorer.
5. Si persiste, inspecciona `~/.config/mimeapps.list` sin borrar otras asociaciones.

[[← Red, Bluetooth y cuentas|Red-Bluetooth-y-cuentas]] · [[Capítulo 5: Archivos, software y datos →|Capitulo-5-Archivos-software-y-datos]]
