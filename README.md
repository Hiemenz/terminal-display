# terminal-display

A working terminal on a **Waveshare 7.5" V2 e-ink display** (800×480) driven by a Raspberry Pi. Plug in a USB or Bluetooth keyboard, or type from an SSH session, and you get a real shell on the panel. It is built for long-lived sessions, such as a `claude` session you leave running on the desk. F11 switches to a system-stats dashboard on the same screen.

## What it does

- **A real shell**: a pseudo-terminal rendered to the panel (via `pyte`), run inside a `tmux` session by default so it survives restarts. A physical keyboard is read straight from `/dev/input` (`src/evdev_input.py`), so it needs no desktop.
- **Made for e-ink**: partial refreshes while you type, region flashes to clear ghosting, a periodic whole-panel flash that waits for you to stop typing, an optional four-level greyscale for still screens, and adaptive refresh timing. Dark mode and a screensaver cover burn-in.
- **Tabs and split panes**: multiple tabs, a left/right split, scrollback with search, and copy mode that feeds tmux's paste buffer.
- **Watches over long jobs**: a status bar with host, time, IP, speed and uptime, plus short-lived alerts for high CPU, low disk, network loss, failed systemd units, under-voltage, SSH logins, and long commands that finish.
- **Knows when `claude` needs you**: it reads a Claude Code tab's own text to tell when it has stopped for a human, and can wake the screen.
- **Extras**: a Markdown viewer for notes, a plain-text notes file in `nano`, an offline chat tab for a local GGUF model (`llama-cpp-python`), a full-screen command cheat sheet, an on-display settings editor, and a QR code of the device's URL.
- **Phone and LAN access**: `src/preview_server.py` mirrors the display image over HTTP, accepts keyboard input from a phone into the terminal, and serves the settings editor, notes and clipboard.

### Hotkeys

| Key | Action |
|---|---|
| F1 / F2 | SSH picker / close tab |
| Ctrl+T, Ctrl+Left/Right | New tab, switch tabs |
| F6 | Command palette (rename tab, notes, local LLM, settings) |
| F7 | Dark mode |
| F9 / F12 | Font size |
| F10 | Full refresh |
| F11 | Switch to the stats dashboard |
| Ctrl+\ , Ctrl+] | Toggle split pane, swap focus |
| Ctrl+F, PgUp/PgDn | Search scrollback, scroll |
| Ctrl+/ | Full-screen list of every command |

## The stats dashboard

`main.py` is a second screen: CPU, memory, disk, network, load and top processes, with sparklines from a history kept on disk. The pipeline is `system_stats.collect()` → `render.render()` → `display_eink.display_image()`. On macOS, or with `--local`, nothing is pushed to hardware. Frames are saved to `output/terminal.bmp`.

## Run it

```bash
uv sync

# Terminal emulator
python eink_terminal.py --local   # dev preview: frames saved to output/*.bmp
python eink_terminal.py           # live on the Pi

# Stats dashboard
python main.py --once --local     # render one frame
python main.py                    # loop and push to the panel
```

`setup-pi.sh` and `auto-update.sh` set up and update a Pi. On the Pi the display normally runs as a systemd service, `eink-display`.

## Configure it

Everything is in [`config/config.yaml`](config/config.yaml), commented key by key. You can also edit it on the device: type `settings` in the terminal, or press F6 and choose Settings. The terminal keys all start with `terminal_` (font size, tmux, keyboard, refresh behavior, status bar, alerts, Claude attention). The dashboard keys are `dark_mode`, `update_interval`, `night_mode`, `disk_path` and `top_process_count`.

## Deploying changes on the Pi

After merging, restart the service:

```bash
restart-display          # wraps: sudo systemctl restart eink-display
systemctl is-active eink-display.service
journalctl -u eink-display.service -n 30 --no-pager
```

The service uses `KillMode=process`, so only the Python process is signalled. tmux and everything in it (tabs, `nano` notes, any `claude` session) survive, and the new process reattaches to the same tmux session.

Do not run the restart from a shell driven by that same service, such as an SSH session typed into the terminal's tmux. Use another connection, or the keyboard attached to the Pi.

## For contributors

[CLAUDE.md](CLAUDE.md) lists the key files, the hotkey and mode details, and the project rules. Tests run with `uv run pytest` and lint with `uv run ruff check .`.
