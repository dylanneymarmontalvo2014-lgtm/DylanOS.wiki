<p align="center"><sub>DYLANOS CRIMSON · WIKI GENERAL</sub></p>
<h1 align="center">DylanOS Store</h1>

<p align="center">
  <img src="https://raw.githubusercontent.com/dylanneymarmontalvo2014-lgtm/DylanOS/development/branding/icons/dylanos-store.svg" alt="Icono de DylanOS Store" width="112">
</p>

DylanOS Store es la tienda oficial para explorar, instalar, actualizar y quitar software. Su interfaz propia se conecta con libdiscover y los backends configurados, incluidos PackageKit, AppStream y Flatpak.

## Abrir

```bash
dylanos-store
dylanos-store --mode Browse
dylanos-store --mode Installed
dylanos-store --mode Update
dylanos-store --search firefox
```

## Secciones

- Inicio y contenido destacado;
- categorías y búsqueda;
- ficha de aplicación;
- biblioteca de instaladas;
- actualizaciones;
- ajustes y fuentes disponibles.

## Instalación real

Store inicia una transacción del backend. PackageKit o Flatpak descargan y aplican el cambio; polkit puede solicitar autorización. La disponibilidad depende de conectividad, repositorios configurados, metadatos y permisos.

## Actualizaciones

Revisa la lista, el origen y el tamaño antes de aplicar. Mantén el equipo conectado a corriente y red. Si una actualización afecta componentes centrales, reinicia cuando el sistema lo recomiende.

## Si el catálogo aparece vacío

1. Comprueba Internet y fecha del sistema.
2. Espera a que finalice la actualización de metadatos.
3. Revisa que PackageKit y AppStream estén instalados.
4. Comprueba fuentes Flatpak si buscas una app de ese origen.
5. Cierra Store y vuelve a abrir tras reparar la fuente.

## Fuentes y confianza

Una aplicación puede provenir de paquetes Debian o de Flatpak. Revisa el origen antes de instalar, especialmente cuando existan varias versiones. Las aplicaciones externas conservan sus permisos y políticas.

## Capturas y opciones de QA

Opciones como `--screenshot`, `--view` o `--action` existen para pruebas del proyecto. Una captura no demuestra que una transacción de paquetes haya terminado.

[[← Configuration|DylanOS-Configuration]] · [[Siguiente: Workspace →|DylanOS-Workspace]]
