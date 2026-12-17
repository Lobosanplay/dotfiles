# Phase 33 — OpenCode Transparent Theme

**Status:** Implemented and linked; live visual confirmation pending.

## Objective

Make the OpenCode TUI translucent like Kitty, with the compositor blur showing
through, and use the system's dynamic colors.

## Context

OpenCode runs inside Kitty, so it has no compositor window of its own. Kitty
already supplies the glass effect (`background_opacity 0.4` from
`.config/kitty/dotfiles-theme.conf`, plus Niri's global `blur` block). OpenCode
covered that with the opaque background of its default `opencode` theme.

## Design decision

Use OpenCode's built-in `system` theme instead of a hand-written theme file.
In OpenCode v2.6.1 the `system` theme is built from the terminal palette that
OpenCode reads from the terminal. Its `background` is the terminal background
with alpha `0`, so cells use Kitty's default background and Kitty's opacity and
blur show through.

This keeps a single source of truth for colors (see `AGENTS.md` §12):

```text
Matugen / DMS → ~/.config/kitty/dank-theme.conf → Kitty palette → OpenCode `system` theme
```

A custom theme JSON with hard-coded hex values would duplicate the palette and
drift away from the dynamic wallpaper theme, so none was added. Elevated
surfaces (dialogs, panels, diff backgrounds) stay slightly opaque. OpenCode
derives them from the terminal background for readability.

## Changed files

- `.config/opencode/cli.json`: new repository-owned OpenCode CLI settings. These
  are the user's existing settings with only `theme.name` changed from
  `opencode` to `system`.
- `scripts/link-configs.sh`: `opencode` added to the managed app list.
- `README.md`: structure listing updated.

`~/.config/opencode/service.json` holds a local service credential. It is not
versioned, linked, or modified; the link script only links files present in
the repository directory.

## Validation

- `python3 -m json.tool .config/opencode/cli.json`: valid JSON.
- `bash -n scripts/link-configs.sh`: passed.
- Link script tested against a temporary `XDG_CONFIG_HOME`. It backed up an
  existing `cli.json` to `cli.json.before-dotfiles-link`, linked the
  repository file, and left `service.json` untouched.
- Applied on the target machine. `~/.config/opencode/cli.json` now links to the
  repository file, and the previous file is kept as
  `cli.json.before-dotfiles-link`. A diff between the two shows only the theme
  name change.
- The last 400 lines of the OpenCode log contained no theme or config errors.
- The `system` theme's transparent background was confirmed by reading the
  theme construction code in the installed OpenCode v2.6.1 binary. It was not
  confirmed with a screenshot.

## Known limitations

- The transparency itself was not checked visually in this phase.
- The `system` theme requires the terminal to answer palette queries. Kitty
  does; other terminals may not, and OpenCode then falls back to its default
  theme.
- If a theme is chosen from OpenCode's settings dialog, OpenCode writes
  `cli.json`. Depending on how it writes the file, the symlink may be replaced
  with a regular file. Rerun `scripts/link-configs.sh` after moving the
  resulting file aside, or edit the repository file instead.

## Rollback

```bash
rm ~/.config/opencode/cli.json
mv ~/.config/opencode/cli.json.before-dotfiles-link ~/.config/opencode/cli.json
```

Alternatively, set `theme.name` back to `opencode` in the repository file.
