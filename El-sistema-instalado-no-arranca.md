<!-- churros-wiki: {"chapter":"Resolver problemas","level":"Avanzado","minutes":18,"next":["Recuperación desde la ISO Live","Rollback con Btrfs"]} -->

# El sistema instalado no arranca

Primero identifica si falla el firmware, GRUB, el kernel o el inicio de sesión. No reinstales inmediatamente: los datos y el sistema suelen seguir en el disco y un log puede indicar una reparación menor.

## Firmware y GRUB

Si el equipo entra a otro sistema, abre el menú de arranque y busca la entrada de ChurrOS. Desde una ISO Live en modo UEFI ejecuta `sudo efibootmgr -v` para listar entradas. Si aparece GRUB, prueba una entrada anterior antes de editar parámetros.

## Kernel y sistema

Un mensaje de emergencia puede señalar un UUID, sistema de archivos o unidad fallida. Desde Live usa `lsblk -f` y `blkid`, monta la raíz de forma controlada y revisa el journal persistente. No ejecutes reparación del sistema de archivos sobre una partición montada.

## Sesión gráfica

Si ves una TTY, inicia sesión y comprueba `systemctl --failed`, espacio libre y logs de usuario. Un archivo de configuración del escritorio puede ser la causa.

## Recuperación

El resultado esperado es recuperar el arranque sin tocar datos personales. Si algo sale mal, conserva la copia de seguridad, desmonta y solicita ayuda antes de reinstalar GRUB o formatear la partición EFI.
