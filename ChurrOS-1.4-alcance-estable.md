<!-- churros-wiki: {"chapter":"Conocer ChurrOS","level":"Inicial","minutes":4,"next":["Descargar ChurrOS","Elegir entre Niri y XFCE"]} -->

# ChurrOS 1.4: alcance estable

Esta wiki documenta ChurrOS 1.4, publicado el 26 de octubre de 2026. El alcance estable incluye las imágenes x86_64 de Niri y XFCE disponibles en el servidor oficial de descargas.

## Ediciones publicadas

**Niri** es la edición predeterminada: usa Wayland, Niri y Noctalia, junto con `foot`, Firefox y las aplicaciones propias. **XFCE** usa X11, panel, menú Whisker, Thunar y las herramientas tradicionales del escritorio. Las dos emplean Calamares y reciben la misma base de paquetes de Arch.

La versión instalada puede consultarse con:

```bash
cat /etc/os-release
cat /etc/churros-edition
```

El primer archivo identifica la distribución y la versión; el segundo indica la edición elegida durante la construcción de la ISO.

## Qué no forma parte de la ruta estable

El repositorio contiene trabajo de desarrollo para otras arquitecturas y perfiles, pero no tienen una imagen estable publicada equivalente a Niri o XFCE 1.4. Por eso no aparecen como opciones de instalación en esta wiki. Las instrucciones del sistema de construcción viven en el repositorio para colaboradores.

## Ciclo de actualización

ChurrOS sigue el modelo rolling release de Arch Linux. “1.4” identifica la imagen y el conjunto de integración publicado; después de instalar se actualiza el sistema completo con `sudo pacman -Syu`. No se hacen actualizaciones parciales.
