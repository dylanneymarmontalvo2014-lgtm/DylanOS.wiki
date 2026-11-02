<p align="center"><sub>DYLANOS CRIMSON · WIKI GENERAL</sub></p>
<h1 align="center">DylanOS Configuration</h1>

<p align="center">
  <img src="https://raw.githubusercontent.com/dylanneymarmontalvo2014-lgtm/DylanOS/development/apps/dylanos-configuration/assets/dylanos-configuration.svg" alt="Icono de DylanOS Configuration" width="112">
</p>

DylanOS Configuration es el centro de configuración oficial. Reúne datos y acciones del sistema en una interfaz Qt/QML y abre módulos KDE especializados cuando esa es la implementación responsable.

## Abrir

```bash
dylanos-configuration
dylanos-configuration --page network
```

## Sus 16 áreas

Sistema, Acerca de, Personalización, Red, Bluetooth, Aplicaciones, Cuentas, Fecha y hora, Privacidad, Energía, Accesibilidad, Actualizaciones, Pantalla, Sonido, Notificaciones y Almacenamiento.

## Qué controla directamente

- información de CPU, memoria, sistema y almacenamiento;
- tema oscuro o claro, acento y fondo;
- Wi-Fi mediante NetworkManager;
- Bluetooth mediante BlueZ;
- volumen, silencio y dispositivos mediante `pactl`;
- brillo y resolución disponible;
- perfiles de energía y batería;
- NTP y zona horaria con autorización cuando corresponde;
- asociaciones de aplicaciones;
- bloqueo de pantalla, papelera y limpieza de caché de paquetes.

## Cuándo abre un módulo nativo

Escala y orientación de pantallas, VPN, proxy, DNS, iconos, fuentes, escritorio, usuarios, notificaciones y varias opciones de accesibilidad se delegan en KCM de KDE. Esto conserva la función completa sin exponer un segundo centro de configuración.

## Autorización

Cambios como zona horaria o limpieza del sistema pueden abrir polkit. Lee la acción solicitada antes de introducir tu contraseña. Configuration no almacena la contraseña.

## Si una página muestra datos incompletos

El hardware o servicio puede no exponer el valor. Revisa que NetworkManager, BlueZ, PipeWire Pulse, PowerDevil o power-profiles-daemon estén activos según el área. Una fila marcada como pendiente no reporta éxito falso.

## Acceso directo a páginas

Las claves comunes incluyen `network`, `sound`, `display`, `power`, `accounts` y `personalization`. Son útiles en scripts personales o accesos del menú, pero para uso normal basta la navegación lateral.

[[← Explorer|DylanOS-Explorer]] · [[Siguiente: Store →|DylanOS-Store]]
