# P0 左前桌桌沿遮挡贴片原型（2026-11-29）

离线美术验证：能否从现有餐厅背景中精确提取左前桌"位于人物前方"的桌沿结构，制作透明 PNG 遮挡贴片，与男顾客坐姿素材组合形成自然前后遮挡。**结论：达成**（详见 `P0_左前桌遮挡原型评审报告.md`）。全程离线，未修改 Unity 工程。

## 图片索引

| 文件 | 用途 |
|---|---|
| `01_original_scene.png` | **A 场景**：正式背景 + 男顾客坐姿（无贴片）。人物腰背压在桌沿亮线上 = 当前穿帮现状 |
| `02_table_occlusion_raw.png` | 原始轮廓提取版贴片预览（棋盘底，桌沿区 2x）。抗锯齿边缘带原背景残色 |
| `03_table_occlusion_defringe.png` | 边缘去污染版贴片预览（棋盘底）。边缘环带 RGB 用邻近内部木色中位数重着色，alpha 不动 |
| `04_composite_comparison.png` | **三联对比（A/B/C 竖排）**：A 原始背景 / B 背景+人物无贴片 / C 背景+人物+贴片。核心验收图 |
| `05_detail_comparison.png` | 4 组细节放大对照（原始版 vs 去污染版）：腰部切线、桌沿亮线、桌裙底/凳交界、桌子左端 |
| `06_alpha_mask.png` | 提取蒙版可视化（红色=半透明边缘，亮区=不透明核心，黑=透明） |
| `08_stool_check.png` | 凳子结构检查：bg+凳后件+人物+贴片+凳前件（拱形镂空）。**含双凳重影**：贴片凳件（0.88 缩放）vs bg 烘死凳错位——正式推广必须以 B1 已验收的 TableBack 擦除重建为底，详见报告 §五 |
| `09_composite_C_full.png` | **C 场景全幅**：bg + 人物 + 最终候选贴片（1920×1080 完整合成预览） |
| `left_front_table_occlusion.png` | **最终候选贴片**（defringe 版）。全幅 1920×1080 RGBA、原坐标系、有效区 x120-584 / py703-811 共 30461px |
| `left_front_table_occlusion_raw.png` | 原始提取版贴片（同 alpha，仅边缘 RGB 未处理），供对照 |
| `P0_左前桌遮挡原型评审报告.md` | 本轮完整评审报告（素材核验、算法、三问回答、推广评估） |

## 素材来源（全部实开核验，非凭文件名）

| 来源 | 尺寸 | 大小 | MD5 |
|---|---|---|---|
| `Assets/Resources/Art/Restaurant_v4/bg/bg_restaurant_empty_catrider_nocat.png`（正式流程加载版） | 1920×1080 | 2903601 | `b49c50e9beb17b0f56871125b1e11d23` |
| `Assets/Resources/Art/Restaurant_v4/skeleton_pilot/office/office_body_back.png`（男顾客背面坐姿） | 512×1024 | 401036 | `b8a9d29085550765cececbe420f1400e` |
| `Assets/Resources/Art/Restaurant_v4/skeleton_pilot/office/office_stool_front_left.png`（凳前件，仅 08 图） | 681×985 中 alpha 区 x60-228/py824-894 | 32788 | `96786365380ab40ad2ca39d05b8da6d5` |

人物锚点：显示 165×330（等比 330/1024）、x310（中心）、脚底 py908.1（臀锚 py815，B1 口径）；贴片叠放顺序 = bg → 人物 → 贴片。

## 标定数据（可复跑）

贴片由逐列强梯度边缘检测生成（`rim top` → `apron bottom` 之间整带取原像素）：

| 参数 | 值 |
|---|---|
| 搜索列范围 XL..XR | 120..585 |
| rim 顶线搜索带 | py703..728（强梯度阈值 25） |
| 桌裙底线搜索带 | py762..812（阈值 18，无梯度则取带底） |
| 检出结果 | rim top 中位 py713、桌裙底中位 py777 |
| 缺列处理 | 左右最近邻插值补洞（防弱梯度列透人，补后覆盖 30461px） |
| 边缘处理 | 2px 端部羽化（alpha）；defringe=1px 边缘环带 RGB 邻近 7×7 内部中位数重着色 |

**复跑命令**（脚本在执行方机器 `C:/tmp/p0_patch2.py`、`C:/tmp/p0_compose.py`）：

```bash
python C:/tmp/p0_patch2.py   # 生成两版贴片 + alpha.npy
python C:/tmp/p0_compose.py  # 生成 01/02/03/04/05/06/08
python C:/tmp/p0_md5s.py     # 重新生成 MD5S.md
```

MD5 清单见 `MD5S.md`。本轮无缺失文件；未推送任何 Unity 工程文件。
