<p align="center"><sub>DYLANOS CRIMSON · WIKI GENERAL</sub></p>
<h1 align="center">Desarrollar componentes DylanOS</h1>

## Antes de editar

Lee `AGENTS.md`, `docs/architecture.md`, la guía del componente y las pruebas relacionadas. Trabaja sobre `development` mediante una rama con alcance claro y conserva cambios ajenos del árbol de trabajo.

## Convenciones

- UI y comentarios de producto en español;
- acciones conectadas a servicios reales;
- una aplicación visible por función;
- identidad Crimson desde los tokens oficiales;
- staging idempotente sobre un root explícito;
- mensajes Git como `feat(scope): …` o `fix(scope): …` en español.

## Qt/QML

- usa `#AARRGGBB` para colores de ocho dígitos;
- referencia `root.state` cuando un hijo necesite el estado de datos;
- importa el módulo del singleton Theme;
- no redefine propiedades `FINAL` de QQuickPopup;
- no ancles horizontal o verticalmente hijos administrados por Row/Column;
- declara propiedades requeridas en delegates que usan `index`;
- fija `desktopFileName` sin la extensión `.desktop`.

## Aplicaciones del sistema

No introduzcas llamadas de shell con rutas del usuario cuando existe una API Qt/KIO. Respeta polkit y permisos. Presenta errores reales y evita estados visuales de éxito antes de finalizar la operación.

## Staging y empaquetado

Si añades un lanzador, actualiza stage, pruebas de entradas, iconos, asociaciones y layout. Si reemplaza un artefacto, elimina el anterior de forma idempotente en chroots reutilizados.

## Documentación

Actualiza la guía activa y el README del componente. No reescribas previews, auditorías fechadas, bitácoras o worktrees históricos. Una wiki para usuarios debe explicar el comportamiento vigente, no el proceso abandonado.

## Validación

Ejecuta pruebas proporcionales al cambio y después la suite general. Para Qt 6.8/KF6, compila y valida en `work/chroot`. Usa VM para shell, SDDM, instalación y acciones que requieren una sesión.

[[← Pruebas y QA|Pruebas-y-QA]] · [[Capítulo 8: Proyecto y comunidad →|Capitulo-8-Proyecto-y-comunidad]]
