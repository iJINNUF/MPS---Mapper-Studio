MPS — Mapper Studio
An all-in-one mapping workspace for Multi Theft Auto: San Andreas.

Developed by Conquer · Carbon Workspace / V1 .

Mapper Studio brings track construction, object editing, geometry, decoration and map analysis into a single integrated Map Editor resource. Search tools, save favorites, switch themes and return to the workspace without managing separate standalone panels.
Interface
The images below are browser captures of the actual bundled ui/index.html, initialized with the tool names, descriptions, themes and guide data from core.lua. The MTA event bridge is simulated; these are not in-game screenshots or proof of native 3D rendering.

<img width="349" height="600" alt="home" src="https://github.com/user-attachments/assets/d0245547-0b0b-4a2a-bc3a-6fd4bca0df11" />
<img width="349" height="600" alt="themes" src="https://github.com/user-attachments/assets/0727f45e-e0b7-4cb2-95d4-41e6e68bff54" />
<img width="349" height="600" alt="settings" src="https://github.com/user-attachments/assets/7fd559ff-c259-48bc-8401-ca2c9ae5d7a1" />




| Tool | Purpose |
| --- | --- |
| Object Library (OLV) | Group selection, transforms, saved collections, orbit preview, insertion and mirror operations. |
| Map Layers | Organize, hide and lock object groups. |
| Object Inspector | Inspect live object properties and copy reports. |
| Object Replace Tool | Replace selected object models. |
| Geometry Forge | Parametric shapes, presets, extrusion and EDF generation. |
| MGT Geometry | Track curves, loops, sculpting, live previews and architecture controls. |
| Magic Tool+ | Adjacent object cloning and placement. |
| Live Symmetry Builder | Live mirror previews, axis and plane controls, Smart Snap. |
| Track Decorator | Place decorations along selected track objects. |
| Track Live Builder | Record a camera path and generate track geometry. |
| AutoShade | Generate track shading on supported models. |
| Track Recording X (TRX) | Record vehicle paths and preview track placement. |
| Map Heatmap | Analyze object density, not FPS. |
| Map Checklist 3D | Mapping tasks, priorities and 3D flags. |
| Object Vision 3D | Object IDs and diagnostics. |

Additional bundled modules include Mapper Analytics/Achievements (MAS), Mapping Community (MCH), Geometric Favorites and Track Map Viewer (TMV).
Workspace customization
- 37 accent themes and 10 Interface Studio surface choices.
- Classic Home, Compact Sidebar and Extended Sidebar layouts.
- Tool search, categories, favorites and recent tools.
- Adjustable panel size, glow, notifications and freecam interface behavior.
- Built-in guides and shared navigation.
Installation
1. Install MTA:SA and its Map Editor resources (including EDF).
2. Download the resource ZIP from this repository's Releases once published.
3. Extract the resource into mods/deathmatch/resources/mps/ so meta.xml is directly inside mps.
4. Stop older standalone copies of the integrated tools to prevent conflicts.
5. In the server console run:


```text
refresh
start mps
```

For updates, back up your existing resource and saved library data before replacing files. Appropriate server/editor permissions are required for EDF object creation.
Controls
Input	Action
M	Open/close workspace or return from active tool
F	Editor cursor/freecam
G	Context-specific selection; OLV red locked / green movable
Arrow keys / Page Up / Page Down	OLV group movement
Ctrl + arrows / Page Up / Page Down	OLV rotation
Shift / Alt	Faster / slower OLV movement
C / Delete	Duplicate / delete movable OLV selection
R / Q	TRX recording / preview selection when armed
X	Magic Tool+ engine while active
/mapperstudio	Toggle workspace
/mapperclose	Close workspace


Use the built-in guide for module-specific controls. Save generated objects with the native Editor Save Map function; temporary previews are not saved.
Stability and latest changes
The bundled December 13, 2026 stability report documents a second audit covering stale preview detection, source transform validation, network reply handling, undo history, layer locks, input isolation, temporary object cleanup, timer lifecycle and incremental object diagnostics.

Reported validation includes 15,304 math/geometry/data checks, 57 server simulation checks, client lifecycle tests at two resolutions, browser tests and an isolated MTA server round trip. These are results reported in the supplied archive, not independently rerun for this README. Connected-client and multiplayer validation remain necessary before production use.

See [CHANGELOG.md](CHANGELOG.md) for highlights. The source archive includes AUDIT.md, STABILITY.md, and tests for detailed technical evidence.
Feedback and bug reports
Use GitHub Issues to report reproducible problems. Include MTA version, tool name, steps to reproduce, expected and actual behavior, and relevant /debugscript 3 output. Avoid sharing private server credentials or personal information.
Credits
- Conquer — Mapper Studio integration, development and interface.
- Dr.CrazY — original MRT (TRX lineage); RTool placement and rotation approaches acknowledged in bundled credits.
- Gr0x — AutoShade; Arezu — rotation helpers.
- chris1384 — Magic Tool+; original idea by Mirage.
- farlezz, Zeet, ~pS|Arezu, ~pS|Rextox — MGT/AMT lineage; Corrupt — testing and feedback.
Original authors retain their respective credits. Consult the bundled CREDITS.txt and mgt/CREDITS.md for upstream details. No new blanket license is asserted here; existing upstream terms must be respected.

**Creator channel:** [Conquer](https://www.youtube.com/@iConquerito)
