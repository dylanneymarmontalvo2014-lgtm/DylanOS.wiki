<p align="center"><sub>DYLANOS CRIMSON · WIKI GENERAL</sub></p>
<h1 align="center">Privacidad y seguridad</h1>

DylanOS no incorpora telemetría propia. Las aplicaciones, sitios web, servicios de red y repositorios externos pueden tener políticas independientes.

## Cuenta y contraseña

Usa una contraseña única y protege la sesión al alejarte. No compartas tu cuenta administrativa. Para varias personas, crea cuentas separadas desde Configuration.

## Actualizaciones

Mantén sistema y aplicaciones al día desde fuentes confiables. Una actualización pendiente puede contener correcciones de seguridad. Revisa cambios importantes y reinicia cuando sea necesario.

## `sudo` y polkit

`sudo` ejecuta comandos con privilegios; polkit autoriza acciones gráficas. Antes de aprobar, comprueba qué aplicación lo solicita y qué operación describe. DylanOS Store y Configuration pueden solicitar autorización para cambios del sistema.

## KWallet

Plasma NetworkManager usa KWallet para guardar credenciales Wi-Fi. Mantenerlo protege secretos mejor que almacenarlos sin cifrado. Una cartera bloqueada puede provocar solicitudes repetidas de contraseña.

## Aplicaciones y permisos

Revisa el origen y los permisos de Flatpak. No ejecutes scripts pegados desde Internet sin leerlos. Evita instaladores que desactiven firmas o añadan repositorios desconocidos.

## Datos de diagnóstico

Antes de publicar registros, elimina:

- contraseñas, tokens y cookies;
- direcciones de correo y claves SSH;
- IP pública, nombres privados de red y rutas con nombres personales;
- números de serie si no son necesarios;
- contenido de documentos.

## Cifrado

El cifrado protege datos en reposo si se configura correctamente. Conserva la frase de recuperación fuera del equipo. No actives un flujo de cifrado que no puedas restaurar.

## Pérdida o sospecha de acceso

Desconecta el equipo de la red si observas actividad activa, cambia credenciales desde otro dispositivo confiable, guarda evidencia, revisa sesiones y restaura desde una copia conocida cuando corresponda.

[[← Copias de seguridad|Copias-de-seguridad]] · [[Capítulo 6: Solución de problemas →|Capitulo-6-Solucion-de-problemas]]
