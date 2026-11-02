<!-- churros-wiki: {"chapter":"Resolver problemas","level":"Inicial","minutes":8,"next":["Cómo pedir ayuda con buenos datos","Servicios y registros del sistema"]} -->

# Diagnóstico rápido

Diagnosticar no es probar comandos al azar: define qué funcionaba, qué cambió y en qué capa falla. Reproduce una vez, guarda la hora y recopila datos antes de reiniciar o editar archivos.

## Estado básico

```bash
cat /etc/churros-edition
uname -r
systemctl --failed
journalctl -b -p err
df -h
```

Para hardware usa `lspci -k` y `lsusb`; para red, `nmcli device status`; para audio, `wpctl status`; para la sesión, `journalctl --user -b`. Evita publicar la salida completa sin revisar información privada.

## Aislar la causa

Comprueba si el fallo afecta a un usuario nuevo, una aplicación o todo el sistema. Recuerda la última actualización, paquete o archivo cambiado. Si existe una copia, compara en vez de reemplazar la configuración entera.

## Cambio controlado

Haz un ajuste por vez y prueba el mismo síntoma. Si no mejora, revierte antes del siguiente. El resultado esperado es reducir el problema a un componente y un mensaje reproducible. Con esos datos, consulta la guía específica o prepara un reporte útil.
