# Workspace Rail

A Discord/Slack-style rail for switching spaces (workspaces) in [Zen Browser](https://zen-browser.app).

![Workspace Rail in Zen](https://raw.githubusercontent.com/joeds13/zen-workspace-rail/main/image.png)

- Shows every space's icon all the time, instead of shrinking them to dots.
- Matches the colour of the current space.
- In compact mode, hides and slides out with the sidebar.
- Stays out of the way in Little Zen, popups, private windows and windows with only one space.

It restyles Zen's own space switcher, so new spaces, icon changes and right-click menus work as usual.

## Install

Workspace Rail isn't in the Zen Mods store. Zen has [paused new mods](https://github.com/zen-browser/theme-store/issues/928) and archived the repository used to submit them, and it can't install mods from a URL or folder. Install it as a `userChrome.css` file instead:

1. In `about:config`, set `toolkit.legacyUserProfileCustomizations.stylesheets` to `true`.
2. In `about:support`, find **Profile Folder** and open it.
3. Create a folder there called `chrome`, if there isn't one.
4. Download [`chrome.css`](https://raw.githubusercontent.com/joeds13/zen-workspace-rail/main/chrome.css) into it.
   - If you don't have a `userChrome.css`, rename the file to `userChrome.css`.
   - If you do, keep the name `chrome.css` and add `@import "chrome.css";` as the first line of your `userChrome.css`.
5. Restart Zen.

To update, replace the file and restart. To uninstall, delete it (and the `@import` line) and restart.

## Settings

To change a setting, add a block like this to the end of `userChrome.css`, with only the lines you want:

```css
:root {
  --mod-workspace-rail-width: 64px;
  --mod-workspace-rail-indicator-color: white;
}
```

| Variable | Default | What it sets |
| --- | --- | --- |
| `--mod-workspace-rail-width` | `56px` | Width of the rail |
| `--mod-workspace-rail-icon-size` | `40px` | Size of each button |
| `--mod-workspace-rail-emoji-size` | `22px` | Size of the icon inside the button |
| `--mod-workspace-rail-gap` | `8px` | Space between buttons |
| `--mod-workspace-rail-indicator-color` | `currentColor` | Bar beside the current space |
| `--mod-workspace-rail-background` | `transparent` | Rail background; transparent matches the space |

## Compatibility

Tested on Zen 1.28b on macOS and Linux. Windows is untested. Older versions of Zen may not work.

Zen's internal layout changes between releases, so an update can break the rail. If that happens, please [open an issue](https://github.com/joeds13/zen-workspace-rail/issues) with your Zen version and a screenshot.

## Known issues

- **Dragging a space sideways moves it to the end of the list.** Zen expects a horizontal strip when the sidebar is expanded, so dragging up or down does nothing. To reorder spaces by dragging, collapse the sidebar to icons first.
- With tabs on the right, the rail stays on the left, except in compact mode, where it joins the sidebar.

## Development

There's no build step. `chrome.css` is the whole mod; `preferences.json` and `theme.json` are metadata for mod stores.

To edit it live, set `devtools.chrome.enabled` and `devtools.debugger.remote-enabled` to `true` in `about:config`, open the Browser Toolbox (`Cmd+Opt+Shift+I` on macOS, `Ctrl+Alt+Shift+I` elsewhere), and use the Style Editor.

## Licence

[MIT](https://github.com/joeds13/zen-workspace-rail/blob/main/LICENSE)
