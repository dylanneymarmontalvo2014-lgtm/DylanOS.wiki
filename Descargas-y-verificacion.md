<p align="center"><sub>DYLANOS CRIMSON · WIKI GENERAL</sub></p>
<h1 align="center">Descargas y verificación</h1>

Las imágenes oficiales deben publicarse en la sección [Releases del repositorio DylanOS](https://github.com/dylanneymarmontalvo2014-lgtm/DylanOS/releases), acompañadas de notas y una suma SHA-256.

> [!IMPORTANT]
> Si Releases no muestra una publicación estable, no existe una imagen estable pública que esta wiki pueda recomendar. Los artefactos temporales de CI, archivos compartidos por terceros y compilaciones sin suma verificable no sustituyen una publicación.

## Cómo reconocer una publicación oficial

Comprueba estos elementos:

1. La URL pertenece a `github.com/dylanneymarmontalvo2014-lgtm/DylanOS`.
2. La publicación identifica claramente la versión y arquitectura.
3. Incluye el archivo de imagen y su archivo `.sha256`.
4. Las notas explican cambios, requisitos o incidencias conocidas.
5. El tamaño descargado coincide con el que muestra GitHub.

## Verificar en Linux

Sitúa la imagen y el archivo de suma en la misma carpeta. Después ejecuta:

```bash
sha256sum -c nombre-de-la-imagen.iso.sha256
```

El resultado esperado incluye `OK`. Si el archivo de suma solo contiene el hash, compara manualmente:

```bash
sha256sum nombre-de-la-imagen.iso
```

## Verificar en Windows

Abre PowerShell en la carpeta de descarga:

```powershell
Get-FileHash .\nombre-de-la-imagen.iso -Algorithm SHA256
```

Compara todos los caracteres con la suma publicada. Una diferencia, aunque sea de un carácter, invalida la descarga.

## Verificar en macOS

En Terminal:

```bash
shasum -a 256 nombre-de-la-imagen.iso
```

## Si la verificación falla

- elimina la imagen dañada;
- vuelve a descargar desde la publicación oficial;
- evita gestores o proxies que reanuden una descarga corrupta;
- comprueba el almacenamiento si los fallos se repiten;
- no escribas la imagen en un USB hasta obtener una suma correcta.

## Alternativa para desarrolladores

Cuando no existe una imagen publicada, puedes [[construir DylanOS desde el código fuente|Construir-DylanOS]]. Esa ruta exige un host Linux amd64, espacio adicional, herramientas de construcción y validación en máquina virtual. Una compilación local es responsabilidad de quien la produce.

[[← Requisitos|Requisitos-y-compatibilidad]] · [[Siguiente: Probar en una máquina virtual →|Probar-en-una-maquina-virtual]]
