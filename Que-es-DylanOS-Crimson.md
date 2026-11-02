<p align="center"><sub>DYLANOS CRIMSON · WIKI GENERAL</sub></p>
<h1 align="center">Qué es DylanOS Crimson</h1>

DylanOS Crimson 1.0 es una distribución Linux de escritorio basada en **Debian 13**, **KDE Plasma 6** y **Qt 6**. Combina la estabilidad de la base Debian con un shell, una identidad visual y un conjunto de aplicaciones propias diseñadas alrededor de tareas cotidianas.

![Paleta oficial DylanOS Crimson](https://raw.githubusercontent.com/dylanneymarmontalvo2014-lgtm/DylanOS/development/docs/assets/crimson-palette.svg)

## Qué lo distingue

La experiencia no es solo un tema visual. DylanOS define una aplicación oficial para cada función principal:

| Tarea | Aplicación oficial |
|---|---|
| Administrar archivos | DylanOS Explorer |
| Configurar el sistema | DylanOS Configuration |
| Buscar aplicaciones y proyectos | DylanOS Spotlight |
| Instalar y actualizar software | DylanOS Store |
| Abrir terminales | DylanOS Console |
| Calcular | DylanOS Calculator |
| Organizar tareas locales | DylanOS Workspace |
| Explorar aplicaciones instaladas | DylanOS App Center |

Explorer usa KIO para acceder a carpetas, papelera, dispositivos y protocolos compatibles. Configuration reúne 16 áreas y delega funciones especializadas en módulos KDE cuando corresponde. Store utiliza los backends reales de libdiscover, PackageKit, AppStream y Flatpak disponibles. Console presenta Kitty con la configuración Crimson.

## El escritorio

El shell combina una barra superior con la aplicación activa, menú global y bandeja; un dock inferior flotante; Spotlight con `Ctrl+Espacio`; y un Centro de Control para notificaciones, red, Bluetooth, brillo, audio y reproducción multimedia. El tema incluye variantes oscura y clara, decoración de ventanas, pantalla de inicio de sesión, GRUB y Plymouth.

## Qué significa “acciones reales”

DylanOS evita mostrar controles que aparenten completar una operación inexistente. Un ajuste realiza la acción mediante la herramienta del sistema o abre el módulo responsable. El resultado puede depender de hardware, permisos, conectividad y servicios activos; los errores se muestran en lugar de ocultarse.

## Para quién está pensado

- personas que quieren un escritorio Linux coherente en español;
- usuarios que prefieren una selección clara de aplicaciones predeterminadas;
- desarrolladores que necesitan Python, C/C++, Node.js, Git y Visual Studio Code en el perfil de desarrollo;
- colaboradores interesados en Qt/QML, Plasma, Debian y diseño de sistemas de escritorio.

## Base abierta

El código del proyecto se publica bajo GPL v3 o posterior, salvo recursos o componentes que indiquen otra licencia. Las aplicaciones de terceros conservan sus propias licencias. Consulta [[Licencias y créditos|Licencias-y-creditos]].

[[← Capítulo 1|Capitulo-1-Empezar]] · [[Siguiente: Requisitos y compatibilidad →|Requisitos-y-compatibilidad]]
