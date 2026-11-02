<p align="center"><sub>DYLANOS CRIMSON · WIKI GENERAL</sub></p>
<h1 align="center">Probar en una máquina virtual</h1>

Una máquina virtual permite conocer el escritorio, revisar el instalador y practicar sin modificar las particiones del equipo. No confirma compatibilidad con Wi-Fi, Bluetooth, GPU, suspensión o periféricos físicos.

## Configuración sugerida

| Opción | Valor recomendado |
|---|---|
| Tipo de sistema | Linux / Debian de 64 bits |
| CPU | 4 vCPU |
| Memoria | 8 GB |
| Disco virtual | 50 GB, dinámico |
| Firmware | UEFI si está disponible |
| Pantalla | 128 MB de vídeo o más |
| Red | NAT |
| Medio óptico | imagen ISO verificada |

Puedes usar QEMU/KVM, GNOME Boxes, virt-manager, VirtualBox o VMware. QEMU/KVM ofrece la ruta más próxima al proceso de QA del proyecto en hosts Linux.

## Secuencia de prueba

1. Crea la VM sin instalar extensiones de terceros.
2. Adjunta la ISO verificada como unidad óptica.
3. Arranca la sesión live y espera a que aparezca el escritorio.
4. Comprueba resolución, teclado, red y apertura de aplicaciones.
5. Abre DylanOS Explorer, Configuration, Store y Console.
6. Ejecuta el instalador sobre el disco virtual.
7. Apaga, retira la ISO y arranca desde el disco virtual.
8. Completa [[Primer inicio|Primer-inicio]].

## Qué observar

- el arranque llega al escritorio sin quedarse en negro;
- la sesión responde al ratón y teclado;
- las ventanas muestran controles integrados;
- el dock y la barra superior aparecen;
- el instalador detecta el disco virtual correcto;
- tras instalar, el sistema arranca sin la ISO;
- el inicio de sesión acepta las credenciales creadas.

## Rendimiento y gráficos

La animación y el desenfoque dependen de la aceleración gráfica virtual. Si el escritorio funciona pero las animaciones son lentas, aumenta memoria de vídeo, habilita aceleración 3D compatible o usa virtio-gpu en QEMU. Un fallo exclusivo de una VM no implica por sí solo un fallo en hardware real.

## Guardar evidencia útil

Antes de informar un problema, anota el hipervisor, versión, firmware virtual, CPU, memoria, adaptador gráfico, modo de red y punto exacto del fallo. Adjunta capturas y mensajes relevantes siguiendo [[Reportar un problema|Reportar-un-problema]].

[[← Descargas|Descargas-y-verificacion]] · [[Siguiente: Crear un USB →|Crear-un-USB-de-instalacion]]
