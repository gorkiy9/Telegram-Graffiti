# Graffiti: a spray can for stickers

Stickers drawn with a finger look like a pen sketch: even lines, hard edges. Graffiti adds a **spray can** to the
drawing tools of Telegram's sticker editor. It paints like real spray paint: a soft, dusty edge, overspray around the
stroke, and paint that runs down in drips where you hold the can still. The result is sent as an ordinary sticker, so
nothing changes for the recipient.

▶️ [Watch the demo](demo.mp4) (0:29, loops)

![Spraying a paper plane with drips, the sticker preview, and the sticker in the chat](screenshots/preview.png)

## Demo

One take on the offline demo build. Leo asks for a tag for the crew. In the sticker panel, **Create Sticker** →
**•••** → **Create** opens an empty canvas, and the spray can is picked in the drawing tools. A paper plane is sprayed
roughly: blue fill first, then a white outline. Wherever the can pauses, paint runs down in drips while the drawing
goes on. **Done** → **Send Sticker**, and Leo answers "daaaaaaamn" 😱.

## What it does

### 1. The spray can

- A new tool in the editor's tool row, next to the pen, marker, neon and eraser. It looks like a real can (black
  body, metal collar, coloured cone shoulder, white nozzle) and is about twice as wide as the other tools, so the row
  lays tools out by their own widths.
- Colour and size come from the drawing tools' own colour picker and size slider.
- Only in the sticker editor: photo and story editing keep their tools as they are.

### 2. How the paint behaves

- Each stroke is made of soft round puffs plus fine droplets (overspray) scattered around them.
- Paint builds up where the can lingers. Once a spot has collected enough paint, a drip starts running down from it,
  thin and uneven, with a round drop at the end. Drips keep running for about a second after the finger lifts.
- What you see while drawing is exactly what ends up in the sticker: every puff, droplet and drip is recorded and
  replayed when the drawing is committed.

### 3. Sending

- A sticker drawn from scratch is sent cut to its paint (512 px on the longer side), not in the rounded square frame,
  so drips and overspray are not clipped. Stickers made from a photo keep the frame.
- Send no longer waits on WebP encoding: the sticker and its thumbnail are encoded in parallel with faster methods,
  so the editor closes right away.

## How it works

- **Built from the client.** The tool is a new `DrawingElement` (`SprayTool` in `DrawingUI/Sources/DrawingSprayTool.swift`)
  next to the existing pen tools, driven by `DrawingView` and shown in `ToolsComponent` with its own assets
  (`Media Editor/ToolSpray`, `ToolSprayTip`, `ToolSprayShadow`). Colours, sizes and the tool row follow the editor's
  existing state (`DrawingToolState`, key `spray`), so saved tool settings migrate automatically.
- **Pure client feature.** The sticker is a regular image sticker, uploaded and sent through the existing
  `uploadSticker` / sticker-set methods. No new API is needed.
- **Faster send.** `WebPBinding` gets `convert(toWebP:quality:method:)`; the old call keeps method 6, the sticker
  editor uses method 4 for the sticker and 2 for the thumbnail, in parallel.
- **The demo build.** The demo is recorded on a separate offline build, so no real data can reach it. It is on only
  when the bundle id contains `GraffitiDemo` (`isGraffitiDemoBuild`): the app signs in to a local account without a
  server, points all data centres at a closed local port, and fills the chats from
  `TelegramUI/Sources/GraffitiDemo.swift`. Uploading, favourites and sticker sets are kept on the device in this
  build. Launching with `-GraffitiDemoReset YES` restores the chats; Leo's next message arrives on
  `xcrun simctl spawn <device> notifyutil -p org.graffiti.demo.incoming`, so a take controls when. A regular build
  never enables any of this.

## Applying the change

`changes.patch` is the difference from the official Telegram-iOS master at commit `24638bc69b` (Telegram 13.2). From a
checkout of that commit (24 files, +1 429 −30):

```
git apply --check changes.patch
git apply changes.patch
```

Key files: `submodules/DrawingUI/Sources/DrawingSprayTool.swift` (the spray engine), `DrawingView.swift`,
`DrawingScreen.swift`, `ToolsComponent.swift` and `DrawingGesture.swift` in `submodules/DrawingUI/Sources/` (the tool
in the editor), `MediaEditorScreen.swift` (sticker mode, cropping to the paint, faster send) and
`submodules/WebPBinding/` (WebP methods).

## Limitations

- Drips always run straight down the canvas.
- The spray can is only in the sticker editor.
