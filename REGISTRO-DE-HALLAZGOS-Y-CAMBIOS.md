# Registro de hallazgos y cambios - WarpOss

## Errores detectados

| Fecha | Hallazgo | Causa | Estado |
|---|---|---|---|
| 2026-12-07 | La pastilla de opciones de una pestaña (menú y cerrar) tapa el botón "+" del panel de pestañas | La pastilla se pinta en una capa flotante sin recorte; cuando la fila queda medio oculta por el desplazamiento de la lista, la pastilla sale del área con scroll y cae sobre la barra de control | Corregido en código (commit eef20ef7); pendiente compilar, instalar y confirmar en pantalla |

## Correcciones

- 2026-12-07: `Stack::add_positioned_clipped_overlay_child` (capa flotante recortada a la capa activa) en `crates/warpui_core/src/elements/gui/stack/`. Se usa en la pastilla de la pestaña y en el icono de fijado del grupo (`app/src/workspace/view/vertical_tabs.rs`). Las demás capas flotantes (menús, ayudas) no cambian.

## Nuevo

- 2026-12-07 (versión 1.2.0): carpetas para organizar pestañas. El motor de grupos de pestañas ya venía en el código (plegar, renombrar, fijar, color, mover; se guardan al cerrar la app) pero estaba sin exponer y en inglés. Se agregó "Nueva carpeta" al menú "+" y se pasaron a español los menús de pestaña, de selección múltiple y de carpeta, el nombre por defecto ("Carpeta nueva") y el contador ("N pestañas"). Commit c55a26c3. Archivos: `app/src/tab.rs`, `app/src/workspace/view.rs`, `app/src/workspace/mod.rs`, `app/src/workspace/view/tab_grouping.rs`, `app/src/workspace/view/vertical_tabs.rs`.
- Pruebas: 143 de 145 del filtro de carpetas y pestañas pasan. Las 2 que fallan (`test_unified_new_session_menu_includes_reopen_closed_session` y `..._uses_new_worktree_config_label_and_order`) ya fallaban antes de este cambio: revisan opciones del menú "+" que el fork quitó.

## Cambios fuera del repo

- 2026-12-07: `"remoteControlAtStartup": true` en `~/.claude/settings.json` para que toda sesión de Claude Code nueva o retomada inicie con el control remoto activo. Respaldo: `~/.claude/settings.json.bak-20261207-remotecontrol`. Reversión: quitar la clave o restaurar el respaldo.

## Pendientes

- Compilar e instalar la app con la corrección y confirmar en pantalla.
- Confirmar en una pestaña nueva que el control remoto queda activo.
