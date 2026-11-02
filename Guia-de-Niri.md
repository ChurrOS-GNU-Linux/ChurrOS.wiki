<!-- churros-wiki: {"chapter":"Escritorios","level":"Inicial","minutes":10,"next":["Atajos de Niri","Noctalia, lanzador y controles rápidos"]} -->

# Guía de Niri

Niri es el compositor Wayland de la edición predeterminada. Organiza ventanas en una tira horizontal desplazable y espacios de trabajo verticales. En lugar de superponer todo, mantiene cada ventana como una columna y permite concentrarse en una parte del recorrido.

## Modelo de trabajo

Abre el lanzador con `Mod + Space`, una terminal con `Mod + Return` y mueve el foco con `Mod` más las flechas o las teclas configuradas. Las ventanas nuevas aparecen junto a la actual. Cambia de espacio de trabajo cuando una actividad necesite su propio contexto.

Noctalia aporta barra, bandeja, notificaciones, lanzador, controles rápidos y OSD. Algunas aplicaciones X11 se ejecutan mediante Xwayland; su comportamiento puede diferir en captura de pantalla o escalado.

## Primer recorrido

Practica abrir, cerrar, enfocar y mover una ventana; después prueba anchos de columna y espacios. Abre `churros-settings` con `Mod + P` para preferencias compatibles. Antes de editar `~/.config/niri/config.kdl`, crea una copia y cambia una cosa por vez.

## Recuperación

Si la sesión no responde, cambia a una TTY con `Ctrl + Alt + F3`, inicia sesión y revisa `journalctl --user -b`. Restaura la copia de la configuración y vuelve a la sesión gráfica. El resultado esperado es poder recorrer ventanas sin depender del ratón.
