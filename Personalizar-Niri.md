<!-- churros-wiki: {"chapter":"Escritorios","level":"Intermedio","minutes":12,"next":["Atajos de Niri","Copias de seguridad y snapshots"]} -->

# Personalizar Niri

ChurrOS ofrece ajustes visuales desde `churros-settings` y conserva Niri como un compositor configurable mediante KDL. Empieza por la interfaz gráfica y edita archivos solo para opciones que comprendas.

## Ajustes seguros

Abre `churros-settings` con `Mod + P` para cambiar tema, acento, fondo y preferencias integradas. Comprueba cada cambio antes de añadir otro. Los archivos del usuario viven bajo `~/.config/`; una actualización del sistema no debería borrar personalizaciones personales.

Para trabajar con `config.kdl`:

```bash
cp ~/.config/niri/config.kdl ~/.config/niri/config.kdl.backup
nano ~/.config/niri/config.kdl
```

Conserva una terminal abierta y evita copiar configuraciones completas de versiones distintas. Los nombres de opciones pueden cambiar.

## Monitores y escalado

Identifica salidas con las herramientas de Niri o logs de la sesión. Define resolución, posición y escala de una salida por vez. En escalado fraccionario, comprueba aplicaciones Wayland y Xwayland.

## Volver atrás

Si Niri rechaza el archivo o la sesión no inicia, entra a una TTY, mueve la configuración rota y restaura la copia. Revisa el mensaje exacto antes de reiniciar otra vez. El resultado esperado es una sesión recargable sin errores en el log.
