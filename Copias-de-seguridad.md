<p align="center"><sub>DYLANOS CRIMSON · WIKI GENERAL</sub></p>
<h1 align="center">Copias de seguridad</h1>

Una copia útil es reciente, verificable y separada del disco principal.

## Qué respaldar

- Documentos, Imágenes, Vídeos, Música y proyectos;
- archivos de configuración necesarios bajo `~/.config`;
- datos de aplicaciones bajo `~/.local/share`;
- notas de Workspace en la ruta XDG `DylanOS/Workspace/notes.sqlite3`;
- claves SSH, repositorios locales y archivos no publicados;
- exportaciones de navegador, correo o gestores de contraseñas según sus propias guías.

## Estrategia 3-2-1

- 3 copias de los datos;
- 2 tipos de almacenamiento;
- 1 copia fuera del equipo.

Un disco USB conectado permanentemente no protege frente a borrado accidental, malware, robo o daño eléctrico.

## Herramientas

La imagen base incluye Kup Backup. También puedes usar `rsync`, Borg, Restic o una solución en red. Elige una herramienta cuyo proceso de restauración puedas probar.

## Copia simple con rsync

Ejemplo hacia una unidad montada:

```bash
rsync -aH --info=progress2 ~/Documentos/ /ruta/del/respaldo/Documentos/
```

No añadas `--delete` hasta entender que elimina del destino archivos ausentes en el origen.

## Verificación

Después de respaldar:

1. abre archivos de varias carpetas desde el destino;
2. revisa que los elementos ocultos importantes estén incluidos;
3. confirma fecha y tamaño;
4. realiza una restauración de prueba en una carpeta temporal;
5. desconecta o protege el medio.

## Antes de instalar o reparar

Haz una copia nueva y verifica la antigua. Una lista de archivos no equivale a una restauración exitosa.

[[← Software|Instalar-y-actualizar-software]] · [[Siguiente: Privacidad y seguridad →|Privacidad-y-seguridad]]
