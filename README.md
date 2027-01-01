# herdr-commander

[🇪🇸 Español](#español) · [🇬🇧 English](#english)

<p align="center">
  <img src="assets/preview-gui.svg" alt="herdr-commander GUI mod preview" width="460" />
  <img src="assets/preview-tui.svg" alt="herdr-commander TUI plugin preview" width="460" />
</p>

---

## Español

**¿Qué es `herdr-commander`?**
Es un lanzador universal de tareas y paleta de comandos para [Herdr](https://herdr.dev) sin dependencias en tiempo de ejecución. Descubre automáticamente las tareas que ya existen en tu proyecto, te permite filtrarlas mientras escribís y las ejecuta donde prefieras: nueva pestaña, split o el panel actual.

Viene en **dos versiones** dentro del mismo repo:

| | Plugin TUI (`herdr` clásico) | Mod GUI (`herdr-app`) |
|---|---|---|
| Runtime | Binario Rust (~1.5 MB) | Mod JavaScript (`gpui-kit`) |
| Instalación | `herdr plugin install lurepos/herdr-commander` | Enlazar/copiar `mods/commander-gui/` en `~/.config/herdr-app/mods/` |
| Atajo | `plugin_action` (`herdr.commander.open-picker`) | `mod.open` (`{ "name": "commander-gui" }`) |

### ¿Cómo funciona?

1. **Descubrimiento automático:** busca hacia arriba desde la carpeta del terminal enfocado:
   - `.vscode/tasks.json` (JSONC, `cwd`/`env`, `dependsOn`, `dependsOrder`, `inputs`).
   - `package.json` (`npm: <script>`).
   - `Cargo.toml` (`check`, `test`, `build`, `build --release`, `clippy`).
   - `Makefile` (todos los targets declarados).
2. **Flujo rápido:** elegir tarea (`Enter` / filtro al escribir) → elegir ubicación (nueva pestaña, split derecha/abajo o panel actual) → completar `inputs` si aplica → ejecutar.
   - Expande `${workspaceFolder}`, `${env:NAME}` y `${input:ID}` antes de correr.
   - Soporta dependencias secuenciales y en paralelo.

### Instalación y atajos

- **TUI (`~/.config/herdr/config.toml`):**
  ```toml
  [[keys.command]]
  key = "f1"
  type = "plugin_action"
  command = "herdr.commander.open-picker"
  description = "Open Herdr Commander"
  ```
- **GUI (`~/.config/herdr-app/keys.json` — o `%USERPROFILE%\.config\herdr-app\keys.json` en Windows):**
  ```jsonc
  "f1": { "command": "mod.open", "args": { "name": "commander-gui" } }
  ```

### Desarrollo y demos

```bash
cargo test                      # tests TUI
bun test mods/commander-gui/    # tests GUI + paridad con TUI
cargo build --release           # binario release
```

Incluye dos proyectos de prueba en `demo/orders-api` (TUI) y `demo/platform` (GUI).

---

## English

**What is `herdr-commander`?**
A universal task runner and command palette for [Herdr](https://herdr.dev) with zero runtime dependencies. It automatically discovers tasks your project already defines, filters them as you type, and runs them in a new tab, a split pane, or the focused terminal.

One repo, **two flavors**:

| | TUI plugin (classic `herdr`) | GUI mod (`herdr-app`) |
|---|---|---|
| Runtime | Rust binary (~1.5 MB) | JavaScript mod (`gpui-kit`) |
| Install | `herdr plugin install lurepos/herdr-commander` | Symlink/copy `mods/commander-gui/` into `~/.config/herdr-app/mods/` |
| Keybind | `plugin_action` (`herdr.commander.open-picker`) | `mod.open` (`{ "name": "commander-gui" }`) |

### How it works

1. **Automatic discovery:** walks up from the focused terminal's folder:
   - `.vscode/tasks.json` (JSONC, `cwd`/`env`, `dependsOn`, `dependsOrder`, `inputs`).
   - `package.json` (`npm: <script>`).
   - `Cargo.toml` (`check`, `test`, `build`, `build --release`, `clippy`).
   - `Makefile` (all declared targets).
2. **Fast flow:** pick a task (type to filter, `Enter` to select) → pick placement (new tab, right/bottom split, or current pane) → answer `inputs` if needed → run.
   - Expands `${workspaceFolder}`, `${env:NAME}`, and `${input:ID}` before running.
   - Handles sequential and parallel dependencies.

### Install & keybinds

- **TUI (`~/.config/herdr/config.toml`):**
  ```toml
  [[keys.command]]
  key = "f1"
  type = "plugin_action"
  command = "herdr.commander.open-picker"
  description = "Open Herdr Commander"
  ```
- **GUI (`~/.config/herdr-app/keys.json` — or `%USERPROFILE%\.config\herdr-app\keys.json` on Windows):**
  ```jsonc
  "f1": { "command": "mod.open", "args": { "name": "commander-gui" } }
  ```

### Development & demos

```bash
cargo test                      # TUI unit tests
bun test mods/commander-gui/    # GUI tests + TUI parity checks
cargo build --release           # release binary
```

Includes two sample workspaces in `demo/orders-api` (TUI) and `demo/platform` (GUI).
