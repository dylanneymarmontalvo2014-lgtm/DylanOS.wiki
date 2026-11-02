<p align="center"><sub>DYLANOS CRIMSON · WIKI GENERAL</sub></p>
<h1 align="center">Barra superior y dock</h1>

La barra superior y el dock forman la navegación principal del escritorio. Ambos pertenecen al shell de Plasma, no a una aplicación concreta.

## Nombre de la aplicación activa

El componente `com.dylanos.activeapp` muestra el nombre completo de la ventana activa. Ayuda a distinguir ventanas con diseños similares y evita abreviaturas ambiguas.

## Menú global

Cuando una aplicación Qt/KDE exporta su menú, la barra puede mostrar Archivo, Editar, Ver y otras acciones. Si no aparece, usa el menú integrado de la aplicación; no todas las aplicaciones son compatibles con el protocolo de menú global.

## Bandeja del sistema

La bandeja contiene estados y servicios en segundo plano, como red, audio, batería, portapapeles o actualizaciones. Un icono oculto no significa que el servicio esté desactivado; abre la expansión de la bandeja para verlo.

## Búsqueda, Centro de Control y reloj

- la lupa abre DylanOS Spotlight;
- el Centro de Control reúne controles frecuentes;
- el reloj abre calendario y funciones de tiempo de Plasma;
- el área de estado puede variar según el hardware.

## Aplicaciones fijadas en el dock

El perfil predeterminado fija aplicaciones mediante sus entradas XDG reales. Para añadir una app, ábrela desde el menú y usa la acción de fijar si está disponible. Si un icono queda genérico o no abre, elimina ese pin y vuelve a fijar la entrada instalada.

Visual Studio Code utiliza la entrada `com.microsoft.VSCode.desktop`. DylanOS Explorer, Configuration, Store, Console y Calculator usan sus identificadores `org.dylanos.*`.

## Indicadores y varias ventanas

El dock indica qué aplicaciones se ejecutan. Al activar una app con varias ventanas, Plasma puede mostrar una lista o recorrerlas. Usa `Alt+Tab` cuando quieras una selección explícita.

## Personalizar con cuidado

Puedes cambiar tamaño, posición o comportamiento desde la edición de paneles de Plasma. Antes de una modificación grande, guarda una copia de la configuración de paneles. Si el dock desaparece tras una edición, cierra sesión y vuelve a entrar antes de asumir que la configuración se perdió.

[[← Recorrido|Recorrido-por-el-escritorio]] · [[Siguiente: Buscar con Spotlight →|Buscar-con-Spotlight]]
