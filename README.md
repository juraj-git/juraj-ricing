# juraj-ricing
My rices for different things

## GNOME

My rice for gnome is a tiling window manager with Adwaitaru red icons (from https://github.com/ricardoherreramx/adwaitaru) and a Tokyonight Red GTK Theme (https://github.com/Fausto-Korpsvart/Tokyonight-GTK-Theme)

### Extensions

Enable these extensions:
Mosaic, 
Blur my shell, 
Dash to dock, 
User Themes (for the Tokyonight theme), 
Arcmenu, 
Clipboard histrory, 
USB and PD monitor, 
User avatar in quick settings, 

### Cursor

I use bibata classic cursor (https://github.com/ful1e5/Bibata_Cursor)

## Ghostty terminal

paste this at the end of the config file (leave a line empty ofc)
```bash
theme = Rose Pine
background-opacity = 0.89
background-blur = true
background-opacity-cells = true
font-size = 11.5
```
This only works for Ghostty

### for kitty

```bash
font_size 11.5
background_opacity 0.89
background_blur 20
```

### for alacritty 

```bash
[font]
size = 11.5

[window]
opacity = 0.89
blur = true
```

## Nano text editor

paste this to ``` ~/.nanorc ```:
```bash
set linenumbers
set numbercolor red
set constantshow
set autoindent
set tabsize 4
set tabstospaces
set softwrap
set atblanks
set smarthome
set mouse
set positionlog
set indicator
include "/usr/share/nano/*.nanorc"
syntax "notes" "\\.notes$"
color brightyellow "TODO|FIXME|NOTE"
color green "--.*$"
color cyan "^[A-Z][A-Z ]+:"
```
## Fastfetch/ Pyfetch
Yes, thats a bit self promo but whatever. Paste this to ``` ~/.config/fastfetch/config.jsonc ``` or ``` ~/.config/pyfetch/config.jsonc ``` into modules :
```bash
  "modules": [
  {
    "type": "title",
    "format": "juraj@fedora"
  },
  "separator",
  { "type": "custom", "key": "╭─   Software ──────────╮" },
  { "type": "os", "key": "│   OS" },
  { "type": "kernel", "key": "│  Kernel" },
  { "type": "init", "key": "│ ⚙︎  Init" },
  { "type": "shell", "key": "│ $ Shell" },
  { "type": "theme", "key": "│ 󰉼 Theme" },
  { "type": "de", "key": "│   Desktop" },
  { "type": "terminal", "key": "│   Terminal" },
  { "type": "packages", "key": "│ 󰏖  Packages" },
  { "type": "custom", "key": "╰─────────────────────────╯" },
  { "type": "custom", "key": "├─ 󰍹  Hardware ─────────────┤" },
  { "type": "host", "key": "│ 󰌢  Host" },
  { "type": "cpu", "key": "│ 󰻠  CPU" },
  { "type": "gpu", "key": "│ 󰢮  GPU" },
  { "type": "custom", "key": "╰───────────────────────────╯" }
]
```
You can change the symbols.
