# Menu-bar app

The menu-bar app shows live power stats in the macOS menu bar. It has no window.

- [app/src/bar.rs](../app/src/bar.rs) decides every word and number.
- [app/swift/StatusBar.swift](../app/swift/StatusBar.swift) draws the item and the menu with AppKit. Tauri's own tray takes only a plain title, so it cannot hold a fixed width.
- [app/src/main.rs](../app/src/main.rs) reads the power once per second and handles the clicks.

Install steps are in [Install](install.md).

## What the menu bar shows

Pick one of three views in **Show in Menu Bar**. The first is the default.

| View | Answers | Example while charging |
| --- | --- | --- |
| **Time Remaining** | How long until the battery is full or empty? | bolt, `1:24` |
| **Battery Flow** | Does the battery gain or lose power, and how fast? | battery gauge, `+16 W` |
| **Input and Load** | Does the charger keep up with the Mac? | plug `58 W`, laptop `42 W` |

Each view keeps one width, so the items next to it do not move. The symbols have one color, and macOS tints them for a light, dark or selected menu bar.

The state sets the symbol and the text:

| State | Time Remaining | Battery Flow |
| --- | --- | --- |
| Full, on a charger | plug, `Full` | full gauge, `0 W` |
| On a charger, not charging | plug, the charge, such as `80%` | gauge, `0 W` |
| Charging | bolt, time to full | gauge, `+` watts |
| On battery | hourglass, time left | gauge, `−` watts |
| Charger too weak | bolt with a warning, time left | gauge with `!`, `−` watts |
| Sampling failed | question mark, `—` | gauge with `?`, `—` |

- A `—` next to a known symbol means that macOS has no time estimate yet.
- The charger is too weak when the battery drains on a charger. A change below half a watt counts as not charging, so the warning does not flicker.

## The menu

![Opening the menu and switching between the three views](media/menu.gif)

- **Summary:** the state, the charge and the time at the top. Below it: input, load and battery net watts, the adapter, its port, the temperature and Low Power Mode. The summary updates while the menu is open.
- **Open Terminal Dashboard:** opens the terminal dashboard. See [Open the terminal dashboard](#open-the-terminal-dashboard).
- **Show in Menu Bar:** a submenu with the three views. A check mark shows the current one.
- **Launch at Login:** a check item. See [Launch at login](#launch-at-login).
- **Install Command-Line Tool:** links the bundled `wattop` to `~/.local/bin/wattop`. A line below it then shows the result. See `install()` in [app/src/cli_link.rs](../app/src/cli_link.rs).
- **Quit Wattop:** quits the app.

## Where the selection is stored

The view saves to `preset.json` in the app config directory. The file holds one name: `"time_remaining"`, `"battery_flow"` or `"input_load"`. Tauri sets the directory from the app identifier, `io.github.tupe12334.wattop`. See `load_preset()` and `save_preset()` in [app/src/main.rs](../app/src/main.rs).

On macOS the path is `~/Library/Application Support/io.github.tupe12334.wattop/preset.json`.

If the file is missing or invalid, the app shows Time Remaining. Versions up to 0.5.0 saved a list of stats in `selection.json`. The app no longer reads that file.

## Launch at login

The app uses `tauri-plugin-autostart` with the `LaunchAgent` launcher. The check item turns the login item on and off. See `on_menu()` in [app/src/main.rs](../app/src/main.rs).

## Open the terminal dashboard

The item looks for a `wattop` binary next to the app executable.

- If the binary exists, the item opens it in iTerm2.
- If not, the item runs `wattop` from `PATH` in Terminal.

See `open_dashboard()` in [app/src/main.rs](../app/src/main.rs).

## Desktop widget

The app bundles the **Power Flow** desktop widget. The app also tells macOS when to reload it. See [Desktop widget](widget.md#when-the-widget-reloads).

## Quit

The **Quit Wattop** item calls `app.exit(0)`. The app keeps running when no window exists. It uses the accessory activation policy, so it has no Dock icon.
