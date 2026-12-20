![Tressform](docs/banner.webp)

# Tressform

[简体中文](README.md) | English | [日本語](README_JA.md)

Tressform is an Agent Skill for analyzing references and creating, refining, or reviewing **stylized thin-sheet hair** in **Blender**. It works with single-view and multi-view references. We currently recommend a single view while we improve consistency across views.

- Model hair with open, single-layer quad sheets. Keep the control cage editable and subdivision unapplied. Model wisps that change the silhouette or negative space and use textures for surface detail and shading.
- **Core Capabilities**: Preserve visible reference traits, design unseen angles (such as side and back views), sculpt continuous wide surfaces with coplanar splits, verify strand paths and layer order across views, and deliver editable `.blend` files.
- **Not For**: Realistic particle hair or Hair Curves grooming.

---

## Showcase

All examples below were generated in Blender using this Skill, covering short hair, long wavy hair, cat-ear twin-bun long hair, a high ponytail, a braided low side bun, plus a **Tressform vs. 3D Diffusion comparison**, **quad topology breakdown**, and **single-view vs. multi-view comparison**:

### 1. Braided Low Side Bun: Tressform vs. 3D Diffusion Model (Same Reference)
*Input: Same single front-view reference ｜ Tressform Model: GPT-6.3 Astra (High / XHigh)*

| Tressform · Textured (GPT-6.3 Astra High / XHigh) | Tressform · Clay 6-View |
| :---: | :---: |
| ![Tressform Braided Low Side Bun - Textured](docs/showcase/braided-side-bun-astra.jpg) | ![Tressform Braided Low Side Bun - Clay](docs/showcase/braided-side-bun-astra-clay.jpg) |
| **3D Diffusion · Retextured by GPT-6.3 Astra** | **3D Diffusion · Clay 6-View** |
| ![Diffusion Braided Low Side Bun - Retextured by Astra](docs/showcase/braided-side-bun-diffusion-retextured.jpg) | ![Diffusion Braided Low Side Bun - Clay](docs/showcase/braided-side-bun-diffusion-clay.jpg) |

**Key Comparison Takeaways**:
- **Polycount & Topology Efficiency**: In this example, the Tressform hair mesh uses only **4,280 quads**, whereas the 3D diffusion model produces **nearly 5 million triangles**—a difference of orders of magnitude.
- **Structure & Layer Clarity**: Tressform's clay render keeps clean open thin-sheet layering with clear wrap-around flow across the back, distinct braids, side bun, and ribbons. In contrast, the diffusion clay mesh fuses the back and side strands into a solid mass with pinched, intersecting, and noisy strips around the bun and loose strands.
- **Shape Integrity Without Textures**: Even after GPT-6.3 Astra repaints the diffusion model's texture to improve the front look, inspecting the clay or side/back views reveals underlying fused blobs and uneven surfaces. Tressform's silhouette and flow hold up cleanly in pure clay without textures.
- **Editability & Downstream Pipeline**: Tressform delivers an editable continuous quad control cage with unapplied Subsurf—ready for silhouette tweaks, flow-aligned UVs, and rigging—whereas dense diffusion meshes are difficult to edit locally or rig cleanly by layer.

### 2. Cat-Ear Twin-Bun Long Hair (Textured / Clay / Topology)
*Input: Single front-view reference*

| Textured (4-View) | Clay (4-View) |
| :---: | :---: |
| ![Cat-Ear Twin-Bun Long Hair - Textured](docs/showcase/cat-ear-long-hair-textured.jpg) | ![Cat-Ear Twin-Bun Long Hair - Clay](docs/showcase/cat-ear-long-hair-clay.jpg) |

**Topology Showcase (Continuous Open Quad Sheets & Clean Coplanar Forks)**:

![Cat-Ear Twin-Bun Long Hair - Topology](docs/showcase/cat-ear-long-hair-topology.jpg)

### 3. Layered Long Wavy Hair
*Input: Single front view ｜ Model: GPT-6.3 Astra (High / XHigh)*

![Layered Long Wavy Hair](docs/showcase/long-wavy-hair-astra.jpg)

### 4. Layered Short Hair (Model Comparison)

| GPT-6.2 Sol (High) · Single Front View | GPT-6.3 Astra (High / XHigh) · Single Front View |
| :---: | :---: |
| ![Layered Short Hair - GPT-6.2 Sol](docs/showcase/short-hair-sol.jpg) | ![Layered Short Hair - GPT-6.3 Astra](docs/showcase/short-hair-astra.jpg) |

### 5. High Ponytail (Single-View vs. Multi-View)

> **Note**: Multi-view reference support in the current version is still being refined and will be improved in upcoming updates.

| Single Front View (GPT-6.3 Astra High / XHigh) | Multi-View Reference (Work in Progress) |
| :---: | :---: |
| ![High Ponytail - Single View](docs/showcase/ponytail-single-view-astra.jpg) | ![High Ponytail - Multi-View](docs/showcase/ponytail-multi-view.png) |

---

## Recommended Models & Reasoning Effort

- Recommended: **GPT-6.3 Astra** or **GPT-6.2 Sol** at **High** reasoning effort or above.
- **Simpler hairstyles** (e.g., standard layered short hair): **GPT-6.2 Sol (High)** reliably completes the clay model; for higher-quality textures, repainting with **GPT-6.3 Astra** is recommended.
- **Complex hairstyles** (e.g., braids, side buns, intricate layered long hair, high ponytails): **GPT-6.3 Astra (High / XHigh)** is recommended for stronger 3D inference on unseen angles and multi-pass refinement.
- **Gemini-4 Neon** produced shared-sheet forks in a clay test using one side-braid reference. Check the braid for alternating crossings and intersections between strands.
- **Claude models** have not been tested.

---

## Workflow Overview

Choose **Reference analysis** for an image-only study, **New build or approved redo**, **Continue**, **Local refinement**, or **Read-only review and comparison**. Full builds follow stages **A–G**. The agent revisits the initial grouping on the clay model and decides when to use a shared sheet, fork a section, or separate layers.

When two readings would lead to visibly different shapes, the agent can [show you the alternatives](references/choice.md) using proposed paths or matched clay views. You can also delegate the choice. The [offline comparison tool](scripts/compare_options.py) supports synchronized zoom and optional path overlays. It runs with the Python 3.9+ standard library or Blender’s bundled Python.

| Stage | Focus | Reference |
| :---: | --- | --- |
| **A** | Trace both edges of a lock through turns and occlusions. Separate visible features from inferred paths and open design choices. | [plan.md](references/plan.md) · [visual-analysis.md](references/visual-analysis.md) |
| **B** | **Volume & Primary Flow**: Plan missing-view paths first, block out volume and direction together, and lock reproducible reference cameras | [envelope.md](references/envelope.md) |
| **C** | **Primary Wide Sheets**: Build continuous control rows; trace full strand paths wherever hair wraps, hides/reappears, merges, or switches layers | [surface.md](references/surface.md) · [structure.md](references/structure.md) |
| **D** | Shape ridges and overlaps. Check where the mesh forks and where the gap first appears in the reference view. | [deformation.md](references/deformation.md) · [layers.md](references/layers.md) · [Fork comparison](references/examples.md#overlap) |
| **E** | **Technical Verification**: Inspect clay renders, specular ribbons, topology, intersections, cross-sections, and unintended repetition/mirroring | [diagnosis.md](references/diagnosis.md) · [repetition.md](references/repetition.md) |
| **F** | **Artistic Review**: Inspect images before reading metrics; check visible accuracy, inferred regions, and cross-zone transitions, rolling back on regressions | [artistic-review.md](references/artistic-review.md) |
| **G** | **Materials & Delivery**: Set up flow-aligned UVs, textures, neutral-gray solid viewport display, and reopen-file verification | [delivery.md](references/delivery.md) |

Read-only background inspection scripts (never saving over your `.blend` file) render orthographic clay/silhouette/gloss/part-ID views, control-edge overlays, per-strand intersection studies, and cross-section SVGs. See [evidence.md](references/evidence.md) and [trace.md](references/trace.md).

---

## Requirements & Installation

### Requirements
- Local **Blender** installation (invoked in background CLI mode).
- **Zero third-party Python dependencies**: All scripts use Blender's bundled Python (`bpy`, `bmesh`, `mathutils`, `numpy`) and the standard library.
- Cross-platform support for **Windows (PowerShell)**, **macOS (zsh)**, and **Linux (Bash)**. If `blender` is not on `PATH`, set `BLENDER_BIN` to the absolute path of the Blender executable.

### Installation

#### Option 1: Let Your Agent Install It (Recommended)

Paste the following prompt into **Claude Code, Codex, Antigravity (Agy), Cursor, DSH**, or any compatible Agent harness:

```text
Please install the Tressform skill for me:
1. Clone https://github.com/Lynays/tressform.git into the appropriate skills directory for this agent harness, keeping the folder name `tressform` (so `tressform/SKILL.md` exists along with `references/`, `assets/`, `scripts/`, and `agents/`).
2. Verify that Blender is installed locally (`blender --version`; if it is not on PATH, locate the Blender executable and tell me what to set for `BLENDER_BIN`).
3. Confirm that the skill is loaded and ready, then report the install path and detected Blender version.
```

#### Option 2: Manual Installation

Clone this repository into your agent's skills directory as `tressform`:

```bash
# Example: shared Agent Skills directory
git clone https://github.com/Lynays/tressform.git ~/.agents/skills/tressform
```

Common global skills paths by harness:
- **Shared / Cross-Agent**: `~/.agents/skills/tressform`
- **Claude Code**: `~/.claude/skills/tressform`
- **Codex**: `~/.codex/skills/tressform`
- **Antigravity (Agy)**: `~/.gemini/antigravity/skills/tressform`
- **Cursor**: `~/.cursor/skills/tressform`

### Usage Example

```text
Use $tressform to model the hairstyle from the attached reference image in Blender, design the unseen angles, verify visible features with renders and geometry checks, iterate as needed, and deliver an editable .blend file.
```

---

## Repository Structure

```text
tressform/
├── SKILL.md              # Skill entry point and A–G workflow overview
├── agents/openai.yaml    # Display name and default trigger prompt
├── references/           # Stage guides, diagnostics, evidence & cross-platform CLI docs
├── assets/               # Diagnostic comparison figures for local modeling issues
├── scripts/              # Blender modeling, rendering, geometry checks and offline image comparison (GPL-3.0-or-later)
├── docs/showcase/        # Showcase renders for README
├── LICENSE               # License for Skill materials
└── scripts/COPYING       # Full GNU GPL v3 text
```

---

## Licensing

This repository uses a **dual-license structure**:

- **Skill Materials** (`SKILL.md`, `agents/`, `references/`, `assets/`, `docs/`, and other original materials without a separate notice): Governed by [LICENSE](LICENSE) (the Chinese terms govern). Individuals and studios may freely use the Skill to learn, create, and deliver commercial work and commissions without restriction on their output. Selling access to the Skill, bundling/integrating it into other projects, or offering it as a hosted service requires prior written permission (please contact the maintainer via GitHub Issues).
- **Python Scripts & GPL Code Examples** (`scripts/` and code blocks marked `SPDX-License-Identifier: GPL-3.0-or-later`): Separately licensed under **GPL-3.0-or-later**. See [scripts/COPYING](scripts/COPYING) for full terms.
