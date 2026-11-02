<!-- churros-wiki: {"chapter":"Escritorios","level":"Intermedio","minutes":12,"next":["Guía de XFCE","Usuarios, idioma, fecha y energía"]} -->

# Personalizar XFCE

XFCE permite cambiar panel, tema, iconos, atajos, ventanas y escritorio desde interfaces gráficas. La clave es modificar una categoría a la vez y conservar una copia de `~/.config/xfce4` antes de una reorganización grande.

## Apariencia y ventanas

En **Apariencia** elige tema, iconos y fuentes. En **Gestor de ventanas** cambia decoración, foco y atajos. Usa un contraste legible y no reduzcas el tamaño de los controles por debajo de lo cómodo para ratón o pantalla táctil.

## Panel

Desbloquea el panel para moverlo y añade complementos desde sus preferencias. Haz una captura de la disposición antes de eliminar elementos. Si desaparece, `xfce4-panel --restart` suele recuperarlo; `xfce4-panel --preferences` abre la configuración directamente.

## Atajos y aplicaciones predeterminadas

Define combinaciones en **Teclado → Atajos de aplicaciones** y evita colisiones con el gestor de ventanas. Selecciona navegador, terminal y gestor de archivos desde aplicaciones preferidas.

## Restablecer con cuidado

Cierra sesión antes de mover archivos de configuración. Renombra la carpeta en vez de borrarla para poder recuperar partes. El resultado esperado es que una sesión nueva cargue panel y escritorio sin errores; si no, revisa `~/.xsession-errors` y el journal del usuario.
