<h1 align="center">Animate 2026 - Frame-by-Frame Vector Animation Studio on Windows 10/11</h1>

<p align="center"><i>Animate 2026 is a Windows 10/11 desktop application for drawing frame-by-frame character animation, building interactive vector scenes, and exporting to video clips or HTML5 canvas bundles. This page is the operational reference for animators, game developers, and web integrators: requirements, configuration paths, export formats, shortcuts, CLI flags, and Windows-specific fixes.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-2ea44f?style=flat&labelColor=24292e" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white&labelColor=24292e" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat&labelColor=24292e" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-166534?style=flat&labelColor=24292e" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-8957e5?style=flat&labelColor=24292e" alt="Version 2026.1"></p>

<p align="center"><img src="./assets/cover.png" alt="Animate 2026 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://woodsmartin.github.io/animate-2026/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## Table of Contents

<p align="center"><a href="#overview">Overview</a> &nbsp;|&nbsp; <a href="#requirements">Requirements</a> &nbsp;|&nbsp; <a href="#key-features">Key Features</a> &nbsp;|&nbsp; <a href="#configuration">Configuration</a> &nbsp;|&nbsp; <a href="#format-comparison">Format Comparison</a> &nbsp;|&nbsp; <a href="#keyboard-shortcuts">Keyboard Shortcuts</a> &nbsp;|&nbsp; <a href="#command-line-options">Command-Line Options</a> &nbsp;|&nbsp; <a href="#troubleshooting">Troubleshooting</a> &nbsp;|&nbsp; <a href="#faq">FAQ</a> &nbsp;|&nbsp; <a href="#notes">Notes</a></p>

## Overview

Animate 2026 combines a vector drawing surface, a timeline with frame-by-frame and tween layers, and a publish pipeline that targets video and web runtimes from a single project file.

### What It Does

Draws characters with the vector brush and pen tools, sequences them on a frame timeline, then renders the same scene to MP4/WebM clips or to an HTML5 canvas package with a JavaScript runtime for game and site embedding.

### Who It Is For

2D animators producing short clips, game teams that need sprite-sheet and canvas-ready output, and front-end developers who want interactive vector scenes they can wire into existing web code without a separate engine.

### What Ships in the Build

The installer bundles the editor, the headless renderer binary (`animate-cli.exe`), the HTML5 canvas runtime, a starter asset library, and the Publish Profiles editor. No external media framework is required for MP4 or WebM export.

## Requirements

| Spec | Minimum | Recommended |
| --- | --- | --- |
| OS | Windows 10 21H2 (64-bit) | Windows 11 23H2 (64-bit) |
| CPU | Quad-core 2.4 GHz | 8-core 3.2 GHz or faster |
| RAM | 8 GB | 16 GB |
| GPU or display | DirectX 11 GPU, 1920x1080 | Discrete GPU with 4 GB VRAM, 2560x1440 |
| Storage | 4 GB free on system drive | 20 GB free NVMe SSD (cache and exports) |
| Timeline depth | 500 frames per scene | 5,000 frames per scene |

## Key Features

* **Frame-by-frame drawing** , capture hand-drawn keyframes with onion-skinning and per-frame brush pressure.
* **Vector tween layers** , interpolate position, scale, rotation, and opacity between keyframes without rasterizing.
* **HTML5 canvas export** , publish a self-contained folder with runtime, assets, and a scene manifest for web embedding.
* **Video render pipeline** , export MP4 (H.264) or WebM (VP9) at up to 4K with configurable frame rate.
* **Sprite-sheet publish** , generate packed PNG atlases with JSON frame metadata for game engines.
* **Symbol library** , reuse nested symbols across scenes with linked instance overrides.
* **Headless CLI render** , batch-render project files from `animate-cli.exe` for CI and build servers.
* **Publish profiles** , store named export presets per target and switch them from the toolbar.

## Configuration

| Path | Purpose |
| --- | --- |
| `%APPDATA%\Animate2026\settings.json` | User preferences: theme, autosave interval, update channel, telemetry |
| `%APPDATA%\Animate2026\keybinds.json` | Custom keyboard shortcut map |
| `%LOCALAPPDATA%\Animate2026\Cache` | Scratch frames, onion-skin previews, render temp files |
| `%LOCALAPPDATA%\Animate2026\Logs` | Rolling session and render logs (`animate.log`, `render.log`) |
| `%PROGRAMDATA%\Animate2026\PublishProfiles` | Machine-wide publish profile definitions shared by all users |
| `%PROGRAMDATA%\Animate2026\Runtime` | Installed HTML5 canvas runtime versions used at publish time |

| Setting | Default | Notes |
| --- | --- | --- |
| Autosave interval | 5 minutes | Range 1 to 60 minutes; writes to `%LOCALAPPDATA%\Animate2026\Cache` |
| Update channel | Stable | Options: `stable`, `beta`, `pinned` |
| Telemetry | Enabled | Toggle key `telemetry.enabled` in `settings.json` |
| Log level | `info` | Options: `error`, `warn`, `info`, `debug` |
| Default video codec | H.264 | Options: `h264`, `vp9`, `prores` |
| Canvas runtime target | `es2020` | Options: `es2017`, `es2020`, `esnext` |
| Render thread count | Auto (half of cores) | Integer 1 to 64 |

## Format Comparison

| Export target | Container or runtime | Typical size (10s clip) | Render speed | When to pick |
| --- | --- | --- | --- | --- |
| MP4 clip | H.264 / AAC | 2 to 6 MB | 14 fps render | Social video, review screening |
| WebM clip | VP9 / Opus | 1.5 to 4 MB | 9 fps render | Web playback where MP4 is not available |
| HTML5 canvas | Runtime + JSON manifest | 120 to 400 KB | n/a (no render) | Interactive scenes, games, sites |
| Sprite sheet | Packed PNG + JSON | 300 KB to 1.5 MB | n/a (no render) | Game engine atlases, Unity/Godot import |
| Animated GIF | GIF89a | 4 to 12 MB | 6 fps render | Legacy chat previews only |

## Keyboard Shortcuts

| Action | Shortcut |
| --- | --- |
| New frame (duplicate current) | `F6` |
| Insert blank keyframe | `F7` |
| Clear current frame | `Shift+F6` |
| Play or pause timeline | `Enter` |
| Step one frame forward / back | `.` / `,` |
| Toggle onion skinning | `O` |
| Convert selection to symbol | `F8` |
| Open Publish Profiles editor | `Ctrl+Shift+P` |
| Render current scene | `Ctrl+Enter` |
| Toggle autosave marker | `Ctrl+Alt+S` |

## Command-Line Options

| Flag | Argument | Purpose |
| --- | --- | --- |
| `--project` | `path.anim` | Project file to load for headless render |
| `--scene` | `name` | Render a single named scene instead of the full timeline |
| `--profile` | `name` | Apply a named publish profile from `PublishProfiles` |
| `--format` | `mp4`, `webm`, `canvas`, `sheet` | Output target format |
| `--out` | `directory` | Destination folder for rendered output |
| `--frames` | `start:end` | Restrict render to a frame range |
| `--threads` | `integer` | Override render thread count |
| `--loglevel` | `error`, `warn`, `info`, `debug` | Console log verbosity |

```bash
animate-cli.exe --project "C:\Projects\Hero.anim" --scene Walk --format canvas --out "C:\Build\web" --loglevel info
```

| Exit Code | Meaning |
| --- | --- |
| `0` | Render completed and all outputs written |
| `2` | Project or scene not found |
| `3` | Publish profile invalid or missing target runtime |
| `5` | Render aborted by user or watchdog timeout |
| `7` | Output path not writable |

## Troubleshooting

### Canvas export opens a blank page in the browser

The published HTML loads but shows no artwork, usually because the runtime manifest was not served over HTTP.

1. Confirm the output folder contains `index.html`, `runtime.js`, and the `assets/` directory.
2. Serve the folder via `animate-cli.exe` companion server or any local static server; `file://` will block manifest fetch.
3. Open the browser console and check for a `manifest.json` 404 or CORS error.
4. Re-publish with `--format canvas` and verify the `canvas.runtime` setting matches the target browser.
5. Confirm that `%PROGRAMDATA%\Animate2026\Runtime` contains the runtime version shown in the publish profile.

### MP4 export fails with codec error

Render stops near the encode stage with a codec availability message.

1. Check `%LOCALAPPDATA%\Animate2026\Logs\render.log` for the missing codec name.
2. Switch the default video codec in settings from `h264` to `vp9`, or update the H.264 encoder pack via the updater.
3. Reduce frame size below 4K if VRAM allocation is the reported cause.
4. Re-run the render using `--threads 4` to rule out concurrency issues on low-core machines.

### Symbol instances render at the wrong scale

Nested symbol instances appear stretched or offset in the final export compared to the editor canvas.

1. Open the symbol in the library and verify the instance transform overrides are intentional.
2. Check for a nonzero stroke scaling factor on the parent layer.
3. Re-render with `--scene` limited to the affected scene to isolate the problem.
4. Reopen and re-save the project to force the symbol index to rebuild.

### CLI render hangs on startup

`animate-cli.exe` returns no output and the process stays resident.

1. Verify no editor instance holds the project lock; close Animate 2026 before batch render.
2. Clear `%LOCALAPPDATA%\Animate2026\Cache` stale frame data.
3. Run with `--loglevel debug` and inspect `%LOCALAPPDATA%\Animate2026\Logs\animate.log`.
4. Run `animate-cli.exe --project <path> --frames 1:1` to confirm the project opens at all.

## FAQ

### Can I render a project without opening the editor on a build server?

Yes. `animate-cli.exe` renders project files headlessly when a publish profile and output folder are supplied; no GUI session is required, though the runtime folder in `%PROGRAMDATA%` must be present.

### Does the HTML5 canvas export depend on any third-party JavaScript library?

No. The published folder bundles the Animate 2026 canvas runtime and a scene manifest; it runs on plain ES2017, ES2020, or ESNext browsers depending on the runtime target in your publish profile.

### How do sprite-sheet frame names map back to my timeline?

Each packed PNG ships with a JSON atlas where frame keys match the scene name and frame index (`SceneName_0001`). Renaming a scene updates its frame keys on the next publish.

## Notes

Animate 2026 is a product of its respective vendor; Windows is a trademark of Microsoft Corporation. Refer to the vendor documentation for the authoritative feature list and licensing terms for this release.