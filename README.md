
````markdown
# Hyprland Workspace Cycler

Scripts to cycle through **non-empty workspaces** in Hyprland easily using custom keybinds.

---

## Features

- Cycle forward and backward through non-empty workspaces.
- Skips empty workspaces automatically.
- Lightweight shell scripts with minimal dependencies.

---

## Dependencies

- [Hyprland](https://github.com/hyprland/hyprland)  
- `jq` (for parsing `hyprctl` JSON output)

Install dependencies on Arch Linux:

```bash
sudo pacman -S hyprland jq
````

---

## Installation

If installed via AUR:

```bash
yay -S hyprland-workspace-cycler
```

Or manually:

```bash
git clone https://github.com/SaimonDahal-02/hyprcyclr
cd hyprcyclr
makepkg -si
```

Scripts will be installed to `/usr/bin/`:

* `cycle_next` — cycle to the next non-empty workspace
* `cycle_prev` — cycle to the previous non-empty workspace

---

## Usage

Add the following binds to your `~/.config/hypr/hyprland.conf`:

```text
# Cycle to next non-empty workspace
bind = SUPER, TAB, exec, cycle_next

# Cycle to previous non-empty workspace
bind = SUPER, SHIFT, TAB, exec, cycle_prev
```

Reload Hyprland config:

```bash
hyprctl reload
```

---

## Example

Press `Super + Tab` to jump to the next workspace with windows.
Press `Super + Shift + Tab` to jump to the previous one.
Empty workspaces are automatically skipped.

---

## License

MIT License. See LICENSE file for details.

---

