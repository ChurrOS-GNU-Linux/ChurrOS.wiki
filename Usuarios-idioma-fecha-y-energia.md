<!-- churros-wiki: {"chapter":"Primeros pasos","level":"Inicial","minutes":9,"next":["Seguridad básica","Servicios y registros del sistema"]} -->

# Usuarios, idioma, fecha y energía

Estas preferencias afectan inicio de sesión, permisos, nombres de archivos y tareas programadas. Haz cambios con herramientas del escritorio cuando existan y usa terminal para verificar el resultado.

## Usuarios y grupos

Consulta tu identidad con `id` y los grupos con `groups`. Para crear otro usuario usa la interfaz disponible o `sudo useradd -m nombre` seguido de `sudo passwd nombre`. No agregues usuarios a grupos administrativos sin una necesidad clara; usa `sudo` solo para tareas concretas.

## Idioma y hora

Comprueba el locale con `locale` y la hora con `timedatectl`. Cambia zona horaria con `sudo timedatectl set-timezone Region/Ciudad` y activa sincronización con `sudo timedatectl set-ntp true`. Una fecha incorrecta rompe firmas, HTTPS y algunos inicios de sesión.

## Energía

En portátiles revisa batería con `upower -i $(upower -e | grep BAT | head -1)` y los perfiles disponibles con `powerprofilesctl`. Prueba suspensión antes de confiar en ella con trabajo abierto. Si el equipo no reanuda, guarda datos, recoge el log del arranque anterior con `journalctl -b -1` y desactiva temporalmente la suspensión automática.

## Resultado esperado

El usuario debe iniciar sesión, la hora debe sincronizarse y las acciones de energía deben regresar al escritorio. Reinicia después de cambios importantes y verifica de nuevo antes de eliminar una cuenta antigua.
