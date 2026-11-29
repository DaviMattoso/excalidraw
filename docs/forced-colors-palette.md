# Color palette in forced colors mode

The proposed fix for [Excalidraw issue #8088](https://github.com/excalidraw/excalidraw/issues/8088) keeps the palette's actual swatch colors when the browser uses forced colors. A system-color border separates each swatch, and the transparent option uses a high-contrast diagonal mark. The selected color has a visible outline.

These screenshots were taken in Chromium with Playwright's `forcedColors: "active"` setting and a light system color scheme. The first reproduces the original behavior by disabling the new forced-colors rule in the browser; the second shows the fix.

Before: the system replaces the palette colors, leaving the swatches indistinguishable.

![Color swatches before the fix in forced colors mode](./forced-colors-before.png)

After: the colors remain visible and transparency has a distinct diagonal mark.

![Color swatches after the fix in forced colors mode](./forced-colors-after.png)

Full editor after the fix, with a selected rectangle and the corrected palette visible:

![Full Excalidraw editor in light forced colors mode](./forced-colors-light.png)

This change only targets the palette. Other UI elements may still need separate forced-colors improvements. Chromium emulation is not the same as a Windows Night sky installation.

The code is on the [`fix/forced-colors-palette` branch](https://github.com/DaviMattoso/excalidraw/tree/fix/forced-colors-palette).
