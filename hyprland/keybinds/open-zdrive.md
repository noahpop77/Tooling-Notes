# Open Rawa Notes

```
SUPER + R
```

> Launch `rawa` in Ghostty

Opens a Ghostty window running `rawa` (`help = "ghostty -e rawa"`) for quick access to your commands, keybinds, and system notes.

## Config

```lua
local help = "ghostty -e rawa"
hl.bind(mainMod .. " + R", hl.dsp.exec_cmd(help))
```
