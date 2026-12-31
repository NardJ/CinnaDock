# CinnaDock

A standalone, macOS-style dock for **Linux Mint Cinnamon on X11**. Pin your
favorite apps, hover to see their open windows and click a preview to switch
directly to that window, even on another workspace.

![CinnaDock with Calculator magnified, running indicators and a three-window badge](docs/screenshots/dock-standard.png)

[Install or update](#install-or-update) · [Using the dock](#using-the-dock) · [Icon styles](#icon-styles) · [Visibility](#visibility) · [Troubleshooting](#troubleshooting)

**New in v73.0** — Auto-hide now uses a timed slide in both directions.
The dock can reverse smoothly from its current position when you return
to the screen edge. [Read the release notes](RELEASE_NOTES.md).

## Install or update

CinnaDock uses Cinnamon's window manager and requires an **X11** session.
Run `echo "$XDG_SESSION_TYPE"` in a terminal to check for `x11`.

1. Clone the repository or download and extract the ZIP.
2. Open a terminal in the folder containing `install.sh`.
3. Run these commands as your normal user.

```bash
bash install.sh
~/.local/bin/cinnadock --version
```

The version command should print `CinnaDock 73.0`. The installer starts the
dock immediately and enables it at login. It uses the system Python 3, GTK 3,
PyGObject and Cairo bindings. It installs no system or Python packages.

**Updating** works the same way. The installer checks that the new code loads
before stopping the previous version. Your pinned apps, settings and custom
icons are kept. If you previously used Adaptive tonal, the dock switches to
Colorize with your chosen color. Symbolic line art remains available.

## Using the dock

| To… | Do this |
| --- | --- |
| Launch, restore or focus an app | Click its icon. Clicking the active app again minimizes its focused window. |
| Pick a specific window | Hover over the icon, move to the highlighted preview you want and click it. |
| Manage windows | Right-click the app for window and workspace actions. Available actions depend on the app and its windows. |
| Pin or unpin an app | Right-click the icon and choose **Keep in Dock** or **Remove from Dock**. |
| Add or reorder launchers | Right-click the dock background. Choose **Add Application…** to add a launcher or enable **Edit Dock** to drag pinned icons into place. |
| Open settings | Right-click the dock background and choose **Dock Settings…**. Click **Apply** to update the running dock. |

Under **Appearance**, changing **Dock height** also resizes the icons.
**Hover zoom** controls how large they grow under the pointer. Adjust the side
margins, bottom offset, background, border and corner radius to fit your desktop.

### AppImages

Enable **Show unpinned running apps** in the dock background menu to see
directly launched AppImages such as Bambu Studio. CinnaDock groups their
windows and uses the icon bundled with the AppImage when it can find one.
An AppImage without a matching desktop launcher appears only while it is
running. To pin it, first integrate it with your desktop using a `.desktop` file.

## Icon styles

Open **Dock Settings → Appearance → Icons & indicators → Icon style**.

| Style | How icons look |
| --- | --- |
| **Original** | Each app keeps its own colors and artwork, including any custom icon you selected. |
| **Colorize** | One hue across the dock, with the original shading and neutral tones preserved by default. Choose grey for greyscale. |
| **Symbolic (monochrome line art)** | A single line color. CinnaDock uses the theme's symbolic icon when available and generates line art for the rest. |

**Colorize** · Green app icons with a matching two-window badge on Chrome.

![CinnaDock with green-tinted icons, white details and a green badge showing two Chrome windows](docs/screenshots/dock-colorize.png)

**Symbolic** · Green line art with hover magnification on Screenshot.

![Green symbolic icons with the Screenshot icon magnified](docs/screenshots/dock-symbolic.png)

In **Symbolic** mode, contrast, line weight, border width and border inset
apply only to generated icons. Native symbolic icons keep their original shapes.

### Replace one icon

Right-click an app and choose **Change Icon…**. Pick a suggested icon, select
**Browse Icons** to search the theme, or choose **Custom Icon…** to load a PNG
or SVG. Click **Apply**. The change is local to CinnaDock. Use **Restore Default**
and **Apply** to undo it.

### Fine-tune Colorize for one app

Set the dock's **Icon color**, **Contrast**, **Saturation** and **Brightness**
under **Appearance**. The three percentage controls are neutral at 100%.

Right-click an icon and choose **Adjust Colorize…**. Compare **Global** on the
left with **Preview** on the right. For example, to tint a white logo on a dark
grey background while keeping the background grey, choose a non-grey icon
color, set **Tint white areas** to 30% and leave **Tint grey areas** at 0%.

- **Lighten shadows** brings out details in dark icons.
- **Tint grey areas** and **Tint white areas** work independently with a non-grey
  icon color. At 100% white tint, pure white takes the selected color before
  contrast, saturation and brightness adjustments.
- Adjusting **Contrast**, **Saturation** or **Brightness** overrides just that
  setting for this app. Check **Global** beside a slider to follow the dock again.

**Apply** saves the preview. **Cancel** discards your changes. To remove all
Colorize adjustments for this app, choose **Reset** and then **Apply**.

### Window-count badges

Under **Appearance → Icons & indicators**, enable **Show window-count badge
for multiple windows**. A badge appears when an app has two or more windows.
Choose **Window-count badge color**, check the sample and click **Apply**.
The background defaults to blue. The number switches between black and white
for readability. **Running indicator color** controls the dot below each app.

## Visibility

Choose a mode under **Dock Settings → Behavior**. The same tab lets you set
the window preview delay in milliseconds.

| Mode | When the dock hides |
| --- | --- |
| **Always visible** | The dock stays on screen. |
| **Auto-hide after delay** | The pointer has been away from the dock for the configured number of seconds. |
| **Dodge overlapping windows** | A window needs the space occupied by the dock. |

To reveal a hidden dock, move the pointer to the bottom edge of the screen
beneath the dock. **Reveal height** sets the trigger area in pixels. You can
give this area a background with its own color, opacity and corner radius.
The strip disappears when the dock returns.

<details>
<summary>Show the Behavior settings</summary>

![Behavior tab showing the preview delay, dodge mode and bottom-edge reveal settings](docs/screenshots/settings-behavior.png)

</details>

## Commands and files

If your shell cannot find `cinnadock`, use `~/.local/bin/cinnadock` instead.

| Command | Action |
| --- | --- |
| `cinnadock` | Start the dock manually |
| `cinnadock --settings` | Open settings |
| `cinnadock --version` | Print the installed version |
| `cinnadock --quit` | Stop the dock for this session |

| Location | Contents |
| --- | --- |
| `~/CinnaDock/` | Installed Python modules |
| `~/.config/cinnadock/config.json` | Settings and pinned apps |
| `~/.config/cinnadock/icons/` | Custom icons and per-app Colorize settings |
| `~/.config/cinnadock/cinnadock.log` | Startup log |
| `~/.config/autostart/cinnadock.desktop` | Login startup entry |
| `~/.local/share/applications/cinnadock.desktop` | Desktop entry |

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| Installation stops before copying files | Run `/usr/bin/python3 -B cinnadock.py --version` in the source folder. Check the first Python error for a missing system binding. |
| The dock exits during startup | Run `tail -n 40 ~/.config/cinnadock/cinnadock.log`. |
| Windows or previews are missing | Confirm you are using Cinnamon on X11. Run `cinnadock --debug-eval` to check the Cinnamon connection. |
| An AppImage has the wrong icon | With the app open, run `cinnadock --debug-appimages`. Look for `icon=bundle`, `icon=launcher` or `icon=theme` to identify the source. |
| The dock appears in the wrong place or hides unexpectedly | Run `cinnadock --debug-layout` or `cinnadock --debug-visibility`. |

### Performance

CinnaDock draws the dock on a GTK 3 canvas with Cairo. It caches scaled icons
and stops the animation callback when movement settles. **About CinnaDock…**
shows disk usage, memory, CPU and animation timings. The profiler runs while
that window is open. Close it before measuring idle CPU usage externally.

## Uninstall

Run the following command from the source folder.

```bash
bash uninstall.sh
```

This removes the installed application directory `~/CinnaDock/`, the command
launcher and both desktop entries. Your settings and custom icons stay in
`~/.config/cinnadock/`.
