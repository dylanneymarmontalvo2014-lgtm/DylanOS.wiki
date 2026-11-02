<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/dylanneymarmontalvo2014-lgtm/DylanOS/assets/chapter-07.png" alt="Capítulo 7: Uso avanzado y desarrollo, sobre una composición Crimson oscura" width="100%">
</p>

<p align="center"><sub>DYLANOS CRIMSON · WIKI GENERAL</sub></p>
<h1 align="center">Uso avanzado y desarrollo</h1>
<p align="center">
  Comprende el sistema, construye imágenes y trabaja sobre sus componentes.<br>
  Esta ruta conecta la arquitectura con las pruebas que protegen el resultado.
</p>

<br>

<h2 align="center">Del diseño a una imagen validada.</h2>

<table>
  <tr>
    <td align="center" width="50%">
      <strong>Arquitectura</strong><br>
      <sub>Capas, aplicaciones oficiales, staging, shell y contratos del sistema.</sub><br><br>
      <a href="Arquitectura-de-DylanOS">Comprender DylanOS →</a>
    </td>
    <td align="center" width="50%">
      <strong>Construcción</strong><br>
      <sub>Host, dependencias, chroot, staging e imagen ISO.</sub><br><br>
      <a href="Construir-DylanOS">Construir DylanOS →</a>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <strong>Perfiles y paquetes</strong><br>
      <sub>Selección base, perfiles opcionales y repositorios externos.</sub><br><br>
      <a href="Perfiles-y-paquetes">Explorar los perfiles →</a>
    </td>
    <td align="center" width="50%">
      <strong>Pruebas y QA</strong><br>
      <sub>Validación estática, aplicaciones, imagen, chroot y QEMU.</sub><br><br>
      <a href="Pruebas-y-QA">Validar el sistema →</a>
    </td>
  </tr>
  <tr>
    <td align="center" colspan="2">
      <strong>Desarrollo de componentes</strong><br>
      <sub>Convenciones, integración, controles reales y flujo de entrega.</sub><br><br>
      <a href="Desarrollar-componentes-DylanOS">Crear para DylanOS →</a>
    </td>
  </tr>
</table>

<br>

> [!IMPORTANT]
> El código vigente y `docs/architecture.md` son la fuente de verdad. Las vistas previas y bitácoras históricas sirven como referencia visual o cronológica, no como especificación funcional.

<h2 align="center">Construye con evidencia.</h2>

<p align="center">
  Cada cambio debe conservar las aplicaciones oficiales, ejecutar acciones reales<br>
  y superar las comprobaciones apropiadas antes de llegar a una imagen distribuible.
</p>

<p align="center">
  <a href="Recuperacion-y-mantenimiento">← Recuperación y mantenimiento</a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="Arquitectura-de-DylanOS"><strong>Explorar la arquitectura →</strong></a>
</p>
