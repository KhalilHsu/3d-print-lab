# 3D Print Lab

个人 3D 打印实验田，记录多色打印、GIS 地形与城市肌理建模、AMS 换料优化与切片测试等实验项目。

## 实验一：温州城市肌理（25 × 25 km · 1:125,000）

基于公开 GIS 高程、地表覆盖与路网数据生成的温州（瓯江、江心屿、鹿城核心区及周边山体）3D 城市肌理模型，面向 **Bambu Lab P2S（0.4 mm 喷嘴）+ AMS 三色 PLA** 打印方案进行了分层与低换料对比实验。

### 预览对比

| `anti/` 方案（装裱合体预览） | `codex/温州/` 方案（装配预览） |
| :---: | :---: |
| ![anti 装裱合体预览](anti/温州25Km城市肌理_装裱合体预览.png) | ![codex 装配预览](codex/温州/温州城市肌理_装配预览.png) |

| `anti/` 极简 3 次换料版预览 | `anti/` 40 mm 核心区原比例试打样 |
| :---: | :---: |
| ![极简3次换料版预览](anti/温州25Km城市肌理_极简3次换料版预览.png) | ![40mm 核心区试打样预览](anti/温州核心区_40mm原比例试打样_预览.png) |

### 目录与模型清单

#### `anti/`
- [温州25Km城市肌理.3mf](anti/温州25Km城市肌理.3mf) — 1:125,000 完整版（盘 1：200 × 200 mm 主体；盘 2：230 × 230 mm `Wenzhou` 定制背板；AMS 低换料优化，约 9 次换料）
- [温州25Km城市肌理_P2S极简3次换料版.3mf](anti/温州25Km城市肌理_P2S极简3次换料版.3mf) — 极简 3 次换料优化版（含 230 × 230 mm 背板）
- [温州核心区_40mm原比例试打样_P2S.3mf](anti/温州核心区_40mm原比例试打样_P2S.3mf) — 江心屿 + 瓯越大桥 + 鹿城 CBD 40 × 40 mm 原比例快速打样块
- 预览图：[俯视](anti/温州25Km城市肌理_俯视预览.png) / [3D 斜视](anti/温州25Km城市肌理_3D斜视预览.png) / [装裱合体](anti/温州25Km城市肌理_装裱合体预览.png) / [极简 3 次换料版](anti/温州25Km城市肌理_极简3次换料版预览.png) / [40 mm 试打样](anti/温州核心区_40mm原比例试打样_预览.png)

#### `codex/温州/`
- [温州城市肌理_1比125000.3mf](codex/温州/温州城市肌理_1比125000.3mf) — 1:125,000 分层配色完整版（盘 1：200 × 200 mm 城市主体，AMS 换料 3 次；盘 2：230 × 230 × 2 mm 暖白背板）
- [温州全图_P2S_AMS三次换料验证_35.5mm.3mf](codex/温州/温州全图_P2S_AMS三次换料验证_35.5mm.3mf) — 全图缩放至 35.5 mm 的 AMS 三次换料验证样块
- [模型说明.txt](codex/温州/模型说明.txt) — 详细切片层高配色、用料估算与地理数据说明
- 预览图：[装配预览](codex/温州/温州城市肌理_装配预览.png)

## 实验二：江苏丹阳城市肌理（25 × 25 km · 1:125,000 · v2 矢量重构版）

以东经 `119.598°`、北纬 `32.008°` 为中心，覆盖**京杭大运河—九曲河—丹金溧漕河—香草河**十字水网枢纽、主城区/开发区、练湖与东北部水晶山/嘉山丘陵（高程约 3.5× 立体强化）。全套采用矢量多边形挤出与 `manifold3d` 河道布尔切割，并完全对齐 Bambu Lab P2S 防串色调优配置（开启擦料塔及 2 mm 裙边、`flush_into_infill=0`、`flush_multiplier=0.9`、盘 2 背板居中 `(128, 128)`）。

### 丹阳预览

| 装裱合体预览（230 mm `Danyang` 背板） | 俯视预览（标准低换料版） |
| :---: | :---: |
| ![丹阳装裱合体预览](anti/丹阳/丹阳25Km城市肌理_装裱合体预览.png) | ![丹阳俯视预览](anti/丹阳/丹阳25Km城市肌理_俯视预览.png) |

| P2S 极简 3 次换料版预览 | 40 mm 核心区原比例试打样（大运河十字枢纽） |
| :---: | :---: |
| ![丹阳极简3次换料版预览](anti/丹阳/丹阳25Km城市肌理_极简3次换料版预览.png) | ![丹阳40mm核心区试打样预览](anti/丹阳/丹阳核心区_40mm原比例试打样_预览.png) |

### 丹阳模型清单（`anti/丹阳/`）

- [丹阳25Km城市肌理.3mf](anti/丹阳/丹阳25Km城市肌理.3mf) — 1:125,000 标准低换料版（盘 1：200 × 200 mm 主体，36.7 万面，**7 次** AMS 换料、约 `2h 46m` / `66.2 g`；盘 2：居中 230 × 230 mm `Danyang` 定制背板，`0` 次换料）
- [丹阳25Km城市肌理_P2S极简3次换料版.3mf](anti/丹阳/丹阳25Km城市肌理_P2S极简3次换料版.3mf) — 极简 **3 次**换料版（每模型层严格单色，约 `2h 27m` / `68.9 g`，含居中 230 × 230 mm 背板）
- [丹阳核心区_40mm原比例试打样_P2S.3mf](anti/丹阳/丹阳核心区_40mm原比例试打样_P2S.3mf) — 大运河—九曲河—丹金溧漕河核心 5 × 5 km 原比例试打样（纯矢量 7,356 面，**2 次**换料、约 `22m 34s` / `4.0 g`）
- [模型说明.txt](anti/丹阳/模型说明.txt) — 详细 v2 矢量建模工艺、切片实测参数与数据合规致谢
- 预览图：[装裱合体](anti/丹阳/丹阳25Km城市肌理_装裱合体预览.png) / [俯视](anti/丹阳/丹阳25Km城市肌理_俯视预览.png) / [3D 斜视](anti/丹阳/丹阳25Km城市肌理_3D斜视预览.png) / [极简 3 次换料版](anti/丹阳/丹阳25Km城市肌理_极简3次换料版预览.png) / [40 mm 试打样](anti/丹阳/丹阳核心区_40mm原比例试打样_预览.png)

### 打印参考

- **软件**：在 Bambu Studio 中以工程方式直接打开 `.3mf`
- **推荐配置**：Bambu Lab P2S · 0.4 mm 喷嘴 · 0.16 mm Standard · 纹理 PEI 热床（已内置擦料塔、`flush_into_infill=0`、`flush_multiplier=0.9`、`detect_thin_wall=1`）
- **三色 PLA 映射**：
  - 材料 1：暖白 / 白色（街区高度带、背板）
  - 材料 2：灰色（平原、道路、山体）
  - 材料 3：深蓝灰 / 黑色（基底、水系）

### 公开地理数据致谢

- **地表高程**：Copernicus DEM GLO-30 (`https://doi.org/10.5270/ESA-c5d3d65`). Produced using Copernicus WorldDEM-30 © DLR e.V. 2010–2014 and © Airbus Defence and Space GmbH 2014–2018 provided under COPERNICUS by the European Union and ESA; all rights reserved.
- **建成区与水体**：ESA WorldCover 2021 v200 (`https://doi.org/10.5281/zenodo.7254221`). © ESA WorldCover project 2021 / Contains modified Copernicus Sentinel data (2021) processed by ESA WorldCover consortium. Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
- **道路与桥梁**：© OpenStreetMap contributors ([ODbL 1.0](https://www.openstreetmap.org/copyright)), via [OpenFreeMap](https://openfreemap.org/) / [OpenMapTiles](https://openmaptiles.org/).
