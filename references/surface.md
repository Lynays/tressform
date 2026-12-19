# C · 主体构造与局部测量

## 主面

从支撑面或束点起笔，按 B 的路径与截面铺面。发量可由多片形成，保留有意的卷心、分流和透空。临时头壳只作支撑。存在绕行、汇聚、跨遮挡或换层时，为独立路径留出带宽，进入 D 前完成[拆解与组合检查](structure.md)。拆分依据见[分层](layers.md)。

**先检查 B 中尚未成形的区段。** 在同一机位关掉引导线和点缀，比较粗形与主体灰模。检查主流在何处改变边界、弧度、层序或收束。若设计有明显转向，而灰模只有通用圆壳，先移动连续横排、改变两侧边与峰线轨迹。仅控制线方向正确不能通过 C。设定要求平整时，看转动中的弧面和底缘是否接得上。

- 先放根部、接触区、最宽点、转向、离开点、分叉与末端的控制横排。纵边沿发流，横边管截面。参考视角定投影，侧视调纵深，斜看遮挡。先校正主曲线，按轮廓与反光需要增加局部密度。
- 每排独立调左右边界和截面弓高。允许一侧继续贴合，另一侧提前外展。宽度峰值、弓高峰值、抬升与扭转无需同步。连续多排渐变，局部浅槽应淡出。截面翻到背面形成管状感时先减弓高、核对列序与扭转。
- 贴合段可直接从支撑面采样每列位置，沿局部法线偏移。过渡到自由段时逐排减弱支撑权重。主面不加厚，不以闭合椭球或背壳支撑轮廓。
- 关闭点缀、覆盖片、描边和材质，保留主发区与必要的编股、束点。按[取证与复拍](evidence.md)检查最宽点、额前开口、侧后体积、主流转折和末端重心。每处缺失回到对应控制排，主体通过再按 [D 局部塑形](deformation.md)加入次级结构。

## 可选 Blender Python 构造器

手工推点、现有工具或直接生成网格都可用。脚本建模可从绝对路径加载 [surface.py](../scripts/surface.py)。下面是拓扑用法测试，数值和等高分叉只为验证接口。在独立场景运行，替换控制排后再用于作品。

```python
# SPDX-License-Identifier: GPL-3.0-or-later
import bpy, runpy
api = runpy.run_path(str(skill_dir / "scripts" / "surface.py"))
Sheet, section = api["Sheet"], api["section"]
def row(x, y, z, left, right, n, bow):
    return section(n, (x,y,z), (0,0,-1), (1,0,0), (left,right), bow)

grid = Sheet(row(0,0,2, .75,.8, 8,.15))
edge = grid.advance(grid.root, row(0,.1,1, .85,.95, 8,.2))
a, b = grid.fork(edge, 3)
a = grid.advance(a, row(-.48,.08,.35, .28,.29, 3,.06))
b = grid.advance(b, row(.37,.02,.25, .48,.47, 5,.12))
grid.advance(a, row(-.38,.02,-.2, .01,.008, 3,.002))
grid.advance(b, row(.2,-.08,-.6, .012,.01, 5,.002))
obj = grid.build("Flow", bpy.context.collection, levels=1)
```

- 先把 `skill_dir` 设为指向本 Skill 的 `pathlib.Path`。构造器仅创建对象和可选细分，不清场、不写盘、不生成贴图。新建时自行归组并保留源控制数据。
- `section(n, center, tangent, side, spans, bow, offset)` 采样 n+1 个点。切向指向发梢，横向从左到右，切向叉乘横向得到弓高方向。spans 是导向点到两端的正距离。可用 `offset(u)` 叠加起伏，端点返回零可锁住边界。也可给构造器直接传入不规则三维点列。
- 用 `side = api["transport"](side, tangent, roll=增量角度)` 延续横向，角度单位为度。相邻排切向几乎平行于旧横向时，先检查是否漏了转折排，再重新指定横向。检查列序与表面法线。
- `advance` 接收一条活动边和相同点数的新排，返回下一排索引。保存各排索引可追踪纵向边链。`fork(edge, 3, 8)` 按当前排局部顶点位置切分，输出各支共享端点的活动边，原边随即失效。只在下一排分离，在后续任意一支上可再次分叉。构造器不判断自交、层间距和审美。
- 改现有模型时先确认形态键、权重、UV 和修改器依赖。优先局部移动已有控制点，避免随意改变顶点序号。

## 定位曲率变化

已知折点区域的控制网格纵向顶点序列时，按[命令约定](evidence.md)运行 [measure_flow.py](../scripts/measure_flow.py)。示例编号只对应上方测试网格。

```powershell
Invoke-BlenderHairCheck measure_flow.py --object Flow --path 0 9 18 28 --path 8 17 27 37 --report flow.json
```

```bash
run_blender_hair_check measure_flow.py --object Flow --path 0 9 18 28 --path 8 17 27 37 --report flow.json
```

每条路径至少三个相邻顶点。沿网格边从根到尖追踪，不跨越相邻分支。报告给出世界空间排距、转角、单位弧长的切向变化 `curvature` 和相邻曲率向量变化率 `change_per_unit`。后者在首个内点没有前值。仅测基础网格，无法反映细分或变形后的亮带。相同尺度下，拿异常点与上下游、邻列、修改前后对比。局部峰值只用于定位，不能跨发型套用阈值。
