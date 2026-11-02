<!-- churros-wiki: {"chapter":"Instalar","level":"Avanzado","minutes":25,"next":["UEFI, BIOS y Secure Boot","Después de instalar"]} -->

# Particionado manual y arranque dual

El particionado manual permite conservar otro sistema, pero una selección incorrecta puede borrar datos. Haz una **copia de seguridad**, guarda la clave de BitLocker y comprueba con `lsblk -f` el disco, la partición EFI y el espacio sin asignar.

## Diseño habitual en UEFI

Reutiliza la partición EFI existente en FAT32, móntala como `/boot` o según indique Calamares y **no la formatees**. Crea una partición raíz en el espacio libre, preferiblemente Btrfs si usarás snapshots. Una partición swap es opcional; la necesidad depende de memoria e hibernación.

No reduzcas NTFS desde Linux si Windows puede hacerlo. Desactiva inicio rápido y deja que Windows compruebe su volumen antes de instalar. Mantén ambos sistemas en modo UEFI.

## Revisión antes de confirmar

Verifica que solo las particiones nuevas o elegidas para ChurrOS estén marcadas para formato, que la EFI correcta tenga punto de montaje y que el cargador vaya al disco adecuado. El resultado esperado es conservar el otro sistema y ver ChurrOS en el menú de arranque.

## Si algo sale mal

No crees nuevas particiones sobre el espacio afectado. Arranca un medio Live, captura `lsblk -f` y `efibootmgr -v`, y restaura desde la copia de seguridad. Si el sistema existe pero no aparece, recupera la entrada de arranque antes de reinstalar todo.
