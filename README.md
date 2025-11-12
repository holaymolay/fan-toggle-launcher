# Fan Toggle Launcher

Simple helper that adds a Cinnamon launcher/icon for toggling the desk fan smart plug via the `python-kasa` CLI. The bundle contains three files:

- `fan-button.sh`: tiny wrapper script executed by the launcher (calls the `fan-toggle` alias).
- `fan-toggle.desktop`: Cinnamon/FreeDesktop launcher.
- `fan.png`: 256px icon used by the launcher.

## Usage
1. Copy the script into your `$PATH` (e.g. `~/.local/bin/fan-button.sh`) and ensure it is executable.
2. Copy `fan.png` into `~/.local/share/icons/hicolor/256x256/apps/`.
3. Copy `fan-toggle.desktop` into `~/.local/share/applications/`.
4. Define the `fan-toggle` alias (or adjust the script):
   ```bash
   alias fan-toggle="$HOME/.local/bin/kasa --type plug --host 192.168.50.218 toggle"
   ```
5. Reload your shell (`source ~/.bashrc`), run `gtk-update-icon-cache ~/.local/share/icons/hicolor -f -t`, then pin "Fan Toggle" from the Cinnamon menu to the panel/desktop.

Adjust the alias IP/arguments if the plug changes.
