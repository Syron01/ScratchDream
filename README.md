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

A Chrome extension that adds the missing drawing half to the Scratch, TurboWarp and PenguinMod costume editor. Same canvas, same undo stack, same `.sb3` file. Nothing is replaced.

## Install

1. Open `chrome://extensions`.
2. Turn on Developer mode.
3. Click **Load unpacked** and pick the `extension/` folder.
4. Reload the editor tab. Open Costumes.

Chrome, Edge, Brave, Opera. Not Firefox.

## What you get

- Pixel art editor with a real grid, compound paths per colour.
- 31 vector shapes, masks, blend modes, a visible layer list.
- Animation anchors: measures each frame's alpha-weighted centre and writes only the rotation centre. Walk cycles stop trembling.
- Plan board: notes and folders in localStorage, never written into the project.
- One-click Optimize: shrinks the project file without touching behaviour. One click of Undo puts every byte back.

## What it doesn't do

- No account, no analytics, no AI keys. Two permissions: `storage` and `declarativeNetRequest`.
- Artwork never leaves the browser.
- Doesn't work on Firefox.

## License

MIT. Scratch, TurboWarp and PenguinMod don't endorse this project.
