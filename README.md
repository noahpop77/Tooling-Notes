# Z-Drive Notes

```
zdrive
```

This set of notes and the Z-Drive tool will serve as a place I will store all of
my notes pertaining to the tools I use regularly.

## Config

The config for this tool resides at the following path by default.

```
~/.config/zdrive/config
```

- Uses `key = value` format
- Lines starting with `#` are comments

#### Config Fields

This is the only mandatory field. It specifies where the note directory is and what
will be used for your install of zdrive.

## Example `~/.config/zdrive/config`

```ini
# Required
note-location = ~/notes/zdrive              # File path

# Optional
editor = nvim                               # Editor of choice
template = ~/.config/zdrive/template.md     # File path
show-categories = true                      # true / false
sort = title                                # "title" / "filename"
```

## Optional Template File (`~/.config/zdrive/template.md`)

Supported placeholders (all optional):
- `{{title}}` — note name you entered
- `{{category}}` — tag/subfolder path (or empty if at root)
- `{{date}}` — current date (`YYYY-MM-DD`)

```markdown
# {{title}}

> Summary

Description here.
```
