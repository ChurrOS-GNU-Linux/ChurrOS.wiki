<!-- churros-wiki: {"chapter":"Comunidad y referencia","level":"Inicial","minutes":8,"next":["Glosario","Comunidad y soporte"]} -->

# Preguntas frecuentes

Esta página responde dudas rápidas y enlaza la guía completa cuando una decisión necesita contexto. Las respuestas cubren ChurrOS 1.4 estable para x86_64.

## Instalación y hardware

**¿Puedo probar sin instalar?** Sí, desde la sesión Live; los cambios normalmente se pierden al reiniciar. **¿Funciona con Secure Boot?** No hay una cadena firmada documentada, así que quizá debas desactivarlo temporalmente. **¿Puedo conservar Windows?** Sí, con particionado manual, una copia verificada y ambos sistemas en el mismo modo UEFI.

**¿Cuál edición elijo?** Niri para Wayland y flujo de teclado; XFCE para un escritorio tradicional sobre X11. Prueba ambas en tu hardware. **¿Cuánto disco necesito?** 20 GB es un mínimo práctico y 30 GB o más da margen para aplicaciones y snapshots.

## Uso diario

**¿Cómo actualizo?** `sudo pacman -Syu`, nunca una actualización parcial. **¿Dónde instalo aplicaciones?** Primero repositorios oficiales; Flatpak para aplicaciones de escritorio; AUR solo después de revisar la receta. **¿Los snapshots son copias?** No, viven en el mismo disco.

## Ayuda

Busca el mensaje exacto en la wiki y recopila edición, kernel, hardware y logs. Usa la comunidad o issues según se trate de una pregunta o un error reproducible. Para seguridad, sigue `SECURITY.md` de forma privada.
