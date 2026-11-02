<!-- churros-wiki: {"chapter":"Instalar","level":"Inicial","minutes":10,"next":["Recorrido inicial","Actualizar el sistema"]} -->

# Después de instalar

El primer arranque confirma que el cargador, el usuario y la edición quedaron configurados. No borres todavía el USB ni la copia de seguridad: completa estas verificaciones antes de considerar terminada la instalación.

## Comprobaciones iniciales

Inicia sesión y abre una terminal. Ejecuta:

```bash
cat /etc/churros-edition
findmnt /
systemctl --failed
journalctl -b -p err
```

La edición debe coincidir con la ISO. `findmnt` muestra el sistema de archivos raíz; `systemctl --failed` idealmente no debe listar unidades críticas. Algunos mensajes de `journalctl` pueden ser inocuos, pero guarda los que coincidan con una función que no trabaja.

## Actualizar y reiniciar

Conecta la red y ejecuta una actualización completa con `sudo pacman -Syu`. No uses `pacman -Sy` de forma aislada. Reinicia si se actualizan kernel, controladores, firmware o systemd y vuelve a comprobar los dispositivos.

## Conservar una salida

El resultado esperado es un arranque repetible, red funcional y cero servicios críticos fallidos. Si algo sale mal, arranca de nuevo con el USB, conserva logs y no borres la copia. Continúa con el [recorrido inicial](Recorrido-inicial) cuando estas comprobaciones sean correctas.
