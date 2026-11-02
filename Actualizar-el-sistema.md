<!-- churros-wiki: {"chapter":"Primeros pasos","level":"Inicial","minutes":8,"next":["Pacman y mantenimiento seguro","Rollback con Btrfs"]} -->

# Actualizar el sistema

ChurrOS sigue el modelo rolling release de Arch Linux. Las actualizaciones deben aplicarse como un conjunto coherente; una sincronización parcial puede mezclar bibliotecas y aplicaciones incompatibles.

## Actualización recomendada

Conecta el equipo a corriente, guarda el trabajo y ejecuta:

```bash
sudo pacman -Syu
```

Lee la lista de paquetes y cualquier aviso antes de confirmar. No uses `pacman -Sy` para instalar después un paquete sin actualizar todo el sistema. Para Flatpak ejecuta `flatpak update`; para AUR, revisa primero los cambios de cada `PKGBUILD` y usa el ayudante de forma separada.

## Antes y después

Si utilizas Btrfs, comprueba el espacio y la lista de snapshots. Después de actualizar el kernel, systemd, controladores o firmware, reinicia. Verifica con `uname -r`, `pacman -Q linux`, `systemctl --failed` y `journalctl -b -p err`.

## Si falla

No interrumpas pacman ni borres su bloqueo sin comprobar que ningún proceso sigue activo. Guarda el error completo. Para firmas revisa fecha y `archlinux-keyring`; para mirrors cambia a una fuente válida. Si el sistema no arranca y existe un snapshot, usa la guía de rollback desde Live.
