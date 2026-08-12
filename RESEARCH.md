# Atom One Dark Omarchy Theme Research

Date: 2026-08-02

## Goal

Build an Omarchy theme that feels like Atom One Dark, not just "a dark blue theme". The integration should use Omarchy's current theme machinery instead of hard-coding every app config.

## Source Findings

Atom's One theme family was shipped as paired UI and Syntax themes, with dark and light variants. The Atom blog described the family as blue-toned and modern, with separate UI and syntax themes.

Primary palette source:

- `atom/one-dark-syntax`: `styles/colors.less`
- `atom/one-dark-syntax`: `styles/syntax-variables.less`
- `atom/one-dark-ui`: `styles/ui-variables-custom.less`

The syntax palette is expressed in HSL. Converted to hex, the important colors are:

| Atom variable | Meaning | Hex |
| --- | --- | --- |
| `@syntax-bg` | syntax background | `#282c34` |
| `@mono-1` | default text | `#abb2bf` |
| `@mono-2` | secondary text | `#828997` |
| `@mono-3` | muted text | `#5c6370` |
| `@hue-1` | cyan | `#56b6c2` |
| `@hue-2` | blue | `#61afef` |
| `@hue-3` | purple | `#c678dd` |
| `@hue-4` | green | `#98c379` |
| `@hue-5` | red | `#e06c75` |
| `@hue-5-2` | deep red | `#be5046` |
| `@hue-6` | orange | `#d19a66` |
| `@hue-6-2` | yellow/orange | `#e5c07b` |
| `@syntax-accent` | cursor/accent | `#528bff` |
| `lighten(@syntax-bg, 10%)` | selection | `#3e4451` |

The official syntax variables map cursor to accent, selection to a 10 percent lightened background, and language token roles to the hue colors: variables/tags red, constants/attributes orange, functions/methods blue, classes yellow/orange, keywords/imports purple, snippets green.

The UI theme adapts its UI colors from the syntax background, so the desktop integration should keep the blue-gray `#282c34` background and avoid making the surrounding shell either pure black or a different dark palette.

License note: the official Atom One Dark UI and syntax repositories are MIT licensed with GitHub Inc. copyright. If this repo distributes files derived from those color definitions, include an MIT-compatible license notice or third-party notice.

## Local Omarchy Findings

Local system inspected: Omarchy 3.8.4, with source at `~/.local/share/omarchy`. That path should be treated as read-only for user customization. Custom themes belong in `~/.config/omarchy/themes/<theme-name>`.

Relevant commands:

```bash
omarchy theme list
omarchy theme current
omarchy theme set <theme-name>
omarchy theme refresh
omarchy theme install <git-repo-url>
```

Theme application flow from `omarchy-theme-set`:

1. Normalize the theme name to lower-case kebab-case.
2. Create `~/.config/omarchy/current/next-theme`.
3. Copy a stock theme from `~/.local/share/omarchy/themes/<name>` if present.
4. Overlay a user theme from `~/.config/omarchy/themes/<name>` if present.
5. Generate template outputs if the copied theme contains `colors.toml`.
6. Atomically replace `~/.config/omarchy/current/theme`.
7. Change background, restart themed components, sync VS Code/browser/keyboard integrations, and run the `theme-set` hook.

Theme installation flow from `omarchy-theme-install`:

- Clones a git repo directly into `~/.config/omarchy/themes`.
- Derives the displayed theme name from the repository basename.
- Strips `omarchy-` prefix and `-theme` suffix from the install name.

This means a distributable repo named `omarchy-atom-one-dark-theme` will install as theme name `atom-one-dark`, shown as `Atom One Dark`.

## Omarchy Theme Contract

The central file is `colors.toml`. On this install, Omarchy's built-in templates consume these keys:

```toml
accent = ""
cursor = ""
foreground = ""
background = ""
selection_foreground = ""
selection_background = ""

color0 = ""
color1 = ""
color2 = ""
color3 = ""
color4 = ""
color5 = ""
color6 = ""
color7 = ""
color8 = ""
color9 = ""
color10 = ""
color11 = ""
color12 = ""
color13 = ""
color14 = ""
color15 = ""
```

From `colors.toml`, Omarchy generates:

- Terminal themes: `alacritty.toml`, `foot.ini`, `ghostty.conf`, `kitty.conf`
- Shell/TUI support: `gum.env.conf`, `btop.theme`, `helix.toml`
- Desktop shell: `hyprland.conf`, `hyprlock.conf`, `mako.ini`, `walker.css`, `waybar.css`, `swayosd.css`
- Apps/integrations: `chromium.theme`, `obsidian.css`, `keyboard.rgb`, `hyprland-preview-share-picker.css`

Theme files already present in the theme folder override generated files. Use overrides only when the template output is not good enough.

Files that are not generated from `colors.toml` and should be supplied explicitly:

- `neovim.lua`: LazyVim plugin fragment for the Neovim colorscheme.
- `vscode.json`: tells Omarchy which VS Code theme and extension to install/set.
- `icons.theme`: optional icon family name.
- `backgrounds/`: one or more wallpaper images.
- `unlock.png` and `preview-unlock.png`: optional lock/unlock style assets.
- `preview.png`: optional preview image for the theme menu.

Do not include `light.mode`; this is a dark theme.

## Recommended Palette Mapping

Use Atom's canonical background and syntax hues. For Omarchy's UI `accent`, prefer Atom's readable function blue `#61afef` over the official syntax accent `#528bff`, because Omarchy uses `accent` for borders and selected UI text. Preserve `#528bff` as the cursor and bright blue slot if stricter Atom fidelity is desired.

Recommended `colors.toml`:

```toml
accent = "#61afef"
cursor = "#528bff"
foreground = "#abb2bf"
background = "#282c34"
selection_foreground = "#abb2bf"
selection_background = "#3e4451"

color0 = "#21252b"
color1 = "#e06c75"
color2 = "#98c379"
color3 = "#d19a66"
color4 = "#61afef"
color5 = "#c678dd"
color6 = "#56b6c2"
color7 = "#abb2bf"
color8 = "#5c6370"
color9 = "#e06c75"
color10 = "#98c379"
color11 = "#e5c07b"
color12 = "#528bff"
color13 = "#c678dd"
color14 = "#56b6c2"
color15 = "#c8ccd4"
```

Notes:

- `color0 = #21252b` is slightly darker than the main background, matching common One Dark UI panel depth and avoiding ANSI black disappearing completely.
- `color3 = #d19a66` and `color11 = #e5c07b` preserve Atom's two orange/yellow hues.
- `selection_foreground = #abb2bf` is more readable on `#3e4451` than using the dark background as selected text.
- If the theme should be maximally literal to Atom's `@syntax-accent`, set `accent = "#528bff"` and accept lower contrast in some Omarchy UI states.

Quick contrast checks from the proposed palette:

| Foreground | Background | Contrast |
| --- | --- | --- |
| `#abb2bf` | `#282c34` | 6.57 |
| `#abb2bf` | `#3e4451` | 4.58 |
| `#282c34` | `#61afef` | 5.92 |
| `#282c34` | `#528bff` | 4.33 |

Potential issue: Omarchy's default `btop.theme.tpl` uses `selected_bg = color8` and `selected_fg = accent`. With `color8 = #5c6370`, the selected row may be lower contrast. If that looks poor in practice, add a custom `btop.theme` override instead of changing the canonical ANSI bright black.

## Recommended Theme Files

Minimum viable theme:

```text
colors.toml
neovim.lua
vscode.json
icons.theme
backgrounds/
README.md
THIRD_PARTY_NOTICES.md
```

Optional polish:

```text
preview.png
unlock.png
preview-unlock.png
btop.theme
waybar.css
hyprland.conf
```

I would start with only `colors.toml` plus explicit editor metadata, then add overrides after testing. That keeps the theme resilient to future Omarchy template improvements.

## Editor Integration

### Neovim

Omarchy stock themes ship a `neovim.lua` LazyVim plugin fragment. Use `navarasu/onedark.nvim`, because it explicitly targets Neovim 0.9+ and is based on Atom One Dark/Light.

Recommended `neovim.lua`:

```lua
return {
  {
    "navarasu/onedark.nvim",
    priority = 1000,
    opts = {
      style = "dark",
      term_colors = true,
    },
  },
  {
    "LazyVim/LazyVim",
    opts = {
      colorscheme = "onedark",
    },
  },
}
```

If exact color alignment matters, test whether `style = "dark"` or `style = "darker"` better matches the desktop `#282c34` background. The plugin's default style is `dark`.

### VS Code, VSCodium, Cursor

Omarchy reads `vscode.json` with this shape:

```json
{
  "name": "Atom One Dark",
  "extension": "akamud.vscode-theme-onedark"
}
```

That extension's package metadata contributes a theme label named `Atom One Dark`, which matches the value Omarchy writes to `workbench.colorTheme`.

## Icons, Browser, Wallpaper

Recommended `icons.theme`:

```text
Yaru-blue
```

Reason: it matches One Dark's blue accent without introducing a separate palette.

Browser color is generated as `chromium.theme` from `background_rgb`, so Chromium, Chrome, Edge, and Brave get `#282c34`.

Wallpaper approach:

- Use one or more subdued wallpapers under `backgrounds/`.
- Best fit: geometric or editor-inspired blue-gray imagery using `#282c34`, `#21252b`, `#3e4451`, and a restrained `#61afef`.
- Avoid screenshots of Atom itself unless the license and provenance are clear.

## Implementation Plan

1. Create repository files in this workspace, not in `~/.local/share/omarchy`.
2. Use `colors.toml` as the source of truth.
3. Add `neovim.lua` and `vscode.json`.
4. Add `icons.theme`.
5. Add at least one background image under `backgrounds/`.
6. Add `README.md` with install instructions:

```bash
omarchy theme install https://github.com/<user>/omarchy-atom-one-dark-theme.git
omarchy theme set "Atom One Dark"
```

For local testing before publishing:

```bash
mkdir -p ~/.config/omarchy/themes/atom-one-dark
cp -r /home/dev/src/omarchy-atom-dark-theme/* ~/.config/omarchy/themes/atom-one-dark/
omarchy theme set "Atom One Dark"
```

7. Validate generated outputs:

```bash
ls ~/.config/omarchy/current/theme
sed -n '1,80p' ~/.config/omarchy/current/theme/alacritty.toml
sed -n '1,80p' ~/.config/omarchy/current/theme/kitty.conf
sed -n '1,80p' ~/.config/omarchy/current/theme/hyprland.conf
hyprctl reload
hyprctl configerrors
```

8. Visual QA:

- Waybar foreground and background have enough contrast.
- Walker selected item and border read clearly.
- Mako notifications are readable.
- Terminal ANSI colors do not disappear on `#282c34`.
- btop selected rows are usable.
- VS Code, Cursor, and VSCodium pick up `Atom One Dark`.
- Neovim starts cleanly and uses `onedark`.
- Wallpaper does not make lock screen text hard to read.

## Risks and Decisions

- Atom One Dark was originally editor-focused and relatively low contrast in muted UI areas. Desktop shell surfaces may need selective overrides for btop or Walker.
- `#528bff` is the official Atom syntax accent, but `#61afef` is a better Omarchy UI accent. This research recommends the practical Omarchy mapping.
- Current Omarchy templates do not generate `vscode.json` or `neovim.lua`; those files must be supplied.
- Extra themes listed by Omarchy include "One Dark Pro", but that is not the same target as Atom One Dark. Avoid using that as the base unless the goal changes to One Dark Pro.
- If this becomes a public repo, include third-party notices for Atom palette derivation and any wallpaper or generated artwork provenance.

## Sources

- Atom blog, "New themes": https://atom-editor.cc/blog/2015/02/18/one-themes
- Atom One Dark Syntax palette: https://raw.githubusercontent.com/atom/one-dark-syntax/master/styles/colors.less
- Atom One Dark Syntax variables: https://raw.githubusercontent.com/atom/one-dark-syntax/master/styles/syntax-variables.less
- Atom One Dark UI variables: https://raw.githubusercontent.com/atom/one-dark-ui/master/styles/ui-variables-custom.less
- Atom One Dark UI license: https://raw.githubusercontent.com/atom/one-dark-ui/master/LICENSE.md
- Omarchy manual, making your own theme: https://learn.omacom.io/2/the-omarchy-manual/92/making-your-own-theme
- Omarchy manual, extra themes: https://learn.omacom.io/2/the-omarchy-manual/90/extra-themes
- Neovim One Dark plugin: https://github.com/navarasu/onedark.nvim
- VS Code Atom One Dark package metadata: https://raw.githubusercontent.com/akamud/vscode-theme-onedark/master/package.json

## Local Files Inspected

- `/home/dev/.local/share/omarchy/bin/omarchy-theme-set`
- `/home/dev/.local/share/omarchy/bin/omarchy-theme-install`
- `/home/dev/.local/share/omarchy/bin/omarchy-theme-set-templates`
- `/home/dev/.local/share/omarchy/bin/omarchy-theme-set-vscode`
- `/home/dev/.local/share/omarchy/default/themed/*.tpl`
- `/home/dev/.local/share/omarchy/themes/catppuccin/colors.toml`
- `/home/dev/.local/share/omarchy/themes/tokyo-night/colors.toml`
- `/home/dev/.local/share/omarchy/themes/catppuccin/neovim.lua`
- `/home/dev/.local/share/omarchy/themes/tokyo-night/neovim.lua`
