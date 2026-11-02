<!-- churros-wiki: {"chapter":"Comunidad y referencia","level":"Intermedio","minutes":10,"next":["Diagnóstico rápido","Pacman y mantenimiento seguro"]} -->

# Comandos útiles

Esta referencia reúne consultas seguras y operaciones frecuentes. Lee la guía completa antes de usar comandos que instalan, eliminan o escriben discos; un resumen no contiene todas las advertencias.

## Sistema y hardware

```bash
cat /etc/churros-edition
uname -r
fastfetch
lspci -k
lsusb
lsblk -f
free -h
df -h
```

`fastfetch` resume el equipo, mientras `lspci -k` muestra controladores. Revisa la salida antes de compartirla.

## Servicios y registros

```bash
systemctl --failed
systemctl status UNIDAD
journalctl -b -p err
journalctl -u UNIDAD -b
journalctl --user -b
```

Usa el nombre real de la unidad. `-b` limita el log al arranque actual.

## Red, audio y paquetes

```bash
nmcli device status
resolvectl status
wpctl status
sudo pacman -Syu
pacman -Ss TERMINO
flatpak list
```

No publiques contraseñas ni ejecutes ejemplos con marcadores literales. La salida esperada es información, salvo la actualización explícita con pacman.
