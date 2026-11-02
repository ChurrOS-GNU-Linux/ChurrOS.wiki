<!-- churros-wiki: {"chapter":"Administración","level":"Intermedio","minutes":12,"next":["Copias de seguridad y snapshots","Rollback con Btrfs"]} -->

# Discos, espacio y archivos

Un sistema sin espacio libre puede fallar al actualizar, iniciar sesión o guardar configuración. Aprende a distinguir capacidad del dispositivo, uso del sistema de archivos e inodos antes de borrar datos.

## Medir

```bash
lsblk -f
df -h
df -ih
du -xhd1 "$HOME" | sort -h
```

`lsblk` muestra dispositivos y montajes; `df` mide sistemas de archivos; `du` localiza directorios grandes sin cruzar otros montajes con `-x`. En Btrfs, `sudo btrfs filesystem usage /` explica datos, metadatos y espacio sin asignar.

## Recuperar espacio

Revisa Descargas, Papelera, caché de paquetes, Flatpak sin usar y snapshots antiguos. Usa `paccache` si está disponible para conservar versiones recientes en vez de vaciar toda la caché. `flatpak uninstall --unused` muestra runtimes no requeridos.

## Seguridad

No ejecutes comandos `rm -rf` copiados sin entender la ruta. No borres archivos de `/usr`, `/var/lib/pacman` o subvolúmenes Btrfs manualmente para ganar espacio. Haz una copia de seguridad y comprueba el contenido. El resultado esperado es liberar espacio identificable sin servicios fallidos ni paquetes incoherentes.
