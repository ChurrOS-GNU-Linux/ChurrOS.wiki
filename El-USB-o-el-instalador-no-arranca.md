<!-- churros-wiki: {"chapter":"Resolver problemas","level":"Intermedio","minutes":12,"next":["UEFI, BIOS y Secure Boot","Cómo pedir ayuda con buenos datos"]} -->

# El USB o el instalador no arranca

Separa tres casos: el firmware no muestra el USB, aparece el menú pero la sesión Live falla, o Live inicia y Calamares no abre. Cada caso pertenece a una capa distinta.

## El firmware no muestra el USB

Verifica la suma de la ISO, graba de nuevo en modo DD, cambia de puerto y evita hubs. Abre el menú de arranque, selecciona la entrada UEFI y revisa Secure Boot. Prueba otro USB para descartar el medio.

## El menú aparece pero Live falla

Anota el último mensaje visible. Prueba la entrada de compatibilidad si existe y retira periféricos no esenciales. En gráficos, un parámetro temporal puede ayudar a diagnosticar, pero no lo conviertas en configuración permanente sin identificar el controlador.

## Calamares no abre

Abre una terminal desde Live y ejecuta el instalador para ver la salida. Comprueba memoria con `free -h`, espacio temporal y logs. Cierra el navegador en equipos limitados.

## Resultado

El resultado esperado es llegar a una sesión Live estable y abrir Calamares. Si no, no escribas el disco: guarda edición, hardware y mensajes, y reporta el punto exacto donde se detiene.
