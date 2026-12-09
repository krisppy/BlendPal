# BlendPal Public Roadmap

> **Core Theme:** *Your AI Art Director & Studio Assistant inside Blender* — 100% native, editable Blender output with BYOK APIs, Local Ollama, and `$0` API-cost subscription CLIs.
>
> All **v2.x** Pro updates are **included free** for [BlendPal Pro](https://pkrisppy.gumroad.com/l/blendpal-pro) owners.  
> [BlendPal Standard](https://pkrisppy.gumroad.com/l/blendpal) continues receiving free Blender 4.2–5.x compatibility updates, AI provider updates, and core UX improvements.

---

## v2.1.0 — AI Art Director & Shot Matching *(Pro — Up Next)*
*Turn reference images into real lights, cameras, and film looks — plus iterative AI visual polish.*

| Feature | Status | What It Does |
| :--- | :---: | :--- |
| **AI Visual Polish Loop** | `Built · In Testing` | Capture your live 3D Viewport or a quick Camera preview, let Vision AI diagnose lighting, material, exposure, and grade issues, auto-apply safe native Blender adjustments, and toggle live **Before ↔ After** (preserving your manual tweaks) or run multi-pass refinement. |
| **AI Shot & Camera Matcher** | `Built · In Testing` | Drop any film still or product photo — Vision AI estimates focal length (mm), camera height/angle, framing, and depth of field, then positions and configures your active Blender Camera to match. |
| **1-Click "Match Reference Shot"** | `Built · In Testing` | Combines Camera Matcher + Vision Image-to-Lighting + Compositor Look-Dev into a single guided pipeline so one reference frame sets up camera, lighting, and color grade together. |

### Included in v2.1.0 for Both Standard & Pro
- **Unified Vertical Colored Icon Rail & Local Auto-Save Chat History:** Clean single-panel workflow tabs (`ALL`, `LOOK`, `LIGHT`, `POSE`, `DEV`, `HISTORY`), `Ctrl + Enter` send, and automatic local JSON chat history.
- **Prompt-Aware "Roll 3 Variations":** Typing a topic in any AI dialog turns *Roll Ideas* into *Roll 3 Variations* tailored around your idea.
- **Improved Material & Ambient Occlusion Prompts:** Cleaner corner contact shading and richer contrast out of the box for procedural and edited materials.
- **Ongoing Blender 4.2 LTS – 5.3+ & Provider Updates.**

> **Note on ArchViz / Floor Plans:** 2D Image-to-FloorPlan has graduated into its own dedicated ArchViz add-on in development so BlendPal stays fast, focused, and uncluttered.

---

## v2.2.0 — AI Motion & Spatial Intelligence *(Pro — Planned)*
*Natural-language animation and geometry-aware scene layout.*

| Feature | Status | What It Does |
| :--- | :---: | :--- |
| **AI Motion & Keyframe Director** | `Planned` | Describe motion in plain English (e.g., *"drop this bottle onto the table with a soft bounce over 40 frames"* or *"slow cinematic push-in with subtle handheld drift"*) to generate clean, editable Blender keyframes and F-Curves. |
| **AI Spatial Set-Dressing & Placement** | `Planned` | Arrange props naturally by prompt using real 3D geometry bounds and surface placement so objects rest solidly without floating or intersecting. |

---

## v2.3.0 — AI Technical & Node Mastery *(Pro — Planned)*
*Eliminate Blender's most tedious technical bottlenecks.*

| Feature | Status | What It Does |
| :--- | :---: | :--- |
| **AI Driver & Rig Expression Builder** | `Planned` | Turn *"make X react to Y"* into real Blender Drivers and custom UI sliders — automatic wheel rotation from movement, proximity light flicker, or one master controller for multiple props. |
| **AI Node-Tree Organizer & Upgrader** | `Planned` | Inspect messy Shader or Geometry Node graphs, organize stages into clean labeled NodeFrames, remove unused dead nodes, and repair deprecated Blender 4.x → 5.x sockets. |

---

## Future Exploration *(v3.0 Vision)*
*Long-term direction currently in exploration:*

- **Autonomous Multi-Step Agent Mode with Undo Checkpoints:** Give a high-level goal (e.g., *"prep this raw CAD model for a 3-angle product render"*) — BlendPal plans visible steps, executes each native tool with self-verification, and lets you roll back any single step cleanly.

---

## Design Principles
1. **100% Native Editable Output:** Every feature produces real Blender meshes, nodes, lights, cameras, keyframes, drivers, or rigs — never locked black-box assets.
2. **Closed-Loop Self-Verification:** Visual and scene checks help BlendPal catch and fix its own mistakes automatically.
3. **Flexible AI Backends:** Works with BYOK APIs (Google AI Studio, OpenRouter, OpenAI, Anthropic, DeepSeek, Custom), 1-click Local Ollama, and `$0` API-cost Subscription CLIs (Google Antigravity, Claude Code, OpenAI Codex).

---

## Request a Feature
Have a workflow you'd love BlendPal to automate? Open an issue in the **[Issues](https://github.com/krisppy/BlendPal/issues)** tab and let us know!

*Note: Roadmap items and release order may evolve based on Blender updates and community feedback.*
