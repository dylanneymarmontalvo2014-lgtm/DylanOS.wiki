<p align="center"><sub>DYLANOS CRIMSON · WIKI GENERAL</sub></p>
<h1 align="center">Diagnóstico rápido</h1>

## 1. Define el síntoma

Describe qué esperabas, qué ocurrió, cuándo empezó y si sucede siempre. “No funciona” es difícil de investigar; “Store abre, pero la búsqueda queda vacía después de cambiar la hora” señala un área concreta.

## 2. Identifica el alcance

- ¿afecta a una app o a toda la sesión?
- ¿ocurre con otro usuario?
- ¿aparece tras reiniciar?
- ¿sucede en la sesión live?
- ¿comenzó después de instalar, actualizar o personalizar algo?

## 3. Reúne información

```bash
cat /etc/os-release
uname -a
systemctl --failed
journalctl -b -p warning
df -h
free -h
```

Para una aplicación, ejecútala desde DylanOS Console y guarda el mensaje. No uses `sudo` salvo que el diagnóstico lo requiera expresamente.

## 4. Revisa lo simple

- espacio libre;
- fecha y hora;
- cable, interruptor físico o dispositivo seleccionado;
- conexión de red;
- paquete instalado;
- permisos de la ruta;
- servicio responsable activo.

## 5. Prueba una hipótesis

Haz el cambio mínimo y verifica el mismo síntoma. Si pruebas cinco cambios a la vez, no sabrás cuál influyó.

## 6. Conserva evidencia

Anota comando, salida relevante, hora, hardware y pasos. Elimina datos sensibles. Adjunta la información a un issue solo después de buscar duplicados.

## Árbol de decisión

| Síntoma | Artículo |
|---|---|
| no llega al escritorio | [Problemas de arranque](Problemas-de-arranque) |
| sin Internet | [Problemas de red](Problemas-de-red) |
| sin sonido o resolución incorrecta | [Problemas de audio y vídeo](Problemas-de-audio-y-video) |
| una app no abre | [Problemas de aplicaciones](Problemas-de-aplicaciones) |
| disco lleno o paquetes rotos | [Recuperación y mantenimiento](Recuperacion-y-mantenimiento) |

[[← Capítulo 6|Capitulo-6-Solucion-de-problemas]] · [[Siguiente: Problemas de arranque →|Problemas-de-arranque]]
