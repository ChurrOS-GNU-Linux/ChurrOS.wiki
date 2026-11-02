<!-- churros-wiki: {"chapter":"Instalar","level":"Intermedio","minutes":20,"next":["Después de instalar","Recorrido inicial"]} -->

# Instalar ChurrOS paso a paso

ChurrOS usa Calamares como instalador gráfico. El recorrido configura idioma, zona horaria, teclado, usuario, particiones y cargador de arranque. Lee el resumen final: es la última oportunidad para detectar un disco equivocado.

## Antes de abrir el instalador

Comprueba que la sesión Live reconoce red, gráficos y almacenamiento. Conecta el equipo a corriente, termina la copia de seguridad y ejecuta `lsblk -f`. Cierra aplicaciones pesadas si el equipo tiene poca memoria.

## Recorrido

1. Abre **Instalar ChurrOS** desde la bienvenida.
2. Elige idioma, región, teclado y zona horaria.
3. Selecciona particionado automático para usar un disco completo o manual para conservar otros sistemas.
4. Crea el usuario con una contraseña única y memorable.
5. Revisa edición, disco, particiones que se formatearán y ubicación del cargador.
6. Confirma y espera; no apagues ni retires el USB.

## Resultado esperado

Calamares debe completar la instalación sin módulos fallidos. Reinicia, retira el USB cuando el firmware deje de leerlo e inicia el sistema instalado. Si algo sale mal, conserva el mensaje y `/var/log/Calamares`; vuelve a Live, verifica el disco y restaura la copia si una partición incorrecta fue afectada.
