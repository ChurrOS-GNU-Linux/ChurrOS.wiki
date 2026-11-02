<!-- churros-wiki: {"chapter":"Administración","level":"Inicial","minutes":12,"next":["Copias de seguridad y snapshots","Actualizar el sistema"]} -->

# Seguridad básica

La seguridad cotidiana depende más de actualizaciones, contraseñas, fuentes confiables y copias verificadas que de instalar muchas herramientas. ChurrOS hereda el modelo de permisos de Linux y el ciclo rápido de Arch.

## Hábitos esenciales

Actualiza el sistema completo, usa una contraseña única para el usuario, bloquea la sesión al alejarte y revisa cada comando con `sudo`. Instala desde repositorios oficiales o Flatpak; para AUR, lee el `PKGBUILD` y su origen antes de construir.

Mantén el navegador y extensiones al día. No pegues comandos ofuscados ni ejecutes scripts remotos directamente con `curl | sh`. Descarga, inspecciona y verifica firmas o hashes cuando el proyecto los publique.

## Red y servicios

Lista puertos con `ss -tulpn` y servicios habilitados con `systemctl list-unit-files --state=enabled`. Deshabilita solo lo que entiendas. Un firewall no corrige un servicio vulnerable, pero limita exposición si se configura según tus necesidades.

## Datos y respuesta

Configura copias de seguridad, considera cifrado durante una instalación planificada y conserva claves de recuperación separadas. Si sospechas una cuenta comprometida, desconecta la red, cambia credenciales desde otro dispositivo confiable y guarda evidencias antes de reinstalar.
