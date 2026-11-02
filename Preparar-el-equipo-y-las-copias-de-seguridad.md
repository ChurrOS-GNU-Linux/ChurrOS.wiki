<!-- churros-wiki: {"chapter":"Instalar","level":"Inicial","minutes":12,"next":["Instalar ChurrOS paso a paso","Particionado automático"]} -->

# Preparar el equipo y las copias de seguridad

La instalación cambia particiones y archivos de arranque. Antes de abrir Calamares, crea una copia de seguridad que puedas restaurar sin depender del mismo disco y registra cómo está organizado el equipo.

## Copia y recuperación

Copia documentos, claves, perfiles del navegador y cualquier archivo irreemplazable a un disco externo o almacenamiento remoto. Abre algunos archivos desde la copia para verificarla. Si usas Windows con BitLocker, guarda la clave de recuperación fuera del equipo y desactiva el inicio rápido.

Desde la sesión Live ejecuta `lsblk -f` y toma una foto o guarda la salida. Anota el tamaño, sistema de archivos y nombre del disco de destino. Desconecta discos que no participen en la instalación.

## Preparar espacio

Para reemplazar todo el sistema no necesitas crear particiones por adelantado. Para arranque dual, reduce Windows desde Administración de discos y deja espacio **sin asignar**; no crees allí una partición desde Windows. Mantén la partición EFI existente.

## Resultado esperado

Debes tener una copia comprobada, la clave de cifrado si aplica, un USB verificado y un mapa claro de discos. Si algo sale mal durante la preparación, detente y restaura desde la copia antes de instalar. No continúes si no puedes distinguir el disco interno del USB.
