# Assets: what Toghen does not make

*Pinned to `@toghen/figma` 0.3.3 and FigCraft 0.21.0. Read this when fonts, icons or images are asked for or missing.*

| Asset | Toghen does | The pipeline must |
|---|---|---|
| Fonts in CSS | Writes `font-family` stacks | Write `@font-face`, or embed fonts, in the design system's own build |
| Fonts in Figma and FigCraft | A text style takes the first family in the stack that the target lists with the style asked for. The plan says what it passed over. A style none of whose families loads is skipped | Install the faces where Figma runs. In FigCraft, check `text.fonts {family}` |
| Icon fonts | Nothing in CSS. In Figma, an icon can be a `TEXT` layer holding the icon's character, with a text style in the icon face. That is not exercised yet (`ui/decisions.md`, *The icon font's cost*) | Write the glyph rules and embed the font in its own build. Install the face where Figma opens the file |
| Vector icons, SVG | No vector layer kind exists (`FRAME`, `SLOT`, `TEXT`, `INSTANCE`, `LINE` only) | Make each icon a component in the file first, then reference it: `INSTANCE Mark component=Icon`. Figma: another tool or a person. FigCraft: `file.import {path}` turns an SVG into a frame named after its file, then `component.create`, then `node.set {id, name}` with the name the component files use |
| Raster images | Not supported; an image `background` is skipped into the notes | Place them outside Toghen. FigCraft: `image.place {path, parent, mode}` |

A component **set** that Toghen did not make, with the name of a component file, blocks that file. Name outside icons differently from your component files.

In Figma, any component with text also needs Inter Regular (unverified for FigCraft). Headless, FigCraft uses the machine's fonts, or, with `FIGCRAFT_NO_SYSTEM_FONTS=1`, its own only, so system-font styles fall back or are skipped.
