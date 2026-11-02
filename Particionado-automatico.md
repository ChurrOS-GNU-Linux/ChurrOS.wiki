<!-- churros-wiki: {"chapter":"Instalar","level":"Inicial","minutes":8,"next":["Cifrado y Btrfs","Después de instalar"]} -->

# Particionado automático

El particionado automático es la ruta más simple cuando ChurrOS utilizará un disco completo. Calamares crea las particiones necesarias y configura el cargador de arranque, pero eliminará los sistemas y archivos existentes en el destino elegido.

## Cuándo usarlo

Úsalo en un disco vacío, un equipo dedicado a ChurrOS o cuando ya verificaste una copia de seguridad completa. Desconecta otros discos externos y comprueba en `lsblk -f` el modelo y la capacidad del destino.

En la pantalla de particiones selecciona **Borrar disco** y revisa el nombre mostrado. Si ofrece Btrfs, esta opción permite snapshots y rollback; ext4 es más simple pero no ofrece el mismo flujo de snapshots. El resumen debe indicar solamente el disco que quieres reemplazar.

## Resultado esperado

Calamares mostrará una partición EFI cuando arranques en UEFI, la raíz y las estructuras que necesite la instalación. Después del primer inicio, `findmnt /` debe identificar el sistema de archivos elegido y `lsblk -f` debe mostrar las particiones montadas.

## Si algo no coincide

No confirmes. Regresa, identifica de nuevo los discos y revisa el modo de arranque. Si ya comenzó una escritura sobre el disco equivocado, apaga y evita nuevas escrituras; recupera desde la copia de seguridad o solicita ayuda profesional.
