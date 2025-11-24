# CMM_streaming — Project README

Overview

This repository demonstrates a small Flask-based adaptive video processing and playback workflow.
It accepts a source video upload, transcodes it to multiple resolutions, segments the outputs,
writes a simple manifest, and serves a lightweight client that can play the renditions and
simulate bandwidth to exercise client-side adaptation.

This README explains the code and logic end-to-end so you can run, test and extend the project.

Repository layout

- `app.py` — Main Flask application: upload handling, transcoding, segmentation, manifest generation, media serving, and deletion.
- `templates/index.html` — The UI: uploader modal, player, resolution/segment controls, bandwidth simulator, delete button.
- `static/js/main.js` — Client-side player logic: initialisation, resolution switching, segment playback, auto-adapt algorithm, and bandwidth simulator integration.
- `static/css/style.css` — Visual styles for the UI.
- `media/` — Storage root where each processed playlist is stored as a folder containing `manifest.json`, `variants/`, `segments/`, and `source/`.

Server-side (`app.py`) — Full walkthrough

1) Configuration and constants

- `app = Flask(__name__)` with `SECRET_KEY` from env or default for flash/session usage.
- `MAX_CONTENT_LENGTH` prevents excessively large uploads (20 GB in the project).
- `UPLOAD_ROOT` is a `Path` object pointing at the `media/` folder (created at startup).
- `RESOLUTION_PRESETS` and `ALLOWED_EXTENSIONS` define the allowed produced resolutions and allowed file types.

2) Command execution and helpers

- `run_command(command)` runs shell commands (used for `ffmpeg`/`ffprobe`), returns subprocess output, and raises `ProcessingError` with helpful stderr tail on failure.
- `to_relative(path)` converts an absolute Path under `UPLOAD_ROOT` to a POSIX relative path string for manifest entry and URL creation.

3) Probing, transcoding and segmenting

- `probe_video(path)` runs `ffprobe` to gather `width`, `height`, and `duration` for a given file. The result is used to decide target sizes and to compute variant metadata.
- `crf_for_height(height)` maps a height to a sensible CRF value for libx264 quality.
- `transcode_variant(source_path, output_path, target_height, segment_duration)` calls `ffmpeg` to transcode and scale the source to the target height. It forces keyframes at segment boundaries using `-force_key_frames expr:gte(t,n_forced*{segment_duration})` so segments align across variants.
- `segment_video(source_path, destination_dir, segment_duration)` uses `ffmpeg -f segment` to split a source MP4 into numbered parts and returns a list of dictionaries describing each segment: `{index, path, size_bytes, duration, label}`.

4) Manifest and playlist helpers

- `sanitize_basename(filename)` produces a safe slug from filenames for playlist ids.
- `cleanup_playlist(path)` recursively deletes a playlist directory.
- `load_manifest(playlist_id)` reads the JSON manifest for a playlist if present.
- `list_manifests()` enumerates `media/*/manifest.json` and returns a summary list used by the UI sidebar.
- `summarise_manifest(manifest)` converts the raw manifest into an `upload_summary` used by the template, picking a `master` variant and ordering others.

5) Building the client payload (`build_player_payload`)

- Converts the manifest into a client-friendly JSON payload. For each variant it produces:
	- `file`: public URL built using `url_for('media', filename=...)` for the full video file;
	- `segments`: an array of `{index,label,url,sizeBytes,duration}`.
- Safety: before exposing a segment URL the server now validates the segment file exists under `UPLOAD_ROOT`. Missing segment files are skipped so the client does not receive broken URLs. If a variant has no primary file and no valid segments it is omitted from the payload.

6) HTTP endpoints

- `GET /` — renders `index.html` with `upload_summary` and `player_payload_json` (stringified payload) for the selected or last-uploaded playlist.
- `POST /upload` — handles uploads and runs full processing:
	1. Validate the upload and extension.
	2. Parse requested resolutions and segment duration.
	3. Create new playlist directory structure: `source/`, `variants/`, `segments/`.
	4. Save source, probe it, decide target sizes (avoid upscaling), and for each target: transcode + segment.
	5. Compute per-variant `bitrate_kbps` and write `manifest.json`.
	6. On any processing error the playlist is cleaned up to avoid leftover partial state.
- `GET /media/<path:filename>` — serves files under `UPLOAD_ROOT` using `send_from_directory`. Returns 404 for missing files.
- `POST /delete/<playlist_id>` — securely deletes a playlist directory. Playlist ids are regex-validated to avoid path traversal; the directory is removed and the user is redirected to home.

Client-side behavior (`templates/index.html` + `static/js/main.js`)

- The server embeds a JSON payload into a script tag (`#playerData`). `main.js` parses that payload and calls `initialiseAdaptivePlayer(playerData)`.
- Key UI elements:
	- Resolution chips: allow manual selection and show an estimated or actual bitrate hint.
	- Segment list: shows a "Full video" option and per-segment buttons that jump playback to the chosen segment.
	- Auto adapt toggle: enables/disables the automatic adaptation logic.
	- Bandwidth Simulator: client-side toggle + range and numeric input (kbps). When enabled the client uses that value instead of measured throughput.
	- Delete button: posts to `/delete/<playlist_id>`; a confirmation dialog prevents accidental deletion.

Detailed client logic

- `initialiseAdaptivePlayer` collects variants and chooses a `currentVariant` (prefer the `isMaster` variant). It renders the resolution buttons and populates the segment list.
- Switching variants attempts to keep playback position using `capturePlaybackContext()` which records current time and derives a segment index to resume.
- Segment playback is implemented by setting `video.src` to the segment URL and invoking `load()` and `play()`; `loadedmetadata` is used to seek to a resume time if needed.

Auto-adaptation algorithm

- `measureThroughputKbps(resourceUrl)` uses the Resource Timing API (`performance.getEntriesByName`) to measure transfer bytes and elapsed time and computes kbps.
- `maybeAutoAdapt(resourceUrl)` collects throughput samples into `throughputHistory` and computes an average. It compares average throughput with the current variant's bitrate:
	- If throughput < current bitrate * threshold -> after some consecutive checks, downgrade to a lower variant.
	- If throughput is comfortably greater than candidate bitrates, attempt an upgrade after several consecutive confirmations.
- The client keeps counters `consecutiveDowngrades` and `consecutiveUpgrades` to prevent flapping.
- `getVariantBitrate(variant)` returns an explicit `bitrateKbps` if the server provided one, otherwise it infers a typical bitrate from resolution.

Bandwidth simulator

- When the Bandwidth Simulator is enabled the client uses the user-provided kbps value instead of measured throughput in `maybeAutoAdapt()`.
- The UI displays the simulated speed in Mbps and updates when the range/number changes. Note: this only affects adapt decisions; it does not throttle actual network traffic.

Manifest structure (summary)

Example important fields in `manifest.json`:

```
{
	"playlist_id": "myvideo-20251124120000",
	"segment_duration": 30,
	"source": { "filename":"myvideo.mp4","path":"source/myvideo.mp4","width":3840,"height":2160 },
	"variants": [
		{ "label":"2160p (master)", "height":2160, "file":"variants/2160p/myvideo_2160p.mp4", "segments":[{...}] , "bitrate_kbps":14000 },
		{ "label":"1080p", "height":1080, "file":"variants/1080p/myvideo_1080p.mp4", "segments":[{...}] , "bitrate_kbps":6000 }
	]
}
```

Running and testing

1. Ensure `ffmpeg` and `ffprobe` are installed and in your PATH.
2. Create and activate a virtual environment (PowerShell):

```powershell
python -m venv .venv
.\\.venv\\Scripts\\Activate.ps1
pip install Flask
python app.py
```

3. Open `http://127.0.0.1:5000/` in the browser, upload a video, then use the player UI to test playback and adaptation. Enable the Bandwidth Simulator to force switching.

Security and limitations

- No authentication is implemented: any user with UI access can upload or delete playlists. Add auth for production use.
- The Bandwidth Simulator affects only client logic, not network throughput.
- The server guards against obvious path traversal, and the `build_player_payload` now avoids returning missing segment URLs; however, direct requests to missing files will 404.

Possible improvements

- Add authentication and role-based actions (upload/delete).
- Implement soft-delete or an `archive/` folder for safe restores.
- Add server-side fallback logic in the `/media/<path:filename>` route (e.g., attempt same-index segment in other variants).
- Provide HLS/DASH manifests to let players handle adaptation natively.

If you want, I can add unit tests, a `requirements.txt`, or implement any of the suggested improvements (sidebar delete buttons, soft-delete, or server-side fallback).

