<p align="center"><sub>DYLANOS CRIMSON · WIKI GENERAL</sub></p>
<h1 align="center">Crear un USB de instalación</h1>

Necesitas una memoria USB cuya capacidad supere el tamaño de la imagen. Su contenido será reemplazado durante la escritura.

> [!WARNING]
> Selecciona el dispositivo completo y confirma su identidad por tamaño y modelo. Elegir un disco equivocado puede destruir datos.

## En Linux con una herramienta gráfica

Aplicaciones como GNOME Disks, KDE ISO Image Writer o Fedora Media Writer pueden escribir una imagen híbrida. Elige “Restaurar imagen” o “Escribir imagen”, selecciona la ISO verificada y después el USB correcto. Expulsa el dispositivo de forma segura al terminar.

## En Linux desde la terminal

Identifica el dispositivo:

```bash
lsblk -o NAME,SIZE,MODEL,TRAN,MOUNTPOINTS
```

Desmonta sus particiones y escribe la imagen, sustituyendo `/dev/sdX` por el dispositivo real:

```bash
sudo umount /dev/sdX?* 2>/dev/null || true
sudo dd if=nombre-de-la-imagen.iso of=/dev/sdX bs=4M status=progress conv=fsync
sync
```

No añadas un número de partición, como `/dev/sdX1`, en `of=`.

## En Windows o macOS

Usa una herramienta de escritura de imágenes que conserve el formato de la ISO, por ejemplo Rufus o balenaEtcher. En Rufus, conserva el modo recomendado para imágenes híbridas si lo solicita. En macOS también puedes usar una herramienta gráfica para reducir el riesgo de seleccionar un disco incorrecto.

## Comprobar el USB

1. Expúlsalo y vuelve a conectarlo.
2. Reinicia el equipo y abre el menú de arranque, normalmente con `F12`, `F9`, `Esc` o la tecla indicada por el fabricante.
3. Elige la entrada UEFI del USB cuando el equipo use UEFI.
4. Confirma que aparece el menú de DylanOS y que inicia la sesión live.

## Si no arranca

- verifica otra vez la suma de la ISO;
- vuelve a escribir el USB, sin copiar el archivo manualmente;
- prueba otro puerto, preferiblemente USB 2.0 en equipos antiguos;
- revisa el orden de arranque y Secure Boot;
- prueba otra memoria USB;
- consulta [[Problemas de arranque|Problemas-de-arranque]].

[[← Probar en VM|Probar-en-una-maquina-virtual]] · [[Siguiente: Instalar DylanOS →|Instalar-DylanOS]]
