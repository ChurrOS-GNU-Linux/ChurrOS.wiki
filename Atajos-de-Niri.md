<!-- churros-wiki: {"chapter":"Escritorios","level":"Inicial","minutes":8,"next":["Guía de Niri","Personalizar Niri"]} -->

# Atajos de Niri

Los atajos convierten el modelo de columnas de Niri en un flujo rápido. `Mod` suele ser la tecla Super. La configuración puede evolucionar, así que confirma los enlaces actuales en `~/.config/niri/config.kdl` antes de reemplazarlos.

## Atajos esenciales

| Acción | Atajo habitual |
| --- | --- |
| Lanzador de Noctalia | `Mod + Space` |
| Terminal foot | `Mod + Return` |
| Ajustes de ChurrOS | `Mod + P` |
| Centro de control | `Mod + C` |
| Menú de sesión | `Mod + Shift + E` |
| Fuzzel alternativo | `Mod + Shift + Space` |

El movimiento de foco, columnas y espacios se define en la sección `binds`. Lee los comentarios existentes: indican qué comando ejecuta cada combinación.

## Personalizar sin perder acceso

Copia el archivo antes de editarlo y mantén una terminal abierta. Evita asignar dos acciones a la misma combinación. Después del cambio, valida la configuración y recarga Niri solo cuando el archivo esté guardado correctamente.

## Si un atajo desaparece

Ejecuta la acción desde una terminal para separar un problema del programa y uno del binding. Revisa `journalctl --user -b`, restaura la copia y vuelve a iniciar sesión. No reemplaces toda la configuración por un ejemplo de otra versión.
