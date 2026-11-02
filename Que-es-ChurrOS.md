<!-- churros-wiki: {"chapter":"Conocer ChurrOS","level":"Inicial","minutes":5,"next":["Filosofía y principios","Elegir entre Niri y XFCE"]} -->

# Qué es ChurrOS

ChurrOS es una distribución GNU/Linux colombiana basada en Arch Linux y construida con archiso. Combina una base de liberación continua con un instalador gráfico, configuraciones listas para usar y aplicaciones propias escritas en Rust.

## Qué ofrece

La versión 1.4 publica imágenes x86_64 con dos experiencias de escritorio. Niri usa Wayland y un flujo de ventanas en mosaico desplazable; XFCE ofrece ventanas flotantes, panel y menú tradicionales. Ambas incluyen Calamares, NetworkManager, Flatpak, herramientas de Arch y utilidades de ChurrOS para el primer inicio y la configuración.

ChurrOS no oculta su base: los paquetes oficiales se administran con `pacman`, los registros con `journalctl` y los servicios con `systemctl`. La configuración añadida por el proyecto busca que esas herramientas estén preparadas desde el primer arranque.

## Para quién está pensado

Es una opción para quien quiere un sistema moderno y ligero, acepta el modelo rolling release de Arch y prefiere una instalación guiada. La edición XFCE resulta familiar en equipos modestos; Niri favorece el teclado y un flujo contemporáneo. Antes de instalar, prueba la sesión Live y revisa la [compatibilidad de hardware](Compatibilidad-de-hardware).

## Qué conviene saber

Una distribución rolling release necesita actualizaciones completas y frecuentes. ChurrOS simplifica tareas comunes, pero no elimina la responsabilidad de leer avisos, conservar copias de seguridad y consultar documentación antes de cambiar discos o el arranque.
