![Tressform](docs/banner.webp)

# Tressform

简体中文 | [English](README_EN.md) | [日本語](README_JA.md)

Tressform 是一款 Blender Agent Skill，可根据单张或多视图参考分析、制作、续做、局部修整或只读评审**风格化连续薄面头发**。目前推荐使用单视图参考，多视图的一致性仍在改进中。

> An Agent Skill for analyzing, building, refining, and reviewing stylized continuous thin-sheet anime hair in Blender from single-view or multi-view references.

- **定位**：用开放的单层四边面塑形，视觉零厚度，保留可编辑控制网格与未应用的细分修改器；影响轮廓或留白的细发可单独建面，纯表面细丝与明暗交由贴图表现。
- **核心能力**：保留参考图可见特征、自主设计未展示区域（如侧面与背面）、塑造连续宽面与共面分流、逐束验证发流路径与层序穿插，并交付可编辑的 `.blend` 工程。
- **不适用**：写实毛发梳理（Particle Hair / Hair Curves Grooming）。

---

## V0.3 基础发流与发片造型

- **[基础发流](references/flow.md)**　每个主要发区都先用粗形交代来向、转折、体积和落点。关掉引导线与点缀，再从不同角度检查发流能否跨过接缝。
- **[发片造型图解](references/strand-design.md)**　从左右两侧边缘设计控制排。八组图例比较宽度、扭转、弓高、峰线、纵深、收势、排距和层次。下载后在浏览器打开[离线图册](assets/strand-guide.html)，勾选“先只看正面”试着判断侧面形状。
- **单片与局部实验**　可以只制作一片刘海或一段发梢。按区域选择直接排点、自写程序或手工修形，用同机位灰模检查变化。

> 试一试　用 $tressform 只做一片刘海，上段饱满，下段翻向侧面，发梢朝外。保留可编辑网格，给我看正面、斜侧和右侧灰模。

---

## V0.2 更新内容

本次 **V0.2** 更新围绕**开做前的立绘读图、共面分叉控制、关键歧义交互决策**以及**跨模型稳健性**进行了重点升级：

- **完善开做前的立绘视觉分析与分束流程（[visual-analysis.md](references/visual-analysis.md)）**：新增独立的**读图与分区**入口；按**整头 → 中层 → 细节**三种尺度观察原图，沿发束两侧轮廓“从梢回追、从支撑顺查”，结合 T 形遮挡判据区分表面笔触、宽面起伏、共面分叉与独立层；并确立“**保留造型、允许改案**”原则，随灰模实际观感主动修订分束，不再死守初稿片数。
- **解耦「拓扑分叉」与「可见开口」（[分叉对照](references/examples.md#overlap)）**：分别控制峰线分化、基础网格开叉排与参考视角首次见缝位置，新增同一拓扑下的「较早展开 vs 分后继续搭接」灰模与控制边对照图；同时允许影响外轮廓与脸侧留白的细发单独建面。
- **新增关键造型歧义「看图选择」与离线对比工具（[choice.md](references/choice.md) · [compare_options.py](scripts/compare_options.py)）**：当局部存在两种会明显改变成品造型的解释时，Agent 可在原图绘制虚线候选路径或输出同机位灰模请用户拍板（也可由用户委托自主决定）；配套零第三方依赖的离线 HTML 对比页，支持同步放大局部与路径开关。
- **增强跨模型适配与中轻量模型表现**：更清晰的读图步骤与分阶段验收约束显著降低了对超强推理能力的依赖——不仅让旗舰模型（**GPT-6.3 Astra**）做出更丰富的层次与更高的视觉还原度，也让 **Gemini-4 Neon** 以及能力稍弱的 **Gemini Helium（Extra High）** 在复杂编发低发髻上的成模质量实现大幅提升。

---

## 效果展示

以下案例均由本 Skill 驱动 Blender 生成，覆盖**新版 vs 旧版 Skill 跨模型对比**、**Tressform vs 3D 扩散模型对比**、**猫耳双团子长发（含拓扑展示）**、**层次波浪长发**、**层次短发**与**高马尾（单视图 vs 多视图）**：

### 1. V0.2 更新对比：V0.1 vs V0.2（同一侧编发低发髻单视图参考）
*输入：同一张单视图正视参考图 ｜ 均为纯灰模 6 视图，左为 V0.1、右为 V0.2*

#### ① GPT-6.3 Astra（High）· 旗舰模型细节与视觉还原度提升

| V0.1（GPT-6.3 Astra） | V0.2（GPT-6.3 Astra High） |
| :---: | :---: |
| ![V0.1 - GPT-6.3 Astra 灰模](docs/showcase/braided-side-bun-astra-clay.jpg) | ![V0.2 - GPT-6.3 Astra High 灰模](docs/showcase/braided-side-bun-astra-v2-clay.jpg) |

- **变化要点**：相比 V0.1 灰模，V0.2 在**前额刘海分层、脸侧细发与头顶呆毛走势**上细节明显更丰富，侧编发股间交错与低发髻衔接更紧凑立体，背面绕向侧发髻的宽面流向层次更饱满，整体剪影与视觉还原度显著提高。

#### ② Gemini-4 Neon · 复杂发型分层与连贯性跃升

| V0.1（Gemini-4 Neon） | V0.2（Gemini-4 Neon） |
| :---: | :---: |
| ![V0.1 - Gemini-4 Neon 灰模](docs/showcase/braided-side-bun-neon-v1-clay.jpg) | ![V0.2 - Gemini-4 Neon 灰模](docs/showcase/braided-side-bun-neon-v2-clay.jpg) |

- **变化要点**：V0.1 前额发片偏宽厚僵硬、侧面与背部大块过渡生硬；V0.2 借助更清晰的立绘分束与灰模改案机制，前额与脸侧碎发层次更轻盈分明，背面绕回低发髻的流向连贯自然，顶视与侧视的整体体量也显著收顺。

#### ③ Gemini Helium（Extra High）· 能力稍弱模型的专项优化

| V0.1（Gemini Helium Extra High） | V0.2（Gemini Helium Extra High） |
| :---: | :---: |
| ![V0.1 - Gemini Helium Extra High 灰模](docs/showcase/braided-side-bun-helium-v1-clay.jpg) | ![V0.2 - Gemini Helium Extra High 灰模](docs/showcase/braided-side-bun-helium-v2-clay.jpg) |

- **变化要点**：V0.1 在背面与侧视容易出现鼓胀的整块“圆壳/头盔感”，顶视结构较松散；V0.2 有效消除了背面圆壳，转化为顺势收向低发髻的分层宽面，同时前额与脸侧碎发细节更丰富、侧影轮廓更贴合设定。

---

## V0.1 效果展示

### 2. 侧编发低发髻：Tressform vs 3D 扩散模型（同参考图详细对比）
*输入：同一张单视图正视参考图 ｜ Tressform 模型：GPT-6.3 Astra（高 / 极高）*

| 参考图（单视图正视） |
| :---: |
| ![侧编发低发髻 - 参考图](docs/showcase/braided-side-bun-ref.png) |

| Tressform · 贴图版（GPT-6.3 Astra 高 / 极高） | Tressform · 灰模 6 视图 |
| :---: | :---: |
| ![Tressform 侧编发低发髻 - 贴图版](docs/showcase/braided-side-bun-astra.jpg) | ![Tressform 侧编发低发髻 - 灰模](docs/showcase/braided-side-bun-astra-clay.jpg) |
| **3D 扩散模型 · GPT-6.3 Astra 重绘贴图** | **3D 扩散模型 · 灰模 6 视图** |
| ![扩散模型侧编发低发髻 - Astra 重绘贴图](docs/showcase/braided-side-bun-diffusion-retextured.jpg) | ![扩散模型侧编发低发髻 - 灰模](docs/showcase/braided-side-bun-diffusion-clay.jpg) |

**对比要点**：
- **面数与拓扑量级**：本例中 Tressform 做出的头发仅 **4,280 个四边面**，而扩散模型生成的网格高达**接近 500 万个三角面**，体量差距超过数百倍。
- **结构与层序清晰度**：Tressform 灰模保持干净的开放薄面分层，背面绕回发流、侧编发、低发髻与丝带边界明确；扩散模型灰模中背面与侧后发束粘连为实心体块，发髻与下垂碎发处存在明显的挤压、穿插与杂乱条带。
- **脱离贴图后的造型成立度**：即使请 GPT-6.3 Astra 为扩散模型重新绘制贴图，正面观感有所改善，但切到灰模或侧/背面视角仍会暴露底模粘连与不规则起伏；Tressform 在关闭贴图后的纯灰模下造型依然利落成立。
- **可编辑性与后续管线**：Tressform 输出连续四边面控制网格与未应用细分，便于直接微调轮廓、展开顺流 UV 与绑骨；扩散模型生成的致密网格难以直接做局部修型与干净的分层绑定。

### 3. 猫耳双团子长发（贴图 / 灰模 / 拓扑全展示）
*输入：单张发型正视图*

| 贴图版（4 视图） | 灰模（4 视图） |
| :---: | :---: |
| ![猫耳双团子长发 - 贴图版](docs/showcase/cat-ear-long-hair-textured.jpg) | ![猫耳双团子长发 - 灰模](docs/showcase/cat-ear-long-hair-clay.jpg) |

**拓扑展示（连续开放四边面与宽面分叉）**：

![猫耳双团子长发 - 拓扑展示](docs/showcase/cat-ear-long-hair-topology.jpg)

### 4. 层次波浪长发
*输入：单张发型正视图 ｜ 模型：GPT-6.3 Astra（高 / 极高）*

| 参考图（单视图正视） | 成品（GPT-6.3 Astra 高 / 极高） |
| :---: | :---: |
| ![层次波浪长发 - 参考图](docs/showcase/long-wavy-hair-ref.jpg) | ![层次波浪长发](docs/showcase/long-wavy-hair-astra.jpg) |

### 5. 层次短发（模型效果对比）

| 参考图（单视图正视） | GPT-6.2 Sol（高）· 单张正视图 | GPT-6.3 Astra（高 / 极高）· 单张正视图 |
| :---: | :---: | :---: |
| ![层次短发 - 参考图](docs/showcase/short-hair-ref.png) | ![层次短发 - GPT-6.2 Sol](docs/showcase/short-hair-sol.jpg) | ![层次短发 - GPT-6.3 Astra](docs/showcase/short-hair-astra.jpg) |

### 6. 高马尾（单视图 vs 多视图对比）

> **说明**：当前版本对**多视图参考**的适配仍在完善中，后续会重点更新优化多视图一致性与约束流程。

| 单张正视图制作（GPT-6.3 Astra 高 / 极高） | 多视图参考制作（适配优化中） |
| :---: | :---: |
| ![高马尾 - 单视图](docs/showcase/ponytail-single-view-astra.jpg) | ![高马尾 - 多视图](docs/showcase/ponytail-multi-view.png) |

---

## 推荐模型与思考度

- **主力推荐**：**GPT-6.3 Astra** 或 **GPT-6.2 Sol**，思考度设为 **高（High）及以上**。
  - **简单发型**（如常规层次短发）：**GPT-6.2 Sol（高）** 即可稳定完成灰模；若追求更精致的贴图，建议由 **GPT-6.3 Astra** 重绘。
  - **复杂发型**（如编发、侧盘发髻、复杂层次长发、高马尾等）：推荐使用 **GPT-6.3 Astra（高 / 极高）**，在立绘细节还原、缺视图空间补全与多轮返工上表现最稳健。
- **Gemini 系列（新版 Skill 实测可用）**：
  - **Gemini-4 Neon**：新版 Skill 在复杂侧编发单视图参考上表现大幅提升，能够稳定做出分层与共面分叉；编发类高频交错区域仍建议复核各股的交替顺序与穿插。
  - **Gemini Helium（极高 / Extra High）**：受益于新版立绘分析与动态分束优化，能力稍弱的模型也能较好完成整体体量、分层与背面绕回（见上方对比图）。
- **Claude 系列**：怕被封号，没试过。

---

## 建模流程

可以只做**读图与分区**，也可以选择**新建或获准重做**、**单片或局部造型实验**、**续做**、**局部修整**或**只读评审与比较**。完整建模按 **A–G** 推进：先按图划分发束，再随灰模决定哪些共用宽面、哪些局部分叉、哪些需要独立分层。

如果两种解释会明显改变造型，Agent 会按[看图选择](references/choice.md)展示候选路径或同机位灰模，也可直接委托 Agent 自主取舍。[离线对比工具](scripts/compare_options.py)支持同步放大局部和切换路径标记，可用 Python 3.9+ 标准库或 Blender 内置 Python 运行。

| 阶段 | 核心内容 | 参考文档 |
| :---: | --- | --- |
| **A** | **读图与视觉分束**：沿发束两侧追踪转折与遮挡，区分可见特征、推测延续与自由设计区域 | [plan.md](references/plan.md) · [visual-analysis.md](references/visual-analysis.md) |
| **B** | **发量与主发流**　确定各主要发区的来向、转折、体积和落点，用粗形验证，固定可复拍的参考机位 | [envelope.md](references/envelope.md) · [flow.md](references/flow.md) |
| **C** | **主体宽面**　从两侧边缘设计带宽、截面与扭转。用侧视核对纵深，沿绕回、汇聚和换层处追踪完整路径 | [surface.md](references/surface.md) · [structure.md](references/structure.md) · [strand-design.md](references/strand-design.md) |
| **D** | **内部塑形与搭接分叉**：调整峰线和搭接，分别核对网格的拓扑分叉排与参考视角首次见缝位置 | [deformation.md](references/deformation.md) · [layers.md](references/layers.md) · [分叉对照](references/examples.md#overlap) |
| **E** | **技术复验**：检查灰模、亮带、拓扑、穿插、截面及同步/镜像重复疑点 | [diagnosis.md](references/diagnosis.md) · [repetition.md](references/repetition.md) |
| **F** | **艺术验收**：放下初稿重看原图与灰模，分别核验可见还原度、补全设计与跨区衔接，退步即回退 | [artistic-review.md](references/artistic-review.md) |
| **G** | **材质与交付**：按需完成发流 UV、贴图、实体中性灰设置与重开工程验证 | [delivery.md](references/delivery.md) |

配套后台取证脚本（纯只读、不保存源 `.blend`）提供正交多视图灰模/剪影/亮带/分色渲染、控制边投影、逐束拆解交线与截面 SVG 生成，详见 [evidence.md](references/evidence.md) 与 [trace.md](references/trace.md)。

---

## 环境要求与安装

### 环境要求
- 本机安装 **Blender**（后台命令行模式运行）。
- **无需安装第三方 Python 包**：所有脚本均使用 Blender 内置 Python（`bpy`、`bmesh`、`mathutils`、`numpy`）及标准库。
- 支持 **Windows（PowerShell）**、**macOS（zsh）** 与 **Linux（Bash）**；如 Blender 不在默认 `PATH` 中，可通过环境变量 `BLENDER_BIN` 指定可执行文件绝对路径。

### 安装方式

#### 方式一：交给 Agent 自动安装（推荐）

直接把下面这段提示词发给 **Claude Code / Codex / Antigravity (Agy) / Cursor / DSH** 等任意 Agent Harness，让它自动完成安装与环境核查：

```text
请帮我安装 Tressform Skill：
1. 将 https://github.com/Lynays/tressform.git 克隆到当前 Agent 环境对应的 skills 目录，并保持目录名为 tressform（确保 SKILL.md 位于 tressform/SKILL.md，保留 references/、assets/、scripts/ 和 agents/）。
2. 检查本机是否已安装 Blender（运行 blender --version；若不在 PATH 中，查找常见安装路径并告诉我如何设置 BLENDER_BIN）。
3. 确认 Skill 已被正确识别后，向我汇报安装路径、Blender 版本以及可以直接开始使用的提示。
```

#### 方式二：手动克隆安装

将本仓库克隆到你的 Agent Skills 目录，并保持目录名为 `tressform`：

```bash
# 示例：安装到通用 Agent Skills 目录
git clone https://github.com/Lynays/tressform.git ~/.agents/skills/tressform
```

不同 Agent 常见全局 Skills 目录参考：
- **通用 / 跨工具**：`~/.agents/skills/tressform`
- **Claude Code**：`~/.claude/skills/tressform`
- **Codex**：`~/.codex/skills/tressform`
- **Antigravity (Agy)**：`~/.gemini/antigravity/skills/tressform`
- **Cursor**：`~/.cursor/skills/tressform`

### 调用示例

**完整制作（推荐）**：

```text
用 $tressform 按参考图制作可编辑的 Blender 发型。根据灰模调整分束，关键造型有歧义时给我看图选择，复查并交付 .blend 文件。
```

**仅做开做前的立绘分析与分区**：

```text
用 $tressform 先分析这张参考图的发束结构、共面分叉与独立层关系，标出有歧义的局部让我确认，先不启动 Blender。
```

---

## 仓库结构

```text
tressform/
├── SKILL.md              # Skill 主入口与 A–G 流程总控
├── agents/openai.yaml    # Agent 展示名与默认触发提示词
├── references/           # 各阶段规范、视觉分析、看图选择、诊断手册与跨平台 CLI 说明
├── assets/               # 局部造型、共面分叉与常见问题的正反对照示意图（供诊断参考）
├── scripts/              # Blender 建模、渲染、几何检查与离线图片对比（GPL-3.0-or-later）
├── docs/showcase/        # README 效果展示图与新旧版本对比图
├── LICENSE               # Skill 材料使用许可
└── scripts/COPYING       # GNU GPL v3 全文
```

---

## 许可说明

本仓库采用**双许可结构**：

- **Skill 材料**（`SKILL.md`、`agents/`、`references/`、`assets/`、`docs/` 及其他未另行标明许可的原创内容）：适用根目录下的 [LICENSE](LICENSE)。个人和工作室可免费用于学习、创作、接单与交付商业作品（作品本身不受约束）；出售 Skill 材料、捆绑整合进其他项目或将其作为托管服务向第三方提供需事先取得书面授权（请通过本仓库 Issues 联系维护者）。
- **Python 脚本与 GPL 代码示例**（`scripts/` 目录及文档中标注 `SPDX-License-Identifier: GPL-3.0-or-later` 的代码块）：单独适用 **GPL-3.0-or-later**，全文见 [scripts/COPYING](scripts/COPYING)。
