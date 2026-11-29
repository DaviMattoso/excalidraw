## Why

In forced colors mode, the browser replaces the color picker's swatch backgrounds with system colors. The different choices become hard to distinguish, especially the transparent swatch. This addresses the palette portion of #8088.

## What changed

- Preserve the actual swatch colors only when `forced-colors` is active.
- Give swatches a system-color border, and show the transparent option with a high-contrast diagonal mark.
- Keep the selected swatch and focus indicator visible with system highlight colors.

## Demo

Before: forced colors replaces the swatch backgrounds, making the choices hard to distinguish.

![Color swatches before the fix in forced colors mode](https://raw.githubusercontent.com/DaviMattoso/excalidraw/notes-forced-colors-palette/docs/forced-colors-before.png)

After: the colors and transparent option are visible.

![Color swatches after the fix in forced colors mode](https://raw.githubusercontent.com/DaviMattoso/excalidraw/notes-forced-colors-palette/docs/forced-colors-after.png)

Full editor after the fix, with a selected rectangle and the corrected palette visible:

![Full Excalidraw editor in light forced colors mode with visible color swatches](https://raw.githubusercontent.com/DaviMattoso/excalidraw/notes-forced-colors-palette/docs/forced-colors-light.png)

Captured in Chromium using Playwright's forced colors emulation with a light system color scheme. The before capture disables this PR's forced-colors rule to reproduce the original behavior. This PR targets the palette only; other UI elements may need separate forced-colors improvements.

## Verification

- Sass compilation and Prettier check passed.
- In Chromium, checked the color swatches, transparent option, and selected state in both light and dark forced colors. The normal color scheme was also checked.
