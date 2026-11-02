<!-- churros-wiki: {"chapter":"Comunidad y referencia","level":"Intermedio","minutes":10,"next":["Editar esta wiki","Licencias y créditos"]} -->

# Contribuir a ChurrOS

Puedes contribuir con documentación, pruebas, traducciones, diseño, soporte, reportes o código. Una observación clara desde hardware real puede ser tan valiosa como una función nueva.

## Primer aporte

Lee el código de conducta y las guías del repositorio. Elige un cambio pequeño y comprobable, comenta en el issue si existe y trabaja en una rama. Describe el problema, la decisión y cómo verificaste el resultado.

Para el entorno de desarrollo:

```bash
git clone https://github.com/ChurrOS-GNU-Linux/ChurrOS.git
cd ChurrOS
./install-deps.sh
./churros doctor
./churros check
```

La construcción de una ISO necesita recursos y puede usar contenedor fuera de Arch. Consulta `docs/getting-started.md` y `docs/testing.md` antes de ejecutar una construcción completa.

## Documentación y pruebas

Para la wiki, corrige primero hechos verificables y enlaza la fuente en el resumen. En pruebas, indica edición, hardware y límite de lo comprobado. No conviertas una suposición en una garantía general.

## Pull request

Mantén cambios coherentes, ejecuta comprobaciones relevantes y evita incluir archivos generados o secretos. Responde la revisión con evidencia y actualiza la documentación cuando el comportamiento visible cambie.
