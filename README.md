# Rawa Notes

```
rawa
```

This set of notes and the Rawa tool will serve as a place I will store all of
my notes pertaining to the tools I use regularly.

## Config

The config for this tool resides at the following path by default.

```
~/.config/rawa/config
```

- Uses `key = value` format
- Lines starting with `#` are comments

#### Config Fields

This is the only mandatory field. It specifies where the note directory is and what
will be used for your install of rawa.

## Example `~/.config/rawa/config`

```ini
# Required
note-location = ~/notes/rawa                # File path

# Optional
editor = nvim                               # Editor of choice
template = ~/.config/rawa/template.md       # File path
show-categories = true                      # true / false
sort = title                                # "title" / "filename"
```

## Optional Template File (`~/.config/rawa/template.md`)

Supported placeholders (all optional):
- `{{title}}` — note name you entered
- `{{category}}` — tag/subfolder path (or empty if at root)
- `{{date}}` — current date (`YYYY-MM-DD`)

```markdown
# {{title}}

> Summary

Description here.
```
