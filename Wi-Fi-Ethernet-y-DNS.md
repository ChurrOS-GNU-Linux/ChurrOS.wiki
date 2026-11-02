<!-- churros-wiki: {"chapter":"Resolver problemas","level":"Intermedio","minutes":12,"next":["Conectarse a Internet y Bluetooth","Cómo pedir ayuda con buenos datos"]} -->

# Wi-Fi, Ethernet y DNS

La conectividad tiene varias capas: el kernel detecta el adaptador, NetworkManager crea una conexión, el equipo obtiene una dirección y DNS traduce nombres. Prueba cada capa en orden.

## Adaptador y radio

Ejecuta `nmcli device status`, `ip link` y `rfkill list`. Si Wi-Fi está bloqueado, activa la radio con `nmcli radio wifi on`; un bloqueo físico debe resolverse con la tecla o interruptor del equipo. Revisa firmware con `journalctl -k -b`.

## Conexión e Internet

Lista redes con `nmcli device wifi list` y conexiones con `nmcli connection show`. Prueba la puerta de enlace, después una IP pública y finalmente un nombre. Si una IP responde pero `archlinux.org` no, revisa `resolvectl status` y la configuración DNS de la conexión.

## Ethernet

Comprueba cable, luces del puerto y negociación con `ethtool interfaz` si está disponible. Cambia cable o puerto antes de editar configuraciones.

## Resultado esperado

La interfaz debe estar conectada, tener dirección y resolver nombres. Si no, conserva `nmcli general logging`, logs de NetworkManager y modelo del chip. No publiques contraseñas ni direcciones privadas completas.
