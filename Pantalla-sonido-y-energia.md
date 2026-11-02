<p align="center"><sub>DYLANOS CRIMSON · WIKI GENERAL</sub></p>
<h1 align="center">Pantalla, sonido y energía</h1>

## Pantalla

DylanOS Configuration muestra la resolución actual y controla brillo cuando PowerDevil y el hardware lo permiten. Para escala, orientación, disposición y varias pantallas abre el módulo KScreen desde la misma página.

Antes de confirmar un cambio de resolución o escala:

- identifica cuál monitor es principal;
- evita valores fuera de rango;
- comprueba que el puntero puede llegar a todas las pantallas;
- espera la confirmación o reversión automática del módulo.

## Sonido

El sistema usa PipeWire Audio con compatibilidad Pulse y `pactl`. Configuration y el Centro de Control pueden ajustar salida, micrófono, silencio y dispositivos presentes.

Si no escuchas audio:

1. revisa silencio y volumen;
2. selecciona la salida correcta, HDMI, analógica, USB o Bluetooth;
3. reproduce sonido en otra aplicación;
4. comprueba que el dispositivo aparezca en Configuration;
5. consulta [[Problemas de audio y vídeo|Problemas-de-audio-y-video]].

## Energía

Los perfiles dependen de `power-profiles-daemon`. PowerDevil gestiona acciones de batería, tapa, suspensión y brillo. En portátiles, prueba suspensión y reanudación antes de confiar en ellas durante un viaje.

## Batería

La capacidad y estado provienen de `/sys`. Un porcentaje incorrecto puede indicar firmware, batería degradada o un controlador. Compara con `upower -d` para diagnóstico.

## Pantallas externas y HDMI

Conectar HDMI o DisplayPort puede añadir una salida de sonido además de vídeo. Después de conectar, revisa tanto KScreen como el dispositivo de audio predeterminado.

## Perfiles temporales

Usa ahorro de energía con batería y equilibrado para trabajo general. Alto rendimiento aumenta consumo y temperatura; úsalo cuando una carga sostenida lo justifique y la refrigeración sea adecuada.

[[← Apariencia|Apariencia-y-temas]] · [[Siguiente: Red, Bluetooth y cuentas →|Red-Bluetooth-y-cuentas]]
