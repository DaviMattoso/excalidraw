# Color palette in forced colors mode

The proposed fix for [Excalidraw issue #8088](https://github.com/excalidraw/excalidraw/issues/8088) keeps the palette's actual swatch colors when the browser uses forced colors. A system-color border separates each swatch, and the transparent option uses a high-contrast diagonal mark. The selected color has a visible outline.

These screenshots were taken in Chromium with Playwright's `forcedColors: "active"` setting. The second also uses `colorScheme: "dark"`. They demonstrate the browser's forced colors behavior; they are not captures from a Windows Night sky installation.

![Excalidraw palette in light forced colors mode](./forced-colors-light.png)

![Excalidraw palette in dark forced colors mode](./forced-colors-dark.png)

The code is on the [`fix/forced-colors-palette` branch](https://github.com/DaviMattoso/excalidraw/tree/fix/forced-colors-palette).
