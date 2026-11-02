<!-- churros-wiki: {"chapter":"Primeros pasos","level":"Intermedio","minutes":10,"next":["Seguridad básica","Pacman y mantenimiento seguro"]} -->

# Flatpak, repositorios oficiales y AUR

Las tres fuentes resuelven necesidades distintas. Entender su nivel de integración y confianza ayuda a evitar duplicados, paquetes abandonados o cambios inesperados en el sistema.

## Repositorios oficiales

Los paquetes administrados por `pacman` se integran con el sistema y reciben actualizaciones en `sudo pacman -Syu`. Son adecuados para kernel, controladores, bibliotecas, terminales y herramientas de administración. Consulta `pacman -Si paquete` antes de instalar.

## Flatpak

Flatpak distribuye aplicaciones con runtimes y permisos propios. Es útil para software gráfico y mantiene su ciclo separado. Revisa permisos con `flatpak info --show-permissions ID` y actualiza con `flatpak update`. Los runtimes compartidos explican parte del espacio adicional.

## AUR

AUR contiene recetas creadas por usuarios, no paquetes oficiales auditados por Arch. `yay` automatiza la descarga y construcción, pero no reemplaza la lectura del `PKGBUILD`, archivos `.install`, comentarios y origen del código. Nunca ejecutes un paquete AUR si no entiendes lo que descargará o hará con privilegios.

## Elegir

Prefiere oficial para el sistema, Flatpak para aplicaciones de escritorio cuando conviene el aislamiento y AUR solo si no existe una fuente adecuada. Evita instalar la misma aplicación desde varias fuentes; primero identifica cuál está ejecutándose.
