<!-- churros-wiki: {"chapter":"Descargar y probar","level":"Intermedio","minutes":12,"next":["Probar la sesión Live","UEFI, BIOS y Secure Boot"]} -->

# Crear un USB desde macOS

En macOS puedes usar balenaEtcher o la terminal. En ambos casos el USB se borra. Guarda una copia de sus archivos y desconecta otros dispositivos externos para reducir el riesgo de seleccionar el destino equivocado.

## Opción gráfica

Con balenaEtcher elige **Flash from file**, abre la ISO de ChurrOS, selecciona el USB por su capacidad y confirma **Flash**. macOS pedirá una contraseña administrativa. Espera la fase de verificación antes de expulsar.

## Desde Terminal

Comprueba el identificador con `diskutil list`. Verifica tamaño y nombre, desmonta con `diskutil unmountDisk /dev/diskN` y escribe usando el dispositivo rápido `rdiskN`:

```bash
sudo dd if=ChurrOS-1.4.iso of=/dev/rdiskN bs=4m
sync
diskutil eject /dev/diskN
```

Sustituye `N` por el número comprobado; no copies el ejemplo sin revisarlo.

## Resultado esperado

`dd` termina mostrando bytes transferidos y `diskutil eject` confirma la expulsión. macOS puede decir que el disco no es legible: ignora y expulsa, no lo inicialices. Si algo sale mal, conserva el disco afectado sin nuevas escrituras y restaura desde la copia de seguridad; para un USB que no arranca, vuelve a verificar la ISO y repite.
