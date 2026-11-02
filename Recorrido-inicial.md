<!-- churros-wiki: {"chapter":"Primeros pasos","level":"Inicial","minutes":10,"next":["Conectarse a Internet y Bluetooth","Actualizar el sistema"]} -->

# Recorrido inicial

El primer día con ChurrOS conviene asegurar conectividad, actualización y una forma de recuperación antes de instalar muchas aplicaciones o cambiar configuraciones. Este orden reduce variables si aparece un problema.

## Cinco pasos

1. Confirma la edición con `cat /etc/churros-edition`.
2. Conecta Wi-Fi o Ethernet y prueba la resolución DNS.
3. Actualiza todo el sistema con `sudo pacman -Syu`.
4. Abre las aplicaciones propias: bienvenida, ajustes, centro de control y recorrido.
5. Configura una copia de seguridad y revisa los snapshots si la raíz usa Btrfs.

En Niri, aprende primero el lanzador, la terminal y el cierre de sesión. En XFCE, revisa el menú Whisker, el panel y Thunar. Evita cambiar muchas cosas a la vez; así podrás relacionar un fallo con su causa.

## Comprobar el estado

Ejecuta `systemctl --failed` y `journalctl -b -p err`. El resultado esperado es que red, audio, brillo y sesión funcionen después de reiniciar. Si algo falla, anota el cambio más reciente, conserva el log y consulta el capítulo de diagnóstico antes de reinstalar.

## Siguiente objetivo

Instala aplicaciones desde repositorios oficiales o Flatpak, personaliza el escritorio de forma gradual y mantén espacio libre. ChurrOS es rolling release: una rutina de actualización y copia de seguridad es parte del uso normal.
