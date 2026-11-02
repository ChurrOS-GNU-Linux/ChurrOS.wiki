<!-- churros-wiki: {"chapter":"Descargar y probar","level":"Intermedio","minutes":12,"next":["Probar la sesión Live","UEFI, BIOS y Secure Boot"]} -->

# Crear un USB desde Linux

Escribir una ISO borra el contenido del dispositivo elegido. Haz una **copia de seguridad** del USB y comprueba dos veces su nombre; confundirlo con el disco interno destruye datos sin posibilidad sencilla de recuperación.

## Identificar y verificar el USB

Conecta el dispositivo y ejecuta `lsblk -o NAME,SIZE,MODEL,TRAN,MOUNTPOINTS`. Verifica tamaño, modelo y que `TRAN` indique `usb`. Desmonta sus particiones desde el gestor de archivos o con `sudo umount /dev/sdX*`, sustituyendo `sdX` solo después de comprobarlo.

## Escribir la imagen

Una opción gráfica segura es Fedora Media Writer o balenaEtcher. Desde terminal puedes usar:

```bash
sudo dd if=ChurrOS-1.4.iso of=/dev/sdX bs=4M status=progress oflag=sync
sync
```

El destino es el dispositivo completo, por ejemplo `/dev/sdb`, nunca una partición como `/dev/sdb1`. No copies literalmente `sdX`.

## Resultado esperado y recuperación

El comando debe terminar sin errores y `sync` debe devolver el control. Expulsa el USB y vuelve a conectarlo; es normal que muestre varias particiones. Si algo sale mal, no escribas sobre el disco afectado: apaga el equipo y recupera la copia de seguridad desde otro medio. Si la ISO no arranca, verifica otra vez la suma y graba el USB de nuevo.
