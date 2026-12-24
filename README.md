![Tressform](docs/banner.webp)

# Tressform

简体中文 | [English](README_EN.md) | [日本語](README_JA.md) | [한국어](README_KO.md) · [更新日志 / Changelog](CHANGELOG.md)

Tressform 是一款 Blender Agent Skill，可根据单张或多视图参考分析、制作、续做、局部修整或只读评审**风格化连续薄面头发**，支持整头、局部或单张发片造型（对话中可使用 `/tref` 简称调用）。目前推荐使用单视图参考，多视图的一致性仍在改进中。

> An Agent Skill for analyzing, building, refining, and reviewing stylized continuous thin-sheet anime hair in Blender from single-view or multi-view references.

- **定位**：用开放的单层四边面塑形，视觉零厚度，保留可编辑控制网格与未应用的细分修改器；影响轮廓或留白的细发可单独建面，纯表面细丝与明暗交由贴图表现。
- **核心能力**：保留参考图可见特征、自主设计未展示区域（如侧面与背面）、塑造连续宽面与共面分流、逐束验证发流路径与层序穿插，并交付可编辑的 `.blend` 工程。
- **不适用**：写实毛发梳理（Particle Hair / Hair Curves Grooming）。

---

## V0.3 更新内容

这次 **V0.3** 对**全发区基础发流设计、发片边缘与多角度造型控制、单个发片/局部实验入口**以及对 **DeepSeek 等模型的稳定性**进行了升级（完整历史版本记录与 V0.1 → V0.2 跨模型对比请见 [CHANGELOG.md](CHANGELOG.md)）：

- **基础发流规划扩展至全部主要发区（[flow.md](references/flow.md)）**：从 V0.2 侧重补全未展示区域，扩展到对**每一个主要发区**先用粗形明确来向、转折、体积与落点；在主体阶段关掉引导线与点缀，从多角度检查发流能否顺畅跨过接缝，显著提升了侧面、头顶与背面等非正视角度的结构连贯性。
- **新增发片的造型图解与 8 组对比图册（[strand-design.md](references/strand-design.md) · [strand-guide.html](assets/strand-guide.html)）**：对于弱一点的模型有些时候不是他们做不出好看的发片，而是他们不知道好看的发片长什么样，于是我加入了这个以指导 Agent 从左右两侧边缘直接布置控制排，通过 8 组灰模与控制网对照图拆解**宽度、扭转、弓高、峰线、纵深、收势、排距与层次**；下载后可用浏览器打开离线图册，勾选「先只看正面」核对正面轮廓与侧面纵深的对应关系。
- **支持单片 / 局部造型实验与多方法混用**：新增独立的「单片或局部造型实验」入口（例如只试作一片刘海或一段发梢，跳过无关的整头、邻层与材质步骤）；支持按发区灵活选用或混用直接排点、自写几何程序、底层曲面工具与手工修形；同时新增对话简称 `/tref`。
- **针对 DeepSeek 等模型的实测优化**：更清晰的主发流与边缘控制约束减少了模型在复杂结构上的走弯路与发束杂糅——在 **DeepSeek V4.1 Flash-1214（思考度 Max）** 实测中，不仅成模还原度与结构合理性大幅提升，单次实测耗时也从 V0.2 的 **44 分 47 秒** 缩短至 **20 分 34 秒**（详见下方对比与说明）。

---

## 效果展示

以下案例均由本 Skill 驱动 Blender 生成，覆盖 **V0.2 vs V0.3 更新对比（含复杂盘发、侧编发回归与 DeepSeek 实测）**、**Tressform vs 3D 扩散模型对比**、**猫耳双团子长发（含拓扑展示）**、**层次波浪长发**、**层次短发**与**高马尾（单视图 vs 多视图）**（V0.1 → V0.2 跨模型对比归档见 [changelog/v0.2.md](changelog/v0.2.md)）：

### 1. V0.3 更新对比：V0.2 vs V0.3

#### ① 高难度复杂盘发对照（单视图参考 · GPT-6.3 Astra High）
*输入：结构更复杂、局部层次较难辨别的单视图正视盘发参考图 ｜ 均为纯灰模 6 视图，左为 V0.2、右为 V0.3*

| 参考图（单视图正视） |
| :---: |
| ![复杂盘发 - 参考图](docs/showcase/updo-hair-ref.jpg) |

| V0.2 灰模 6 视图 | V0.3 灰模 6 视图 |
| :---: | :---: |
| ![复杂盘发 - V0.2 灰模](docs/showcase/updo-hair-astra-v2-clay.jpg) | ![复杂盘发 - V0.3 灰模](docs/showcase/updo-hair-astra-v3-clay.jpg) |

- **变化要点**：
  - **正面观感**：单看正视图，诚实的来说个人其实更喜欢 V0.2 的正面表现，但是侧面等看不到的地方有了更好的提升。
  - **侧面与头顶提升**：对于正视图未能直接体现的**侧面与顶部**区域，V0.3 带来了极大质量提升——侧面发丝走向更符合逻辑、更加顺滑，细节增多的同时没有产生凌乱感，整体观感反而比 V0.2 更加干净。
  - **背面结构质变**：V0.2 的背面盘发出现了较明显的崩坏，后脑发丝走向缺少逻辑、形体怪异，盘发位置也错位到了后方；而 V0.3 的背面发丝走向清晰合理，能直观看到后脑头发逐渐汇聚到盘发处、再自然形成扎束感，盘发本身的形体也更加优美。V0.3 WIN

#### ② 侧编发低发髻回归对照（同 V0.2 单视图参考 · GPT-6.3 Astra High）
*输入：与 V0.2 展示相同的侧编发低发髻单视图参考图 ｜ 纯灰模 6 视图，左为 V0.2、右为 V0.3*

| V0.2 灰模 6 视图 | V0.3 灰模 6 视图 |
| :---: | :---: |
| ![侧编发低发髻 - V0.2 灰模](docs/showcase/braided-side-bun-astra-v2-clay.jpg) | ![侧编发低发髻 - V0.3 灰模](docs/showcase/braided-side-bun-astra-v3-clay.png) |

- **变化要点**：提升方向与复杂盘发一致——无论是**侧面、背面还是头顶**，V0.3 的整体结构与发流走向都更加清晰、干净，同时发丝层次与局部细节也没有减少。

#### ③ DeepSeek 的实际表现（DeepSeek V4.1 Flash-1214 · 思考度 Max）
*输入：同一侧编发低发髻单视图参考图 ｜ 模型：DeepSeek V4.1 Flash-1214（思考度 Max），左为 V0.2、右为 V0.3*

| V0.2（DeepSeek V4.1 Flash-1214 · Max） | V0.3（DeepSeek V4.1 Flash-1214 · Max） |
| :---: | :---: |
| ![DeepSeek V0.2 灰模](docs/showcase/braided-side-bun-deepseek-v2-clay.jpg) | ![DeepSeek V0.3 灰模](docs/showcase/braided-side-bun-deepseek-v3-clay.jpg) |

- **质量对比**：V0.2 版本下各区发束基本杂糅成了一团（侧面与背面结构错乱明显）；V0.3 版本的成品还原度明显更高，前后与侧面的发流结构合理得多。
- **耗时与成本实测**：在 **DeepSeek V4.1 Flash-1214（思考度 Max）** 下，本次实测中 V0.2 总耗时 **44 分 47 秒**，V0.3 总耗时 **20 分 34 秒**，完成速度几乎快了一倍；V0.3 本次单次制作实测 API 费用约 **3–4 元人民币**。
- **叠甲**：上述 3–4 元的花费仅针对本例这一张发型，其他发型我没有测试；上述执行时间也仅各测试了一次，未做多次重复测试，因此不代表全部情况下都能获得同等幅度的提速。（虽然这句话看起来防御性拉满，但这真的是我手打的。）

<details>
<summary>展开查看 DeepSeek V0.2 vs V0.3 实测耗时截图</summary>

| V0.2 耗时：44 分 47 秒 | V0.3 耗时：20 分 34 秒 |
| :---: | :---: |
| ![DeepSeek V0.2 耗时截图](docs/showcase/braided-side-bun-deepseek-v2-time.jpg) | ![DeepSeek V0.3 耗时截图](docs/showcase/braided-side-bun-deepseek-v3-time.jpg) |

</details>

---

## 经典案例展示（V0.1）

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
  - **复杂发型**（如编发、复杂盘发、侧盘发髻、复杂层次长发、高马尾等）：推荐使用 **GPT-6.3 Astra（高 / 极高）**，在立绘细节还原、缺视图空间补全与多轮返工上表现最稳健。
- **Gemini 系列（V0.2 起实测可用）**：
  - **Gemini-4 Neon**：在复杂侧编发单视图参考上能够稳定做出分层与共面分叉；编发类高频交错区域仍建议复核各股的交替顺序与穿插（V0.1 → V0.2 对比见 [changelog/v0.2.md](changelog/v0.2.md)）。
  - **Gemini Helium（极高 / Extra High）**：受益于新版立绘分析与动态分束优化，能力稍弱的模型也能较好完成整体体量、分层与背面绕回。
- **DeepSeek 系列（V0.3 专项优化）**：
  - **DeepSeek V4.1 Flash-1214（思考度 Max）**：V0.3 相比 V0.2 在结构合理性与还原度上改善显著，避免发束杂糅成团；在侧编发低发髻单次实测中耗时 **20 分 34 秒**、API 花费约 **3–4 元**（仅单次单案例实测，不同发型耗时与费用可能存在差异）。另外我认为 DeepSeek 做出来的成品仍需要事后人工进行一定调整。如果你本身会建模，并且没有订阅 AI 会员的情况下，那么使用 DeepSeek 或许是不错的选择。
- **Claude 系列**：怕被封号，没试过。

---

## 建模流程

可以只做**读图与分区**，也可以选择**新建或获准重做**、**单片或局部造型实验**、**续做**、**局部修整**或**只读评审与比较**。完整建模按 **A–G** 推进：先按图划分发束，再随灰模决定哪些共用宽面、哪些局部分叉、哪些需要独立分层。

如果两种解释会明显改变造型，Agent 会按[看图选择](references/choice.md)展示候选路径或同机位灰模，也可直接委托 Agent 自主取舍。[离线对比工具](scripts/compare_options.py)支持同步放大局部和切换路径标记，可用 Python 3.9+ 标准库或 Blender 内置 Python 运行。

| 阶段 | 核心内容 | 参考文档 |
| :---: | --- | --- |
| **A** | **读图与视觉分束**：沿发束两侧追踪转折与遮挡，区分可见特征、推测延续与自由设计区域 | [plan.md](references/plan.md) · [visual-analysis.md](references/visual-analysis.md) |
| **B** | **发量与主发流**：确定各主要发区的来向、转折、体积和落点，用粗形验证，固定可复拍的参考机位 | [envelope.md](references/envelope.md) · [flow.md](references/flow.md) |
| **C** | **主体宽面**：从两侧边缘设计带宽、截面、扭转与纵深，搭连续控制排；沿绕回、汇聚和换层处追踪完整路径 | [surface.md](references/surface.md) · [structure.md](references/structure.md) · [strand-design.md](references/strand-design.md) |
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

*(对话中均可用 `/tref` 替代 `$tressform` 作为简称)*

**完整制作（推荐）**：

```text
用 $tressform 按参考图制作可编辑的 Blender 发型。先确定主发流，再塑造发片与层次，关键歧义给我看图选择，复查灰模并交付 .blend 文件。
```

**单片 / 局部造型实验（V0.3 新增）**：

```text
用 $tressform 只做一片刘海，上段饱满，下段翻向侧面，发梢朝外。保留可编辑网格，给我看正面、斜侧和右侧灰模。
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
├── CHANGELOG.md          # 各版本更新简介与历史日志索引（含中/英/日/韩版本）
├── changelog/            # 各版本详细更新说明与历史对比归档（v0.1 / v0.2 / v0.3）
├── agents/openai.yaml    # Agent 展示名与默认触发提示词
├── references/           # 各阶段规范、基础发流、发片造型图解、视觉分析、看图选择与诊断手册
├── assets/               # 发片造型 8 组对比图与离线图册（strand-guide.html）、诊断示意图
├── scripts/              # Blender 建模、渲染、几何检查与离线图片对比（GPL-3.0-or-later）
├── docs/showcase/        # README 与历史 Changelog 效果展示及对比图
├── LICENSE               # Skill 材料使用许可
└── scripts/COPYING       # GNU GPL v3 全文
```

---

## 许可说明

本仓库采用**双许可结构**：

- **Skill 材料**（`SKILL.md`、`agents/`、`references/`、`assets/`、`docs/`、`changelog/` 及其他未另行标明许可的原创内容）：适用根目录下的 [LICENSE](LICENSE)。个人和工作室可免费用于学习、创作、接单与交付商业作品（作品本身不受约束）；出售 Skill 材料、捆绑整合进其他项目或将其作为托管服务向第三方提供需事先取得书面授权（请通过本仓库 Issues 联系维护者）。
- **Python 脚本与 GPL 代码示例**（`scripts/` 目录及文档中标注 `SPDX-License-Identifier: GPL-3.0-or-later` 的代码块）：单独适用 **GPL-3.0-or-later**，全文见 [scripts/COPYING](scripts/COPYING)。
