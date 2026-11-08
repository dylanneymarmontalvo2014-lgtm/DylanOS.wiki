<p align="center"><sub>DYLANOS CRIMSON · WIKI GENERAL</sub></p>
<h1 align="center">DylanOS Process</h1>

<p align="center">
  <img src="https://raw.githubusercontent.com/dylanneymarmontalvo2014-lgtm/DylanOS/development/branding/icons/dylanos-process.svg" alt="Icono de DylanOS Process" width="112">
</p>

DylanOS Process es el monitor oficial de procesos y recursos de DylanOS. Muestra
procesos, sensores, páginas configurables y gráficas usando los datos reales de
KSysGuard y `ksystemstats`.

## Abrir

```bash
dylanos-process
```

También aparece en el menú de aplicaciones como **DylanOS Process** y puede abrirse
desde la página Monitor de Workspace cuando se necesita una vista avanzada.

## Qué permite hacer

- consultar CPU, memoria, procesos y sensores disponibles;
- configurar páginas y gráficas del monitor;
- finalizar procesos desde las acciones de KDE, siempre con confirmación;
- conservar las preferencias de la aplicación entre sesiones.

El lanzador XDG es `org.dylanos.process.desktop`, el binario es `dylanos-process`
y el nombre de icono es `dylanos-process`. Su icono Crimson representa un núcleo
conectado a nodos de proceso y una gráfica de actividad.

## Seguridad y procedencia

Finalizar un proceso usa las señales reales de KDE con los permisos de la sesión; la
aplicación no eleva privilegios. El paquete `plasma-systemmonitor` permanece instalado
para aportar `ksystemstats`, libksysguard y los módulos de ejecución, mientras
DylanOS Process mantiene su desktop ID y sus recursos propios.

[[← DylanOS Browser|DylanOS-Browser]] · [[Siguiente: Aplicaciones predeterminadas →|Aplicaciones-predeterminadas]]
