<!-- churros-wiki: {"chapter":"Descargar y probar","level":"Intermedio","minutes":8,"next":["El USB o el instalador no arranca","Instalar ChurrOS paso a paso"]} -->

# UEFI, BIOS y Secure Boot

El firmware inicia el USB antes que Linux. Los equipos recientes usan UEFI; algunos antiguos emplean BIOS heredada. Elegir el modo correcto evita instalaciones que después no aparecen en el menú de arranque.

## Identificar el modo

En Windows abre `msinfo32` y revisa **Modo de BIOS**. Desde Linux, la existencia de `/sys/firmware/efi` indica que la sesión actual arrancó en UEFI. Cuando el menú muestre dos entradas para el USB, elige UEFI en equipos modernos.

Instala en el mismo modo que utiliza el otro sistema si mantendrás arranque dual. En UEFI debe existir una partición del sistema EFI en FAT32; no la formatees si Windows ya la usa, salvo que hayas decidido borrar todo el disco.

## Secure Boot

ChurrOS no documenta una cadena de arranque firmada para Secure Boot. Si el USB no inicia, desactiva Secure Boot temporalmente desde el firmware. Guarda antes la clave de recuperación de BitLocker en equipos Windows, porque un cambio de firmware puede solicitarla.

## Resultado esperado

El firmware debe mostrar el USB y abrir el menú de ChurrOS. Si algo sale mal, restaura el ajuste anterior, prueba otro puerto y revisa el modo de escritura. No cambies opciones desconocidas como almacenamiento o TPM; anota cada modificación para poder revertirla.
