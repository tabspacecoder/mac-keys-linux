# mac-keys-linux

Mac-style keyboard shortcuts on Linux (GNOME) for a Logitech Pebble K380s,
using [keyd](https://github.com/rvaiya/keyd). Only the K380s (`046d:b377`) is
remapped. Other keyboards are left alone.

## Install

```bash
sudo bash setup-mac-keys.sh
```

The script installs `keyd` if needed, asks you to press the Command key to find
out whether it sends Super or Alt (it depends on the keyboard's OS mode), writes
`/etc/keyd/mac-k380s.conf` (backing up any existing one), checks it and
restarts `keyd`.

Other modes:

```bash
sudo CMD_KEY=meta bash setup-mac-keys.sh   # skip detection (meta or alt)
bash setup-mac-keys.sh --print alt         # print the config, change nothing
sudo bash setup-mac-keys.sh --uninstall    # remove the config
```

If the keyboard misbehaves, press Backspace + Escape + Enter together to stop
`keyd`.

## Shortcuts

| Mac shortcut | Result |
|---|---|
| Cmd+C / V / X | Copy, paste, cut (Ctrl+Insert, Shift+Insert, Shift+Delete, so they work in terminals) |
| Cmd + any other key | Ctrl + that key (undo, redo, select all, find, save, new tab, close tab, quit, preferences) |
| Cmd+Space | Ctrl+Space (opens the Spotlight GNOME extension) |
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
