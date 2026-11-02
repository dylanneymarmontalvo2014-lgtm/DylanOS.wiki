<p align="center"><sub>DYLANOS CRIMSON · WIKI GENERAL</sub></p>
<h1 align="center">Requisitos y compatibilidad</h1>

DylanOS se construye para equipos **amd64/x86_64**. La compatibilidad final depende del kernel Linux, el firmware incluido, la GPU y los dispositivos del equipo.

## Perfil recomendado

| Recurso | Mínimo práctico | Recomendado |
|---|---:|---:|
| Procesador | x86_64 de 2 núcleos | 4 núcleos o más |
| Memoria | 4 GB | 8 GB o más |
| Espacio libre | 25 GB | 50 GB o más |
| Pantalla | 1280 × 720 | 1920 × 1080 |
| Arranque | BIOS o UEFI | UEFI de 64 bits |
| Internet | opcional para iniciar | recomendado para actualizaciones |

Los valores son una guía de uso, no un límite técnico rígido. Aplicaciones como el navegador, LibreOffice, el monitor del sistema, máquinas virtuales o toolchains de desarrollo aumentan el consumo.

## Hardware que conviene probar en la sesión live

- Wi-Fi y Ethernet;
- salida de sonido, micrófono y Bluetooth;
- brillo, suspensión y reanudación;
- resolución, escalado y pantallas externas;
- cámara, lector de tarjetas y almacenamiento USB;
- teclado, distribución regional, touchpad y botones especiales;
- GPU dedicada o configuración híbrida.

## Firmware y controladores

La selección base incorpora firmware libre y paquetes para hardware Intel, AMD y Realtek. Algunos equipos necesitan firmware o controladores con condiciones de distribución diferentes. Si un dispositivo no aparece, identifica primero su modelo con `lspci -nn` o `lsusb` y busca el paquete adecuado para Debian 13.

## UEFI, Secure Boot y cifrado

Confirma en el firmware si el equipo usa UEFI y si Secure Boot está activo. No asumas compatibilidad con Secure Boot o cifrado de disco hasta validarlos con la imagen concreta que vas a instalar. Guarda las claves de recuperación de otros sistemas antes de modificar el arranque.

## Equipos con otro sistema operativo

El instalador puede trabajar sobre un disco seleccionado, pero la coexistencia requiere entender el particionado y el cargador de arranque. Si deseas conservar otro sistema, crea una copia completa y practica antes en una VM. El modo automático está pensado para una instalación clara sobre el disco elegido; no debe usarse si no quieres que ese disco sea reorganizado.

## Lista de decisión

Continúa cuando puedas responder “sí” a todo:

- [ ] Mi procesador es x86_64.
- [ ] Tengo una copia de seguridad verificada.
- [ ] Sé qué disco usaré.
- [ ] Probé red, pantalla, sonido y almacenamiento.
- [ ] Entiendo qué ocurrirá con las particiones.
- [ ] La imagen proviene de una publicación oficial y verifiqué su suma.

[[← Qué es DylanOS|Que-es-DylanOS-Crimson]] · [[Siguiente: Descargas y verificación →|Descargas-y-verificacion]]
