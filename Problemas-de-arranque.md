<p align="center"><sub>DYLANOS CRIMSON · WIKI GENERAL</sub></p>
<h1 align="center">Problemas de arranque</h1>

## El USB no aparece

- vuelve a escribir la ISO verificada;
- abre el menú de arranque del firmware;
- elige la entrada UEFI correcta;
- prueba otro puerto o memoria;
- revisa Secure Boot y modo de firmware.

## El menú aparece, pero el sistema no inicia

Prueba la opción gráfica segura si la publicación la ofrece. Retira periféricos no esenciales. Anota la última línea visible en modo detallado y el modelo de GPU.

## Pantalla negra

Espera a confirmar que no sea una carga lenta. Prueba cambiar a una TTY con `Ctrl+Alt+F3`. Si aparece inicio de sesión textual, el sistema arrancó y el problema está en la sesión gráfica, GPU o gestor de sesión.

```bash
systemctl status sddm
journalctl -b -u sddm
journalctl -b | grep -Ei 'drm|gpu|kwin|sddm'
```

## GRUB no encuentra DylanOS

Confirma que el firmware arranque el disco instalado. En UEFI, revisa que exista una partición EFI y una entrada de arranque. No reinstales GRUB sobre un disco distinto sin identificarlo.

## El inicio de sesión rechaza la contraseña

Comprueba teclado, Bloq Mayús y usuario seleccionado. Prueba la misma contraseña en una TTY. Si funciona allí, investiga SDDM o sesión; si no, sigue un procedimiento de recuperación de contraseña con acceso físico y autorización.

## Reunir un informe

Incluye firmware, modo UEFI/BIOS, GPU, imagen usada, método de escritura, punto exacto, foto del error y salida relevante de `journalctl`. No publiques contraseñas ni números de serie innecesarios.

[[← Diagnóstico|Diagnostico-rapido]] · [[Siguiente: Problemas de red →|Problemas-de-red]]
