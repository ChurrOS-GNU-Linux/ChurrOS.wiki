<!-- churros-wiki: {"chapter":"Escritorios","level":"Inicial","minutes":8,"next":["Aplicaciones propias de ChurrOS","Personalizar Niri"]} -->

# Noctalia, lanzador y controles rápidos

Noctalia integra la superficie principal de Niri: barra, lanzador, notificaciones, OSD y centro de control. Su objetivo es mostrar estado y acciones frecuentes sin abrir varias utilidades separadas.

## Lanzador y barra

`Mod + Space` abre el lanzador para buscar aplicaciones. La barra muestra espacios de trabajo, red, sonido, batería y hora según la configuración. Haz clic en un módulo o usa `Mod + C` para abrir controles rápidos.

Fuzzel permanece disponible como lanzador alternativo con `Mod + Shift + Space`. Si una aplicación no aparece, verifica que su archivo `.desktop` exista en `/usr/share/applications` o `~/.local/share/applications` y que no esté marcado como oculto.

## Notificaciones y OSD

Los cambios de volumen, brillo y reproducción producen indicadores breves. Las notificaciones pueden acumularse en el panel. Evita ejecutar dos demonios de notificación a la vez; causan mensajes duplicados o ninguno.

## Diagnóstico

Si la barra desaparece, revisa procesos y el log de usuario, después reinicia el componente desde una terminal. Confirma que la entrada `spawn-at-startup` siga presente en Niri. Restaura la configuración original si el fallo empezó tras una edición.
