<p align="center"><sub>DYLANOS CRIMSON · WIKI GENERAL</sub></p>
<h1 align="center">Recuperación y mantenimiento</h1>

## Disco lleno

```bash
df -h
du -xhd1 ~ | sort -h
```

Vacía la papelera, revisa Descargas y elimina cachés desde herramientas responsables. No borres directorios del sistema por tamaño aparente.

## Paquetes incompletos

```bash
sudo dpkg --configure -a
sudo apt --fix-broken install
sudo apt update
```

Lee los cambios propuestos. Si APT quiere retirar el escritorio o muchas dependencias centrales, cancela y pide ayuda.

## Servicios fallidos

```bash
systemctl --failed
journalctl -b -p err
```

Investiga cada unidad por nombre. Reiniciar un servicio puede ser una prueba, pero no corrige una configuración o dependencia dañada.

## Perfil de usuario dañado

Crea un usuario temporal desde Configuration. Si el problema desaparece, compara configuraciones de la aplicación afectada. Migra cambios específicos en lugar de reemplazar todo el perfil.

## Recuperar datos desde live

Arranca una sesión live, monta el disco con cuidado y copia datos a un medio externo. Si el almacenamiento muestra errores físicos, minimiza escrituras y considera una imagen con herramientas de recuperación.

## Reinstalación

Reinstalar es el último paso. Antes:

- verifica dos copias de los datos;
- exporta claves y configuraciones necesarias;
- anota aplicaciones instaladas;
- confirma que puedes arrancar el USB;
- identifica el disco correcto.

## Mantenimiento periódico

Actualiza, verifica copias, revisa espacio, limpia la papelera, prueba restauración y observa errores de disco o batería. Un sistema estable necesita menos limpieza manual de la que suelen sugerir los scripts genéricos.

[[← Aplicaciones|Problemas-de-aplicaciones]] · [[Capítulo 7: Uso avanzado →|Capitulo-7-Uso-avanzado-y-desarrollo]]
