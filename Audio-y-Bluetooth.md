<!-- churros-wiki: {"chapter":"Resolver problemas","level":"Intermedio","minutes":12,"next":["Conectarse a Internet y Bluetooth","Servicios y registros del sistema"]} -->

# Audio y Bluetooth

ChurrOS usa PipeWire y WirePlumber para audio. Bluetooth añade el servicio BlueZ, perfiles y emparejamiento. Confirma primero que los dispositivos existen y no están silenciados.

## Audio

Ejecuta `wpctl status` para ver fuentes y salidas. Selecciona la salida correcta desde el centro de control y revisa volumen. Comprueba servicios con `systemctl --user status pipewire wireplumber`. En `alsamixer`, verifica que el control físico no esté en `MM`.

Para HDMI, el monitor debe estar encendido y puede aparecer como perfil diferente. Micrófonos internos y auriculares pueden compartir un conector con detección automática.

## Bluetooth

Comprueba `systemctl status bluetooth`, `rfkill list bluetooth` y abre `bluetoothctl`. Elimina un emparejamiento antiguo con `remove DIRECCION`, vuelve a poner el dispositivo en modo pairing y repite `scan`, `pair`, `trust` y `connect`.

## Diagnóstico

Revisa `journalctl --user -b` y `journalctl -u bluetooth -b`. El resultado esperado es un dispositivo predeterminado en `wpctl` y un perfil Bluetooth adecuado. Si falla, reinicia el periférico, prueba otro perfil y evita instalar servidores de audio paralelos.
