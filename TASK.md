# Task: clean up and refactor home-surveillance-system

I built this self-hosted home surveillance system with a web UI for my webcam. It reaches Apple Home through Home Assistant (HA). It runs on a Raspberry Pi 4 and I am moving it to a Pi 5. I want it to be vendor agnostic.

Read README.md first, then the code. This local folder is the source of truth. The notes below come from v0.4.0 (commit 1d94bb7), so check each one before acting on it.

## Rules

- Do NOT commit, stage, stash, push or tag. I review the changes and commit them myself.
- Run `git status` first. If there are uncommitted changes other than TASK.md, stop and tell me before editing.
- Never run git commands that discard changes (reset, restore, checkout of files, clean).
- Work on the branch `refactor/stream`. Create it with `git switch -c refactor/stream` if it does not exist.
- Do not edit TASK.md.
- Keep existing API endpoints working.
- Do one phase at a time. After each phase:
  1. Run the frontend build, lint and tests.
  2. List the changed files and say why each changed.
  3. Say what you could not test.
  4. Suggest a commit message.
  5. Stop.
- Do not start the next phase until I say I have committed.

## Phase 1: remove Lovable

- `frontend/index.html`: title, description, author, `og:` and `twitter:` tags. Use "Home Surveillance" and remove the lovable.dev images and @Lovable.
- `frontend/package.json`: uninstall `lovable-tagger` with npm so `package-lock.json` updates too.
- `frontend/bun.lockb`: delete it if nothing uses bun. The Docker build uses npm.
- Remove the Lovable comments in `frontend/src/hooks/useCamera.ts` and `frontend/src/pages/Index.tsx`.
- `README.md`: remove "from glance-at-home".
- `frontend/public/favicon.ico`: replace it if it is the Lovable icon.
- Delete unused files in `frontend/src/components/ui`, and `HomeAssistantPanel.tsx`, which is unused and only fakes a connection. Then remove npm packages that nothing uses any more.
- Do not change how the app behaves in this phase.
- Finish with: `git grep --untracked -niI lovable -- ':!TASK.md'` must return nothing.

## Phase 2: fix the stream

Current pipeline:

```
webcam -> OpenCV (draws clock) -> JPEG -> FFmpeg -> H.264 -> MediaMTX RTSP :8554/cam -> HA
```

The browser polls `/api/snapshot` at 10 fps.

Goals:

- The web UI plays the real stream over WebRTC, directly from MediaMTX. Video never goes through FastAPI, so do not add an MJPEG `/api/stream` endpoint.
- Nothing polls `/api/snapshot` any more. Today it floods the log with about 10 requests per second per open page.
- The web UI shows the date and time on top of the video. The RTSP stream to HA and Apple Home has no clock.
- Remove the clock from the video itself (`_annotate` in `camera.py`). Keep it only as an env option, default off.
- Less delay in HA, where the clock lagged a bit.

Known problems:

- FFmpeg is told a fixed 25 fps. With a simulated 10 fps camera, the video clock ran at 0.40x real time. Use wall-clock timestamps, minimal buffering and a time-based keyframe every second.
- OpenCV may pick slow uncompressed video. Request MJPG and buffer size 1.
- `camera.py` never reopens a failed camera, and `/api/snapshot` keeps serving the last frame.
- `config.py` never imports `socket`, so the public RTSP URL is wrong. Build public URLs from the request hostname.
- The UI Stop button disables the camera for everyone, including HA and recordings. Separate "stop viewing" from "disable camera" (privacy mode).

WebRTC:

- Enable it in MediaMTX and publish TCP 8889 and UDP 8189.
- Set `webrtcAdditionalHosts` from an env variable (the host's LAN IP), because MediaMTX runs on a bridge network.
- Return a `webrtc_url` in `/api/status`.
- Add a WHEP client for `http://<host>:8889/cam/whep` with reconnect. `CameraFeed` already accepts a MediaStream.
- If WebRTC fails, show "Reconnecting" in the UI. Do not fall back to snapshot polling.

Clock in the web UI:

- Draw it in the page, not in the video. `CameraFeed.tsx` already has a `LiveTimestamp` component, but it shows only the time and only on hover. Make it always visible while live, with date, 24-hour time and seconds, also in fullscreen.
- Hide it when the video stops or freezes, so an old picture never appears next to a running clock. Detect this from the video actually advancing, not only from the connection state.

API and logs:

- Keep `/api/snapshot` as a single still image on request (for HA thumbnails or notifications). It must return 503 when the camera is down, never an old frame.
- With `DEV_MODE=true` there is no RTSP stream, so the UI should say that live view needs MediaMTX. Keep the browser webcam preview that is used when the backend is not running.
- Poll `/api/status` every 10 seconds instead of 3, and leave successful `/api/status` requests out of the access log. Errors must still be logged.

Test: 10 and 25 fps cameras, camera unplug and replug, MediaMTX restart, and playback in Chrome and Safari.

## Phase 3: vendor agnostic

- Any Linux host, amd64 or arm64. Remove "RPi" from UI labels and comments where it is not needed.
- Encoder as a setting: auto, software or hardware. "auto" must test that an encoder works, not just check for `/dev/video10`. The Pi 5 has no hardware H.264 encoder, so software must work well there (720p, 15 fps).
- Camera source as a setting: USB device or RTSP URL. If the camera already provides H.264, copy it without re-encoding.
- HA and HomeKit stay optional. The core must work without them.
- Add example Quadlet files to the repo, with configurable paths and devices and pinned image versions. Ask me for the current files from the Pi first, do not guess them:
  - `sudo cat /etc/containers/systemd/hss*`
  - `sudo podman exec hss-backend ffmpeg -hide_banner -f v4l2 -list_formats all -i /dev/video0`

## Phase 4: Home Assistant and docs

- Give me the HA camera config using the clean RTSP stream. Do not add a clock to it, because HomeKit Bridge exposes the same camera to Apple Home.
- Optional, as a separate snippet: a picture-elements card that shows `sensor.date_time` on top of the camera on my HA dashboard only.
- Explain how to check whether HA plays the camera over WebRTC or HLS, because HLS adds delay.
- Update README.md to match the new setup.

## Later, not now

Login, limiting who can publish to RTSP, recording cleanup and motion detection. Do not make security worse than it is today.
