# CinnaDock 73.0 — Auto-hide animation

CinnaDock now uses a timed slide when the dock appears or disappears. The time it waits before hiding is still controlled by your visibility settings.

## Changes

- A full slide takes approximately 300 ms. The dock accelerates gradually and slows as it approaches its destination.
- Reversing direction starts a shorter slide from the current position.
- The dock reuses its horizontal position and skips redundant window moves when the rounded pixel position stays the same.
- Pointer checks refresh stale screen-edge coordinates that could leave the dock visible after the pointer moved away.
- The reveal indicator receives fewer redundant redraw requests.

## Testing and known limitations

Show, hide and mid-slide reversal were tested on Linux Mint Cinnamon under X11. The dock reached both endpoints without logged animation errors. Occasional gaps between position updates were still observed, particularly during reversal. Actual frame pacing depends on the desktop session.

## Upgrading

Keep your existing configuration and login entry. Follow the [README](README.md) to replace the application files. The login delay is independent of the slide duration.
