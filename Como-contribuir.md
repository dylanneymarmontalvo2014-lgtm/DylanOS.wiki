<p align="center"><sub>DYLANOS CRIMSON · WIKI GENERAL</sub></p>
<h1 align="center">Cómo contribuir</h1>

Las contribuciones pueden ser código, documentación, pruebas, reproducciones, traducciones o revisión visual.

## Preparación

1. Lee `CONTRIBUTING.md`, `AGENTS.md` y la documentación activa.
2. Busca issues existentes y el proyecto **DylanOS issues**.
3. Define un cambio pequeño con resultado comprobable.
4. Crea una rama desde `development`.
5. Conserva la arquitectura de una app por función.

## Flujo de código

```bash
git switch development
git pull --ff-only
git switch -c tipo/descripcion-corta
```

Realiza cambios enfocados, ejecuta las pruebas relacionadas y documenta el resultado. Usa mensajes como:

```text
feat(explorer): añade …
fix(configuration): corrige …
docs(wiki): documenta …
```

## Pull request

Explica el problema concreto, el comportamiento nuevo, cómo se verificó y cualquier límite. Incluye capturas cuando cambie una interfaz. No mezcles refactors sin relación con una corrección pequeña.

## Documentación

Actualiza las guías activas en el mismo cambio funcional. No modifiques registros históricos para que parezcan actuales; añade una guía vigente o una nota nueva en el lugar correcto.

## Diseño

Usa la paleta oficial, tipografías y patrones existentes. Prueba temas oscuro y claro donde correspondan, teclado, foco, textos largos y pantallas pequeñas.

## Conducta

Mantén conversaciones respetuosas, técnicas y centradas en el trabajo. Explica evidencia y tradeoffs. Una revisión puede pedir cambios aunque la idea sea válida si rompe contratos del sistema.

[[← Capítulo 8|Capitulo-8-Proyecto-y-comunidad]] · [[Siguiente: Reportar un problema →|Reportar-un-problema]]
