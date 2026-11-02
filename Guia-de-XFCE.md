<!-- churros-wiki: {"chapter":"Escritorios","level":"Inicial","minutes":10,"next":["Personalizar XFCE","Aplicaciones propias de ChurrOS"]} -->

# Guía de XFCE

XFCE ofrece un escritorio tradicional sobre X11: panel, menú Whisker, ventanas flotantes, Thunar y herramientas de configuración separadas. Es una ruta familiar y ligera para trabajar principalmente con ratón.

## Elementos principales

El menú abre aplicaciones y permite buscar por nombre. El panel muestra ventanas, red, audio, reloj y sesión. Thunar administra archivos y dispositivos extraíbles. El gestor de configuración reúne pantalla, teclado, energía, apariencia y panel.

Usa los botones de la ventana para minimizar, maximizar y cerrar; cambia de aplicación con `Alt + Tab`. Los espacios de trabajo permiten separar actividades sin el modelo de columnas de Niri.

## Primer recorrido

Configura resolución y escala, comprueba el perfil de energía y fija en el panel las aplicaciones frecuentes. Abre la terminal de XFCE y ejecuta `systemctl --failed` para confirmar que el escritorio no oculta un fallo del sistema.

## Recuperación

Si el panel desaparece, ejecuta `xfce4-panel --restart`. Si una personalización impide iniciar, cambia temporalmente el nombre de `~/.config/xfce4` desde una TTY y prueba con la configuración predeterminada. Conserva la carpeta antigua para recuperar ajustes selectivos.
