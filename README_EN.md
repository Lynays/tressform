![Tressform](docs/banner.webp)

# Tressform

[简体中文](README.md) | English | [日本語](README_JA.md) | [한국어](README_KO.md) · [Changelog](CHANGELOG_EN.md)

Tressform is an Agent Skill for analyzing references and creating, continuing, locally refining, or read-only reviewing **stylized continuous thin-sheet hair** in **Blender**. It supports full-head, regional, and single-strand builds (you can also call it using the `/tref` shorthand). Single-view references are currently recommended while multi-view consistency is being improved.

- **Approach**: Model hair with open, single-layer quad sheets of zero visual thickness, keeping the control cage editable and Subdivision Surface unapplied. Model wisps that affect the silhouette or negative space, and leave pure surface strands and shading to textures.
- **Core Capabilities**: Preserve visible reference traits, design unseen angles (such as side and back views), sculpt continuous wide surfaces with coplanar splits, verify strand paths and layer order across views, and deliver editable `.blend` files.
- **Not For**: Realistic particle hair or Hair Curves grooming.

---

## V0.3 Update Highlights

**V0.3** focuses on **full-head primary hair flow planning**, **edge-driven multi-angle strand shaping**, **single-strand / local experiment workflows**, and **better stability on models like DeepSeek** (for past release notes and V0.1 → V0.2 cross-model comparisons, see [CHANGELOG_EN.md](CHANGELOG_EN.md)):

- **Primary Hair Flow Extended to Every Major Region ([flow.md](references/flow.md))**: Instead of focusing mainly on filling unseen angles like in V0.2, **every major hair zone** now starts with coarse shapes that define origin, turns, volume, and destination. Toggling off guides and accents to check whether main flow carries smoothly across seams from multiple angles dramatically improves side, top, and back views.
- **Hair Strand Shaping Guide & 8 Visual Reference Studies ([strand-design.md](references/strand-design.md) · [strand-guide.html](assets/strand-guide.html))**: With weaker models, sometimes it's not that they can't build nice hair strands—they just genuinely don't know what a good strand looks like. So I added this visual guide to teach the agent to lay out control rows straight from both strand edges, breaking down **width, twist/roll, arch/bow, ridge profile, depth, tip taper, row spacing, and layering** across 8 clay + control-cage comparison sheets. Open the offline HTML viewer locally and toggle **"Front view only first"** to check how front silhouettes map to side depth.
- **Single-Strand / Local Experiments & Hybrid Modeling**: Adds a standalone entry mode for building just a single bang lock or hair tip (skipping unrelated full-head, neighbor-layer, and material steps); allows mixing direct vertex placement, custom procedural scripts, surface utilities, and manual shaping per region; and adds the `/tref` shorthand.
- **Real-World DeepSeek Optimization**: Clearer flow and edge constraints cut down wandering and tangled clumps—in testing on **DeepSeek V4.1 Flash-1214 (Max reasoning)**, V0.3 not only delivers much stronger fidelity and cleaner structure, it also dropped single-run time from **44m 47s** (V0.2) to **20m 34s** (see comparisons and disclaimers below).

---

## Showcase

All examples below were generated in Blender using this Skill, covering **V0.2 vs. V0.3 comparisons (complex updo, braided side bun regression check, and DeepSeek benchmarks)**, a **Tressform vs. 3D Diffusion comparison**, **cat-ear twin-bun long hair (with topology)**, **layered long wavy hair**, **layered short hair**, and a **high ponytail (single-view vs. multi-view)** (archived V0.1 → V0.2 cross-model comparisons live in [changelog/v0.2_EN.md](changelog/v0.2_EN.md)):

### 1. V0.3 Comparison: V0.2 vs. V0.3

#### ① Complex Updo Stress Test (Single-View Reference · GPT-6.3 Astra High)
*Input: A more intricate single front-view updo reference with trickier overlapping layers ｜ Pure clay 6-view renders — V0.2 on the left, V0.3 on the right*

| Reference (Single Front View) |
| :---: |
| ![Complex Updo - Reference](docs/showcase/updo-hair-ref.jpg) |

| V0.2 Clay 6-View | V0.3 Clay 6-View |
| :---: | :---: |
| ![Complex Updo - V0.2 Clay](docs/showcase/updo-hair-astra-v2-clay.jpg) | ![Complex Updo - V0.3 Clay](docs/showcase/updo-hair-astra-v3-clay.jpg) |

- **Highlights**:
  - **Front View**: Honestly, looking strictly at the front view, I personally still like V0.2's front look a bit more—but everywhere the front view doesn't show saw a huge upgrade.
  - **Side & Crown Improvements**: For the unseen **side and top** angles, V0.3 is a massive step up—side strand flow is much more logical and smooth, and even with extra detail it never gets messy; if anything, it reads much cleaner than V0.2.
  - **Back View Breakthrough**: V0.2's back updo pretty much fell apart—the back strands lacked logical flow, formed awkward shapes, and the bun drifted out of place toward the back. V0.3's back view has clear, logical strand flow that visibly gathers toward the bun and wraps into a natural tied-up feel, with a much more graceful bun silhouette overall. **V0.3 WIN.**

#### ② Braided Low Side Bun Regression Check (Same V0.2 Reference · GPT-6.3 Astra High)
*Input: Same single front-view braided low side bun reference from the V0.2 showcase ｜ Pure clay 6-view renders — V0.2 on the left, V0.3 on the right*

| V0.2 Clay 6-View | V0.3 Clay 6-View |
| :---: | :---: |
| ![Braided Low Side Bun - V0.2 Clay](docs/showcase/braided-side-bun-astra-v2-clay.jpg) | ![Braided Low Side Bun - V0.3 Clay](docs/showcase/braided-side-bun-astra-v3-clay.png) |

- **Highlights**: Same story here—across the **side, back, and crown**, V0.3's overall structure and flow are noticeably cleaner and more coherent, without losing any strand layering or fine detail.

#### ③ DeepSeek in Practice (DeepSeek V4.1 Flash-1214 · Max Reasoning)
*Input: Same single front-view braided low side bun reference ｜ Model: DeepSeek V4.1 Flash-1214 (Max reasoning) — V0.2 on the left, V0.3 on the right*

| V0.2 (DeepSeek V4.1 Flash-1214 · Max) | V0.3 (DeepSeek V4.1 Flash-1214 · Max) |
| :---: | :---: |
| ![DeepSeek V0.2 Clay](docs/showcase/braided-side-bun-deepseek-v2-clay.jpg) | ![DeepSeek V0.3 Clay](docs/showcase/braided-side-bun-deepseek-v3-clay.jpg) |

- **Quality Comparison**: On V0.2, the strands mostly mashed together into a tangled mess (especially on the side and back views). On V0.3, the result is far more faithful to the reference with much more sensible structure front, side, and back.
- **Timing & Cost Benchmark**: Running **DeepSeek V4.1 Flash-1214 (Max reasoning)**, V0.2 took **44m 47s** total while V0.3 finished in **20m 34s**—nearly twice as fast. This single V0.3 run cost roughly **3–4 RMB** in API usage.
- **Quick disclaimer (covering all my bases here)**: That 3–4 RMB cost estimate is only for this specific hairstyle—I haven't tested others. Both timings are also single-run measurements rather than multi-run averages, so I can't guarantee the same speedup in every scenario. *(Yes, I know this sounds super defensive—like ChatGPT wrote it—but I swear I actually typed it by hand.)*

<details>
<summary>Expand to view DeepSeek V0.2 vs. V0.3 timing screenshots</summary>

| V0.2 Runtime: 44m 47s | V0.3 Runtime: 20m 34s |
| :---: | :---: |
| ![DeepSeek V0.2 Timing Screenshot](docs/showcase/braided-side-bun-deepseek-v2-time.jpg) | ![DeepSeek V0.3 Timing Screenshot](docs/showcase/braided-side-bun-deepseek-v3-time.jpg) |

</details>

---

## Classic Showcases (V0.1)

### 2. Braided Low Side Bun: Tressform vs. 3D Diffusion Model (Same Reference)
*Input: Same single front-view reference ｜ Tressform Model: GPT-6.3 Astra (High / XHigh)*

| Reference (Single Front View) |
| :---: |
| ![Braided Low Side Bun - Reference](docs/showcase/braided-side-bun-ref.png) |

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

### 3. Cat-Ear Twin-Bun Long Hair (Textured / Clay / Topology)
*Input: Single front-view reference*

| Textured (4-View) | Clay (4-View) |
| :---: | :---: |
| ![Cat-Ear Twin-Bun Long Hair - Textured](docs/showcase/cat-ear-long-hair-textured.jpg) | ![Cat-Ear Twin-Bun Long Hair - Clay](docs/showcase/cat-ear-long-hair-clay.jpg) |

**Topology Showcase (Continuous Open Quad Sheets & Clean Coplanar Forks)**:

![Cat-Ear Twin-Bun Long Hair - Topology](docs/showcase/cat-ear-long-hair-topology.jpg)

### 4. Layered Long Wavy Hair
*Input: Single front view ｜ Model: GPT-6.3 Astra (High / XHigh)*

| Reference (Single Front View) | Result (GPT-6.3 Astra High / XHigh) |
| :---: | :---: |
| ![Layered Long Wavy Hair - Reference](docs/showcase/long-wavy-hair-ref.jpg) | ![Layered Long Wavy Hair](docs/showcase/long-wavy-hair-astra.jpg) |

### 5. Layered Short Hair (Model Comparison)

| Reference (Single Front View) | GPT-6.2 Sol (High) · Single Front View | GPT-6.3 Astra (High / XHigh) · Single Front View |
| :---: | :---: | :---: |
| ![Layered Short Hair - Reference](docs/showcase/short-hair-ref.png) | ![Layered Short Hair - GPT-6.2 Sol](docs/showcase/short-hair-sol.jpg) | ![Layered Short Hair - GPT-6.3 Astra](docs/showcase/short-hair-astra.jpg) |

### 6. High Ponytail (Single-View vs. Multi-View)

> **Note**: Multi-view reference support in the current version is still being refined and will be improved in upcoming updates.

| Single Front View (GPT-6.3 Astra High / XHigh) | Multi-View Reference (Work in Progress) |
| :---: | :---: |
| ![High Ponytail - Single View](docs/showcase/ponytail-single-view-astra.jpg) | ![High Ponytail - Multi-View](docs/showcase/ponytail-multi-view.png) |

---

## Recommended Models & Reasoning Effort

- **Primary Recommendations**: **GPT-6.3 Astra** or **GPT-6.2 Sol** at **High** reasoning effort or above.
  - **Simpler hairstyles** (e.g., standard layered short hair): **GPT-6.2 Sol (High)** reliably completes the clay model; for higher-quality textures, repainting with **GPT-6.3 Astra** is recommended.
  - **Complex hairstyles** (e.g., braids, intricate updos, side buns, layered long hair, high ponytails): **GPT-6.3 Astra (High / XHigh)** is recommended for the strongest visual fidelity, unseen-angle inference, and multi-pass refinement.
- **Gemini Series (Verified Since V0.2)**:
  - **Gemini-4 Neon**: Consistently builds clean layering and shared-sheet forks on complex single-view side-braid references; for dense braids, still check alternating strand crossings and intersections (see V0.1 → V0.2 comparisons in [changelog/v0.2_EN.md](changelog/v0.2_EN.md)).
  - **Gemini Helium (Extra High)**: Benefits noticeably from the upgraded reference analysis and dynamic grouping workflow, achieving much cleaner overall volume, layering, and back wrap-around.
- **DeepSeek Series (Optimized in V0.3)**:
  - **DeepSeek V4.1 Flash-1214 (Max reasoning)**: V0.3 delivers a clear leap over V0.2 in structural logic and fidelity without tangling strands into one clump. In the single-run braided side bun test, it finished in **20m 34s** at roughly **3–4 RMB** in API cost (single-case measurement only; cost and time will vary by hairstyle). That said, I still think DeepSeek's output needs some manual touch-up afterward—if you already know how to model and don't have a paid AI subscription, DeepSeek can be a pretty solid option.
- **Claude Models**: Not tested yet (out of concern for account bans).

---

## Workflow Overview

Choose **Reference analysis** for an image-only study, **New build or approved redo**, **Single-strand or local shaping experiment**, **Continue**, **Local refinement**, or **Read-only review and comparison**. Full builds follow stages **A–G**: start with visual grouping on the reference, then revisit the plan on the clay model to decide where to share a wide sheet, fork a section, or separate layers.

When two readings would lead to visibly different shapes, the agent can [show you the alternatives](references/choice.md) using proposed paths or matched clay views, or you can delegate the choice. The [offline comparison tool](scripts/compare_options.py) supports synchronized zoom and optional path overlays using only the Python 3.9+ standard library or Blender's bundled Python.

| Stage | Focus | Reference |
| :---: | --- | --- |
| **A** | **Reading & Visual Grouping**: Trace both edges of a lock through turns and occlusions; separate visible features, inferred continuations, and free-design zones | [plan.md](references/plan.md) · [visual-analysis.md](references/visual-analysis.md) |
| **B** | **Volume & Primary Flow**: Establish origin, turns, volume, and destination across all major hair zones with coarse forms, and lock reproducible reference cameras | [envelope.md](references/envelope.md) · [flow.md](references/flow.md) |
| **C** | **Primary Wide Sheets**: Design width, cross-section, twist, and depth from both strand edges; trace full paths across wraps, merges, and layer changes | [surface.md](references/surface.md) · [structure.md](references/structure.md) · [strand-design.md](references/strand-design.md) |
| **D** | **Internal Shaping & Layering**: Adjust ridges and overlaps; separately verify where the mesh forks and where the gap first opens in the reference view | [deformation.md](references/deformation.md) · [layers.md](references/layers.md) · [Fork comparison](references/examples.md#overlap) |
| **E** | **Technical Verification**: Inspect clay renders, specular ribbons, topology, intersections, cross-sections, and unintended repetition/mirroring | [diagnosis.md](references/diagnosis.md) · [repetition.md](references/repetition.md) |
| **F** | **Artistic Review**: Put aside the initial plan and re-inspect the clean reference alongside clay renders; check visible accuracy, inferred regions, and cross-zone transitions | [artistic-review.md](references/artistic-review.md) |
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

### Usage Examples

*(You can use `/tref` in place of `$tressform` as a chat shorthand.)*

**Full Build (Recommended)**:

```text
Use $tressform to build an editable hairstyle in Blender from the attached reference. Establish primary hair flow first, then sculpt strands and layers, show visual comparisons when key shapes are ambiguous, verify the clay renders, and deliver a .blend file.
```

**Single-Strand / Local Experiment (New in V0.3)**:

```text
Use $tressform to build just a single bang strand: fuller at the top, flipping toward the side near the bottom, with the tip kicking outward. Keep the mesh editable and show me front, three-quarter, and right-side clay renders.
```

**Pre-Modeling Reference Analysis Only**:

```text
Use $tressform to analyze the strand grouping, coplanar forks, and independent layers in this reference image first, and highlight any ambiguous areas for me to confirm before starting Blender.
```

---

## Repository Structure

```text
tressform/
├── SKILL.md              # Skill entry point and A–G workflow overview
├── CHANGELOG_EN.md       # Release overview & index (available in ZH / EN / JA / KO)
├── changelog/            # Per-version release notes & archived comparisons (v0.1 / v0.2 / v0.3)
├── agents/openai.yaml    # Display name and default trigger prompt
├── references/           # Stage guides, primary flow, strand shaping guide, visual analysis & diagnostics
├── assets/               # 8 strand-shaping visual studies, offline viewer (strand-guide.html) & diagnostic figures
├── scripts/              # Blender modeling, rendering, geometry checks & offline image comparison (GPL-3.0-or-later)
├── docs/showcase/        # Showcase renders and version comparison figures for README & Changelog
├── LICENSE               # License for Skill materials
└── scripts/COPYING       # Full GNU GPL v3 text
```

---

## Licensing

This repository uses a **dual-license structure**:

- **Skill Materials** (`SKILL.md`, `agents/`, `references/`, `assets/`, `docs/`, `changelog/`, and other original materials without a separate notice): Governed by [LICENSE](LICENSE) (the Chinese terms govern). Individuals and studios may freely use the Skill to learn, create, and deliver commercial work and commissions without restriction on their output. Selling access to the Skill, bundling/integrating it into other projects, or offering it as a hosted service requires prior written permission (please contact the maintainer via GitHub Issues).
- **Python Scripts & GPL Code Examples** (`scripts/` and code blocks marked `SPDX-License-Identifier: GPL-3.0-or-later`): Separately licensed under **GPL-3.0-or-later**. See [scripts/COPYING](scripts/COPYING) for full terms.
