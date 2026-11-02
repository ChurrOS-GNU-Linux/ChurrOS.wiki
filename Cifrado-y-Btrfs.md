<!-- churros-wiki: {"chapter":"Instalar","level":"Avanzado","minutes":15,"next":["Copias de seguridad y snapshots","Rollback con Btrfs"]} -->

# Cifrado y Btrfs

Btrfs aporta subvolúmenes y snapshots; el cifrado protege datos cuando el equipo está apagado. Son funciones diferentes y ninguna sustituye una **copia de seguridad** externa. Comprueba qué opciones ofrece la versión de Calamares antes de asumir que el disco quedará cifrado.

## Btrfs

La instalación de ChurrOS puede organizar la raíz y el directorio personal en subvolúmenes. Verifica después con `findmnt -t btrfs` y `sudo btrfs subvolume list /`. Los snapshots antes de operaciones de paquetes ayudan a volver atrás, pero consumen espacio en el mismo disco.

## Cifrado

Si el instalador muestra una opción de cifrado, usa una frase larga que puedas recuperar y confirma qué particiones protege. Guarda la clave en un lugar seguro separado. No documentes ni fotografíes la contraseña junto al equipo. Si la opción no aparece, no improvises comandos de LUKS durante una instalación que no has practicado.

## Resultado esperado

En Btrfs, `findmnt /` debe mostrar el tipo y subvolumen previstos. Con cifrado, el arranque debe pedir la frase antes de montar el sistema. Si algo sale mal, vuelve a Live, revisa `lsblk -f` y restaura la copia; perder la clave de cifrado puede hacer irrecuperables los datos.
