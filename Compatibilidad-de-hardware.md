<!-- churros-wiki: {"chapter":"Conocer ChurrOS","level":"Intermedio","minutes":8,"next":["Probar la sesión Live","Pantalla, NVIDIA y gráficos"]} -->

# Compatibilidad de hardware

ChurrOS hereda el kernel, controladores y firmware de Arch Linux. La mayoría de equipos x86_64 comunes puede iniciar, pero una lista de componentes no sustituye una prueba Live del modelo exacto.

## Prueba esencial

Arranca la ISO sin instalar y comprueba red inalámbrica, Ethernet, sonido, micrófono, brillo, suspensión, cámara, Bluetooth y monitores externos. En Niri, verifica además que el cursor y las ventanas se dibujen sin parpadeos; en XFCE, comprueba resolución y aceleración.

Recoge una descripción del hardware con:

```bash
lspci -k
lsusb
inxi -Fz
```

`lspci -k` muestra el controlador usado por cada dispositivo. `inxi -Fz` evita parte de la información privada, pero revisa siempre la salida antes de compartirla.

## Gráficos y red

Intel y AMD suelen usar controladores incluidos en el kernel y Mesa. NVIDIA puede necesitar un controlador y configuración acordes con el modelo; consulta la guía de gráficos antes de instalar paquetes al azar. Para Wi-Fi, identifica el chip y busca mensajes de firmware con `journalctl -k -b`.

## Si algo no funciona

No instales todavía si falta una función imprescindible. Guarda el modelo del dispositivo, la salida relevante y el log del arranque. Consulta la documentación de Arch para ese chip y pregunta en la comunidad indicando qué edición probaste. Nunca publiques números de serie, direcciones MAC completas ni credenciales.
