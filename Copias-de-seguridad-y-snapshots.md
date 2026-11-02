<!-- churros-wiki: {"chapter":"Primeros pasos","level":"Intermedio","minutes":10,"next":["Rollback con Btrfs","Discos, espacio y archivos"]} -->

# Copias de seguridad y snapshots

Una copia de seguridad protege datos frente a errores, robo o fallo del disco. Un snapshot Btrfs guarda rápidamente el estado de subvolúmenes en el mismo sistema de archivos. Son complementarios, no equivalentes.

## Estrategia mínima

Mantén al menos una copia fuera del equipo y otra separada del disco principal. Incluye documentos, fotos, claves, configuraciones importantes y una lista de aplicaciones. Automatiza la frecuencia según cuánto trabajo podrías aceptar perder.

Verifica la copia restaurando archivos de muestra. Un proceso que solo muestra “completado” no prueba que puedas recuperar. Cifra el medio si contiene información sensible y conserva su clave por separado.

## Snapshots de ChurrOS

En una raíz Btrfs, ChurrOS puede crear snapshots antes de transacciones de paquetes. Lista y revisa con `sudo churros-snapshot list`. Mantén espacio libre y elimina snapshots antiguos de forma deliberada; no borres subvolúmenes manualmente sin entender la jerarquía.

## Recuperación

Usa snapshots para volver atrás después de una actualización defectuosa y copias externas para un disco dañado o archivos eliminados. El resultado esperado es poder recuperar una muestra y conocer el procedimiento antes de una emergencia. Documenta dónde están los medios y cuándo fue la última verificación.
