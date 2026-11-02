<p align="center"><sub>DYLANOS CRIMSON · WIKI GENERAL</sub></p>
<h1 align="center">DylanOS Console</h1>

<p align="center">
  <img src="https://raw.githubusercontent.com/dylanneymarmontalvo2014-lgtm/DylanOS/development/branding/icons/dylanos-console.svg" alt="Icono de DylanOS Console" width="112">
</p>

DylanOS Console es la terminal oficial. Ejecuta Kitty mediante el wrapper `dylanos-console`, con JetBrains Mono, paleta Crimson, transparencia y desenfoque cuando el compositor los admite.

## Abrir

```bash
dylanos-console
dylanos-console --directory ~/Proyectos
```

## Prompt y recomendaciones

El entorno Bash incluye un prompt propio y recomendaciones fantasma basadas en historial o comandos disponibles. Cuando aparezca una sugerencia adecuada, acéptala con `Tab` o flecha derecha. Escribe normalmente para ignorarla.

## Información del sistema

```bash
neofetch
sistema
about
```

`neofetch` usa el wrapper estable de DylanOS y muestra el logo gráfico. `sistema` es un alias interactivo. `about` lee la lista de mantenedores instalada y no inventa créditos.

## Copiar y pegar

Usa `Ctrl+Mayús+C` y `Ctrl+Mayús+V`. En una terminal, `Ctrl+C` interrumpe el proceso actual. También puedes usar el menú contextual de Kitty.

## Pestañas y desplazamiento

Kitty mantiene un historial amplio y pestañas minimalistas. Los atajos exactos se definen en `kitty.conf`; revisa la ayuda de Kitty si personalizas combinaciones.

## Buenas prácticas

- lee un comando antes de ejecutarlo con `sudo`;
- evita pegar bloques que no comprendes;
- trabaja como usuario normal y eleva solo la operación necesaria;
- usa comillas alrededor de rutas con espacios;
- guarda salidas de diagnóstico en un archivo sin incluir contraseñas o tokens.

## Si la transparencia no funciona

Comprueba que KWin y el compositor estén activos. En una VM o sesión sin aceleración puede no haber desenfoque; la terminal seguirá siendo funcional.

[[← Workspace|DylanOS-Workspace]] · [[Siguiente: Calculator y App Center →|Calculator-y-App-Center]]
