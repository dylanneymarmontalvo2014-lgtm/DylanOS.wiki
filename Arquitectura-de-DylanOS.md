<p align="center"><sub>DYLANOS CRIMSON · WIKI GENERAL</sub></p>
<h1 align="center">Arquitectura de DylanOS</h1>

DylanOS se organiza en capas para separar la base Debian, el shell Plasma, las aplicaciones y el proceso de construcción.

```text
Hardware
└── Debian 13 + kernel + systemd
    ├── KDE Plasma 6 + KWin + SDDM
    │   ├── Look-and-feel Crimson
    │   ├── Barra superior y dock
    │   └── Plasmoids DylanOS
    ├── Servicios: NetworkManager, BlueZ, PipeWire, PowerDevil, polkit
    ├── Aplicaciones DylanOS Qt/QML y PySide6
    └── Aplicaciones predeterminadas y perfil de desarrollo
```

## Directorios principales

| Ruta | Contenido |
|---|---|
| `apps/` | aplicaciones y plasmoids propios |
| `branding/` | logo, colores, iconos y fondos |
| `configs/` | configuración de Plasma, Kitty, Bash y apps predeterminadas |
| `installer/` | instalador DylanOS |
| `packages/` | paquetes por perfil y dependencias de construcción |
| `scripts/` | build, staging, ISO, QA y QEMU |
| `themes/` | Plasma, Aurorae, SDDM, GRUB, Plymouth y GTK |
| `docs/` | documentación activa y registros históricos identificados |

## Aplicaciones nativas

Explorer, Configuration y Store combinan C++/Qt 6/QML. Workspace y Spotlight usan Python/PySide6. Calculator es Qt/QML. Console es un wrapper sobre Kitty. Cada app gráfica fija su `desktopFileName` para que Wayland, Plasma y el dock asocien correctamente ventana, icono y entrada.

## Integración real

- Explorer usa KIO y Solid.
- Configuration llama `nmcli`, `bluetoothctl`, `pactl`, `timedatectl`, PowerDevil y KCM.
- Store usa libdiscover y backends PackageKit/AppStream/Flatpak.
- Centro de Control usa servicios Plasma y MPRIS.
- SDDM autentica mediante su API y usuarios reales.

## Staging

`scripts/stage.py` instala recursos en un root explícito, es idempotente y elimina artefactos obsoletos. Oculta centros de configuración alternativos sin retirar los módulos KCM necesarios. También aplica asociaciones MIME, entradas de escritorio y configuración del perfil nuevo.

## Construcción

`scripts/build.sh` prepara un chroot Debian aislado, instala dependencias, compila apps, aplica staging y purga herramientas de construcción y duplicados. `scripts/iso.sh` vuelve a ejecutar staging antes de crear squashfs y el medio arrancable.

## Convenciones QML

Qt interpreta colores de ocho dígitos como `#AARRGGBB`. Los componentes que usan el singleton Theme deben importar su módulo. Las ventanas propias son frameless y usan controles integrados. Las acciones visibles deben conectar con datos o servicios reales.

[[← Capítulo 7|Capitulo-7-Uso-avanzado-y-desarrollo]] · [[Siguiente: Construir DylanOS →|Construir-DylanOS]]
