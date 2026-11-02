<!-- churros-wiki: {"chapter":"Administración","level":"Avanzado","minutes":18,"next":["Recuperación desde la ISO Live","Copias de seguridad y snapshots"]} -->

# Rollback con Btrfs

ChurrOS puede crear snapshots Btrfs antes de transacciones de paquetes. Un rollback recupera el estado del sistema, pero trabaja sobre subvolúmenes y puede causar pérdida si se elige el disco equivocado. Conserva una **copia de seguridad** externa y comprueba `findmnt /` antes de continuar.

## Revisar snapshots

Desde el sistema activo ejecuta `sudo churros-snapshot list` y anota el identificador, fecha y descripción del snapshot. Verifica espacio con `sudo btrfs filesystem usage /`. Crear o listar no sustituye comprobar que la raíz sea Btrfs.

## Restaurar desde Live

La raíz montada no se restaura en uso. Arranca la ISO, verifica el disco con `lsblk -f` y ejecuta la orden documentada para tu versión, por ejemplo `sudo churros-snapshot restore -d /dev/disco IDENTIFICADOR`. El destino es el disco comprobado, no un ejemplo copiado.

## Resultado esperado

La herramienta debe conservar el estado anterior con un nombre de respaldo y activar el snapshot elegido como raíz. Reinicia sin el USB y revisa versión, red y servicios. Si algo sale mal, vuelve a Live, no borres subvolúmenes de respaldo y recupera desde la copia o solicita ayuda con la salida exacta.
