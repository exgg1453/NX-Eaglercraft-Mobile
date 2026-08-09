# NX Eaglercraft Mobile

EaglercraftX 1.21.11 WASM-GC offline single file client, rebuilt for mobile browsers.

Client version: u1-beta (Minecraft 1.21.11)

## Play

https://exgg1453.github.io/NX-Eaglercraft-Mobile/

## Launch parameters

| Parameter | Effect |
| --- | --- |
| `?epw=URL` | Load a different EPW client build from a URL |
| `?webgl1=1` | Force WebGL 1.0 context for older devices |
| `?singlethread=1` | Run the client in single thread mode |

A different EPW build can also be loaded from local storage using the file picker on the launch screen.

## Mobile changes

- Canvas `touch-action` forced to `none` so the browser cannot steal touch gestures
- Pull to refresh, double tap zoom, pinch zoom, long press selection and callout disabled
- Viewport rebuilt with `viewport-fit=cover`, dynamic viewport height and safe area insets
- Fullscreen request, landscape orientation lock and Screen Wake Lock on the launch gesture
- Launch countdown replaced with a launch screen that reports WebGL level, memory and core count
- WebGL 1.0 mode and single thread mode selectable before launch
- Floating control bar for fullscreen, orientation lock and reload
- Portrait warning overlay and an early error banner

## On screen controls

The client ships with a customizable touch control layer. A gear button at the top of the screen opens the settings sheet.

- Show, hide, resize and fade the whole control layer
- Edit mode: drag any control to move it, tap it to open its editor
- Assign a key from the preset list, capture a key from a physical keyboard, or bind a mouse button
- Lock mode makes a control behave as a toggle instead of a hold button
- Add unlimited new controls, delete any control, or restore the default layout
- Analog stick control that maps to W A S D with multi touch support

The layout is stored in `localStorage` so it survives reloads.
