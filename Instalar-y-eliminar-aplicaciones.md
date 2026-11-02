<!-- churros-wiki: {"chapter":"Primeros pasos","level":"Inicial","minutes":10,"next":["Flatpak, repositorios oficiales y AUR","Discos, espacio y archivos"]} -->

# Instalar y eliminar aplicaciones

Elige la fuente según el tipo de software. Los repositorios oficiales de Arch son la primera opción para herramientas del sistema; Flatpak funciona bien para aplicaciones de escritorio aisladas; AUR requiere una revisión adicional.

## Con pacman

Busca e instala paquetes oficiales:

```bash
pacman -Ss nombre
sudo pacman -S paquete
pacman -Qi paquete
```

Elimina un paquete y dependencias que ya no necesita con `sudo pacman -Rns paquete`, pero lee la lista antes de confirmar. No elimines componentes del escritorio ni del arranque solo porque aparecen como dependencia.

## Con Flatpak

Comprueba remotos con `flatpak remotes`, busca con `flatpak search nombre` e instala desde el remoto elegido. Bazaar ofrece una interfaz gráfica para este flujo. Revisa permisos y tamaño de descarga.

## Mantenimiento

Antes de instalar, actualiza el sistema completo. Después, abre la aplicación y verifica su origen con `pacman -Qi` o `flatpak info`. Si algo sale mal, desinstala únicamente el paquete nuevo y revisa logs; no mezcles paquetes de fuentes no confiables para “forzar” dependencias.
