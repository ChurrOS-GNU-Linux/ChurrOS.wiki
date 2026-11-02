<!-- churros-wiki: {"chapter":"Resolver problemas","level":"Intermedio","minutes":14,"next":["Compatibilidad de hardware","Cómo pedir ayuda con buenos datos"]} -->

# Pantalla, NVIDIA y gráficos

Una pantalla negra puede originarse en firmware, kernel, controlador, servidor gráfico o configuración de monitores. Identifica la GPU y el controlador cargado antes de instalar un paquete.

## Recopilar datos

```bash
lspci -k | grep -A3 -E 'VGA|3D|Display'
journalctl -k -b | grep -iE 'drm|gpu|nvidia|amdgpu|i915'
```

En Niri revisa también `journalctl --user -b`; en XFCE, el log de la sesión X. Conecta un solo monitor y vuelve a la resolución nativa para descartar una disposición inválida.

## NVIDIA

El paquete depende de la generación de GPU y del kernel. Consulta la documentación actual de Arch para elegir controlador propietario o abierto; no instales varios controladores incompatibles. Después de un cambio, reconstruye lo que indique el paquete y reinicia.

## Diagnóstico temporal

`nomodeset` puede permitir un arranque básico para recoger datos, pero desactiva aceleración y no es una solución permanente. Si una actualización causó el fallo, prueba un kernel anterior o un snapshot.

## Resultado esperado

`lspci -k` debe mostrar un controlador en uso y el journal no debe repetir errores de inicialización. Si falla, revierte el último cambio desde TTY o Live y aporta modelo exacto, edición y logs recortados.
