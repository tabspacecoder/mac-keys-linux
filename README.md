# mac-keys-linux

Mac-style keyboard shortcuts on Linux (GNOME) for an external keyboard with a
Command key, using [keyd](https://github.com/rvaiya/keyd). Only the keyboard
matching `DEVICE_ID` is remapped (defaults to `046d:b377` if omitted). Other
keyboards are left alone.

## 1. Install keyd

Install `keyd` first so you can use `keyd monitor` in the next step (on
Arch-based distros, the install script will also install it via `pacman` if you
skip straight to Step 3 with a known device ID).

Arch, CachyOS, Manjaro:

```bash
sudo pacman -S keyd
```

Debian and recent Ubuntu:

```bash
sudo apt install keyd
```

Any other distro, build it from source:

```bash
git clone https://github.com/rvaiya/keyd
cd keyd
make && sudo make install
cd ..
```

Then start it now and at every boot:

```bash
sudo systemctl enable --now keyd
```

## 2. Pick your keyboard

The script remaps one keyboard, chosen by its USB or Bluetooth ID. Find yours
by running `sudo keyd monitor`, pressing a key on the keyboard, and reading the
`vendor:product` ID on that line (for example `046d:b377`). Press `Ctrl+C` to
exit. You pass that ID to the script in the next step.

## 3. Install the shortcuts

Replace `046d:b377` with your keyboard's ID (if omitted, `DEVICE_ID` defaults
to `046d:b377`).

Direct install from GitHub:

```bash
curl -fsSL https://raw.githubusercontent.com/tabspacecoder/mac-keys-linux/main/setup-mac-keys.sh | sudo DEVICE_ID=046d:b377 bash
```

Or clone the repository and run it locally:

```bash
git clone https://github.com/tabspacecoder/mac-keys-linux.git
cd mac-keys-linux
sudo DEVICE_ID=046d:b377 bash setup-mac-keys.sh
```

The script asks you to press the Command key to find out whether it sends Super
or Alt (it depends on the keyboard's OS mode). If `script` (`util-linux`) is
not installed or `keyd` is not running, it falls back to a manual `1`/`2`
prompt. It then writes `/etc/keyd/mac-keys.conf` (backing up any existing one),
checks it, and restarts `keyd`.

Other modes:

```bash
sudo DEVICE_ID=046d:b377 CMD_KEY=meta bash setup-mac-keys.sh  # skip detection (meta or alt)
DEVICE_ID=046d:b377 bash setup-mac-keys.sh --print alt        # print the config, change nothing
sudo bash setup-mac-keys.sh --uninstall                       # remove the config
```

To uninstall without cloning the repo:

```bash
curl -fsSL https://raw.githubusercontent.com/tabspacecoder/mac-keys-linux/main/setup-mac-keys.sh | sudo bash -s -- --uninstall
```

If the keyboard misbehaves, press Backspace + Escape + Enter together to stop
`keyd`.

## Shortcuts

| Mac shortcut | Result |
|---|---|
| Cmd+C / V / X | Copy, paste, cut (Ctrl+Insert, Shift+Insert, Shift+Delete, so they work in terminals) |
| Cmd + any other key | Ctrl + that key (undo, redo, select all, find, save, new tab, close tab, quit, preferences) |
| Cmd+Space | Ctrl+Space (opens a launcher if bound to Ctrl+Space, e.g. a separate Spotlight GNOME extension) |
| Cmd+Left / Right | Start / end of line (Shift selects) |
| Cmd+Up / Down | Start / end of document (Shift selects) |
| Cmd+Backspace | Delete to start of line |
| Option+arrows | Move by word or paragraph (Shift selects) |
| Cmd+Tab, Cmd+\` | App switcher, windows of the same app |
| Cmd+H, Cmd+M | Minimize window |
| Cmd+[ and ] | Back and forward |
| Cmd+Shift+[ and ], Cmd+Option+Left / Right | Previous and next tab |
| Cmd+Shift+3 / 4 / 5 | Screenshots with GNOME's tool |
| Cmd+Ctrl+Q, Cmd+Ctrl+F | Lock screen, full screen |

## Terminals

Ghostty and Alacritty need Shift+Insert to paste the normal clipboard:

- Ghostty (`~/.config/ghostty/config.ghostty`): `keybind = shift+insert=paste_from_clipboard`
- Alacritty (`~/.config/alacritty/alacritty.toml`):

  ```toml
  [[keyboard.bindings]]
  key = "Insert"
  mods = "Shift"
  action = "Paste"
  ```

## Limits

- The config cannot tell which app has focus. In terminals, Cmd+T and Cmd+W
  send Ctrl+T and Ctrl+W (Cmd+W deletes a word in a shell).
- Option+Backspace stays as Alt+Backspace so word delete works in terminals.
  The config has a commented line to change it.
- Cmd+1 to 9 becomes Ctrl+number: tab switching in Chromium and Brave, not Firefox.
- Control+A and Control+E keep their Linux behavior.

## Sources

- [keyd macOS example](https://sources.debian.org/src/keyd/2.5.0-5/examples/macos.conf)
- [meta-mac](https://github.com/canadaduane/meta-mac)
- [gnome-macos-remap](https://github.com/petrstepanov/gnome-macos-remap)
- [Apple: Mac keyboard shortcuts](https://support.apple.com/102650)
