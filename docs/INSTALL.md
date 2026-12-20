# Install and remove the preview tray

If you only need the [browser preview](../README.md#try-it-without-installing-anything), skip installation. The tray adds a monitor icon and a menu for opening previews. It starts a private local web server on an available port. The public preview installer leaves sign-in items, system services, Deskflow, monitor settings and firmware alone.

## Before starting

1. Use a regular signed-in desktop account with Git and Python 3.12 or newer. Use an interpreter with `venv` and `ensurepip`. The scripts download pinned wheels for the current user. No administrator rights are needed.
2. Follow the [clone steps](../README.md#try-it-without-installing-anything) once. Keep the checkout at `~/dev/deskdeck` in an ordinary directory without symlinks or junctions. Keep it until you uninstall.
3. Stop any terminal preview with Ctrl+C. Choose your OS below. Install **once**. Use the separate launch command each time you want the icon.

## macOS

In Terminal, check that `python3 --version` is at least 3.12. If needed, set `DESKDECK_PYTHON` to your interpreter's full path for both install and uninstall.

```sh
cd "$HOME/dev/deskdeck"
sh scripts/install.sh
```

To start the tray, run this command and leave the terminal open.

```sh
"$HOME/Library/Application Support/DeskDeck/venv/bin/python3" -I "$HOME/Library/Application Support/DeskDeck/launch.py"
```

Look for the monitor icon in the menu bar. Preview needs no Accessibility or Input Monitoring grant.

## Linux

Use the distribution's Python 3.12+ with PyGObject, GTK and a compatible AppIndicator or Ayatana indicator. GNOME may require a tray extension. A menu-less Xorg backend cannot show the profile menu. The following opt-in makes the distribution's GTK bindings visible inside the dedicated Python environment. It installs no system packages.

```sh
cd "$HOME/dev/deskdeck"
/usr/bin/python3 --version
DESKDECK_PYTHON=/usr/bin/python3 sh scripts/install.sh --system-gtk
```

Start from a terminal in your desktop session. Leave it open and look in the indicator area.

```sh
"$HOME/.local/share/deskdeck/venv/bin/python3" -I "$HOME/.local/share/deskdeck/launch.py"
```

## Windows

Use a regular PowerShell window.

```powershell
Set-Location "$HOME\dev\deskdeck"
py -3 --version
.\scripts\install.ps1
```

To launch without a separate console, run the following.

```powershell
& "$HOME\AppData\Local\DeskDeck\venv\Scripts\pythonw.exe" -I "$HOME\AppData\Local\DeskDeck\launch.py"
```

Check hidden notification icons on the taskbar. If `py` is missing, supply `-Python 'C:\path\to\python.exe'` to install and uninstall with the absolute path to your existing interpreter. Follow the normal PowerShell execution policy. The installer checks ownership and restricts the new installation directory to you and SYSTEM.

## Verify and quit

Choose **Open DeskDeck**. The preview should open in a browser. Choose a **Preview** profile and check the diagram. **Quit DeskDeck** stops this tray and its preview server. Starting the icon should never change monitor inputs or move the pointer.

## Uninstall

Quit the tray first. Use the same external Python you used for installation. Choose one command for your OS.

| Platform | Command |
| --- | --- |
| macOS | `sh "$HOME/dev/deskdeck/scripts/uninstall.sh"` |
| Linux | `DESKDECK_PYTHON=/usr/bin/python3 sh "$HOME/dev/deskdeck/scripts/uninstall.sh"` |
| Windows PowerShell | `& "$HOME\dev\deskdeck\scripts\uninstall.ps1"` |

Removal checks the inventory before deleting managed files. The checkout remains. If you installed with an optional `--setup` file (`-Setup` on Windows), keep the copy under `config/desk.json`. Move that retained configuration somewhere safe before reinstalling into the same location.

## Troubleshooting

- **Existing installation** — The installer refuses to overwrite a directory. Quit and uninstall the earlier copy before reinstalling.
- **Missing dependencies** — Check the installation directory's `install.log` for Python or wheel errors. If a failed install recorded an incomplete inventory, use the matching uninstall script.
- **Changed files** — Removal stops if a managed file changed or the folder contains unrecognized entries. Inspect the differences first. Avoid recursive deletion.
- **Missing icon** — Check the desktop prerequisites and run the launch command in a terminal. On Windows, replace `pythonw.exe` with `python.exe` to see diagnostics.

See the [installer source](../deskdeck/installer.py) for the exact [pystray](https://pypi.org/project/pystray/0.19.5/), [Pillow](https://pypi.org/project/pillow/13.0.0/) and platform wheel versions. Run `python3 -B -m unittest discover -s tests -v` from the checkout for automated checks. Verifying a visible icon and menus takes a real desktop session.
