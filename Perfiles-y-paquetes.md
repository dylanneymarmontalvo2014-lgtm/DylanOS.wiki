<p align="center"><sub>DYLANOS CRIMSON · WIKI GENERAL</sub></p>
<h1 align="center">Perfiles y paquetes</h1>

La selección se divide en listas para mantener explícita la composición de la imagen.

## Perfil base

`packages/default/packages.list` contiene kernel, systemd, Plasma, SDDM, servicios de red/audio/energía, firmware, runtimes Qt/PySide6 y aplicaciones predeterminadas.

Aplicaciones destacadas:

- Firefox ESR, Kate, VLC, Gwenview, Ark, Okular;
- LibreOffice, Elisa, Kamoso, Thunderbird;
- Plasma System Monitor, Spectacle y Partition Manager;
- Flatpak, PackageKit y AppStream para Store.

## Perfil de desarrollo

`packages/development/packages.list` añade:

- Git y OpenSSH;
- GCC/G++, Make, CMake, Ninja, GDB y pkg-config;
- Python, pip, venv y cabeceras;
- Node.js y npm;
- Podman y herramientas rootless;
- jq, ripgrep y shellcheck;
- Visual Studio Code desde el repositorio oficial de Microsoft.

## Perfiles reservados

Los directorios gaming e IoT existen como espacios de perfil, pero una lista vacía no debe presentarse como una edición publicada. La composición real siempre se determina por archivos de paquetes y scripts del commit construido.

## Duplicados que no se envían

DylanOS excluye gestores que compiten con sus apps oficiales: Dolphin como app visible, KCalc, Konsole y VSCodium. `systemsettings` permanece como proveedor de `kcmshell6`, pero sus lanzadores se ocultan porque Configuration es el centro visible.

## Añadir un paquete

1. Elige la lista correcta.
2. Explica por qué pertenece al perfil.
3. Comprueba licencia y repositorio.
4. Actualiza documentación y pruebas de contrato.
5. Construye en chroot limpio o controlado.
6. Verifica tamaño, dependencias y duplicados.

## Repositorios externos

Cada repositorio debe configurarse mediante un script idempotente, con clave y fuente verificables. No añadas repositorios de otra versión de Debian para resolver un paquete aislado.

[[← Construir|Construir-DylanOS]] · [[Siguiente: Pruebas y QA →|Pruebas-y-QA]]
