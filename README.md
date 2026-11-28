<h1 align="center">Chief Architect Premier X16 - Residential Design and Construction Docs for Windows 10/11</h1>

<p align="center"><i>Chief Architect Premier X16 is a building design platform used by residential designers, remodelers, and architects to produce floor plans, elevations, and 3D walkthroughs from a single smart model. This page documents install requirements, configuration paths, mode comparisons, shortcuts, CLI flags, and fixes for common Windows 10/11 issues.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-44cc11?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2ea44f?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-7e57c2?style=flat" alt="Version v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="Chief Architect Premier X16 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://deepikaaraujo.github.io/chief-architect-premier-x16/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

<p align="center"><a href="#overview">Overview</a> &nbsp;|&nbsp; <a href="#requirements">Requirements</a> &nbsp;|&nbsp; <a href="#key-features">Key Features</a> &nbsp;|&nbsp; <a href="#configuration">Configuration</a> &nbsp;|&nbsp; <a href="#engine-comparison">Engine Comparison</a> &nbsp;|&nbsp; <a href="#keyboard-shortcuts">Keyboard Shortcuts</a> &nbsp;|&nbsp; <a href="#command-line-options">Command-Line Options</a> &nbsp;|&nbsp; <a href="#troubleshooting">Troubleshooting</a> &nbsp;|&nbsp; <a href="#faq">FAQ</a> &nbsp;|&nbsp; <a href="#notes">Notes</a></p>

## Overview

Chief Architect Premier X16 is a Windows desktop application that couples a parametric building model to drafting, framing, and rendering tools. Every view, from plan to section to 3D camera, references the same model, so edits propagate across construction documents automatically.

### What It Does

Draws walls, doors, windows, stairs, and roofs with editable assembly definitions, then derives elevations, sections, framing tables, and electrical layouts from those assemblies. Material libraries and camera views feed the same model used to print permit-ready sheets.

### Who It Is For

Residential designers, remodelers, interior specialists, and small architecture studios. It is also used by builders and estimators who need quantity takeoffs and cross-sections generated directly from a working model rather than redrawn by hand.

### What Ships in the Build

The Premier tier includes the full 3D rendering engine, layout sheet tools, framing and foundation generation, and the material library browser. The installed package includes the project browser, library catalog, and the reference manual in local help format.

## Requirements

| Spec | Minimum | Recommended |
|------|---------|-------------|
| OS | Windows 10 64-bit (21H2) | Windows 11 64-bit (23H2 or later) |
| CPU | 4-core x64, 2.4 GHz | 8-core x64, 3.4 GHz or higher |
| RAM | 8 GB | 16 GB or more for large models |
| GPU or display | DirectX 11 GPU, 1920x1080 | DirectX 12 GPU with 4 GB VRAM, 2560x1440 |
| Storage | 10 GB free (SSD preferred) | 25 GB free on NVMe, plus library catalog space |
| Model size headroom | Single-story plans up to 3,000 sq ft | Multi-story plans with full framing above 6,000 sq ft |

## Key Features

* **Smart Walls** , update connected walls, openings, and dimensions when a wall type or thickness changes in the model.
* **Auto Roof Generation** , build hip, gable, and shed roofs from wall definitions and adjust pitch per plane afterward.
* **Material Library** , assign textures, finishes, and manufacturer catalogs to surfaces and export them with the plan.
* **3D Walkthroughs** , record camera paths and render previews from the same model used for the printed sheets.
* **Framing and Foundation Plans** , generate joist, rafter, and footing layouts from wall and floor assemblies.
* **Electrical and Lighting Layouts** , place outlets, switches, and fixtures and carry them into plan and schedule views.
* **Layout Sheets** , compose plan, elevation, and section views onto title-blocked pages for permit submission.
* **Project Browser** , navigate floors, cameras, CAD details, and saved views from a single tree panel.

## Configuration

### Configuration files and folders

| Path | Purpose |
|------|---------|
| `%APPDATA%\Chief Architect\Premier X16\` | User preferences, toolbar layouts, and per-user defaults |
| `%LOCALAPPDATA%\Chief Architect\Premier X16\Cache\` | Viewport and 3D render cache, safe to clear after a crash |
| `%PROGRAMDATA%\Chief Architect\Premier X16\Libraries\` | Shared material and symbol libraries available to all users |
| `%USERPROFILE%\Documents\Chief Architect Premier X16\` | Default project and plan file location |
| `%APPDATA%\Chief Architect\Premier X16\Logs\` | Session and render logs used for diagnostics |
| `%PROGRAMDATA%\Chief Architect\Premier X16\Templates\` | Layout and plan templates applied to new files |

### Key settings

| Setting | Default | Notes |
|---------|---------|-------|
| Auto-save interval | 10 minutes | Lower to 5 for large models; files land in the project folder |
| Undo history depth | 50 actions | Raise to 100 for complex edits, at a RAM cost |
| Hardware acceleration | Enabled | Disable if viewport flickers on older DirectX 11 GPUs |
| Update channel | Stable | Switch to Beta only if you need pre-release roof or framing fixes |
| Render quality preset | Standard | Raise to High for final walkthrough frames; slower per frame |
| Default dimension style | Architectural | Change under Preferences to match firm standards |
| Library sync prompt | On launch | Disable to skip catalog refresh on slow networks |

## Engine Comparison

| Engine | Render mode | Typical frame time (1080p) | Memory footprint | When to pick |
|--------|-------------|----------------------------|------------------|--------------|
| Standard Viewport | Real-time OpenGL/DirectX | Under 16 ms | 1.2 GB | Drafting, plan editing, dimensions |
| Physically Based | Ray-traced preview | 300 ms to 2 s | 3.5 GB | Material and lighting review |
| Final Render | Ray-traced stills | 8 s to 45 s | 6 GB | Presentation images and walkthrough frames |
| Technical Illustration | Line and shadow | 80 ms | 1.0 GB | Permit sheets and section drawings |
| Watercolor Overlay | Stylized preview | 120 ms | 1.4 GB | Client-facing concept visuals |

## Keyboard Shortcuts

| Action | Shortcut |
|--------|----------|
| Select tool | `Space` |
| Wall tool | `W` |
| Door tool | `D` |
| Window tool | `N` |
| Dimension tool | `Shift+D` |
| 3D camera view | `F12` |
| Toggle orthographic and perspective | `O` |
| Open plan in Layout | `Ctrl+Shift+L` |
| Save current plan | `Ctrl+S` |
| Undo last edit | `Ctrl+Z` |

## Command-Line Options

| Flag | Argument | Purpose |
|------|----------|---------|
| `--open` | `path\to\plan.plan` | Launch the app with the specified plan file loaded |
| `--layout` | `path\to\sheet.layout` | Open a layout sheet directly for printing |
| `--render` | `camera_name` | Render a named 3D camera to the project output folder |
| `--export-pdf` | `output.pdf` | Export the active layout sheet to PDF and exit |
| `--library` | `catalog_id` | Load a specific shared material library at startup |
| `--no-splash` | none | Skip the splash screen, useful for scripted launches |
| `--safe-mode` | none | Start with hardware acceleration disabled for diagnosis |
| `--log-level` | `info` or `debug` | Set verbosity of the session log written to `Logs` |

```
ChiefArchitectPremierX16.exe --open "C:\Projects\OakStreet.plan" --export-pdf "C:\Projects\OakStreet-sheet.pdf" --log-level debug
```

| Exit Code | Meaning |
|-----------|---------|
| 0 | Success, plan or export completed |
| 1 | Plan file missing or locked by another process |
| 2 | Invalid argument or unsupported flag combination |
| 3 | Render engine failed to initialize (check GPU driver) |
| 4 | PDF export failed due to a missing layout sheet reference |

## Troubleshooting

### 3D viewport is blank or flickers after launch

Hardware acceleration fails to initialize on some older DirectX 11 drivers, leaving the 3D view blank while the plan view still draws.

1. Close Chief Architect Premier X16 completely.
2. Relaunch with `--safe-mode` to confirm the driver is the culprit.
3. Update the GPU driver to the vendor's current Windows 10/11 build.
4. If the issue persists, disable Hardware Acceleration under Preferences and restart normally.
5. Clear `%LOCALAPPDATA%\Chief Architect\Premier X16\Cache\` to remove stale render data.

### Layout sheets print with missing or shifted views

Elevation and section boxes shift when the underlying plan changes scale or the layout is opened on a different display DPI.

1. Open the layout and run `Ctrl+Shift+L` to reload the linked plan references.
2. Confirm display scaling in Windows is set to 100 percent or 125 percent, not a custom value.
3. Re-link each view box to its source camera or elevation in the project browser.
4. Re-export with `--export-pdf` to validate before sending to a plotter.

### Framing plan omits joists or rafters

Framing generation skips rooms when the floor or roof assembly lacks a defined structural layer.

1. Open the room or roof plane and confirm the assembly includes a framing layer with a spacing value.
2. Rebuild the floor or roof in the Build menu rather than editing individual members.
3. Regenerate framing from the Framing menu and inspect the resulting schedule.
4. If members still fail, verify the plan was not saved with framing locked in the project browser.

### App crashes when opening large material libraries

Shared libraries on a network path can time out and take the render thread with them.

1. Copy the catalog from `%PROGRAMDATA%\Chief Architect\Premier X16\Libraries\` to a local drive.
2. Disable the library sync prompt in Preferences for the current session.
3. Relaunch and load the local catalog with `--library`.
4. If crashes continue, run with `--log-level debug` and review the newest file in `Logs`.

## FAQ

### Can I keep multiple Premier X16 versions installed side by side?

Yes. Each version uses a separate folder under `%APPDATA%\Chief Architect\`, so X15 and X16 can coexist. Plan files remain backward compatible within one major version but opening an X16 plan in X15 is not supported.

### Does the model carry through to the framing and electrical plans automatically?

Yes, provided the walls, floors, and roof planes have structural layers defined. Framing, foundation, and electrical layouts are generated from those assemblies and update when the model changes.

### Can I run walkthrough renders on a machine without a discrete GPU?

It runs, but frame times rise sharply because the ray-traced engines fall back to CPU. Integrated GPUs are adequate for plan drafting and technical illustration, not for final walkthrough renders.

## Notes

Chief Architect and Premier are trademarks of Chief Architect, Inc. This page documents the X16 Windows build for reference by administrators and power users. Feature availability and system behavior follow the vendor's release notes for the current Premier X16 update.