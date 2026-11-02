<p align="center"><sub>DYLANOS CRIMSON · WIKI GENERAL</sub></p>
<h1 align="center">DylanOS Workspace</h1>

DylanOS Workspace reúne seis áreas locales en una sola aplicación:

| Página | Función |
|---|---|
| Bienvenida | accesos rápidos y estado |
| Archivos | navegación y operaciones básicas |
| Notas | notas locales en SQLite |
| Desarrollo | detección de herramientas y plantillas |
| Monitor | CPU, memoria, disco, procesos y uptime |
| Ajustes | apariencia y accesos a Configuration |

## Abrir una página

```bash
dylanos
dylanos --page notes
dylanos --page dev
dylanos --page monitor
```

## Notas

Las notas se almacenan en los datos XDG del usuario, dentro de `DylanOS/Workspace/notes.sqlite3`. No se sincronizan con una nube. Incluye ese archivo en las copias de seguridad y cierra Workspace antes de copiar la base.

## Desarrollo

Detecta un conjunto de herramientas instaladas y puede crear plantillas locales para Python, Web y C++. Crear una plantilla no descarga dependencias. Después puedes abrir el proyecto en Visual Studio Code, Console o Explorer.

## Monitor

Actualiza CPU, memoria, disco, uptime y procesos aproximadamente cada 2,5 segundos. Puedes pausarlo. Para inspección avanzada abre Plasma System Monitor.

## Archivos

La página de archivos permite navegación y operaciones habituales, pero Explorer es la aplicación completa para KIO, dispositivos, protocolos remotos, vistas y papelera.

## Cuándo usar Workspace

Úsalo como panel personal para tareas rápidas y datos locales. Para una función especializada, salta a la app dedicada mediante los accesos integrados.

[[← Store|DylanOS-Store]] · [[Siguiente: Console →|DylanOS-Console]]
