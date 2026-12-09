# Plugins

A plugin is a small Python script that adds commands to WELSIM's **Plugins**
menu — glue between WELSIM and your own tools, files, or lab equipment. Since
WELSIM 3.4 the plugin host ships on Windows and Linux: you drop a file into a
folder, and WELSIM picks it up at the next scan. No recompiling, no restart
required (**Plugins → Reload Plugins** rescans immediately).

This page describes what runs today. The full roadmap (dock panels, custom
object types, solver adapters, an event bus) is documented in the
[welsim-plugins repository](https://github.com/WelSimLLC/welsim-plugins).

## The plugin folder

WELSIM scans two roots; a plugin in your folder with the same id overrides a
built-in one of the same name.

| Root | Windows | Linux |
|---|---|---|
| Yours (writable) | `%APPDATA%\WELSIM\plugins\` | `~/.config/WELSIM/plugins/` (honors `$XDG_CONFIG_HOME`) |
| Built-in (read-only) | `<install>\plugins\` | `<install>/plugins/` |

**Plugins → Plugin Folder** opens your folder in Explorer / your file manager.
On a locked-down machine the environment variable `WELSIM_PLUGIN_DIR` points
the user root anywhere else — handy for testing or keeping plugins in a synced
folder.

## Your first plugin

Save this as `hello.py` inside your plugin folder, then press
**Plugins → Reload Plugins**:

```python
from welsim import menu

@menu("My First Command")
def hello(ctx):
    info = ctx.call("describe_api", {})
    print("WELSIM answered with", info.get("method_count"), "methods")
```

The command now sits in the **Plugins** menu. Each click runs the handler in
its own Python child process, so a slow or crashing plugin can never freeze
the UI. The handler receives a `ctx` object; `print()` output stays readable
per plugin (see *Plugin Issues* below, and the `plugin_status` automation
verb for scripts/agents).

A plugin must not do real work at import time — WELSIM loads the file twice
(once briefly to read its menu declarations, once live to run a handler).
Put everything inside handler functions.

## Talking to WELSIM

`ctx.call(method, args)` is a single round-trip into the running application
and reaches every automation command — the same registry the
[scripting interface](scripting.md) exposes: fire any GUI command, read and
write object properties, take screenshots, query meshes and results::

    @menu("Screenshot Current View")
    def shot(ctx):
        ctx.call("runCommand", {"name": "StdViewIsometric"})
        ctx.call("screenshot", {"file": "view.png"})

Handlers also receive `ctx.args` — a dict supplied by automation when the
plugin is started with the `plugin_run` verb instead of a menu click.

## Folder plugins with a manifest

For more than one file, use a folder with a `plugin.json` next to the code:

```
mytool/
├── plugin.json
└── main.py
```

```json
{
  "id": "mytool",
  "name": "My Tool",
  "version": "1.0.0",
  "entry": "main.py",
  "menus": [{ "text": "Run My Tool", "handler": "run" }]
}
```

Keys understood today: `id` (required), `name`, `version`, `entry`
(defaults: `main.py`, then `<id>.py`), `enabled` (set `false` to keep the
plugin listed but inactive), `api_min`, and `menus`/`commands` as above. The
`handler` names a function decorated with `@menu`/`@on` or a plain function
name in the entry file.

## Managing and troubleshooting

The **Plugins** menu always ends with the same housekeeping items:

* **Plugin Folder** — open the folder to install or remove plugins.
* **Plugin Issues** — every plugin that failed to load, with the exact reason
  (a broken plugin never disappears silently).
* **Reload Plugins** — rescan both roots and rebuild the menu; `@on("startup")`
  handlers of newly seen plugins run once.
* **Safe Mode (next start)** — start WELSIM without running any plugin; use it
  when a plugin makes startup misbehave. The environment variable
  `WELSIM_SAFE_MODE=1` does the same from a shortcut or terminal.

Plugins run with the system Python found on `PATH` (`python`, else `python3`);
set `WELSIM_PYTHON` to point at a specific interpreter. Each plugin gets one
short introspection child (bounded to a few seconds) at scan time, so one
broken plugin cannot block the rest.

Ready-made examples live in the
[welsim-plugins repository](https://github.com/WelSimLLC/welsim-plugins)
(`api.json` there is the machine-readable contract; `docs/first-plugin.md` is
the long-form walkthrough).
