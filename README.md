# Thingraph DWG Viewer (2D) & CAD Viewer (3D) for Google Drive™

Free browser-based CAD applications for **Google Drive™** and local files — no desktop CAD software required:

- **DWG Viewer (2D)**: Open and view `DWG` and `DXF` drawings ([Google Workspace Marketplace](https://workspace.google.com/marketplace/app/dwg_viewer/641533811831) · [Local Viewer](https://cad.thingraph.site/dwg-viewer))
- **CAD Viewer (3D)**: Open and view 3D CAD models — `glTF`, `GLB`, `OBJ`, `FBX`, `STL`, `IFC`, `STP`, `STEP`, `IGS`, `IGES` ([Google Workspace Marketplace](https://workspace.google.com/marketplace/app/cad_viewer/688654001920) · [Local Viewer](https://cad.thingraph.site/cad-viewer))
- **CAD Editor (3D)**: Inspect and edit 3D scenes in the browser ([Local Editor](https://cad.thingraph.site/cad-editor))

Live web portal: [https://cad.thingraph.site/](https://cad.thingraph.site/) · Dedicated DWG Viewer site: [https://drive.thingraph.site/](https://drive.thingraph.site/)

---

## Supported File Formats

| Product | Formats |
|---------|---------|
| **DWG Viewer** | `DWG`, `DXF` (2D CAD drawings) |
| **CAD Viewer** | `glTF`, `GLB`, `OBJ`, `FBX`, `STL`, `IFC`, `STP`, `STEP`, `IGS`, `IGES` (3D models) |
| **CAD Editor** | `glTF`, `GLB`, `OBJ`, `FBX`, `STL`, `IFC`, `STP`, `STEP`, `IGS`, `IGES` (3D scene editing) |

---

## Features

- **100% client-side WebGL rendering** — files are parsed and rendered entirely in your browser (Three.js + LibreDWG WebAssembly), never uploaded to Thingraph servers
- **2D CAD tools (DWG Viewer)** — layer management, model/paper space layout switching, distance/area/angle measurement with osnap, markups, and PNG screenshot export
- **3D model tools (CAD Viewer & CAD Editor)** — orbit/pan/zoom, section planes, model hierarchy tree view, measurement, screenshot export, and lightweight scene editing in CAD Editor
- **Google Drive™ integration** — right-click a file and choose **Open with** without a manual download

---

## Powered by x-viewer SDK

Built on **`@x-viewer/core`**, **`@x-viewer/plugins`**, **`@x-viewer/ui`**, and **`@x-viewer/dwg`**:

- SDK examples repository: [github.com/thingraph1/dwg-viewer-example](https://github.com/thingraph1/dwg-viewer-example)
- Live SDK demos: [dwg.thingraph.site](https://dwg.thingraph.site/)

---

## How to Use with Google Drive™

1. Install **DWG Viewer** (for 2D DWG/DXF) or **CAD Viewer** (for 3D models) from [cad.thingraph.site/install](https://cad.thingraph.site/install)
2. Open [Google Drive™](https://drive.google.com) in your browser
3. Right-click a supported file and choose **Open with → DWG Viewer** or **CAD Viewer**
4. Sign in with Google if prompted — the app only accesses the specific file you open

You can also open local files without connecting Google Drive™ at [cad.thingraph.site/dwg-viewer](https://cad.thingraph.site/dwg-viewer) (2D) or [cad.thingraph.site/cad-viewer](https://cad.thingraph.site/cad-viewer) (3D).

---

## Privacy & Data

- Requests only `drive.file` and `drive.install` OAuth scopes
- File content is processed entirely in your browser — never uploaded to Thingraph servers
- We do not store, index, or share your files or file metadata

---

## Contact

- Email: thingraph@outlook.com
- GitHub Issues: [github.com/thingraph1/dwg-viewer-example/issues](https://github.com/thingraph1/dwg-viewer-example/issues)

---

*Google Drive™ is a trademark of Google LLC. Thingraph is not affiliated with or endorsed by Google LLC.*

## SDK documentation

Built with the **x-viewer SDK**. [Documentation](https://docs.thingraph.site/) · [Format and product matrix](https://docs.thingraph.site/guide/formats) · [SDK examples](https://dwg.thingraph.site/).

**DWG Viewer** opens 2D DWG/DXF drawings; **CAD Viewer** inspects 3D models; **CAD Editor** edits 3D scenes in the web app. SDK examples also demonstrate PDF; this does not add PDF support to the VS Code extensions. Files are parsed and rendered on the device; network requests and telemetry follow each application’s privacy policy.
