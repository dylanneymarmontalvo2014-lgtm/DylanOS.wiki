<p align="center"><sub>DYLANOS CRIMSON · WIKI GENERAL</sub></p>
<h1 align="center">Problemas de red</h1>

## Estado general

```bash
nmcli general status
nmcli radio
nmcli device status
```

Si Wi-Fi está desactivado, actívalo desde Centro de Control o `nmcli radio wifi on`. Revisa también teclas físicas y modo avión.

## La red aparece, pero no conecta

- confirma la contraseña y distribución de teclado;
- olvida la conexión y vuelve a crearla;
- acércate al punto de acceso;
- prueba 2,4 GHz si el adaptador no soporta la banda usada;
- revisa KWallet si pide credenciales repetidamente.

## Conecta, pero no navega

Separa red, ruta y DNS:

```bash
ip route
ping -c 3 1.1.1.1
getent hosts github.com
```

Si la IP responde y el nombre no, investiga DNS. Si ninguna responde, revisa ruta, portal cautivo, firewall o router.

## HTTPS falla

Comprueba fecha y hora:

```bash
timedatectl
```

Una hora incorrecta invalida certificados. Activa sincronización desde Configuration.

## Ethernet

Prueba otro cable y puerto. `nmcli device status` debe mostrar el adaptador. Usa `ip link` para confirmar que la interfaz existe.

## Hardware no detectado

Identifica el dispositivo:

```bash
lspci -nnk | grep -A3 -Ei 'network|ethernet'
lsusb
```

Busca firmware compatible con Debian 13. No descargues controladores de sitios aleatorios.

[[← Arranque|Problemas-de-arranque]] · [[Siguiente: Audio y vídeo →|Problemas-de-audio-y-video]]
