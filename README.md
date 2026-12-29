<p align="center"><img src="assets/logo.svg" width="128" alt="Activity Cleaner for Instagram logo"></p>

# Activity Cleaner for Instagram

English | [한국어](README.ko.md)

A desktop app that cleans up your Instagram **comments, story replies and likes** in batches. It drives a browser with Playwright and has a CustomTkinter interface.

> [!WARNING]
> - Deleted or removed items **cannot be restored.**
> - Instagram's terms prohibit unauthorized automation. Using this tool may get **your account temporarily restricted or disabled**, and you use it at your own risk.
> - This is an unofficial tool, not affiliated with Instagram or Meta.

## Features

- Delete comments, delete story replies and remove likes (select one or more)
- Configurable batch size, delay between batches and maximum per target
- Stop a run in progress
- Interface in 한국어 / English / 日本語
- Never handles your password: you log in yourself in the opened browser

## Installation

**Windows:** download `ActivityCleaner.exe` from [Releases](https://github.com/PCS0206/Instagram_tools/releases/latest); no Python needed. It uses the installed Edge or Chrome. To run from source, follow the steps below.

Runs on Windows, macOS and Linux. Requires Python 3.

### Windows

```bash
git clone https://github.com/PCS0206/Instagram_tools.git
cd Instagram_tools
pip install -r requirements.txt
playwright install chromium
```

### macOS / Linux

```bash
git clone https://github.com/PCS0206/Instagram_tools.git
cd Instagram_tools
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/playwright install chromium
```

### Extra steps for macOS / Linux

- macOS (Homebrew Python): `brew install python-tk`
- Ubuntu / Debian: `sudo apt install python3-tk python3-venv`, then `.venv/bin/playwright install-deps chromium`

If Playwright's Chromium cannot be launched, the app falls back to an installed Edge, then Chrome.

## Running

Windows: double-click `run.bat`, or run:

```bash
python app.py
```

macOS / Linux:

```bash
sh run.sh
```

## Usage

1. Click **Open browser / Log in**, and log in manually if you are not signed in.
2. Choose the targets. Comments is selected by default.
3. Adjust the settings if needed.
4. Click **Start** and approve the confirmation dialog.
5. Click **Stop** to halt. A batch that has already reached the action step may still be processed.

## Settings

| Setting | Default | Description |
|---|---|---|
| Items per batch | 20 | Number of items selected in one batch |
| Delay between batches (s) | 8 | Wait time between batches |
| Max items per target | 0 | Limit per target for this run (0 = unlimited) |

The counts in the log are **items requested for deletion**. Check "Your activity" on Instagram to confirm the result.

## Generated files

| Path | Contents |
|---|---|
| `profile/` | Browser profile and **login session** |
| `debug/` | Screenshot (`page.png`) and HTML (`page.html`) saved when something goes wrong |
| `config.json` | Selected interface language |

`profile/` and `debug/` may contain account information. **Do not share them or commit them to Git.**

## Troubleshooting

- **"'Select' button not found":** Check that you are logged in and that items remain.
- **"Nothing to select":** Everything has been processed, or Instagram's page structure has changed. `debug/` files may be saved even when a run finishes normally.
- **Buttons are never found:** Set your Instagram account's display language to Korean, English or Japanese.

## License

[MIT](LICENSE)
