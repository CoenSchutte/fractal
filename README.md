# Fractal

A tiling window manager for macOS. Your windows sit in tiles that never overlap, split as deep as you like, and you can zoom into any part of the layout.

![New windows split the focused tile; a window too small for its tile shows as a picture; the view zooms in and back out](https://fractalwm.app/demo.svg)

Website: [fractalwm.app](https://fractalwm.app/)

Needs a Mac with Apple silicon and macOS 14 or later.

## Install

1. Download `Fractal-<version>.zip` from the [latest release](https://github.com/CoenSchutte/fractal/releases/latest), unzip it and move Fractal to Applications.
2. Open it. The first time, macOS says it can't verify the app: open System Settings › Privacy & Security and click **Open Anyway**.
3. Paste your license key when Fractal asks for it.
4. The welcome window asks for **Accessibility** (required, to move windows) and **Screen Recording** (optional, for pictures of windows in small tiles), and points out other window tools that would get in the way. Click **Start with the Tour** to see everything in about two minutes.

Fractal updates itself: it checks every hour, or use **Check for Updates…** in its menu.

If you use Rectangle or a similar tool, quit it: it uses the same shortcuts and moves windows too.

## Use

New windows split the focused tile in half. Closing a window gives its space back.

| Shortcut | What it does |
|---|---|
| ⌃⌥ = / ⌃⌥ − | Zoom in toward the focused window / back out |
| ⌃⌥ ↩ | Show the focused window alone |
| ⌃⌥ ⌫ | Show everything |
| ⌃⌥ arrows | Move the focused window into the next tile |
| ⌃⌥⇧ arrows | Move the focus to the next window |
| ⌃⌘ arrows | Dock the focused window into the next tile, splitting it the other way: windows side by side stack, stacked ones go side by side, on the side of the arrow |
| ⌃⌥⇧ = / ⌃⌥⇧ − | Grow / shrink the focused window's tile |
| ⌃⌥ F | Fit: the focused window's tile takes the smallest size its app allows, so a picture tile becomes the window |
| ⌃⌥ Space | Find a window by its title or app and go to it; saved layouts and commands are found there too |
| ⌃⌥ [ / ⌃⌥ ] | Back to the window focused before / forward again |
| ⌃⌥ Z | Undo the last change to the layout or the zoom |
| ⌃⌥⇧ A | Arrange all windows afresh |
| ⌃⌥ P | Pause Fractal, and resume it with the same layout |
| ⌃⌥ S | Save the layout under a name |
| ⌃⌥ 1 to 9 | Put back a saved layout |
| ⌃⌥ pinch or scroll | Zoom in toward the window under the pointer, or out |
| ⌘⇧ drag | Draw a box over windows to zoom to them |

With the mouse:

- Drag a window by its title bar onto another tile to swap them, or near a tile's edge to split that tile.
- Drag the border between two windows to resize both.
- A tile too small for its window shows a picture of it. Double-click it to go to the window; hover it for a × to close it.
- Click a picture tile to pick its window: ⌃⌥= zooms toward it, and ⌘M, ⌘W and ⌘Q work on it.
- Bringing a window forward (Cmd-Tab, the Dock) takes you to it. Maximizing a window shows it alone.

Saved layouts are under **Layouts** in the menu, and each has a link, `fractal://layout/<name>`. A window of the layout that was closed since is matched to an open window of the same app, by title first.

A window alone in view fills the screen, without the gap around it.

With more than one display, each display (and each of its desktops) has a layout of its own. ⌃⌥ arrows past the edge of a display move the window to the display on that side, beside the nearest tile there; ⌃⌥⇧ arrows move the focus across the same way. Drag a window onto a tile on another display to swap or split there, or onto an empty display to fill it. Unplug a display and its windows move to the others; plug it back in and they return to their places.

After each zoom, a small map of the whole layout shows for a moment with the view outlined.

Change shortcuts under **Shortcuts and Links…** in the menu. Each command also has a `fractal://` link (for example `fractal://zoom-in`) for Raycast, Alfred, Shortcuts or scripts. **Settings…** has the gap between tiles, animations, the map, open at login and apps to leave alone.

If Fractal ever quits unexpectedly, the windows it had moved out of view are put back on screen. If its Accessibility access is switched off, it pauses until the access is back.

Something wrong? **Report a Problem…** in the menu puts Fractal's log and recent recordings (window titles replaced) in a zip on your Desktop and opens a GitHub issue to attach it to.

## Uninstall

Quit Fractal, delete it from Applications, and if you like remove its data:

```
rm -rf ~/Library/Preferences/dev.fractalwm.Fractal.plist ~/Library/"Application Support"/Fractal ~/Library/Logs/Fractal ~/Library/Caches/Fractal
```

Then remove it from Accessibility and Screen Recording in System Settings › Privacy & Security.

