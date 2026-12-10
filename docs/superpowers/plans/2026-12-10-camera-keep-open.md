# Keep Camera Open Setting Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add a "Keep camera open" setting so an Echo Show running EchoLocal can let its camera close when idle. The setting shows in the web UI and in Home Assistant.

**Architecture:** The camera session hub (`libcountertop/pkg/camera/session`) gets a runtime keep switch. The live camera (`libcountertop/pkg/camera/live`) exposes it as a `keep_open` toggle knob. Knobs already feed the web settings and the ESPHome entities HA sees. echolocal only changes for the test build (a temporary `replace` to the fork).

**Tech Stack:** Go 1.27, GitHub Actions (fork CI and the tag-triggered goreleaser release), adb.

**Spec:** `docs/superpowers/specs/2026-12-10-camera-keep-open-design.md` (same branch as this plan)

## Global Constraints

- Runs on the user's Linux build server. Clone side by side into one workspace folder: `libcountertop` (fork jonny190/libcountertop) and `echolocal` (fork jonny190/echolocal). Work on branch `camera-keep-open` in both. Paths below are relative to that workspace.
- Setting name `keep_open`, group `StreamGroup`, icon `mdi:camera-timer`, default on.
- Only offered when `live.Options.Turn != nil`. That is the same condition that sets `session.Options.Keep` today.
- With the setting off, idle close uses the existing `session.Linger` (30s). No new timings.
- The temporary `replace` in echolocal `go.mod` must never go into an upstream PR.
- Device: `adb -s 192.168.15.35:5555` (Echo Show 8, board athena, installed echod 0.0.18, init service `echod`). Back up `/data/misc/echolocal/state.json` before running a test build. Never write to `/system`.
- Commit messages end with `Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>`. No em dashes, no emojis in text.

## Review Focus

- Turning keep off while a call or snapshot is still using the camera must not cut it. It closes only after the last user leaves. (Task 1 test `TestKeepOffWaitsForTheLastUser`)
- A device without `Turn` (older API) must not grow a setting that does nothing. (Task 2 test `TestKeepOpenIsOnlyOfferedWhenTheCameraCanStayOpen`)
- A saved `off` must take effect after a reboot, before the keep loop opens the camera. (Task 2 test `TestASavedKeepOffAppliesAtStart`)
- Resetting camera settings must put keep back on. (Task 2 test `TestResetPutsKeepOpenBackOn`)
- The shutter or mute still close the camera regardless of the setting. Covered by the existing `TestConfigurationReplacementAndMuteRetireTheCorrectSession`, which must still pass.

---

### Task 0: Toolchain check on the server

- [ ] **Step 1:** Report what is present: `go version` (needs go1.27+), `cmake --version`, `$ANDROID_NDK_HOME` pointing at NDK `30.0.16248370` (the version `echolocal/.github/workflows/release.yml` installs), `make`, `adb version`. Ask the user before installing anything missing. Mirror the release workflow's install steps for the NDK.
- [ ] **Step 2:** Check whether this server can reach the Echo: `adb connect 192.168.15.35:5555`. Record the answer, because Task 4 depends on it.

### Task 1: Runtime keep switch on the hub

**Files:**
- Modify: `libcountertop/pkg/camera/session/hub.go` (Hub struct, `release`, `keep`, new methods)
- Test: `libcountertop/pkg/camera/session/hub_test.go`

**Interfaces:**
- Produces: `func (h *Hub) SetKeep(on bool)` and `func (h *Hub) Keeping() bool`. `Keeping` is true only when the hub was built with `Options.Keep` and keep has not been turned off.

- [ ] **Step 1: Write failing tests** in `hub_test.go`. Each builds a hub like `TestKeepOpensWithoutUsersAndTellsTheHelperWhatIsWatched` (Keep true, Linger `time.Millisecond`, Poll `5 * time.Millisecond`, `opened` channel):
  - `TestKeepOffLetsAnIdleCameraClose`: Start, take the first transport, `h.SetKeep(false)`. Its `closed` channel closes within 1s. Nothing arrives on `opened` within 50ms after that. `h.Keeping()` is false.
  - `TestKeepBackOnReopensTheCamera`: same as above, then `h.SetKeep(true)`. A new transport arrives on `opened` within 1s and `h.Keeping()` is true.
  - `TestKeepOffStillOpensForAUser`: `h.SetKeep(false)` before `h.Start()`. Nothing is opened within 50ms. `h.Join(0)` opens one. After `h.Leave(s, frames)` it closes within 1s.
  - `TestKeepOffWaitsForTheLastUser`: Start, `h.Join(0)`, `h.SetKeep(false)`. The transport is not closed within 50ms. After Leave it closes within 1s.
  - `TestSetKeepIsIgnoredWithoutKeep`: hub from `newFakeHub(t, time.Millisecond)` (Keep false). `h.SetKeep(true)` leaves `h.Keeping()` false.

- [ ] **Step 2: Run them and check they fail:** `go test ./pkg/camera/session/ -run 'Keep' -v`. Expected: build failure, `h.SetKeep undefined`.

- [ ] **Step 3: Implement.** Add `keepOff bool` to `Hub`. `Keeping()` locks `h.mu` and returns `h.options.Keep && !h.keepOff`, using an unexported `keeping()` for callers that already hold the lock. `release` uses `keeping()` in place of `h.options.Keep`. `keep()` only acquires when `keeping()`. `SetKeep` locks, sets `keepOff = !on`. When keep goes off and `h.cur != nil && h.cur.users == 0`, it schedules the same idle retire `release` uses: factor that `s.idle.Schedule(h.options.Linger, ...)` block into `func (h *Hub) linger(s *Session)` and call it from both places. `Start` is unchanged: it still launches `keep()` when `Options.Keep`.

- [ ] **Step 4: Run the whole package:** `go test ./pkg/camera/session/ -v`. Expected: all PASS, including the existing keep and mute tests.

- [ ] **Step 5: Commit** `feat(camera): let the session hub stop keeping the camera open`.

### Task 2: keep_open knob on the live camera

**Files:**
- Modify: `libcountertop/pkg/camera/live/knobs.go` (`Knobs.KeepOpen bool`, `Defaults` sets `KeepOpen: true`)
- Modify: `libcountertop/pkg/camera/live/streams.go` (`streamRows` appends `toggle("keep_open", "mdi:camera-timer", ...)` first when `c.options.Turn != nil`)
- Modify: `libcountertop/pkg/camera/live/live.go` (`Start`, `Set`, `Reset` call `c.hub.SetKeep(c.Saved().KeepOpen)`. In `Start` this happens before `c.hub.Start()`)
- Modify: `libcountertop/pkg/say/messages/{en,de,it,nl,vi}.yaml` (key `keep_open` next to `main_on`)
- Test: `libcountertop/pkg/camera/live/controls_test.go`

**Interfaces:**
- Consumes: `Hub.SetKeep(on bool)`, `Hub.Keeping() bool` from Task 1. `(*Camera).Sessions() *session.Hub` already exists.

- [ ] **Step 1: Write failing tests** in `controls_test.go`. Add a helper `func (m *memory) turning() *Camera`, the same as `camera()` but with `Turn: func() int { return 0 }` and `Open` returning a stub transport (copy the minimal fake from the session tests, or a `session.Transport` stub whose `Next` blocks until Close):
  - `TestKeepOpenIsOnlyOfferedWhenTheCameraCanStayOpen`: `m.camera().Controls().Value("keep_open")` returns an error. `m.turning().Controls().Value("keep_open")` returns `"on"`.
  - `TestTurningKeepOpenOffReachesTheHub`: on `turning()`, `Controls().Change("keep_open", "off")` succeeds. `m.cam.Settings["keep_open"] == "off"` and `Sessions().Keeping()` is false.
  - `TestASavedKeepOffAppliesAtStart`: set `m.cam.Settings["keep_open"] = "off"` before `New`. After `c.Start(context.Background())`, `Sessions().Keeping()` is false. Call `c.Close()` in cleanup.
  - `TestResetPutsKeepOpenBackOn`: change to off, then `c.Reset()`. `Sessions().Keeping()` is true.

- [ ] **Step 2: Run them and check they fail:** `go test ./pkg/camera/live/ -run 'Keep' -v`. Expected: FAIL, `keep_open` unknown.

- [ ] **Step 3: Implement** the knob as in the Files list. English text:
  ```yaml
      keep_open:
        _: Keep camera open
        help: Keeps the camera running when nothing is watching so calls and snapshots start at once; off lets it close after 30 seconds idle
  ```
  Add the same key to de, it, nl and vi with a translated `_` and `help`. The catalog test needs the key present in every language.

- [ ] **Step 4: Run all tests and vet:** `go test ./... && go vet ./...`. Expected: all PASS, including `pkg/say` catalog tests.

- [ ] **Step 5: Commit** `feat(camera): add a keep camera open setting`, then `git push -u origin camera-keep-open`.

### Task 3: Build echod for athena against the fork

**Files:**
- Modify: `echolocal/go.mod`, `echolocal/go.sum`

- [ ] **Step 1:** In `echolocal` on branch `camera-keep-open`, run `go mod edit -replace github.com/ygelfand/libcountertop=../libcountertop`. Commit it as `test: build against the keep_open libcountertop fork`. It is temporary and never goes upstream.
- [ ] **Step 2:** Run `make upx`, then `make build-echod BOARD=athena PACK="bin/upx-5.3.0/build/upx --lzma -2"`. If the native staging targets (`countertop-native-source`) cannot find the sources through a directory replace, switch the replace to `github.com/jonny190/libcountertop@<pushed task 2 sha>` and run `go mod tidy`. Expected: `bin/echod-athena-arm` exists, and `file` reports a 32-bit ARM ELF.
- [ ] **Step 3 (fallback, only if the native build will not run on this server):** push the branch, tag `0.0.19-keepcam.1`, run `git push origin 0.0.19-keepcam.1` (fork only), watch with `gh run watch -R jonny190/echolocal`, and download `echod-athena-arm` from that release.

### Task 4: Device test on 192.168.15.35

If Task 0 found the Echo unreachable from this server, stop after Task 3. Tell the user the full path of `bin/echod-athena-arm` so they can copy it to the PC that runs adb, and hand Task 4 back to them.

- [ ] **Step 1: Back up.** Copy `/data/misc/echolocal/state.json` to `/data/local/tmp/state.json.bak`, and `adb pull` a copy into a workspace `backup/` folder.
- [ ] **Step 2: Push.** `adb push bin/echod-athena-arm /data/local/tmp/echod` and `chmod 755` it.
- [ ] **Step 3: Swap.** Run `setprop ctl.stop echod`, then start `/data/local/tmp/echod run` detached with `nohup`. Confirm the dashboard comes back and `/data/local/tmp/echod --version` reports the new build, not 0.0.18.
- [ ] **Step 4: Check the setting appears.** `ctl settings camera.keep_open` reads `on`. The web UI camera Streams page shows "Keep camera open". In HA, reload the EchoLocal (ESPHome) integration and a "Keep camera open" switch appears. The user confirms the UI and HA parts.
- [ ] **Step 5: Check it works.** With the shutter open, turn the setting off in HA. Within about 35s logcat shows `Closed Camera 0` and `camerahalserver` is near 0% CPU. Take an HA snapshot of the device camera (or run `ctl camera still`): the camera opens, the picture arrives, and it closes again within about 35s. Turn it on: the camera reopens within about 2s.
- [ ] **Step 6: Restore.** Kill the test echod, then `setprop ctl.start echod`. Confirm `echod --version` is back to `0.0.18` and the dashboard works. Restore `state.json` from the backup only if the old echod complains about it.
- [ ] **Step 7: Report** the results to the user, then offer to prepare the upstream PRs: libcountertop branch to ygelfand/libcountertop, and an echolocal bump with the `replace` removed. Nothing gets posted without their go-ahead.
