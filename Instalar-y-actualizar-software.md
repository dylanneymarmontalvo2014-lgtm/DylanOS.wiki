<p align="center"><sub>DYLANOS CRIMSON · WIKI GENERAL</sub></p>
<h1 align="center">Instalar y actualizar software</h1>

## Ruta recomendada

Usa DylanOS Store para aplicaciones y actualizaciones. Store muestra los recursos que ofrecen PackageKit, AppStream y Flatpak según las fuentes configuradas.

## Antes de instalar

- confirma nombre, desarrollador y origen;
- revisa tamaño y permisos;
- evita versiones duplicadas de varios orígenes si no las necesitas;
- comprueba espacio libre;
- guarda trabajo antes de actualizar componentes centrales.

## Paquetes del sistema

Los paquetes Debian se integran con APT y PackageKit. Para diagnóstico avanzado:

```bash
sudo apt update
apt list --upgradable
```

No mezcles repositorios de otras versiones de Debian. Un paquete “más nuevo” de una fuente incompatible puede romper dependencias.

## Flatpak

Flatpak distribuye aplicaciones con runtimes y permisos propios. Revisa acceso a archivos, dispositivos y sesión. Puedes administrar fuentes y permisos con herramientas compatibles si están instaladas.

## Actualizaciones interrumpidas

No fuerces el apagado. Si ocurrió, inicia el sistema y revisa Store. Desde Console, un administrador puede usar:

```bash
sudo dpkg --configure -a
sudo apt --fix-broken install
```

Lee el plan de cambios antes de aceptar.

## Quitar software

Desinstalar una app puede conservar datos del usuario. Elimina datos solo después de respaldarlos y confirmar que no los necesita otra versión. No retires componentes `org.dylanos.*`, Plasma, KIO, NetworkManager, PipeWire o polkit como parte de una limpieza rutinaria.

## Reinicios

Las actualizaciones de kernel, servicios centrales o sesión gráfica pueden necesitar reinicio. Completa las operaciones pendientes y reinicia desde el menú del sistema.

[[← Archivos y papelera|Organizar-archivos-y-papelera]] · [[Siguiente: Copias de seguridad →|Copias-de-seguridad]]
