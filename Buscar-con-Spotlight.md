<p align="center"><sub>DYLANOS CRIMSON · WIKI GENERAL</sub></p>
<h1 align="center">Buscar con Spotlight</h1>

DylanOS Spotlight es el lanzador rápido del sistema. Ábrelo con `Ctrl+Espacio`, con la lupa de la barra o desde Console:

```bash
dylanos-spotlight
```

`Esc` cierra la ventana.

## Qué encuentra

### Aplicaciones

Lee entradas `.desktop` visibles del sistema y del usuario. Escribe parte del nombre o descripción y pulsa `Enter` para abrir el resultado.

### Proyectos

Busca carpetas inmediatas dentro de:

- `~/Proyectos`
- `~/Projects`
- `~/DylanOS`
- `~/workspace`

Las carpetas se abren con DylanOS Explorer.

### Cálculos sencillos

Puede reconocer expresiones aritméticas válidas mientras escribes. Para operaciones largas o uso continuado abre DylanOS Calculator.

### Búsqueda web

Una consulta puede abrir DuckDuckGo en el navegador predeterminado. El texto se codifica antes de formar la URL.

## Categorías

La interfaz presenta Todo, Apps, Proyectos, Archivos, Web y Calcular. La búsqueda de archivos no constituye un índice completo del contenido del disco. Para buscar por nombre dentro de una ubicación usa Explorer; para búsquedas avanzadas emplea las herramientas de archivos o terminal.

## Si una aplicación no aparece

1. Confirma que tenga una entrada `.desktop` en `/usr/share/applications`, `/usr/local/share/applications` o `~/.local/share/applications`.
2. Revisa que la entrada no esté marcada como oculta.
3. Cierra y vuelve a abrir Spotlight.
4. Prueba la aplicación desde App Center o desde Console.
5. Si la línea `Exec` está dañada, reinstala el paquete responsable.

## Uso eficiente

Escribe pocas letras distintivas, usa flechas para seleccionar y pulsa `Enter`. Para proyectos con nombres parecidos, incluye una parte única del nombre. Spotlight no ejecuta metacaracteres mediante un intérprete de shell: procesa la entrada de escritorio como argumentos.

[[← Barra y dock|Barra-superior-y-dock]] · [[Siguiente: Centro de Control →|Centro-de-Control]]
