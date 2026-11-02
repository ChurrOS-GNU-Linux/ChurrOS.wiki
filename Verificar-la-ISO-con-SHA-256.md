<!-- churros-wiki: {"chapter":"Descargar y probar","level":"Inicial","minutes":5,"next":["Crear un USB desde Linux","Crear un USB desde Windows","Crear un USB desde macOS"]} -->

# Verificar la ISO con SHA-256

La suma SHA-256 funciona como una huella del archivo. Si un solo byte cambia durante la descarga, el resultado será distinto. Verificar la ISO evita perder tiempo con un USB que nunca podrá arrancar correctamente.

## Linux

Abre una terminal en la carpeta de descargas y ejecuta:

```bash
sha256sum ChurrOS-*.iso
```

Compara los 64 caracteres con la línea correspondiente de `SHA256SUMS`. Si descargaste ambos archivos en la misma carpeta, también puedes usar `sha256sum -c SHA256SUMS` y comprobar que la imagen elegida muestre `OK`.

## Windows y macOS

En PowerShell usa `Get-FileHash .\ChurrOS-archivo.iso -Algorithm SHA256`. En macOS usa `shasum -a 256 ChurrOS-archivo.iso`. Copia la suma sin espacios adicionales y compárala carácter por carácter con la fuente oficial.

## Resultado esperado

La suma local debe ser idéntica a la publicada. Una diferencia no se repara grabando otra vez: borra el archivo, revisa la conexión y vuelve a descargar. Si algo sale mal repetidamente, prueba otro navegador o red y confirma que comparas la suma de la misma edición.
