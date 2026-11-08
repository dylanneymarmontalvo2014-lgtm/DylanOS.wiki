<p align="center"><sub>DYLANOS CRIMSON · WIKI GENERAL</sub></p>
<h1 align="center">Catálogo de aplicaciones</h1>

## Aplicaciones propias

| Aplicación | Función | Comando |
|---|---|---|
| DylanOS Explorer | archivos y dispositivos | `dylanos-explorer` |
| DylanOS Configuration | ajustes del sistema | `dylanos-configuration` |
| DylanOS Store | software y actualizaciones | `dylanos-store` |
| DylanOS Spotlight | búsqueda y lanzamiento | `dylanos-spotlight` |
| DylanOS Workspace | notas, proyectos y monitor | `dylanos` |
| DylanOS Console | terminal | `dylanos-console` |
| DylanOS Calculator | cálculos | `dylanos-calculator` |
| DylanOS App Center | aplicaciones instaladas | `dylanos-app-center` |
| DylanOS Installer | instalación del sistema | `dylanos-installer` |
| DylanOS Browser | navegador web basado en Gecko | `dylanos-browser` |
| DylanOS Process | procesos y recursos del sistema | `dylanos-process` |

## Aplicaciones predeterminadas

La selección base incluye Firefox ESR para web, Kate para texto, VLC para vídeo, Gwenview para imágenes, Ark para archivos comprimidos, Okular para documentos, LibreOffice para oficina, Elisa para música, Kamoso para cámara y Thunderbird para correo. DylanOS Browser se mantiene como integración en preparación hasta disponer de un candidato de paquete listo para sustituirlo.

El perfil de desarrollo añade Git, OpenSSH, compiladores C/C++, Python, Node.js, npm, CMake, Ninja, GDB, Podman, ripgrep, shellcheck y Visual Studio Code desde el repositorio oficial de Microsoft.

## Cómo elegir una aplicación

- usa App Center para ver y abrir lo que ya está instalado;
- usa Store para buscar, instalar, actualizar o quitar software;
- usa Spotlight cuando conoces el nombre;
- usa Configuration para cambiar asociaciones predeterminadas;
- usa Explorer para abrir un archivo con la aplicación asociada.

## Identificadores y lanzadores

Cada aplicación gráfica tiene una entrada `.desktop`. Estos identificadores permiten al shell asociar ventanas, iconos y pines. Si un pin queda roto después de reinstalar una aplicación, elimínalo y fíjalo de nuevo desde su entrada actual.

## Aplicaciones de terceros

Las apps externas pueden seguir su propio tema, sistema de actualizaciones, permisos y política de datos. Instálalas desde una fuente que puedas identificar y revisa qué acceso solicitan.

[[← Capítulo 3|Capitulo-3-Aplicaciones-DylanOS]] · [[Siguiente: Explorer →|DylanOS-Explorer]]
