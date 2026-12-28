# Zen Workspace Rail

A Discord/Slack-style vertical workspace switcher for [Zen Browser](https://zen-browser.app).

Pins every workspace (Space) icon to a permanent rail on the left edge of the window, with a sliding active indicator and hover labels. Handles compact mode gracefully and gets out of the way in Little Zen popup windows.

![Preview](screenshots/preview.png)

## Features

- **All workspace icons always visible** — no more "dots for inactive, icon only for active". Every workspace shows its emoji at all times.
- **Discord-style pills** — circles that morph to squircles on hover and when active, with a sliding white indicator bar on the active workspace.
- **Hover labels** — the workspace name appears to the right on hover.
- **Workspace-tinted background** — the rail picks up the current workspace's accent colour at adjustable opacity.
- **Compact mode aware** — in compact mode, the rail slides off-screen with the sidebar and reveals alongside it when you hover the left edge. Never blocks the compact-mode toggle button.
- **Little Zen safe** — automatically hides in Little Zen popup windows (added in Zen 1.25b) and any other minimal-chrome window. No empty rail sitting there with nothing in it.
- **macOS-aware** — leaves the native traffic-light buttons where they belong, with correct top padding for the first workspace icon to clear them.
- **Fully configurable** — rail width, icon size, corner radius, animation timing, indicator colour and more, all exposed in Zen's Mod settings.

## Install

### From the Zen Mods marketplace (recommended, once listed)

Open Zen → Settings → Zen Mods → search for "Workspace Rail" → Install.

### From GitHub (manual)

1. Clone this repo somewhere
2. Zen → Settings → Zen Mods → "+" → Install from local folder → select this repo
3. Reload

### As a plain userChrome.css (no mod system)

If you'd rather skip the mod system entirely, copy `chrome.css` into your profile's `chrome/` folder as `userChrome.css`:

```
~/Library/Application Support/zen/Profiles/<your-profile>/chrome/userChrome.css
```

Then set `toolkit.legacyUserProfileCustomizations.stylesheets` to `true` in `about:config` and restart. You lose the preferences UI but get the defaults baked in.

## Configuration

All settings are exposed in Zen → Settings → Zen Mods → Workspace Rail.

| Setting | Default | What it does |
| --- | --- | --- |
| Rail width | `56px` | Total column width |
| Icon size | `40px` | Diameter of each workspace pill |
| Emoji font size | `22px` | Size of the emoji inside each pill |
| Gap between icons | `8px` | Vertical spacing |
| Idle corner radius | `50%` | `50%` = circle, lower = squircle |
| Active corner radius | `14px` | Shape when hovered or active |
| Indicator bar colour | `#ffffff` | Left-edge bar on the active workspace |
| macOS top padding | `40px` | Clearance below traffic-light buttons |
| Windows/Linux top padding | `8px` | Clearance above the first icon |
| Background opacity | `60` | 0 = transparent, 100 = solid workspace colour |
| Animation duration | `200ms` | Hover and compact-mode transitions |

## Compatibility

- **Tested**: Zen 1.19.13b through 1.28b, macOS
- **Should work**: all platforms, Zen 1.19+
- **Known-safe-but-untested**: Windows, Linux

If Zen ships a release that renames the `#zen-workspaces-button` ID or the `zen-workspace-id` attribute, this mod will stop working until updated. Open an issue.

## Troubleshooting

**Icons show as dots instead of emojis** — Zen is applying `transform: scale(0)` to inactive workspace icons. Section 3 of `chrome.css` should be overriding this; if a future Zen release changes the selector, inspect a dot in the Browser Toolbox (`Cmd+Opt+Shift+I` on macOS) and look for which rule is scaling it to zero. [File an issue](https://github.com/joeds13/zen-workspace-rail/issues) with the rule.

**Rail appears in Little Zen popups** — The popup detection uses several heuristics (`chromehidden`, `windowtype`, and a `:has()` check for an empty workspace list). If a specific popup type slips through, inspect `#main-window` in the Browser Toolbox and tell me what attributes it has.

**Compact mode sidebar overlaps the rail** — Zen's compact-mode reveal attribute name may have changed. The CSS tries `zen-has-hover`, `zen-user-show`, `flash`, and bare `:hover`. If none fire, inspect `#navigator-toolbox` while compact mode is revealing and check which attribute flips to `true`.

**Indicator bar misaligned on the active workspace** — Likely a transform-origin issue with a non-default icon size. Try setting icon size back to `40px` or adjust the bar height via custom CSS.

## Why this exists

Zen's default workspace switcher sits at the bottom of the sidebar and collapses inactive workspaces to small dots once you have more than a few. If you've used Discord, Slack, or Arc, you probably want a persistent vertical rail of all your workspaces, always visible, one click away. This mod does exactly that.

## Development

The whole thing is one CSS file (`chrome.css`) plus a Zen mod manifest (`theme.json` + `preferences.json`). No JavaScript, no build step.

To iterate locally:
1. Install the mod via "Install from local folder"
2. Enable `devtools.chrome.enabled` and `devtools.debugger.remote-enabled` in `about:config`
3. Open Browser Toolbox (`Cmd+Opt+Shift+I` on macOS)
4. Edit `chrome.css` directly — Zen hot-reloads mod CSS

## Licence

MIT. See [LICENSE](LICENSE).

## Credits

Built iteratively with a lot of back-and-forth DOM inspection. Thanks to the Zen team for a hackable browser and to everyone whose mod repos I read to figure out the manifest format.
