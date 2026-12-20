![Tressform](docs/banner.webp)

# Tressform

[简体中文](README.md) | [English](README_EN.md) | 日本語

Tressform は、リファレンス画像を読み取り、**Blender** で薄い面を使った**アニメ調の髪**の制作、継続制作、部分修正、読み取り専用のレビューを行う Agent Skill です。単一視点と複数視点の画像に対応しています。複数視点での整合性は改善中のため、現時点では単一視点を推奨します。

- 厚みのない単層の四角ポリゴンで造形し、編集可能なコントロールメッシュと未適用のサブディビジョンを保持します。輪郭や余白に影響する細い毛束は個別に造形し、表面の毛筋や陰影はテクスチャで表現します。
- **主な機能**：リファレンス画像に見える特徴の保持、見えていない領域（側面・背面など）の補完デザイン、連続した幅広面と同一面内での分岐造形、毛束ごとの流れ・重なり順・貫通の検証、および編集可能な `.blend` ファイルの納品。
- **非対象**：リアル系ヘアーのグルーミング（パーティクルヘアー / Hair Curves）。

---

## 作例ショーケース

以下の作例はいずれも本 Skill を通じて Blender で生成したものです。ショート、ロング、猫耳ツインお団子ロング、ハイポニーテール、サイド編み込み低めお団子ヘアに加え、**Tressform と 3D 拡散モデルの比較**、**トポロジー表示**、**単一視点 vs 多視点の比較**を掲載しています。

### 1. サイド編み込み低めお団子ヘア：Tressform vs 3D 拡散モデル（同一リファレンス比較）
*入力：同一の正面単一視点リファレンス ｜ Tressform 使用モデル：GPT-6.3 Astra（高 / 極高）*

| Tressform・テクスチャ版（GPT-6.3 Astra 高 / 極高） | Tressform・クレイ 6 視点 |
| :---: | :---: |
| ![Tressform サイド編み込みお団子 - テクスチャ版](docs/showcase/braided-side-bun-astra.jpg) | ![Tressform サイド編み込みお団子 - クレイ](docs/showcase/braided-side-bun-astra-clay.jpg) |
| **3D 拡散モデル・GPT-6.3 Astra によるリテクスチャ** | **3D 拡散モデル・クレイ 6 視点** |
| ![拡散モデル サイド編み込みお団子 - Astra リテクスチャ](docs/showcase/braided-side-bun-diffusion-retextured.jpg) | ![拡散モデル サイド編み込みお団子 - クレイ](docs/showcase/braided-side-bun-diffusion-clay.jpg) |

**比較ポイント**：
- **ポリゴン数とトポロジー効率**：本例において、Tressform で制作した髪メッシュはわずか **4,280 四角ポリゴン** であるのに対し、3D 拡散モデルが生成したメッシュは **約 500 万三角ポリゴン** に達しており、データ量に数百倍の差があります。
- **構造とレイヤーの明瞭さ**：Tressform のクレイ表示では、開放薄板によるクリーンな階層構造が保たれ、背面の回り込みやサイドの編み込み・お団子・リボンの境界がはっきり分かれています。一方、拡散モデルのクレイでは背面や側後部の毛束が塊状に癒着し、お団子や後れ毛周辺に潰れ・貫通・乱れた細片が見られます。
- **テクスチャ無しでの造形成立度**：拡散モデルに GPT-6.3 Astra でテクスチャを描き直しても、クレイ表示や側面・背面に切り替えるとベースメッシュの癒着や不規則な凹凸が露呈します。Tressform はテクスチャをオフにしたクレイ状態でもシルエットと毛流れが明快に成立しています。
- **編集性と後工程への適性**：Tressform は連続した四角ポリゴンのコントロールメッシュと未適用サブディビジョンで納品されるため、シルエット微調整・毛流れに沿った UV 展開・リギングへそのまま移行できます。拡散モデルの高密度メッシュは局所修正やレイヤー別のクリーンなリギングが困難です。

### 2. 猫耳ツインお団子ロング（テクスチャ / クレイ / トポロジー）
*入力：正面の単一視点リファレンス*

| テクスチャ版（4 視点） | クレイ（4 視点） |
| :---: | :---: |
| ![猫耳ツインお団子ロング - テクスチャ版](docs/showcase/cat-ear-long-hair-textured.jpg) | ![猫耳ツインお団子ロング - クレイ](docs/showcase/cat-ear-long-hair-clay.jpg) |

**トポロジー表示（連続した開放四角ポリゴンとクリーンな面内分岐）**：

![猫耳ツインお団子ロング - トポロジー](docs/showcase/cat-ear-long-hair-topology.jpg)

### 3. レイヤーウェーブ・ロングヘア
*入力：正面の単一視点リファレンス ｜ モデル：GPT-6.3 Astra（高 / 極高）*

![レイヤーウェーブ・ロングヘア](docs/showcase/long-wavy-hair-astra.jpg)

### 4. レイヤーショートヘア（モデル比較）

| GPT-6.2 Sol（高）・単一正面視点 | GPT-6.3 Astra（高 / 極高）・単一正面視点 |
| :---: | :---: |
| ![レイヤーショートヘア - GPT-6.2 Sol](docs/showcase/short-hair-sol.jpg) | ![レイヤーショートヘア - GPT-6.3 Astra](docs/showcase/short-hair-astra.jpg) |

### 5. ハイポニーテール（単一視点 vs 多視点比較）

> **注記**：現行バージョンでは**多視点リファレンス**への最適化がまだ発展途上であり、今後のアップデートで多視点整合性と制約フローを重点的に改善する予定です。

| 単一正面視点から制作（GPT-6.3 Astra 高 / 極高） | 多視点リファレンスから制作（最適化中） |
| :---: | :---: |
| ![ハイポニーテール - 単一視点](docs/showcase/ponytail-single-view-astra.jpg) | ![ハイポニーテール - 多視点](docs/showcase/ponytail-multi-view.png) |

---

## 推奨モデルと思考レベル

- **GPT-6.3 Astra** または **GPT-6.2 Sol** を **高（High）以上** の思考レベルで使用することを推奨します。
- **シンプルな髪型**（標準的なレイヤーショートなど）：**GPT-6.2 Sol（高）** でクレイ造形まで安定して完結できます。より高品質なテクスチャを求める場合は、仕上げに **GPT-6.3 Astra** でリテクスチャするのがおすすめです。
- **複雑な髪型**（編み込み、サイドお団子、複雑なレイヤーロング、ハイポニーテールなど）：未表示角度の空間補完と複数回のリテイク精度が高い **GPT-6.3 Astra（高 / 極高）** を推奨します。
- **Gemini-4 Neon** では、サイドの編み込みの参考画像を 1 枚使ったクレイモデルのテストで、同一面からの分岐を確認しました。編み込みは、毛束が交互に上下を入れ替えているか、互いに貫通していないかを確認してください。
- **Claude シリーズ**は未検証です。

---

## モデリングフロー（A–G）

**画像の分析と領域分け**だけを行うほか、**新規制作・承認済みの作り直し**、**継続制作**、**部分修正**、**読み取り専用のレビュー・比較**を選べます。制作全体は **A–G** の 7 段階で進みます。クレイモデルを見ながら毛束の分け方を見直し、面の共有、部分的な分岐、別レイヤーでの造形を使い分けます。

解釈によって仕上がりが大きく変わる場合は、候補の経路や同じアングルのクレイ画像を[見比べて選べます](references/choice.md)。判断をエージェントに任せることもできます。[オフライン比較ツール](scripts/compare_options.py)は同期ズームと経路表示の切り替えに対応し、Python 3.9 以降の標準ライブラリまたは Blender 同梱の Python で動作します。

| 段階 | 主な作業内容 | リファレンス |
| :---: | --- | --- |
| **A** | 毛束の両側の輪郭をたどって曲がりや重なりを調べ、見えている特徴、推測した経路、自由に設計できる範囲を分けます。 | [plan.md](references/plan.md) · [visual-analysis.md](references/visual-analysis.md) |
| **B** | **ボリュームと主毛流れ**：未表示領域の経路を先に設計し、粗面・ガイドで量感と流れを同時に構築。再撮影可能な基準カメラを固定 | [envelope.md](references/envelope.md) |
| **C** | **主体となる幅広面**：連続コントロール列を構築。回り込み・隠れて再出現・合流・層移動が起きる箇所は毛束ごとに経路を検証 | [surface.md](references/surface.md) · [structure.md](references/structure.md) |
| **D** | 稜線や重なりを調整し、メッシュの分岐位置と参考視点で隙間が見え始める位置を個別に確認します。 | [deformation.md](references/deformation.md) · [layers.md](references/layers.md) · [分岐の比較](references/examples.md#overlap) |
| **E** | **技術チェック**：クレイ・ハイライト帯・トポロジー・貫通・断面、および意図しない反復や左右対称の違和感を検査 | [diagnosis.md](references/diagnosis.md) · [repetition.md](references/repetition.md) |
| **F** | **アート検収**：数値より先に画像を確認し、視認部の再現・補完設計・領域間のつながりを検証。劣化が出たら前版へロールバック | [artistic-review.md](references/artistic-review.md) |
| **G** | **マテリアルと納品**：必要に応じて毛流れに沿った UV・テクスチャ・ソリッド表示のニュートラルグレー設定・再オープン検証を実施 | [delivery.md](references/delivery.md) |

同梱のバックグラウンド検査スクリプト（読み取り専用・元の `.blend` を上書きしません）は、平行投影のクレイ / シルエット / ハイライト / パーツ色分けレンダリング、コントロール辺オーバーレイ、毛束別の交差線分解、断面 SVG 出力に対応しています。詳細は [evidence.md](references/evidence.md) と [trace.md](references/trace.md) を参照してください。

---

## 動作環境とインストール

### 動作環境
- ローカルに **Blender** がインストールされていること（バックグラウンド CLI モードで実行）。
- **外部 Python パッケージ不要**：すべてのスクリプトは Blender 同梱の Python（`bpy`、`bmesh`、`mathutils`、`numpy`）と標準ライブラリのみで動作します。
- **Windows（PowerShell）**、**macOS（zsh）**、**Linux（Bash）** に対応。`blender` が `PATH` に通っていない場合は、環境変数 `BLENDER_BIN` に実行ファイルの絶対パスを指定してください。

### インストール方法

#### 方法 1：Agent に自動インストールさせる（推奨）

以下のプロンプトを **Claude Code / Codex / Antigravity (Agy) / Cursor / DSH** などの Agent Harness にそのまま貼り付けて実行してください：

```text
Tressform Skill をインストールしてください：
1. https://github.com/Lynays/tressform.git を現在の Agent 環境に対応する skills ディレクトリへクローンし、フォルダ名を `tressform` にしてください（`tressform/SKILL.md` と `references/`、`assets/`、`scripts/`、`agents/` が揃っている状態にしてください）。
2. ローカルに Blender がインストールされているか確認してください（`blender --version` を実行し、PATH に無い場合は実行ファイルを探して `BLENDER_BIN` の設定方法を教えてください）。
3. Skill が正しく認識されたことを確認し、インストール先パスと検出された Blender のバージョンを報告してください。
```

#### 方法 2：手動でクローンする

利用している Agent の skills ディレクトリに `tressform` というフォルダ名でクローンします：

```bash
# 例：共通 Agent Skills ディレクトリへのインストール
git clone https://github.com/Lynays/tressform.git ~/.agents/skills/tressform
```

主な Agent のグローバル skills ディレクトリ例：
- **共通 / クロスツール**：`~/.agents/skills/tressform`
- **Claude Code**：`~/.claude/skills/tressform`
- **Codex**：`~/.codex/skills/tressform`
- **Antigravity (Agy)**：`~/.gemini/antigravity/skills/tressform`
- **Cursor**：`~/.cursor/skills/tressform`

### 呼び出し例

```text
$tressform を使って添付のリファレンス画像から Blender で髪をモデリングしてください。見えていない角度は自然に補完デザインし、レンダリングと形状チェックで特徴を検証・修正した上で、編集可能な .blend ファイルを納品してください。
```

---

## リポジトリ構成

```text
tressform/
├── SKILL.md              # Skill エントリーポイントと A–G フロー全体制御
├── agents/openai.yaml    # 表示名とデフォルト呼び出しプロンプト
├── references/           # 各段階のガイド・診断マニュアル・検査とクロスプラットフォーム CLI 仕様
├── assets/               # 局所造形とよくある問題の比較図（診断用リファレンス）
├── scripts/              # Blender モデリング、レンダリング、形状検査、オフライン画像比較（GPL-3.0-or-later）
├── docs/showcase/        # README 用ショーケース画像
├── LICENSE               # Skill マテリアルの利用許諾
└── scripts/COPYING       # GNU GPL v3 全文
```

---

## ライセンス

本リポジトリは**デュアルライセンス構成**を採用しています：

- **Skill マテリアル**（`SKILL.md`、`agents/`、`references/`、`assets/`、`docs/` および別途記載のないオリジナルコンテンツ）：ルートディレクトリの [LICENSE](LICENSE) が適用されます（中国語本文が正文となります）。個人・スタジオを問わず、学習・制作・有償案件や商用作品の納品に無料で利用でき、制作物自体には本ライセンスの制限は及びません。Skill マテリアル自体の販売、他プロジェクトへの組み込み・同梱、または第三者向けサービスとしての提供には事前の書面許諾が必要です（GitHub Issues よりメンテナーへご連絡ください）。
- **Python スクリプトおよび GPL コード例**（`scripts/` 配下およびドキュメント内で `SPDX-License-Identifier: GPL-3.0-or-later` が明記されたコードブロック）：個別に **GPL-3.0-or-later** が適用されます。全文は [scripts/COPYING](scripts/COPYING) をご参照ください。
