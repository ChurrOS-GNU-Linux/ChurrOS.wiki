<!-- churros-wiki: {"chapter":"Descargar y probar","level":"Inicial","minutes":10,"next":["Preparar el equipo y las copias de seguridad","Compatibilidad de hardware"]} -->

# Probar la sesión Live

La sesión Live ejecuta ChurrOS desde el USB sin instalarlo. Sirve para conocer Niri o XFCE y comprobar el hardware antes de modificar el disco, aunque el rendimiento del USB puede ser menor que el de una instalación.

## Arrancar

Reinicia con el USB conectado y abre el menú de arranque del fabricante, normalmente con `F12`, `F11`, `Esc` o una tecla indicada al encender. Elige la entrada UEFI del USB cuando exista. En el menú de ChurrOS inicia la opción Live y espera la pantalla de bienvenida.

## Lista de comprobación

Conéctate a Wi-Fi y abre una página. Reproduce audio, prueba micrófono y Bluetooth, cambia el brillo, suspende y reanuda, conecta un monitor externo y verifica teclado, panel táctil y cámara. En una terminal ejecuta `lspci -k`, `nmcli device status` y `wpctl status` para identificar controladores y dispositivos.

## Limitaciones

Los cambios de la sesión Live no son una prueba de persistencia y suelen perderse al reiniciar. El instalador puede usar más memoria mientras copia archivos. Si una función crítica falla, no instales todavía: guarda el modelo del hardware y consulta la guía específica. El resultado esperado es una sesión estable que reconozca todo lo necesario para tu trabajo diario.
