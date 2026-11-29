## Why

In forced colors mode, the browser replaces the color picker's swatch backgrounds with system colors. The different choices become hard to distinguish, especially the transparent swatch. This addresses the palette portion of #8088.

## What changed

- Preserve the actual swatch colors only when `forced-colors` is active.
- Give swatches a system-color border, and show the transparent option with a high-contrast diagonal mark.
- Keep the selected swatch and focus indicator visible with system highlight colors.

## Demo

Dark forced colors:

![Excalidraw color palette in dark forced colors mode](https://raw.githubusercontent.com/DaviMattoso/excalidraw/notes-forced-colors-palette/docs/forced-colors-dark.png)

Light forced colors:

![Excalidraw color palette in light forced colors mode](https://raw.githubusercontent.com/DaviMattoso/excalidraw/notes-forced-colors-palette/docs/forced-colors-light.png)

Captured in Chromium using Playwright's forced colors emulation. These are browser emulations, not Windows Night sky screenshots.

## Verification

- Sass compilation and Prettier check passed.
- In Chromium, checked the color swatches, transparent option, and selected state in both light and dark forced colors. The normal color scheme was also checked.
