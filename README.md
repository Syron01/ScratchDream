```
        .   *   .
           /^\
          / | \
         |  .  |
         |     |
        /|     |\
       / |     | \
      |  |     |  |
       \_|     |_/
         |  |  |
         |/   \|
         `~   ~`
        .   *   .
```

# ScratchDream

Scratch's costume editor is fine for putting a hat on a cat. It falls apart the
moment you draw something on purpose: no pixel grid, no masks, no blend modes,
a layer list you can't see, and a pivot point you set by hand on every single
frame.

ScratchDream adds the drawing half. It doesn't replace the editor. Same canvas,
same panels, same undo stack, same `.sb3`. The buttons borrow the editor's own
colours, so on a custom TurboWarp theme they recolour themselves. No hardcoded
colour anywhere.

![ScratchDream](docs/assets/banner.png)

## Install

1. Open `chrome://extensions`.
2. Turn on Developer mode.
3. Click **Load unpacked** and pick the `extension/` folder.
4. Reload the editor tab (`F5`). Open Costumes.

Chrome, Edge, Brave, Opera. Not Firefox: it needs `MAIN`-world content scripts
and `declarativeNetRequest`.

## What you get

- **Pixel art editor.** A real pixel grid with 1:1 and 2:2 sizing picked from the
  thinnest stroke in your art. Compound paths per colour, so a flat fill becomes
  a few tall rectangles instead of one path per pixel.
- **Vector tools.** 31 shapes, masks, blend modes, and a layer list you can
  actually see and reorder.
- **Animation anchors.** It rasterises every costume, takes the alpha-weighted
  centre, subtracts the pivot, and prints the jump in pixels. `Alt+D`, pick a
  plan, apply. Only the rotation centre is written. The walk cycle stops
  trembling.
- **Plan board.** Notes and folders in `localStorage`, never written into the
  project file.
- **One-click Optimize.** Shrinks the project without touching behaviour or
  visual quality: vector SVG cleanup with pixel-identical raster checks, bitmap
  recompression, WAV to MP3, dead code and unused declarations removed, sprite
  folders derived from names. One click of Undo puts every byte back.
- **Site panels.** The home page, forums, Explore, profile grid and comment box
  get rewritten too.

## What it doesn't do

- It doesn't replace Scratch or TurboWarp. It's a costume editor upgrade, not a
  new editor.
- It doesn't send anything anywhere as part of drawing. Your artwork never
  leaves the browser. (Site panels do call Scratch's own API, fonts and one
  forum search host; details in the privacy section of the original README.)
- It doesn't work on Firefox.
- It has no account, no analytics, no background worker, no AI keys. Two
  permissions: `storage` and `declarativeNetRequest`.

## Keys

`Alt+P` `Alt+D` `Alt+M` `Alt+B` `Alt+J` `Alt+X`, `[` and `]` for the nib, `Esc`
backs out of the panel then the tool. Nothing is grabbed while you're typing in
a field.

## License

MIT. Scratch, TurboWarp and PenguinMod don't endorse this and get nothing from
it.
