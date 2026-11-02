<!-- churros-wiki: {"chapter":"Primeros pasos","level":"Inicial","minutes":8,"next":["Wi-Fi, Ethernet y DNS","Audio y Bluetooth"]} -->

# Conectarse a Internet y Bluetooth

ChurrOS usa NetworkManager para Wi-Fi y Ethernet. Niri ofrece controles desde Noctalia; XFCE muestra los indicadores del panel. Las mismas conexiones pueden administrarse desde terminal con `nmcli`.

## Red

Comprueba interfaces y redes visibles:

```bash
nmcli device status
nmcli device wifi list
```

Para conectar una red desde terminal usa `nmcli device wifi connect "NOMBRE" password "CONTRASEÑA"`. La contraseña queda gestionada por NetworkManager; evita pegarla en capturas o reportes. Verifica Internet con `ping -c 3 archlinux.org` y DNS con `resolvectl status`.

## Bluetooth

Activa Bluetooth desde el centro de control o abre `bluetoothctl`. Dentro usa `power on`, `scan on`, `pair DIRECCION` y `connect DIRECCION`. Confirma que el dispositivo esté en modo de emparejamiento y retira entradas antiguas si el PIN se repite.

## Resultado esperado

`nmcli device status` debe mostrar la interfaz conectada y `bluetoothctl devices Connected` el periférico activo. Si no aparece un adaptador, revisa `rfkill list`, los logs del kernel y la guía específica antes de instalar controladores desconocidos.
