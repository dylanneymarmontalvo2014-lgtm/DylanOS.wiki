<p align="center"><sub>DYLANOS CRIMSON · WIKI GENERAL</sub></p>
<h1 align="center">Construir DylanOS</h1>

Construir una imagen requiere Linux amd64, acceso de administrador para el chroot y al menos 25 GB libres. El flujo oficial parte de la raíz del repositorio.

## Preparar el entorno

```bash
git clone git@github.com:dylanneymarmontalvo2014-lgtm/DylanOS.git
cd DylanOS
git switch development
bash init.sh
```

`init.sh` detecta el host. En Debian/Ubuntu amd64 prepara dependencias nativas y `.venv`; en otras distribuciones Linux amd64 puede usar Docker Engine y Compose v2. Antes de instalar o construir, el script explica la acción.

## Flujo con Make

```bash
make check PYTHON=.venv/bin/python
make build
make iso
make test-iso
```

`make` sin argumentos muestra ayuda. El perfil predeterminado incluye herramientas de desarrollo. Para una base reducida:

```bash
make build PROFILE=minimal
```

Para continuar un chroot existente:

```bash
make build RESUME=1
```

## Docker

```bash
docker compose build builder
docker compose run --rm builder make check
docker compose run --rm builder make build
docker compose run --rm builder make iso test-iso
```

El builder necesita modo privilegiado para namespaces y montajes del chroot. Ejecútalo solo con código de confianza. Si el daemon requiere `sudo`, aplica el prefijo al comando Compose, no a scripts internos arbitrarios.

## Reglas importantes

- ejecuta `scripts/build.sh` como usuario normal; el script eleva solo las etapas necesarias;
- no edites `work/chroot` a mano como fuente de cambios;
- usa `--resume` únicamente cuando entiendas el estado del chroot;
- deja que `iso.sh` reaplique staging antes de squashfs;
- valida la imagen en QEMU antes de instalar en hardware.

## Paralelismo

La variable `BUILD_JOBS` del Makefile y `DYLANOS_BUILD_JOBS` del script controlan trabajos de CMake. Ajusta según CPU y memoria; más trabajos pueden agotar RAM y no siempre reducen el tiempo.

## Artefactos

La imagen y su suma se generan en la raíz del repositorio. Una compilación local no se convierte automáticamente en publicación oficial; documenta commit, perfil, host, comandos y pruebas.

[[← Arquitectura|Arquitectura-de-DylanOS]] · [[Siguiente: Perfiles y paquetes →|Perfiles-y-paquetes]]
