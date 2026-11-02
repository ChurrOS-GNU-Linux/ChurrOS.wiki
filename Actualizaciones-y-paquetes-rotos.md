<!-- churros-wiki: {"chapter":"Resolver problemas","level":"Avanzado","minutes":16,"next":["Pacman y mantenimiento seguro","Rollback con Btrfs"]} -->

# Actualizaciones y paquetes rotos

Un fallo puede venir de firma, mirror, interrupción, conflicto de archivos o paquete incompatible. Guarda el mensaje completo y no encadenes soluciones que modifiquen varias capas.

## Firmas y mirrors

Verifica fecha con `timedatectl`. Si el llavero está desactualizado, actualiza `archlinux-keyring` según la documentación oficial y repite `sudo pacman -Syu`. Para un mirror caído, cambia a uno sincronizado; no desactives la verificación de firmas.

## Transacción interrumpida

Confirma que no hay otro pacman activo antes de tocar `db.lck`. Revisa procesos y el journal. Después completa la actualización; Arch no soporta mantener el sistema parcialmente actualizado.

## Conflictos y bibliotecas

Identifica el paquete propietario con `pacman -Qo ruta` y compara archivos `.pacnew`. No uses un `--overwrite` global. Para un paquete AUR, reconstruye contra las bibliotecas actuales o elimínalo temporalmente.

## Recuperación

Si el sistema arrancaba antes, usa caché o snapshot de manera controlada. Reinicia solo cuando la transacción termine. El resultado esperado es `sudo pacman -Syu` sin errores y `systemctl --failed` sin nuevas unidades críticas.
