<!-- churros-wiki: {"chapter":"Administración","level":"Intermedio","minutes":12,"next":["Actualizar el sistema","Actualizaciones y paquetes rotos"]} -->

# Pacman y mantenimiento seguro

Pacman administra los paquetes del sistema y su base de datos. Es rápido y predecible si se usa con actualizaciones completas, listas revisadas y copias de seguridad antes de cambios importantes.

## Operaciones habituales

```bash
sudo pacman -Syu
pacman -Ss termino
pacman -Qi paquete
pacman -Ql paquete
sudo pacman -S paquete
sudo pacman -Rns paquete
```

Antes de eliminar, lee dependencias y paquetes que desaparecerán. `pacman -Qo archivo` identifica qué paquete posee una ruta. `pacman -Qkk paquete` comprueba archivos instalados, aunque cambios de configuración pueden aparecer como diferencias legítimas.

## Reglas importantes

No hagas actualizaciones parciales con `pacman -Sy` seguido de instalaciones. No borres `/var/lib/pacman/db.lck` sin confirmar que ningún proceso usa pacman. Conserva varias versiones recientes de la caché cuando necesites volver a un paquete anterior.

## Mantenimiento

Revisa huérfanos con `pacman -Qtdq` antes de eliminarlos y limpia caché de forma moderada. Vigila espacio con `df -h`. Si algo falla, guarda la salida completa, revisa noticias de Arch y corrige la causa; no fuerces archivos con `--overwrite '*'` como solución general.
