# REDWideGamutRGB / Log3G10 → Rec.709 物理胶片还原 3D LUT 合集（v5.2 · 内建 `-1.7 EV`）

> 本仓库提供 **29 款**电影级物理胶片还原 3D LUT（共 **58 个 `.cube` 文件**，每款同时包含 **`65×65×65`** 后期精调版与 **`33×33×33`** 监看版，全部 29 款配方相互独立无重复），专为 **RED R3D** 与 **尼康 Z 系列 R3D NE** 视频工作流打造。
>
> **`v5.2` 重大升级**：全量升级至 **SpektraLab V2** 单级场景线性物理直算管线（开启物理眩光与 DIR 耦合器、引入 `Minilab 65³` / `Negative Hue` 校准相纸模型、新增 Portra `160NC / 160VC / 400NC / 400VC` 及精选暗房相纸配对），并基于实拍 16-bit R3D（含 `+2.0~+2.3 EV` 高曝光画面）与 Nikon N-Log 静帧完成校准：相纸白点由 v1 的 `~216` 温和提亮至 **`239.3 / 255`**，暗部去底灰但不压死黑位，实拍高曝光静帧 `0.0000%` 高光硬裁。
>
> **系列配套仓库**：
> - 尼康 N-Log `BT.2020 → Rec.709 (-1.7 EV)` 3D LUT（v5.2 双机精准匹配）：[N-log_to_Rec.709_FilmLike_3DLut](https://github.com/baigeili341-dev/N-log_to_Rec.709_FilmLike_3DLut)
> - 尼康机内直出自定义优化校准 `.NP3`（v5.1 同源 29 配方）：[Nikon_filmlike_looks](https://github.com/baigeili341-dev/Nikon_filmlike_looks)
> - Windows 物理胶片模拟引擎修改版：[Film-Simulation](https://github.com/baigeili341-dev/Film-Simulation)

![R3D 实拍 29 款胶片模拟总览](previews/All29-v5.2-R3D-1.jpg)
![R3D 实拍场景 1 对比（Official vs v1 vs v5.1 vs v5.2）](previews/Compare-v5.2-R3D-1.jpg)
![R3D 实拍高曝光场景对比（原曝光 +2.2~2.3 EV 与 -0.5 EV 线性预调）](previews/Compare-v5.2-R3D-3-raw-and-m0.5EV.jpg)

---

## 核心技术规格（v5.2 实测）

| 参数项 | 规格说明 |
|---|---|
| **输入色彩空间** | `REDWideGamutRGB` + `Log3G10`（RED IPP2 Rev C 官方标准） |
| **输出色彩空间** | `Rec.709` 原色 + 纯 `Gamma 2.4`（BT.1886 标准） |
| **内建曝光补偿** | **`-1.7 EV`**（专供前期拍摄手动向右曝光 ETTR **`+1.7 EV`** 后一步拉回） |
| **3D 网格精度** | **`65×65×65`**（274,625 格点，达芬奇 / PR / FCPX 后期精调）+ **`33×33×33`**（35,937 格点，外置监视器 / 尼康 ZR 机内监看；全部偶数索引共享格点与 65³ 逐值一致） |
| **影调定标** | `0 EV` 18% 灰锚定在 **`121.04—124.72 / 255`**（精准对齐官方基准）；相纸白点校准至 **`239.34 / 255`**（~94% IRE，`tanh` 柔和肩部 + 高光色度保护）；趾部底灰清理不压死深黑胶片 |
| **跨系统一致性** | 与同系列 `N-Log (-1.7 EV)` v5.2 LUT 同款对拍：18% 灰卡最大通道差 **`8.85×10⁻¹⁰`**，24 色卡四面体 `RED 65³ vs Nikon 65³` 平均色差 **$\Delta E_{00} = 0.1548$**；`RED 65³` 对物理直渲染平均 **$\Delta E_{00} = 0.1782$** |
| **覆盖胶片** | 29 款全独立 SpektraLab V2 配方（6 款电影卷 / 15 款经典彩负含 Portra NC & VC / 4 款反转正片 / 4 款黑白负片），29 个唯一 SHA-256 |

---

## 为什么内建 `-1.7 EV`？（ETTR 实战拍摄指南）

在尼康 R3D NE / RED Log3G10 视频拍摄中，为了获得更纯净的暗部信噪比与更充分的高光保护，常见做法是在前期拍摄时**向右曝光（ETTR）手动增加 `+1.7 EV`**，后期再拉回标准曝光。

本套 LUT 直接将 **`-1.7 EV` 线性曝光补偿**精准融合进胶片物理显影前级：

- **常规 0 EV 的 18% 灰卡**：场景线性 `0.18`，对应 `Log3G10 = 0.333333`。
- **前期手动 `+1.7 EV` 拍摄的 18% 灰卡**：场景线性 `0.18 × 2^1.7 ≈ 0.584822`，精确对应 **`Log3G10 = 0.442306`**。
- **套用本套 `-1.7 EV` LUT 后**：`0.442306` 处的灰卡精准落回每款胶片自身的标准 0 EV 中灰亮度，同时向上仍保留约 **+8.3 EV** 的高光宽容度，即便实拍偏亮至 `+2.2~+2.3 EV` 依然顺滑滚降不死白。

> **非 `+1.7 EV` 素材用法**：若素材按正常 `0 EV` 拍摄，在 LUT **之前的节点**在线性域补加 `+1.7 EV`；若实拍偏亮至 `+2.2~+2.3 EV`，在 LUT 前轻微预调 `-0.5 EV` 即可精准还原最佳反差与色彩密度。

---

## 目录结构

```text
.
├── 65x65x65/                # 29 个 65³ 高精度 .cube（达芬奇 / PR / FCPX / 剪映）
├── 33x33x33/                # 29 个 33³ 轻量化 .cube（监视器 / 机内监看）
├── previews/                # v5.2 实拍 16-bit R3D 29 配方总览图与多版本对比图
├── SPEKTRAFILM_LICENSE.txt  # 上游胶片配置原始许可证（CC BY-SA 4.0）
├── CHANGELOG.txt            # 版本变更记录
└── README.md
```

---

## 全部 29 款 LUT 清单（v5.2）

所有文件名均采用 `<胶片基名>_RWG_Log3G10_to_Rec709_m1.7EV_<65|33>.cube` 统一命名：

### 一、电影卷 · Kodak Vision3 / Verita / CineStill（6 款）

| # | 文件基名 | 胶片 + 相纸 / 拷贝片 | +1.7 EV 中灰输出（BT.1886 R/G/B） | 风格特点 |
|---:|---|---|---|---|
| 1 | `Kodak_Vision3_50D_2383` | Vision3 50D + Kodak 2383 | 0.479 / 0.481 / 0.482 | 细腻低感日光电影卷配经典 2383 拷贝片 |
| 2 | `Kodak_Vision3_200T_2383` | Vision3 200T + Kodak 2383 | 0.480 / 0.482 / 0.483 | 室内/夜景钨丝灯电影卷，清冷青蓝调 |
| 3 | `Kodak_Vision3_250D_2383` | Vision3 250D + Kodak 2383 | 0.478 / 0.480 / 0.481 | 百搭日光电影主力卷，青橙影调均衡 |
| 4 | `Kodak_Vision3_500T_2383` | Vision3 500T + Kodak 2383 | 0.479 / 0.480 / 0.481 | 经典高感夜景电影卷，暗部扎实、高光柔和 |
| 5 | `Kodak_Verita_200D_2383` | Kodak Verita 200D + Kodak 2383 | 0.480 / 0.481 / 0.482 | 柔和通透的日光电影负片 |
| 6 | `CineStill_800T_SupraEndura` | CineStill 800T + Kodak Supra Endura | 0.483 / 0.483 / 0.483 | 改配 Supra Endura 静态相纸，与 500T 2383 完全独立 |

### 二、经典静态彩色负片（15 款，SpektraLab V2 校准管线 + 精选相纸）

| # | 文件基名 | 胶片 + 相纸 | +1.7 EV 中灰输出（BT.1886 R/G/B） | 风格特点 |
|---:|---|---|---|---|
| 7 | `Kodak_Portra_160` | Kodak Portra 160 + Portra Endura | 0.484 / 0.483 / 0.483 | 柔和细腻低反差人像，干净通透肤色 |
| 8 | `Kodak_Portra_160NC` | Kodak Portra 160NC + Portra Endura | 0.484 / 0.483 / 0.483 | 自然清淡中性彩负，柔顺过渡 |
| 9 | `Kodak_Portra_160VC_SupraEndura` | Kodak Portra 160VC + Supra Endura | 0.481 / 0.482 / 0.481 | 鲜艳增强版 Portra 160，色彩明快 |
| 10 | `Kodak_Portra_400` | Kodak Portra 400 + Portra Endura（Minilab 65³） | 0.483 / 0.482 / 0.482 | 全能自然暖调人像与旅拍，V2 标定管线 |
| 11 | `Kodak_Portra_400NC` | Kodak Portra 400NC + Portra Endura | 0.484 / 0.483 / 0.483 | 低饱和自然人像与婚礼纪实 |
| 12 | `Kodak_Portra_400VC_SupraEndura` | Kodak Portra 400VC + Supra Endura | 0.482 / 0.482 / 0.482 | 浓郁明快的高反差 Portra 400 |
| 13 | `Kodak_Portra_800` | Kodak Portra 800 + Portra Endura | 0.484 / 0.483 / 0.483 | 略饱和温暖，黄昏/室内人像出众 |
| 14 | `Kodak_Portra_800_Push1` | Portra 800（Push +1）+ Portra Endura | 0.480 / 0.479 / 0.479 | 反差与色彩密度提升的迫冲质感 |
| 15 | `Kodak_Portra_800_Push2` | Portra 800（Push +2）+ Portra Endura | 0.476 / 0.474 / 0.474 | 强烈反差与浓郁色彩的 +2 档迫冲 |
| 16 | `Kodak_Gold_200_EktacolorEdge` | Kodak Gold 200 + Ektacolor Edge | 0.485 / 0.484 / 0.484 | 标志性阳光暖金调，日常/旅拍经典 |
| 17 | `Kodak_Ultramax_400_EktacolorEdge` | Kodak Ultramax 400 + Ektacolor Edge | 0.485 / 0.484 / 0.484 | 明快活泼的经典消费级柯达卷 |
| 18 | `Kodak_Ektar_100_EnduraPremier` | Kodak Ektar 100 + Endura Premier | 0.476 / 0.475 / 0.474 | 高饱和鲜明红黄，风光/建筑冲击力强 |
| 19 | `Fuji_Pro_400H` | Fujifilm Pro 400H + Crystal Archive Type II | 0.485 / 0.486 / 0.486 | 日系清透青绿高光与温和肤色 |
| 20 | `Fuji_C200` | Fujifilm C200 + Crystal Archive Type II | 0.482 / 0.483 / 0.482 | 经典富士民用卷，清新青绿与明朗色彩 |
| 21 | `Fuji_X-Tra_400` | Fujifilm X-Tra 400 + Crystal Archive Type II | 0.483 / 0.483 / 0.483 | 反差稍强的富士街头胶片感 |

### 三、彩色反转片 / 正片（4 款，正片直扫）

| # | 文件基名 | 胶片 | +1.7 EV 中灰输出（BT.1886 R/G/B） | 风格特点 |
|---:|---|---|---|---|
| 22 | `Fuji_Provia_100F` | Fujifilm Provia 100F | 0.494 / 0.487 / 0.484 | 通透扎实、立体感极佳的专业正片 |
| 23 | `Fuji_Velvia_100` | Fujifilm Velvia 100 | 0.494 / 0.484 / 0.486 | 高饱和浓烈风光正片，极强视觉张力 |
| 24 | `Kodak_Ektachrome_100` | Kodak Ektachrome 100 | 0.495 / 0.489 / 0.477 | 干净清爽的经典现代反转片 |
| 25 | `Kodak_Kodachrome_64` | Kodak Kodachrome 64 | 0.494 / 0.487 / 0.475 | 经典传奇纪实正片，复古暖红与厚重影调 |

### 四、黑白负片（4 款，配 Ilford Multigrade IV RC）

| # | 文件基名 | 胶片 + 相纸 | +1.7 EV 中灰输出（BT.1886） | 风格特点 |
|---:|---|---|---|---|
| 26 | `Fuji_Acros_100_II` | Fujifilm Neopan 100 Acros II + Ilford RC | 0.487 | 经典正色性黑白，灰阶细腻、暗调沉稳 |
| 27 | `Ilford_HP5_Plus_400` | Ilford HP5 Plus 400 + Ilford RC | 0.486 | 宽容度大、中间调过渡丰富的纪实黑白 |
| 28 | `Kodak_T-Max_100` | Kodak T-Max 100 + Ilford RC | 0.487 | 高反差锐利、蓝天压暗明显的现代黑白 |
| 29 | `Kodak_Tri-X_400` | Kodak Tri-X 400 + Ilford RC | 0.488 | 经典新闻街头黑白，对比干脆硬朗 |

---

## 各软件与设备接入教程

### 1. DaVinci Resolve（达芬奇，推荐 `65×65×65`）
1. 项目设置 → 色彩管理：**色彩科学**选 `DaVinci YRGB`，**时间线与输出色彩空间**设为 `Rec.709 Gamma 2.4`，**3D LUT 插值**设为 **四面体（Tetrahedral）**。
2. 在 **Camera RAW（RED）** 面板确认解码色彩空间为 `REDWideGamutRGB`，Gamma 曲线为 `Log3G10`。
3. 将 `65x65x65/` 放入达芬奇 LUT 目录并刷新，在节点链**最后一个输出节点**套用对应 LUT；在 LUT **之前的节点**调整曝光与白平衡。
4. **与尼康 N-Log 双机混剪**：R3D 轨道套本仓库同名 LUT，N-Log 轨道套 [N-log_to_Rec.709_FilmLike_3DLut](https://github.com/baigeili341-dev/N-log_to_Rec.709_FilmLike_3DLut) v5.2 同名 LUT，实测 24 色卡平均色差仅 **0.155 ΔE₀₀**。

### 2. Adobe Premiere Pro（推荐 `65×65×65`）
1. 右键 R3D 素材 → 源设置（Source Settings），确认色彩空间为 `REDWideGamutRGB`、Gamma 为 `Log3G10`；在色彩管理中保持原始 Log 信号直通。
2. 在 Lumetri Color 中加载 `65x65x65/` 的 `.cube` 文件，序列设为标准 `Rec.709`。

### 3. 外置监视器与尼康 ZR 机内监看（推荐 `33×33×33`）
- **外置监视器**（Atomos / SmallHD / Portkeys 等）：导入 `33x33x33/` `.cube`，关闭监视器自带 Log 转换，看着监看画面正常曝光即自动完成 `+1.7 EV` ETTR 拍摄。
- **尼康 ZR 机内加载**：将 `33x33x33/` 中的 `.cube` 放入存储卡，进入自定义菜单 `g15`（`3D LUT → Import CUBE File`）导入即可监看。

---

## 致谢与开源许可

本仓库 `.cube` 3D LUT 为基于以下开源项目与胶片配置数据生成的直接衍生物，遵循 **CC BY-SA 4.0** 协议发布（完整许可文本见 [SPEKTRAFILM_LICENSE.txt](SPEKTRAFILM_LICENSE.txt)）：

- **原始胶片物理模型与实测配置**：**Andrea Volpato** — [andreavolpato/spektrafilm](https://github.com/andreavolpato/spektrafilm)（**CC BY-SA 4.0**）
- **原生渲染引擎与 Windows 移植上游**：[JamesQiu2005/SpektraLab](https://github.com/JamesQiu2005/SpektraLab)（GPL-3.0）→ [trouble123456/Film-Simulation](https://github.com/trouble123456/Film-Simulation)（GPL-3.0）→ [baigeili341-dev/Film-Simulation](https://github.com/baigeili341-dev/Film-Simulation)（GPL-3.0）

---

## English Summary

**v5.2 — 29 physical film-emulation 3D LUTs** (58 `.cube` files: **`65×65×65`** grading & **`33×33×33`** monitoring lattices, 29 unique SHA-256 hashes) mapping **`REDWideGamutRGB / Log3G10`** (RED R3D & Nikon R3D NE) directly to **`Rec.709 / BT.1886 (Gamma 2.4)`** with a **built-in `-1.7 EV` linear exposure offset** for ETTR (`+1.7 EV`) shooting:

- Upgraded to single-stage scene-linear **SpektraLab V2** rendering (physical glare & DIR couplers, Minilab 65³ for Portra 400, Negative Hue + curated papers, plus Portra 160NC/160VC/400NC/400VC and distinct `CineStill 800T SE`).
- Calibrated on real 16-bit RED R3D (including `+2.0–2.3 EV` overexposed shots) and Nikon N-Log stills: 0 EV 18% gray anchored at `121.0–124.7 / 255`, paper white cleanly adapted to `239.3 / 255` (~94% IRE) with smooth `tanh` shoulder & toe-only Dmin BPC (`0.0000%` highlight clipping even on raw overexposed R3D footage).
- Cross-system matched with [N-log_to_Rec.709_FilmLike_3DLut](https://github.com/baigeili341-dev/N-log_to_Rec.709_FilmLike_3DLut) v5.2: max 18% gray delta `8.85×10⁻¹⁰`, `65³` mean ColorChecker $\Delta E_{00} = 0.1548$ (RED `65³` vs direct render = `0.1782`).
- Licensed under **CC BY-SA 4.0** (full attribution to Andrea Volpato / `andreavolpato/spektrafilm`, see [SPEKTRAFILM_LICENSE.txt](SPEKTRAFILM_LICENSE.txt)).
