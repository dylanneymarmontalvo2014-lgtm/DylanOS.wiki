<p align="center"><sub>DYLANOS CRIMSON · WIKI GENERAL</sub></p>
<h1 align="center">Red, Bluetooth y cuentas</h1>

## Wi-Fi y Ethernet

NetworkManager administra las conexiones. El Centro de Control permite cambios rápidos y DylanOS Configuration ofrece la lista y conexión Wi-Fi. Las opciones avanzadas de VPN, proxy y DNS abren el módulo de red de KDE.

Las credenciales Wi-Fi pueden guardarse mediante KWallet. No elimines KWallet si deseas conservar integración segura con Plasma NetworkManager.

## Diagnóstico básico de red

```bash
nmcli general status
nmcli device status
ip address
ip route
```

No publiques direcciones MAC, IP públicas, nombres de red privados o configuraciones VPN completas al pedir ayuda.

## Bluetooth

Configuration usa `bluetoothctl` para encender, conectar, desconectar y olvidar dispositivos. Para emparejar:

1. activa Bluetooth;
2. pon el dispositivo en modo detectable;
3. selecciónalo y confirma el código si aparece;
4. espera a que muestre conexión;
5. para audio, selecciona después el perfil o salida correcta.

## Cuentas de usuario

La página Cuentas muestra el usuario actual y abre el módulo nativo de usuarios para administración. Crear, borrar o cambiar privilegios requiere autorización. No borres la única cuenta administrativa.

## Cierre de sesión

Guarda documentos antes de cerrar sesión. DylanOS solicita el cierre mediante KSMServer para que las aplicaciones puedan reaccionar. Una aplicación bloqueada puede retrasar el proceso.

## Fecha y zona horaria

Una hora incorrecta puede romper HTTPS, catálogos de software y autenticación. Activa NTP y confirma la zona horaria en Configuration. Los cambios de sistema pueden solicitar polkit.

[[← Pantalla, sonido y energía|Pantalla-sonido-y-energia]] · [[Siguiente: Aplicaciones predeterminadas →|Aplicaciones-predeterminadas]]
