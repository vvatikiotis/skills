# Theme specification: modified Catppuccin Mocha

Use this specification to implement the theme for another application. It describes the current Neovim theme and distinguishes explicit choices from defaults and cross-application adaptations.

## Implementation procedure

1. Identify the target application's theme format, supported color roles, transparency support, and text styles.
2. Map its roles to the palette and semantic rules below. Preserve explicit mappings where the target has an equivalent role.
3. For roles not specified here, start with the application's Catppuccin Mocha theme if one exists. Otherwise, choose the nearest palette color based on the role's function and contrast.
4. Validate the configuration with the application's available tooling. Report unsupported features, approximations, and any choices that materially affect the appearance.

The reference is `lua/plugins/colorscheme.lua`. Palette defaults below are from the locally installed Catppuccin Mocha palette; the Neovim configuration overrides `base` and `pink` and explicitly sets `mantle`.

## Palette

All values are hexadecimal RGB.

| Name | Value | Name | Value |
|---|---|---|---|
| rosewater | `#f5e0dc` | flamingo | `#f2cdcd` |
| pink | **`#d92a7c`** | mauve | `#cba6f7` |
| red | `#f38ba8` | maroon | `#eba0ac` |
| peach | `#fab387` | yellow | `#f9e2af` |
| green | `#a6e3a1` | teal | `#94e2d5` |
| sky | `#89dceb` | sapphire | `#74c7ec` |
| blue | `#89b4fa` | lavender | `#b4befe` |
| text | `#cdd6f4` | subtext1 | `#bac2de` |
| subtext0 | `#a6adc8` | overlay2 | `#9399b2` |
| overlay1 | `#7f849c` | overlay0 | `#6c7086` |
| surface2 | `#585b70` | surface1 | `#45475a` |
| surface0 | `#313244` | base | **`#000000`** |
| mantle | `#181825` | crust | `#11111b` |

Additional explicit colors:

| Use | Value |
|---|---|
| Markdown heading 1–4 foreground | `#4ec9c9` |
| Context-bottom separator foreground | `#fefefe` |
| Selected Git hunk / command-time background | `#d6ddf7` |

`base` is black rather than Catppuccin Mocha's standard `#1e1e2e`. `pink` is a vivid, saturated pink, `#d92a7c`, rather than the standard `#f5c2e7`. It is balanced to work both as text on the black `base` (WCAG contrast ratio about 4.6:1) and as a background behind white `#ffffff` text (about 4.6:1). This is close to the highest contrast any color can reach against both black and white. Against the slightly grey `text` color the contrast is lower, so prefer white or `base` text on a pink background.

## General appearance

- **Theme:** dark, Catppuccin Mocha accents on a black base.
- **Primary background:** transparent where the application supports it. Use `base` as the opaque fallback. Transparency is explicitly enabled in Neovim; individual elements may still specify an opaque background. A transparent main editor background shows the terminal's background rather than forcing black.
- **Primary foreground:** `text`.
- **Accent:** `pink` (`#d92a7c`). Use it for the target's single accent role, such as the primary highlight, active element, or brand color. It works both as text on `base` and as a background behind white or `base` text. This is a cross-application choice: Neovim itself uses pink only through Catppuccin defaults and Markdown quotes.
- **Surface:** use `mantle` (`#181825`, set explicitly in `lua/plugins/colorscheme.lua`) as the general surface color for panels and secondary background regions. The source uses `mantle` for the context region, code backgrounds, and Quarto prose.
- **Layering:** use `surface0` and `surface1` for highlighted areas such as the current line and selection, and `crust` for subdued background regions where the target supports equivalent roles.
- **Text styles:** preserve bold, italic, underline, strikethrough, and undercurl where supported. If a style is unavailable, retain the specified color and report the approximation.
- **Inactive windows:** the source enables Catppuccin's inactive-window dimming with `shade = "light"` and percentage `0.5`. Apply an equivalent only if the target provides one; do not assume this parameter means a portable 50% opacity.

## Editor and interface roles

| Role | Foreground | Background | Style |
|---|---|---|---|
| Current line | inherited | `surface0` | |
| Current line number | `text` | inherited | |
| Other line numbers | `surface1` | inherited | |
| Color column | inherited | `crust` | |
| Selection | inherited | `surface1` | |
| Current search match | inherited | `yellow` | |
| Yank/copy flash | `base` | `yellow` | |
| Substitution preview | `base` | `yellow` | |
| Jump target / surround highlight (pink background) | `base` | `pink` | |
| Floating panel | inherited | `base` | |
| Completion menu, command-line popup | `text` | `base` | |
| Lavender floating border | `lavender` | inherited | |
| Yellow floating border | `yellow` | inherited | |
| Context region | inherited | `mantle` | |
| Context line number | `surface1` | inherited | |
| Context-bottom separator | `#fefefe` | inherited | double underline |
| Definition highlight | inherited | `surface1` | |
| Reference under cursor | inherited | transparent | underline |
| Definition usage highlight | inherited | transparent | no underline |

“Inherited” means the source does not explicitly set that attribute for the role. Preserve the target's suitable default rather than treating it as a request to clear the attribute.

## Syntax and diagnostics

The table lists explicit customizations. Other syntax colors come from Catppuccin Mocha defaults.

| Role | Foreground | Style |
|---|---|---|
| Comments | `overlay2` | italic |
| Functions | Catppuccin default | bold |
| Booleans and constants | `text` | bold |
| Numbers | `text` | |
| Operators | `yellow` | |
| Parameters | `peach` | italic |
| Error virtual text | `maroon` | italic |
| Hint, warning and informational virtual text | Catppuccin default | italic |
| Misspelling | inherited | maroon undercurl |
| Capitalization error | inherited | yellow undercurl |

The source enables diagnostic underlines for errors; hint, warning, and informational underline styles are empty. It also enables an inlay-hint background with Catppuccin's `0.6` darkening setting. Treat that setting as implementation-specific rather than a universal color formula.

## Markdown and prose

| Role | Foreground | Background | Style |
|---|---|---|---|
| Heading 1 | `#4ec9c9` | inherited | bold, underline |
| Heading 2 | `#4ec9c9` | inherited | bold, underline |
| Heading 3 | `#4ec9c9` | inherited | bold |
| Heading 4 | `#4ec9c9` | inherited | |
| Heading 5 | `text` | inherited | bold |
| Heading 6 | `text` | inherited | |
| Strong text | `red` | inherited | bold |
| Emphasis | `rosewater` | inherited | italic |
| Strikethrough | `text` | inherited | strikethrough |
| Quote | `pink` | inherited | |
| Links, labels, URLs | `blue` | inherited | italic, underline |
| Inline and block code | `blue` | `mantle` | |

Headings have no background of their own, so they show the transparent (or `base`) document background. Headings 1–4 share one color and differ only in style. Heading 1 deliberately matches heading 2: it appears once, at the top, so its position identifies it. If the target cannot style heading levels separately, use `#4ec9c9` bold for all of them.

## Git and document-specific roles

Apply these when the target exposes comparable concepts.

| Role | Foreground | Background |
|---|---|---|
| Added lines (diff) | inherited | `#324430` |
| Deleted lines (diff) | inherited | `#492a32` |
| Changed lines (diff) | inherited | `#151b26` |
| Changed text within a line (diff) | inherited | `#3e5171` |
| Unstaged changes | `red` | inherited |
| Untracked files | `sky` | inherited |
| Modified change indicator | `red` | inherited |
| File path | `blue` | inherited |
| Diff header | `yellow` | `base` |
| Highlighted diff context | inherited | `base` |
| Highlighted hunk header | `base` | `#d6ddf7` |
| Active Git item | `base` | `subtext1` |
| Git graph author | `text` | inherited |
| Git command time | `base` | `#d6ddf7` |
| Quarto prose/Markdown (`.qmd` only) | inherited | `mantle` |
| Quarto R/Python code-cell content (`.qmd` only) | inherited | `base` |
| Quarto green fence | `base` | `green` |
| Quarto red fence | `base` | `red` |

The source derives the four diff backgrounds by blending a palette color into the black `base`: `green` at 30%, `red` at 30%, `blue` at 15%, and `blue` at 45%. The table gives the resulting values. Catppuccin's default diff colors are tuned for its grey-blue `#1e1e2e` background, so these stronger values keep diffs visible on black.

In `.qmd` buffers, Markdown headings also take the window-local `mantle` prose background. R/Python chunk contents use black (`base`), preserve syntax foregrounds, and retain green/red opening/closing fences. Other filetypes retain the general Markdown rules above.

## Boundaries

- The Neovim file enables several plugin integrations but does not explicitly define every color they use. Use Catppuccin Mocha defaults for equivalent unspecified roles, not invented mappings presented as source facts.
- Terminal colors are enabled in Neovim, but the configuration does not specify an independent ANSI color mapping. Resolve one from the target's Catppuccin Mocha implementation when needed.
- The source's transparent background means the final appearance depends on the underlying window or compositor. An opaque black fallback is an adaptation, not an exact reproduction of transparency.
