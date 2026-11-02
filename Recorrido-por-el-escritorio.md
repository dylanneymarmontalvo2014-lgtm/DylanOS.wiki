<p align="center"><sub>DYLANOS CRIMSON · WIKI GENERAL</sub></p>
<h1 align="center">Recorrido por el escritorio</h1>

El escritorio de DylanOS usa KDE Plasma como base y aplica el look-and-feel `org.dylanos.crimson`. Los perfiles nuevos reciben una barra superior y un dock inferior flotante.

![Fondo oscuro oficial DylanOS](https://raw.githubusercontent.com/dylanneymarmontalvo2014-lgtm/DylanOS/development/branding/wallpapers/DylanOS-Dark.png)

## Barra superior

De izquierda a derecha puede incluir el lanzador, el nombre completo de la aplicación activa, acciones de ventana, menú global, bandeja, búsqueda, Centro de Control y reloj. El menú global solo aparece cuando la aplicación lo exporta.

En pantalla completa real, KWin permite que una ventana cubra la barra. Maximizar una ventana conserva el acceso normal al shell.

## Dock inferior

El dock muestra aplicaciones fijadas, indica cuáles están abiertas y amplía los iconos próximos al puntero. La papelera permanece al final. Un clic abre o activa; el menú contextual ofrece acciones que dependen de cada lanzador.

## Ventanas DylanOS

Las aplicaciones propias integran controles de cerrar, minimizar y maximizar en su interfaz. Puedes mover una ventana arrastrando su barra de título. Las aplicaciones externas usan la decoración Aurorae Crimson para mantener coherencia.

## Escritorios y organización

Plasma permite cambiar entre ventanas, usar escritorios virtuales y ajustar ventanas a bordes. El comportamiento exacto puede cambiar desde DylanOS Configuration mediante los módulos de escritorio y ventanas.

## Tema oscuro y claro

DylanOS ofrece esquemas `DylanOSDark` y `DylanOSLight`. El tema oscuro usa fondos negros y superficies grises; el claro conserva el Crimson como acento. Algunas aplicaciones propias detectan el esquema, mientras Explorer mantiene su interfaz Crimson oscura.

## Primeros gestos

- abre el menú para ver todas las aplicaciones;
- pulsa `Ctrl+Espacio` para Spotlight;
- mueve el puntero sobre el dock;
- abre el Centro de Control desde la barra;
- arrastra una ventana por su cabecera;
- usa `Alt+Tab` para alternar aplicaciones;
- pulsa `Meta` para abrir el lanzador si el atajo está disponible en tu perfil.

## Perfiles existentes

El layout se aplica al crear un perfil. Si reutilizas una carpeta personal o una configuración Plasma anterior, los paneles existentes pueden conservarse. Restablecer paneles es una acción de configuración y conviene respaldar `~/.config/plasma-org.kde.plasma.desktop-appletsrc` antes de hacerlo.

[[← Capítulo 2|Capitulo-2-Escritorio-Crimson]] · [[Siguiente: Barra superior y dock →|Barra-superior-y-dock]]
