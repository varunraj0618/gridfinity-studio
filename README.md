# Gridfinity Drawer Organizer Studio / V1

A dependency-free static browser application. All drawer planning, camera-image processing, mesh generation and export happen locally. The only optional network operations are user-triggered BYOK layout requests and MCP bridge calls. No API key is required for the default workflow.

## Launch

- Open `index.html` in a desktop browser. On iPhone, host the file over HTTPS and open the resulting URL in Safari; an attachment preview may not execute scripts.
- For local testing, run `python -m http.server 8000` in this folder and visit `http://localhost:8000/`.
- For a shareable web URL, put `index.html` at the root of a GitHub repository, enable GitHub Pages (Settings > Pages > Deploy from a branch > main / root), and open the URL GitHub provides. No build step or server is required. Hosting is not provisioned by this package.

## Quick start

1. Step 01 Drawer setup: the 12 x 17 x 3.5 inch example loads with seven bins and 70 cells at 42 mm pitch. Enter width, depth and height, or open the camera scanner. Object sizes are illustrative, not measured. The default 5U grooming trays are 209.5 mm long; measure your actual comb/brush before printing. Continue to the layout editor, or generate a starting layout from the optional description.
2. Step 02 Edit layout: select a bin, drag it or its lower-right resize handle, or edit U/mm dimensions in the inspector. Footprint edits snap to 42 mm units with a 0.5 mm total fit gap. Height is in millimeters or 7 mm U. Collision and bounds checks reject invalid placements. Drawer height and bed warnings block export. Use Change drawer size to return to Step 01.
3. Use Generate layout for the local deterministic parser and packer; Alternative changes the packing order. Apply only after reviewing the proposed sizes and unplaced items. Optional BYOK accepts an HTTPS OpenAI-compatible chat-completions endpoint and validates returned items locally. The API key is not persisted.
4. Open camera scanner from Step 01 or Step 02. The demo is a synthetic perspective scene of five objects on A4, not a real camera photograph. Upload a real image or use the phone camera input. Verify four sheet corners, calibrate and detect. For exact mode select one object, set clearance, pocket depth and smoothing, then add. Free space is required; remove bins or use a larger drawer if needed.
5. Step 03 Build plates and export: arrange parts on P2S plates, drag or nudge, rotate, inspect the 3D schematic, and export. Default packing uses a 5 mm bed margin and 3 mm spacing. Parts that cannot fit are flagged.
6. Open each exported 3MF in Bambu Studio as geometry, select the real printer/nozzle/material/process profile and slice. The ZIP includes binary STLs, 3MFs, settings JSON, validation JSON and the drawer project. It does not include Bambu proprietary project settings, sliced G-code or printer-ready instructions.

## Engineering decisions and limitations

- Fixed 42 mm pitch, centered grid and integrated outer rims only. Split tiles have low-profile stepped male seam tabs and underside female recesses; this is a prototype dovetail-like geometry, not a certified Gridfinity connector standard. The baseplate is 6.1 mm tall, and the feet use a stepped square profile instead of fully chamfered/rounded community reference geometry. No magnets, screws or stacking lip are implemented. Print a small fit coupon before a full drawer. Account for actual drawer tolerances, corner radii, obstructions and printer shrinkage. The nominal drawer dimensions are used without additional fit clearance; reduce entered width/depth if necessary.
- Exact-shape pockets use the largest outer contour of a segmented object, optional Chaikin smoothing and a distance-based clearance offset, sampled on a 1 mm orthogonal grid. They are watertight 3D solids with feet, not mathematically exact smooth curves. Internal silhouette holes, true 3D object depth and undercuts are not reconstructed. Camera segmentation is threshold-based and auto-corner detection is a brightness heuristic; real photos require manual review. The 3D view is an interactive schematic, not a triangle-for-triangle mesh viewer.
- Round wells and scoop geometry are also sampled. Slide-in dividers have opposing half-depth crossing slots and paired guide rails; tolerances and support requirements are not physically tested.
- Estimates are heuristic rather than Bambu Studio slicer results. Nozzle, layer height, wall loops, floor, infill, pattern, material density and spool price are represented; actual extrusion paths, supports, purge, speed/acceleration, cooling, AMS changes and brim are not simulated. Infill and pattern are process settings, not modeled lattice geometry. Standard 3MFs carry geometry and transforms, not printer-specific metadata.
- Printer presets use nominal build envelopes; H2D uses the combined nominal envelope. Real nozzle-specific usable regions, purge zones, clamps and exclusion zones are not modeled. Review in the actual slicer.
- MCP is a generic Streamable HTTP JSON-RPC client: initialize, list tools, call status/read tools, and upload the current 3MF when a discovered upload tool exposes a recognized string content/base64 field. It does not assume a universal Bambu MCP tool schema or provide automatic print start. The actual community bridge, P2S, AMS, BYOK provider, iOS camera and Bambu Studio import have not been live-tested. The bridge must support CORS and expose the session header. Keep LAN credentials on the bridge, not in the app. Use HTTPS for remote connections. Browser mixed-content/private-network restrictions may require a local or same-origin proxy.

## Automated tests

`node test_core.js` checks pitch, margin distribution, split coverage, collision rules, projective calibration round trips, 14 mesh types/instances (including a concave cutout), exact bounding boxes, binary STL sizes, all printer packing presets and prompt constraints.

`python test_xss.py` imports a project containing HTML/script payloads and checks that names, labels and colors render as inert text.

`python test_browser.py` requires Python Playwright and Chromium or Chrome. By default it tests the single-file app via `page.set_content`. Set `GRIDFINITY_URL` to a live server URL to exercise the hosted files, including `favicon.svg`. It checks the desktop/mobile 3-step workflow, unit toggle, 3D views, pointer drag, direct editing, collision rejection, scanner calibration, exact-cutout addition, prompt application and actual downloaded ZIP/STL/3MF files. It writes `demo-export.zip` and screenshots.

`python verify_exports.py` requires numpy and trimesh. It independently parses the demo binary STLs and each 3MF XML, checks closed and consistently oriented single-shell meshes, millimeter extents, transformed plate margins and spacing. Run after the first two tests. The included JSON reports are from the tested build.

No physical print, fit coupon, Bambu Studio import, live camera capture or MCP bridge test was performed. Do not treat topology checks as proof of production printability.

## Source

`index.html` is the ready-to-host, self-contained build. `index.template.html`, `core.js` and `app.js` are the editable source. Rebuild with `python build.py`.
