<p align="center"><sub>DYLANOS CRIMSON · WIKI GENERAL</sub></p>
<h1 align="center">Centro de Control</h1>

El Centro de Control ofrece cambios rápidos sin abandonar la tarea actual. Se abre desde el área derecha de la barra superior.

## Funciones

| Área | Acción |
|---|---|
| Notificaciones | ver avisos y activar No molestar |
| Wi-Fi | consultar estado y cambiar conectividad disponible |
| Bluetooth | activar o desactivar el adaptador |
| Brillo | ajustar pantallas compatibles |
| Audio | volumen de salida, silencio y micrófono |
| Medios | reproducción MPRIS de una app compatible |
| Apariencia | alternar esquema oscuro o claro |

## Dependencias reales

Los controles consultan servicios del sistema. Red usa NetworkManager; Bluetooth requiere BlueZ; audio usa `pactl` sobre PipeWire Pulse o PulseAudio; medios necesitan un reproductor MPRIS; brillo depende del hardware y PowerDevil. Un control puede no aparecer o quedar inactivo cuando el servicio no ofrece esa capacidad.

## Actualización de datos

El panel realiza una lectura al abrirse y pausa sondeos frecuentes mientras está cerrado. Así reduce trabajo en segundo plano. Los valores pueden tardar unos segundos en reflejar un cambio hecho desde otra aplicación.

## Centro de Control o Configuration

Usa Centro de Control para cambios momentáneos: volumen, brillo, conectividad o No molestar. Abre DylanOS Configuration para seleccionar dispositivos, configurar perfiles, redes, cuentas, notificaciones y módulos avanzados.

## Solución rápida

- si no hay audio, abre Configuration y confirma el dispositivo de salida;
- si Wi-Fi está vacío, comprueba NetworkManager y el interruptor físico;
- si Bluetooth no cambia, revisa que el equipo tenga adaptador y BlueZ esté activo;
- si brillo no aparece, la pantalla puede no exponer control por software;
- si no hay controles multimedia, abre un reproductor compatible y empieza una pista.

[[← Spotlight|Buscar-con-Spotlight]] · [[Siguiente: Atajos de teclado →|Atajos-de-teclado]]
