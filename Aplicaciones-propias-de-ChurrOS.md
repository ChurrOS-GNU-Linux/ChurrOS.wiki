<!-- churros-wiki: {"chapter":"Escritorios","level":"Inicial","minutes":9,"next":["Recorrido inicial","Noctalia, lanzador y controles rápidos"]} -->

# Aplicaciones propias de ChurrOS

ChurrOS desarrolla utilidades en Rust con GTK 4 y libadwaita para tareas que pertenecen a la distribución. Se integran con Niri y XFCE sin reemplazar las herramientas estándar de Linux.

## Aplicaciones principales

`churros-welcome` muestra información del equipo y accesos rápidos, especialmente en la sesión Live. `churros-settings` reúne preferencias y actualizaciones; en Niri se abre con `Mod + P`. `churros-control-center` centraliza red, Bluetooth, brillo, batería y audio. `churros-popup` ofrece paneles rápidos y `churros-tour` acompaña el primer inicio del sistema instalado.

La biblioteca `churros_services` comparte operaciones entre aplicaciones y no es un programa que se abra desde el menú. Bazaar es una aplicación de terceros incluida para gestionar Flatpak.

## Diagnóstico

Abre una aplicación desde terminal para ver mensajes, por ejemplo `churros-settings`. Comprueba el binario con `command -v` y el paquete propietario con `pacman -Qo /usr/bin/nombre`. Los paneles rápidos pueden escribir logs en `/tmp/churros/`.

## Reportar un problema

Indica aplicación, edición, pasos y salida de terminal. No compartas tokens, contraseñas ni detalles de redes. Si el fallo afecta solo una preferencia, prueba con una copia limpia del archivo correspondiente antes de borrar toda la configuración.
