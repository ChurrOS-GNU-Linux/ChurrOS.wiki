<!-- churros-wiki: {"chapter":"Resolver problemas","level":"Inicial","minutes":8,"next":["Comunidad y soporte","Reportar errores"]} -->

# Cómo pedir ayuda con buenos datos

Un reporte útil permite que otra persona reproduzca o descarte causas. Describe el síntoma y el contexto antes de pegar logs; “no funciona” obliga a empezar desde cero.

## Información mínima

Incluye edición, versión del kernel, hardware relevante, última acción antes del fallo, resultado esperado y resultado real. Comandos útiles:

```bash
cat /etc/churros-edition
uname -r
systemctl --failed
lspci -k
```

Añade solo el log del intervalo y componente afectado, por ejemplo `journalctl -u NetworkManager -b` o `journalctl --user -b --since "10 minutes ago"`.

## Pasos reproducibles

Enumera desde un estado conocido: abrir, pulsar, ejecutar y observar. Di si ocurre siempre, con otro usuario o en Live. Menciona qué probaste y qué cambió.

## Privacidad

Elimina contraseñas, tokens, claves, correos, números de serie, IP públicas y rutas personales. No uses capturas cuando el texto pueda copiarse. Si se trata de una vulnerabilidad, sigue el canal privado de `SECURITY.md` y no abras un issue público.

## Cierre

Actualiza el reporte con la solución y la versión. Esto convierte una conversación en referencia para la siguiente persona.
