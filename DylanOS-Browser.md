<p align="center"><sub>DYLANOS CRIMSON · WIKI GENERAL</sub></p>
<h1 align="center">DylanOS Browser</h1>

<p align="center">
  <img src="https://raw.githubusercontent.com/dylanneymarmontalvo2014-lgtm/DylanOS/development/branding/icons/dylanos-browser.svg" alt="Icono de DylanOS Browser" width="112">
</p>

DylanOS Browser es el navegador propio de DylanOS Crimson. Usa Gecko y conserva una
procedencia trazable desde el fork de Zen Browser; la identidad visual y el empaquetado
pertenecen a DylanOS.

## Estado

La integración del paquete está en preparación. Firefox ESR sigue siendo el navegador
estable y predeterminado de la imagen hasta que un candidato real de DylanOS Browser
complete sus pruebas de build, smoke test e integración.

## Abrir

Cuando el paquete esté instalado:

```bash
dylanos-browser
dylanos-browser https://dylan-os.example
```

El lanzador XDG es `org.dylanos.browser.desktop`, el binario es `dylanos-browser`
y el nombre de icono es `dylanos-browser`. El icono Crimson combina una ventana de
navegador con un globo y una flecha de navegación para conservar legibilidad en el
menú, el dock y el selector de ventanas.

## Procedencia y seguridad

El código parte de Zen Browser 1.24b sobre Firefox 159.0, con su licencia MPL-2.0 y
avisos de procedencia conservados. DylanOS Browser no está afiliado ni respaldado por
Mozilla o Zen. Las actualizaciones no usan el servicio de Zen; el paquete de DylanOS
seguirá el canal de distribución que se publique para el sistema.

[[← Aplicaciones|Capitulo-3-Aplicaciones-DylanOS]] · [[Siguiente: DylanOS Process →|DylanOS-Process]]
