<p align="center"><sub>DYLANOS CRIMSON · WIKI GENERAL</sub></p>
<h1 align="center">Instalar DylanOS</h1>

El instalador oficial se abre desde el acceso **Instalar DylanOS** de la sesión live o con:

```bash
dylanos-installer
```

## Preparación

Antes de abrirlo:

- conecta el equipo a la corriente;
- desconecta discos externos que no participarían en la instalación;
- verifica la copia de seguridad;
- prueba red, pantalla, teclado y sonido en la sesión live;
- identifica el disco de destino por modelo y capacidad.

## Recorrido

1. **Bienvenida:** selecciona idioma y revisa la información inicial.
2. **Ubicación y teclado:** confirma zona horaria y distribución.
3. **Disco:** elige el disco de destino y el modo de particionado.
4. **Usuario:** define nombre, cuenta y contraseña.
5. **Resumen:** revisa cada decisión antes de iniciar.
6. **Instalación:** mantén el equipo encendido mientras se copian y configuran los archivos.
7. **Finalización:** reinicia cuando el instalador lo indique y retira el USB.

## Particionado

El modo automático prepara el disco seleccionado para DylanOS. Úsalo únicamente cuando aceptes que el contenido de ese disco puede ser reemplazado. El modo manual requiere una partición Linux compatible ya preparada y una comprensión clara de la partición EFI cuando el equipo usa UEFI.

> [!CAUTION]
> Los controles visuales no sustituyen una revisión del disco real. Si el resumen no coincide con tu intención, vuelve atrás o cancela.

## Contraseña y cuenta

Elige una contraseña que puedas introducir con la distribución de teclado seleccionada. Evita depender de caracteres cuya posición cambia entre teclados hasta confirmar el layout. Conserva la contraseña en un gestor seguro; se usará para iniciar sesión y autorizar tareas administrativas.

## Después de copiar los archivos

Si el equipo vuelve a la sesión live, apágalo, retira el USB y enciéndelo de nuevo. Si no encuentra el sistema instalado, abre el menú de firmware y elige el disco de destino. Consulta [[Problemas de arranque|Problemas-de-arranque]] si la entrada no aparece.

## Verificación mínima

Una instalación está lista cuando:

- inicia desde el disco sin el USB;
- muestra el inicio de sesión DylanOS;
- acepta la cuenta creada;
- carga barra superior y dock;
- conserva teclado, zona horaria y red;
- DylanOS Configuration reconoce sistema, memoria y almacenamiento.

[[← Crear un USB|Crear-un-USB-de-instalacion]] · [[Siguiente: Primer inicio →|Primer-inicio]]
