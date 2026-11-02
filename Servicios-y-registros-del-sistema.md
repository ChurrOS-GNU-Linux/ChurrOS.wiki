<!-- churros-wiki: {"chapter":"Administración","level":"Intermedio","minutes":12,"next":["Diagnóstico rápido","Cómo pedir ayuda con buenos datos"]} -->

# Servicios y registros del sistema

Systemd inicia servicios y conserva un journal estructurado. Consultar estado y logs antes de cambiar configuración suele revelar el componente exacto que falla.

## Servicios

```bash
systemctl --failed
systemctl status NetworkManager
systemctl is-enabled NetworkManager
sudo systemctl restart NetworkManager
```

Reiniciar interrumpe temporalmente el servicio. Para habilitarlo al arranque usa `sudo systemctl enable --now unidad`, pero solo si la documentación del paquete lo indica. Los servicios de usuario usan `systemctl --user` y no requieren `sudo`.

## Journal

`journalctl -b` muestra el arranque actual; `journalctl -b -1` el anterior. Filtra una unidad con `journalctl -u unidad -b`, errores con `journalctl -b -p err` y mensajes recientes con `journalctl --since "10 minutes ago"`.

## Compartir de forma segura

Recorta el intervalo y revisa nombres de usuario, direcciones, rutas y tokens antes de publicar. No pegues el journal completo. El resultado esperado es relacionar hora, unidad y mensaje con la acción que falló. Cambia una sola variable, reproduce y compara el nuevo log.
