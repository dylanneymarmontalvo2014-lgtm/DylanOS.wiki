<p align="center"><sub>DYLANOS CRIMSON · WIKI GENERAL</sub></p>
<h1 align="center">DylanOS Explorer</h1>

<p align="center">
  <img src="https://raw.githubusercontent.com/dylanneymarmontalvo2014-lgtm/DylanOS/development/apps/dylanos-explorer/assets/dylanos-explorer.svg" alt="Icono de DylanOS Explorer" width="112">
</p>

DylanOS Explorer es el gestor de archivos oficial. Usa Qt 6/QML para la interfaz y KIO para listar ubicaciones, abrir archivos, trabajar con dispositivos y realizar operaciones.

## Abrir

Desde el menú, el icono de archivos o Console:

```bash
dylanos-explorer
dylanos-explorer ~/Documentos
```

## Vistas y navegación

Ofrece Inicio, cuadrícula, lista, columnas y vista previa. La barra lateral presenta lugares, carpetas XDG, dispositivos, red y papelera. Puedes ir atrás, adelante, subir, escribir una ruta y mostrar archivos ocultos.

## Operaciones

- crear carpetas y archivos;
- copiar, cortar, pegar, mover y renombrar;
- progreso y cancelación en copias grandes;
- selección múltiple y propiedades;
- abrir con la aplicación predeterminada;
- enviar a papelera, restaurar y vaciar;
- deshacer operaciones compatibles con `Ctrl+Z`;
- buscar por nombre desde Inicio con un límite razonable de resultados.

## Red y dispositivos

KIO permite ubicaciones como `trash:/`, `remote:/`, `smb:/` o `mtp:/` cuando el protocolo y sus dependencias están disponibles. Los dispositivos se montan bajo demanda mediante la infraestructura KDE/Solid.

## Seguridad

Explorer no usa `sudo` ni construye comandos de shell con nombres de archivo. Respeta los permisos del usuario y protege rutas críticas como `/`, la carpeta personal, directorios principales del sistema y carpetas XDG frente a ciertas operaciones destructivas.

## Papelera

La papelera principal usa `~/.local/share/Trash`. Otras particiones pueden gestionar papeleras separadas que no siempre aparecen en la misma vista. `Mayús+Supr` solicita eliminación definitiva; úsalo solo cuando no necesites recuperación.

## Límites prácticos

El tema de Explorer es Crimson oscuro. La vista de columnas es compacta, no un árbol jerárquico completo. Directorios enormes pueden tardar porque el listado actual es síncrono. La búsqueda no reemplaza un índice global del disco.

## Si no abre una ubicación

Confirma permisos, montaje y protocolo. Prueba la ruta local, revisa el mensaje mostrado y usa `kioclient6` o herramientas de red solo para diagnóstico avanzado. No cambies permisos de forma recursiva sin entender el alcance.

[[← Catálogo|Catalogo-de-aplicaciones]] · [[Siguiente: Configuration →|DylanOS-Configuration]]
