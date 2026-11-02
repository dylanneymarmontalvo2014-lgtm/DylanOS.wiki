<p align="center"><sub>DYLANOS CRIMSON · WIKI GENERAL</sub></p>
<h1 align="center">Pruebas y QA</h1>

Una suite verde demuestra contratos automatizados; no sustituye arranque, interacción gráfica o instalación real.

## Comprobación general

```bash
DYLANOS_PYTHON="$PWD/.venv/bin/python" bash scripts/check.sh
```

La suite valida sintaxis Bash, shellcheck, listas de paquetes, unittest por módulo, compilación Python, staging, entradas de escritorio y carga QML offscreen de Workspace.

## Explorer

Los tests C++ se ejecutan en el chroot con CTest e incluyen operaciones reales en directorios temporales. Compila con las versiones Qt/KF6 de Debian 13.

## Configuration

Captura sus 16 páginas en modo offscreen y revisa que `stderr` quede limpio:

```bash
dylanos-configuration --page system --screenshot /tmp/system.png --size 1280x800
```

Repite por página en un entorno construido correctamente.

## Store

Las pruebas de modelos y backend validan filtros, controlador y contratos. Las capturas de QA prueban render, no una instalación real de paquetes.

## SDDM

El tema se prueba con `sddm-greeter --test-mode` y captura opt-in. Busca `ReferenceError`, `TypeError` y fallbacks. La autenticación final necesita una sesión real o VM.

## Imagen y QEMU

```bash
make test-iso
make qemu-test
```

`test-iso` inspecciona estructura. `qemu-test` valida arranque mediante QEMU. La aprobación final debe incluir inicio live, instalación en disco virtual, reinicio, inicio de sesión, apps, red, pantalla y apagado.

## Matriz mínima

| Capa | Evidencia |
|---|---|
| Código | lint y tests |
| Staging | archivos, desktop entries y asociaciones |
| QML | carga y capturas sin errores |
| ISO | estructura y suma |
| VM | arranque e instalación |
| Hardware | dispositivos y suspensión |

## Informe de resultados

Registra commit, host, perfil, comandos exactos, salida, artefactos y limitaciones. “Pasó CI” no significa “validado en hardware”.

[[← Perfiles|Perfiles-y-paquetes]] · [[Siguiente: Desarrollar componentes →|Desarrollar-componentes-DylanOS]]
