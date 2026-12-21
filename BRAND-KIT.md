# Brand Kit: image-password

Part of the Glass Finch family. The house brand lives in the [King Maki Lisk hub](https://github.com/makijurowski/KingMakiLisk/blob/main/BRAND-KIT.md); this file is the skin for this repo.

## Mood

Editor-at-night. The default theme runs **Monokai**, the colour scheme of a thousand late-night coding sessions, because a knowledge gate themed like a text editor is a small joke that the right people get. The deck is Yu-Gi-Oh, so the whole thing reads as "a hacker who also played a children's card game," which is the correct energy.

## Colour (the default theme)

From `src/config/collection-configs.ts`. Swap these when you build a new theme; do not hardcode them anywhere else.

| Token | Hex | Role |
| --- | --- | --- |
| Monokai purple | `#ae81ff` | primary |
| Monokai red | `#f92672` | secondary |
| Monokai yellow | `#e6db74` | accent |
| Background | `#272822` → `#3e3d32` | the editor gradient |

## Type

System font stack. This app is a gate, not a magazine, so it uses whatever the device ships and loads nothing extra. Keep it that way: a fast door beats a pretty one.

## Theming is the brand

The real identity of this project is that it has no fixed identity. The colours, the images and every word live in JSON and asset folders, not in the code. A memorial theme should feel nothing like the Yu-Gi-Oh theme, and that is the point. When you make a theme, give it a whole coherent look: palette, images, copy. Half a theme looks worse than the default.

## Don't

- Don't bake theme colours or theme words into components. They live in config. [CODE-STYLE.md](CODE-STYLE.md) means it.
- Don't ship a theme with copyrighted images as if they were yours. The shipped Yu-Gi-Oh art is Konami's, used as demo challenge content, and labelled as such.
