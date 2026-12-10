# Keep camera open setting

## Why

On the Echo Show 8 (athena, Android 9, API 28) EchoLocal keeps the camera streaming 720p30 all the time. `livecam.go` gives every API 26+ device a `Turn` hook, `live.New` turns that into `session.Options.Keep = true`, and the hub then reopens the camera every second and never lets it idle out. That costs around 60% of a core in `camerahalserver` and adds to an already high load average. Today the only ways to stop it are closing the camera shutter or muting the mic.

## Goals

- An on/off setting, "Keep camera open", in the camera Streams group.
- It shows in the EchoLocal web settings and as a Home Assistant switch. Both come from the shared camera settings table, so one new knob covers both.
- With it off, the camera closes once idle (the hub's existing 30 second linger) and reopens on demand for calls, snapshots and live views.

## Non-goals

- Changing what the main/sub stream toggles, the shutter or mic mute do.

## Anti-goals

- Any change for people who never touch the setting. The default stays on.
- Breaking calls or Home Assistant snapshots when it is off.

## Approaches

1. Fork both repos and build with the project's own tag-triggered release workflow. Chosen: it already has the NDK, UPX and Go toolchain and produces the exact release artifacts.
2. Local Docker or WSL toolchain. Rejected: slow and fiddly to set up for a one-off.

## Design

- libcountertop `session.Hub`: `SetKeep(on bool)` and `Keeping() bool`. Keep only applies to hubs built with `Options.Keep: true`. Turning it off with no users schedules the normal idle retire; turning it back on lets the keep loop reopen the camera.
- libcountertop `live`: a `keep_open` toggle in the Streams group, only offered when the device can keep the camera open (`Turn != nil`), default on. Its value is pushed to the hub at start, on change and on reset.
- English label and help text, plus the same key in de, it, nl and vi so the catalog test passes.
- echolocal fork: a temporary `replace` pointing at the libcountertop fork, used only for the test build.

## Testing

- Unit tests for the hub and the live knob.
- Device test from `/data/local/tmp` on 192.168.15.35 with the installed echod stopped. Pass when, with the setting off and the shutter open, `camerahalserver` sits near 0% at idle, a Home Assistant snapshot still works, and the switch shows in HA and the web UI.

## Left to the builder

Exact names, test details, label wording.
