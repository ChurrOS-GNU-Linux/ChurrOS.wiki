<!-- churros-wiki: {"chapter":"Administración","level":"Intermedio","minutes":10,"next":["Servicios y registros del sistema","Compatibilidad de hardware"]} -->

# Impresoras y periféricos

Impresoras, escáneres, cámaras y tabletas dependen del kernel, udev y servicios del espacio de usuario. Identificar el dispositivo y el protocolo evita instalar controladores de fuentes poco confiables.

## Identificar

Conecta el periférico y compara `lsusb` antes y después. Revisa mensajes recientes con `journalctl -k --since "2 minutes ago"`. Para cámaras usa `v4l2-ctl --list-devices` si la herramienta está instalada; para sonido, `wpctl status`.

## Impresión

Comprueba CUPS con `systemctl status cups` y abre `http://localhost:631` cuando el servicio esté activo. Prefiere impresión sin controlador mediante IPP si el modelo la soporta. Para impresoras de red, confirma que equipo e impresora estén en la misma red y que el firewall permita el descubrimiento necesario.

## Permisos y fallos

No uses `chmod 777` sobre dispositivos. Revisa reglas udev y grupos solo según documentación del componente. Si un periférico desaparece, prueba otro puerto y cable, evita hubs y consulta el log. El resultado esperado es que el dispositivo aparezca de forma estable después de reiniciar y sin ejecutar aplicaciones como root.
