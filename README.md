# ML4W Custom Sidepad

Custom sidepad script for ML4W/Hyprland: slide-in panel with multi-monitor and multi-resolution support.

## Features

- **Toggle:** Show/hide with shortcut (e.g. SUPER+S / SUPER+D)
- **Multi-monitor:** Automatically hides to the correct edge (left/right) per monitor
- **Multi-resolution:** Scale-aware gaps and sizing (Waybar, effective width/height)
- **Stages:** 1/3 → 1/2 → 2/3 → max width, then cycle back
- **Workspace-aware:** Moves panel to active workspace when invoked from another

## Requirements

- Hyprland
- `jq`, `awk`
- Window with a known class (e.g. `dotfiles-sidepad` for Spotify/Firefox/Kitty)

## Installation

```bash
git clone https://github.com/hannespix/ml4w-sidepad.git
mkdir -p ~/.config/sidepad
cp -r ml4w-sidepad/sidepad ml4w-sidepad/pads ~/.config/sidepad/
chmod +x ~/.config/sidepad/sidepad
```

## Hyprland keybindings

Add to your config (e.g. `~/.config/hypr/conf/keybindings/default.conf` or `custom.conf`):

```
bind = $mainMod, S, exec, ~/.config/sidepad/sidepad --class dotfiles-sidepad
bind = $mainMod, D, exec, ~/.config/sidepad/sidepad --class dotfiles-sidepad
```

## Usage

- **Toggle panel:** Run `~/.config/sidepad/sidepad --class dotfiles-sidepad` (or your app’s class).
- **Force hide:** `~/.config/sidepad/sidepad --class dotfiles-sidepad --hide`
- **Help:** `~/.config/sidepad/sidepad --help`

## Pads

The `pads/` directory holds app-specific configs (e.g. Spotify, Firefox, Kitty). Use with ML4W’s sidepad launcher or your own wrapper that sources the right pad and launches the script.

## License

MIT
