# Registro de hallazgos y cambios - WarpOss

## Errores detectados

| Fecha | Hallazgo | Causa | Estado |
|---|---|---|---|
| 2026-12-07 | La pastilla de opciones de una pestaña (menú y cerrar) tapa el botón "+" del panel de pestañas | La pastilla se pinta en una capa flotante sin recorte; cuando la fila queda medio oculta por el desplazamiento de la lista, la pastilla sale del área con scroll y cae sobre la barra de control | Corregido en código (commit eef20ef7); pendiente compilar, instalar y confirmar en pantalla |

## Correcciones

- 2026-12-07: `Stack::add_positioned_clipped_overlay_child` (capa flotante recortada a la capa activa) en `crates/warpui_core/src/elements/gui/stack/`. Se usa en la pastilla de la pestaña y en el icono de fijado del grupo (`app/src/workspace/view/vertical_tabs.rs`). Las demás capas flotantes (menús, ayudas) no cambian.

## Cambios fuera del repo

- 2026-12-07: `"remoteControlAtStartup": true` en `~/.claude/settings.json` para que toda sesión de Claude Code nueva o retomada inicie con el control remoto activo. Respaldo: `~/.claude/settings.json.bak-20261207-remotecontrol`. Reversión: quitar la clave o restaurar el respaldo.

## Pendientes

- Compilar e instalar la app con la corrección y confirmar en pantalla.
- Confirmar en una pestaña nueva que el control remoto queda activo.
