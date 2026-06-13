# Known Issues

This document lists known limitations, technical debt, and planned improvements
across the MavSphere open source repositories. It is intended to give contributors
an honest picture before diving in.

For platform-level issues relating to the backend and UI (which are not publicly
available) please refer to the private platform issue tracker.

---

## Go — no unit tests

`mavsphere-layout-agent` and `mavsphere-layout-simulator` have zero `*_test.go`
files. Adding tests is one of the best ways to contribute to either repo.

**Priority targets for `mavsphere-layout-agent`:**
- `speedCap()` in the throttle guard
- Pipeline builder in `pkg/media/janusvr_sink.go`
- STOMP reconnect logic

**Priority targets for `mavsphere-layout-simulator`:**
- Physics engine (`internal/physics/engine.go`)
- Route state poller (`internal/routestate/poller.go`)

`mavsphere-mav-agent` has partial test coverage (`config_test.go`,
`failsafe_test.go`, `policy_test.go`). Expanding coverage of the MAVLink message
handling and WebRTC session lifecycle would be valuable.

---

## Layout agent — large files, prime split targets

These files are functional but too large to maintain or review comfortably.

| File | Lines | Suggested split |
|---|---|---|
| `pkg/media/janusvr_sink.go` | 1,796 | Pipeline builder, ICE handler, run loop as separate packages |
| `cmd/layoutagent/main.go` | 1,152 | Extract into `internal/app/app.go` with `Run(ctx, cfg)` |

---

## `mavsphere-layout-simulator` — early stage, use with caution

The simulator is the recommended starting point for development and lets you run
the full platform without physical hardware. However it is early-stage — useful for
integration and development work but not suitable for safety or performance
validation. Physics modelling is incomplete and some edge cases in route state are
not yet handled correctly.

The simulator is not currently bundled with the agent release. Packaging them
together as a single download is under consideration to simplify the getting-started
experience.

---

## `mavsphere-mav-agent` — single camera only

`mavsphere-mav-agent` supports a single camera via a flat video config
(`videoDevice`, `videoWidth`, `videoHeight`, `videoFps`, etc.). The layout agent
supports multiple cameras via a `[]CameraConfig` slice with per-camera resolution
and FPS overrides.

MAV use cases — particularly rovers and boats — benefit from multiple cameras
(forward, rear, gimbal). Bringing the mav-agent up to parity with the layout
agent's multi-camera model is the right path. Effort: medium.

Additionally, the mav-agent's video config handling and persistence has not been
brought to the same robustness level as the layout agent's camera config system.
This should be addressed alongside the multi-camera work.

---

## Video — multi-resolution stream publishing not implemented

Both agents currently publish a single fixed-resolution stream. Publishing multiple
quality tracks (low, medium, high) and exposing a quality selector in the UI would
allow remote operators to match stream quality to their available bandwidth. Effort:
medium-to-large.

---

## Video — GStreamer pipeline launched as a fixed instance

Both agents launch GStreamer as a fixed pipeline at stream start. A more capable
approach would use GStreamer bindings (e.g. `go-gst`) to control the pipeline
dynamically at runtime, enabling adaptive bitrate control, resolution switching
without a pipeline restart, and injection of a known-colour pixel or frame marker
for true glass-to-glass latency measurement. Effort: large.

---

## JMRI integration — potential for a dedicated plugin

The current JMRI integration works by running the layout agent as a reverse proxy
in front of the JMRI web server. A better long-term integration would be a native
JMRI plugin that exposes the control and topology API MavSphere needs directly,
removing the need for a separate reverse proxy process and making adoption simpler
for existing JMRI users. This is a meaningful contribution opportunity for anyone
with JMRI plugin development experience. Effort: large; requires JMRI internals
knowledge.

---
p[
    -
]
## Agent config — plaintext credentials
`mavsphere-layout-agent` and `mavsphere-mav-agent` currently store backend
credentials as a username and password in `config.json`. The planned improvement
is a scoped, revocable agent token issued during pairing — similar to how Tailscale
or ngrok handle device auth. This would remove the need to store a real user account
password on the device. Effort: medium. Not a blocker for current use given the
local deployment model.

---

## Layout agent — RailDriver cab controller not supported

[PI Engineering RailDriver](https://piengineering.com/products/raildriver) desktop
cab controllers are not currently supported. These are USB HID devices popular with
model railway simulation users. Support would require USB HID input handling in the
agent or browser and mapping to throttle/direction/function controls. Effort: medium.
Good fit as an external contribution.

---
