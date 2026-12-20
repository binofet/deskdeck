# DeskDeck

Plan a multi-computer desk around one Dell UltraSharp. Save which computer goes in each pane, see where your extra displays sit and draft the pointer routes for [Deskflow](https://github.com/deskflow/deskflow).

[Install the tray](docs/INSTALL.md) · [Monitor compatibility](docs/COMPATIBILITY.md) · [Report a model](https://github.com/binofet/deskdeck/issues/new?template=monitor.yml)

**This checkout opens a six-profile preview.** You can explore layouts and export Deskflow drafts without touching your monitor or changing keyboard and mouse settings. The [optional macOS backend](docs/DIRECT-MONITOR.md) requires a separately supplied helper and private binding. Its two video transitions are Main focus and Four-way. A standard install stays in preview.

## Try it without installing anything

Use Git and Python 3.12 or newer. The local browser preview needs no additional packages. For a first checkout, run the following commands. If you already have the source, open its directory and run only the last command.

**macOS and Linux**

```sh
git clone https://github.com/binofet/deskdeck.git "$HOME/dev/deskdeck"
cd "$HOME/dev/deskdeck"
python3 -m deskdeck serve
```

**Windows PowerShell**

```powershell
git clone https://github.com/binofet/deskdeck.git "$HOME\dev\deskdeck"
Set-Location "$HOME\dev\deskdeck"
py -3 -m deskdeck serve
```

Open [127.0.0.1:8765](http://127.0.0.1:8765). Select **Four-way desk**, try a fullscreen profile and return to **Four-way desk**. The diagram should show the original four computers again. A disabled **Apply** button is expected in preview. Press **Ctrl+C** in the terminal when finished.

![DeskDeck preview with three computers sharing a Dell and a laptop on either side](docs/images/preview.png)

## Use the optional tray icon

Quit the terminal preview first. The tray starts its own local preview and stays quiet until you choose **Open DeskDeck** or a **Preview** item. **Quit DeskDeck** closes that tray and its server. Nothing starts automatically at sign-in.

| Desktop | Icon location | Install from the checkout | Remove after quitting |
| --- | --- | --- | --- |
| [Windows](docs/INSTALL.md#windows) | Notification area, possibly under hidden icons | `.\scripts\install.ps1` | `.\scripts\uninstall.ps1` |
| [macOS](docs/INSTALL.md#macos) | Menu bar | `sh scripts/install.sh` | `sh scripts/uninstall.sh` |
| [Linux](docs/INSTALL.md#linux) | Desktop panel with a compatible indicator | `sh scripts/install.sh --system-gtk` | `sh scripts/uninstall.sh` |

**Installation and launch are separate.** Follow the [launch instructions for your OS](docs/INSTALL.md) after installing. Use your usual desktop account and keep the checkout in `~/dev/deskdeck`. Linux needs the desktop's GTK and indicator support. If the tray is unavailable, you can still use the browser preview. Uninstall preserves your setup and source checkout.

## Plan your desk

- **Shared desk** puts one computer on the left and stacks two on the right.
- **Four-way desk** gives each video source one quadrant.
- **Focus** uses the whole display for one of the four sources.

Use [Your computers & screens](docs/COMPUTERS-AND-ANCHORS.md) to place laptops and external displays. Export your draft before moving to a new browser or computer. To preview physical wiring, pass `--setup examples/desk-setup.json` to `serve`. Editor exports and wiring files serve different purposes. Neither enables live control.

For a text version, run these commands from the checkout. On Windows, replace `python3` with `py -3`.

```sh
python3 -m deskdeck profiles
python3 -m deskdeck plan shared-four --setup examples/desk-setup.json
python3 -m deskdeck deskflow-draft focus-mac
```

Check [edge routing](docs/EDGE-ROUTES.md) before using a generated configuration. The draft works with whole computer desktops. Actual pointer crossings depend on screen arrangement, scaling and Deskflow configuration.

## Does it work with my monitor?

**U5226KW** is the only hardware target tested so far. **U4323QE** is the first four-computer candidate we would test next. **U4924DW**, **U4025QW** and **U3425WE** are candidates for smaller two-computer layouts. All four additional models are untested. See [Dell specifications, test scope and how to help](docs/COMPATIBILITY.md). Repository topics include models we want to hear about.

## Contributing

Read [the contributor guide](CONTRIBUTING.md) and [hardware notes](docs/HARDWARE.md). Keep setup files in the ignored `.local/` directory. Leave machine names, monitor identifiers, network addresses, certificates and private screenshots out of reports and commits.

DeskDeck is an independent [MIT-licensed](LICENSE) project. Dell and Deskflow are separate projects. The preview requires neither a Dell utility nor a firmware change.
