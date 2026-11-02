<!-- churros-wiki: {"chapter":"Conocer ChurrOS","level":"Inicial","minutes":5,"next":["Compatibilidad de hardware","Descargar ChurrOS"]} -->

# Requisitos del sistema

ChurrOS 1.4 se publica para equipos x86_64. Los valores siguientes son recomendaciones prácticas para ejecutar la sesión Live, el instalador gráfico y un escritorio cotidiano; el consumo real depende del navegador, las aplicaciones y el hardware.

## Recomendación práctica

| Componente | Recomendación |
| --- | --- |
| Procesador | x86_64 con firmware UEFI o BIOS |
| Memoria | 4 GB para instalar con comodidad; más para cargas pesadas |
| Disco | 20 GB como mínimo práctico; 30 GB o más recomendado |
| USB | 8 GB o más para la imagen de instalación |
| Red | Conveniente para actualizar después de instalar |

La instalación recién terminada ocupa mucho menos que 20 GB, pero las actualizaciones, cachés, Flatpak y archivos personales necesitan margen. Deja espacio libre para snapshots si eliges Btrfs.

## Comprobar el equipo

Desde otro Linux o desde la sesión Live ejecuta:

```bash
lscpu
free -h
lsblk
```

`lscpu` debe mostrar arquitectura `x86_64`. `lsblk` permite identificar el disco de destino, pero no escribas todavía sobre él. En equipos muy justos de memoria, cierra el navegador durante la instalación.

## Antes de decidir

Los requisitos no garantizan que cada chip tenga controlador. Prueba red, gráficos, audio, suspensión y periféricos en Live. Si una función esencial falla, consulta [Compatibilidad de hardware](Compatibilidad-de-hardware) antes de modificar el disco.
