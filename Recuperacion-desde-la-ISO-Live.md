<!-- churros-wiki: {"chapter":"Resolver problemas","level":"Avanzado","minutes":22,"next":["Rollback con Btrfs","Cómo pedir ayuda con buenos datos"]} -->

# Recuperación desde la ISO Live

Una sesión Live permite montar la instalación sin iniciarla. Antes de modificar, crea o verifica una **copia de seguridad**, comprueba el disco con `lsblk -f` y anota subvolúmenes, cifrado y partición EFI.

## Montar con cuidado

En una instalación Btrfs habitual, identifica primero la raíz y luego monta el subvolumen correcto:

```bash
sudo mount -o subvol=@ /dev/RAIZ /mnt
sudo mount /dev/EFI /mnt/boot
```

Los nombres son marcadores: no los copies. Si hay cifrado, abre el volumen según su configuración antes de montar. Verifica con `findmnt /mnt` y revisa que `/mnt/etc/os-release` pertenezca a ChurrOS.

## Entrar y reparar

Usa `arch-chroot /mnt` solo después de montar también sistemas necesarios. Dentro puedes actualizar llavero, reinstalar un paquete o regenerar configuración de arranque siguiendo una guía específica. No ejecutes herramientas de sistema de archivos sobre volúmenes montados.

## Resultado esperado y salida

La reparación debe terminar sin errores. Sal del chroot, desmonta en orden y reinicia. Si algo sale mal, no borres particiones ni subvolúmenes; vuelve a montar solo lectura, recupera archivos desde la copia y comparte el mapa de montajes con la comunidad.
