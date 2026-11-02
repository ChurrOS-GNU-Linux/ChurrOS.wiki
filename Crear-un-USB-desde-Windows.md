<!-- churros-wiki: {"chapter":"Descargar y probar","level":"Inicial","minutes":10,"next":["Probar la sesión Live","UEFI, BIOS y Secure Boot"]} -->

# Crear un USB desde Windows

Rufus y balenaEtcher pueden escribir la imagen de ChurrOS desde Windows. El proceso elimina todos los archivos del USB, así que copia antes cualquier información importante y desconecta discos externos que no necesites.

## Con Rufus

Descarga Rufus desde su sitio oficial, ejecútalo y selecciona el USB correcto en **Dispositivo**. Pulsa **Seleccionar**, abre la ISO de ChurrOS 1.4 y conserva los valores recomendados. Para equipos modernos usa GPT y UEFI; para hardware antiguo quizá necesites MBR y BIOS, de acuerdo con el firmware del equipo.

Cuando Rufus pregunte por el modo de escritura, el modo ISO suele funcionar; si el USB no arranca, repite en modo DD. Revisa de nuevo el nombre y la capacidad antes de pulsar **Empezar**.

## Con balenaEtcher

Selecciona la ISO, después el USB y finalmente **Flash**. Etcher verifica la escritura al terminar. No retires el dispositivo durante el proceso.

## Resultado esperado

La herramienta debe indicar escritura y verificación completas. Windows puede ofrecer formatear alguna partición que no reconoce: cancela ese aviso. Si algo sale mal, verifica la ISO, prueba otro puerto o USB y repite la escritura; no formatees manualmente la estructura recién creada.
