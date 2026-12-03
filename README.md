# REDWideGamutRGB / Log3G10 → Rec.709 物理胶片还原 3D LUT 合集（内建 `-1.7 EV`）

> 本仓库提供 **29 款**电影级物理胶片还原 3D LUT（共 **58 个 `.cube` 文件**，每款同时包含 **`65×65×65`** 后期精调版与 **`33×33×33`** 监看版），专为 **RED R3D** 与 **尼康 Z 系列 R3D NE** 视频工作流打造。
>
> 全部 LUT 均在真场景线性浮点空间（Scene-Linear ProPhoto RGB）中经 81 波长物理胶片与暗房相纸模拟引擎（[Film-Simulation v3.0.0-mod1](https://github.com/baigeili341-dev/Film-Simulation) / [spektrafilm](https://github.com/andreavolpato/spektrafilm)）逐格点渲染生成，完整保留 Log3G10 的高光宽容度与物理胶片 S 形肩部滚落。
>
> 配套尼康相机机内直出自定义优化校准 `.NP3` 仓库请见：[Nikon_filmlike_looks](https://github.com/baigeili341-dev/Nikon_filmlike_looks)。

![Log3G10 灰阶响应曲线](previews/Log3G10-Gray-Response.png)
![ColorChecker 24 色卡与渐变测试](previews/Log3G10-ColorChecker-and-Ramps.png)

---

## 核心技术规格

| 参数项 | 规格说明 |
|---|---|
| **输入色彩空间** | `REDWideGamutRGB` + `Log3G10`（RED IPP2 Rev C 官方标准） |
| **输出色彩空间** | `Rec.709` 原色 + 纯 `Gamma 2.4`（BT.1886 标准） |
| **内建曝光补偿** | **`-1.7 EV`**（专供前期拍摄手动向右曝光 ETTR **`+1.7 EV`** 后一步拉回） |
| **3D 网格精度** | **`65×65×65`**（274,625 格点，达芬奇 / PR / FCPX 后期精调）+ **`33×33×33`**（35,937 格点，外置监视器 / 尼康 ZR 机内监看；共享格点与 65³ 精确一致） |
| **文件格式** | 标准 Adobe `.cube`（R 变化最快、G 次之、B 最慢，输入域 `0.0`—`1.0`） |
| **覆盖胶片** | 25 款全部胶片配默认相纸 + 4 款 Kodak Vision3 × Kodak 2393 拷贝片变体（共 29 款） |

---

## 为什么内建 `-1.7 EV`？（ETTR 实战拍摄指南）

在尼康 R3D NE / RED Log3G10 视频拍摄中，为了获得更纯净的暗部信噪比与更充分的高光保护，常见做法是在前期拍摄时**向右曝光（ETTR）手动增加 `+1.7 EV`**，后期再拉回标准曝光。

本套 LUT 直接将 **`-1.7 EV` 线性曝光补偿**精准融合进胶片物理显影前级：

- **常规 0 EV 的 18% 灰卡**：场景线性 `0.18`，对应 `Log3G10 = 0.333333`（上图中左侧虚线，RED 官方 IPP2 0 EV 基准）。
- **前期手动 `+1.7 EV` 拍摄的 18% 灰卡**：场景线性 `0.18 × 2^1.7 ≈ 0.584822`，精确对应 **`Log3G10 = 0.442306`**（上图中右侧虚线）。
- **套用本套 `-1.7 EV` LUT 后**：`0.442306` 处的灰卡被精准拉回至每款胶片自身的标准 0 EV 中灰亮度（最大插值误差 < $2\times10^{-8}$），同时向上仍覆盖原场景中灰上方约 **+8.3 EV** 的高光宽容度，在物理胶片肩部平滑过渡，不生硬死白。

> **如果你有一段素材不是按 `+1.7 EV` 拍的（比如按正常 0 EV 拍的）**：只需在套用本 LUT **之前的节点**（在 Log3G10 线性域中）补加 **`+1.7 EV` 曝光**（或按实际过曝差值微调），即可同样精确匹配！

---

## 目录结构

```text
.
├── 65x65x65/                # 29 个 65³ 高精度 .cube（达芬奇 / PR / FCPX / 剪映）
├── 33x33x33/                # 29 个 33³ 轻量化 .cube（监视器 / 机内监看）
├── previews/                # Log3G10 灰阶曲线与 ColorChecker 验收图
├── SPEKTRAFILM_LICENSE.txt  # 上游胶片配置原始许可证（CC BY-SA 4.0）
├── CHANGELOG.txt            # 衍生物变更记录
└── README.md
```

---

## 全部 29 款 LUT 清单

所有文件名均采用 `<胶片名>_RWG_Log3G10_to_Rec709_m1.7EV_<65|33>.cube` 统一命名：

### 一、电影卷 · Kodak Vision3 / CineStill / Verita（10 款，配 Kodak 2383 / 2393 电影拷贝片）

| # | 文件基名 | 胶片 + 拷贝片 | +1.7 EV 中灰输出（BT.1886 R/G/B） | 风格特点 |
|---:|---|---|---|---|
| 1 | `Kodak_Vision3_50D_2383` | Vision3 50D + Kodak 2383 | 0.479 / 0.481 / 0.482 | 细腻低感日光电影卷配经典 2383 拷贝片 |
| 2 | `Kodak_Vision3_200T_2383` | Vision3 200T + Kodak 2383 | 0.480 / 0.482 / 0.483 | 室内/夜景钨丝灯电影卷，清冷青蓝调 |
| 3 | `Kodak_Vision3_250D_2383` | Vision3 250D + Kodak 2383 | 0.478 / 0.480 / 0.481 | 最百搭的日光电影主力卷，青橙影调均衡 |
| 4 | `Kodak_Vision3_500T_2383` | Vision3 500T + Kodak 2383 | 0.479 / 0.480 / 0.481 | 经典高感夜景电影卷（注 1） |
| 5 | `CineStill_800T` | CineStill 800T + Kodak 2383 | 0.479 / 0.480 / 0.481 | 钨丝灯电影卷（去光晕后同 500T 乳剂，注 1） |
| 6 | `Kodak_Verita_200D` | Kodak Verita 200D + Kodak 2383 | 0.480 / 0.481 / 0.482 | 柔和通透的日光电影负片 |
| 7 | `Kodak_Vision3_50D_2393` | Vision3 50D + Kodak 2393 | 0.458 / 0.462 / 0.463 | 2393 高反差深黑拷贝片版 |
| 8 | `Kodak_Vision3_200T_2393` | Vision3 200T + Kodak 2393 | 0.459 / 0.462 / 0.464 | 更紧实的夜景暗部与影院反差 |
| 9 | `Kodak_Vision3_250D_2393` | Vision3 250D + Kodak 2393 | 0.457 / 0.461 / 0.462 | 厚重浓郁的高反差院线日光风格 |
| 10 | `Kodak_Vision3_500T_2393` | Vision3 500T + Kodak 2393 | 0.458 / 0.461 / 0.462 | 深沉黑位夜景电影风格 |

### 二、经典静态彩色负片（11 款，配 Portra Endura / Crystal Archive Type II 相纸）

| # | 文件基名 | 胶片 + 相纸 | +1.7 EV 中灰输出（BT.1886 R/G/B） | 风格特点 |
|---:|---|---|---|---|
| 11 | `Kodak_Portra_160` | Kodak Portra 160 + Portra Endura | 0.484 / 0.483 / 0.483 | 柔和细腻低反差人像，干净通透肤色 |
| 12 | `Kodak_Portra_400` | Kodak Portra 400 + Portra Endura | 0.483 / 0.482 / 0.482 | 全能自然暖调人像与旅拍 |
| 13 | `Kodak_Portra_800` | Kodak Portra 800 + Portra Endura | 0.484 / 0.483 / 0.483 | 略饱和温暖，黄昏/室内人像出众 |
| 14 | `Kodak_Portra_800_Push1` | Portra 800（Push +1）+ Portra Endura | 0.480 / 0.479 / 0.479 | 反差与色彩密度提升的迫冲质感 |
| 15 | `Kodak_Portra_800_Push2` | Portra 800（Push +2）+ Portra Endura | 0.475 / 0.474 / 0.474 | 强烈反差与浓郁色彩的 +2 档迫冲 |
| 16 | `Kodak_Gold_200` | Kodak Gold 200 + Portra Endura | 0.483 / 0.483 / 0.483 | 标志性阳光暖金调，日常/旅拍经典 |
| 17 | `Kodak_Ultramax_400` | Kodak Ultramax 400 + Portra Endura | 0.484 / 0.483 / 0.483 | 明快活泼的经典消费级柯达卷 |
| 18 | `Kodak_Ektar_100` | Kodak Ektar 100 + Portra Endura | 0.482 / 0.481 / 0.481 | 高饱和鲜明红黄，风光/建筑冲击力强 |
| 19 | `Fuji_Pro_400H` | Fujifilm Pro 400H + Crystal Archive | 0.485 / 0.485 / 0.485 | 日系清透青绿高光与温和肤色 |
| 20 | `Fuji_C200` | Fujifilm C200 + Crystal Archive | 0.482 / 0.483 / 0.482 | 经典富士民用卷，清新青绿与明朗色彩 |
| 21 | `Fuji_X-Tra_400` | Fujifilm X-Tra 400 + Crystal Archive | 0.483 / 0.483 / 0.483 | 反差稍强的富士街头胶片感 |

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
1. 项目设置 → 色彩管理：**色彩科学** 选 `DaVinci YRGB`（非色彩管理直通模式），**时间线与输出色彩空间** 设为 `Rec.709 Gamma 2.4`，**3D LUT 插值** 务必设为 **四面体（Tetrahedral）**。
2. 在 **Camera RAW（RED）** 面板确认解码色彩空间为 `REDWideGamutRGB`，Gamma 曲线为 `Log3G10`。
3. 将 `65x65x65/` 放入达芬奇 LUT 目录并刷新，在调色节点链的**最后一个输出节点**套用对应 LUT。
4. 在该 LUT **之前的节点**进行曝光/白平衡微调（例如某条镜头实际只过曝了 `+1.2 EV`，则在 LUT 前补 `+0.5 EV`）。

> 若使用 `DaVinci YRGB Color Managed`，请关闭系统对该片段的自动 CST 还原，或确保本 LUT 节点实际接收到未经转换的 `REDWideGamutRGB / Log3G10`，避免发生两次 Rec.709 还原导致过曝/发灰。

### 2. Adobe Premiere Pro（推荐 `65×65×65`）
1. 右键 R3D 素材 → 源设置（Source Settings），确认色彩空间为 `REDWideGamutRGB`、Gamma 为 `Log3G10`；在「修改 → 解释素材 → 色彩管理」中关闭自动 Rec.709 覆盖（或设为直通保留原始 Log 空间）。
2. 在 Lumetri Color 的 **基本校正 → 输入 LUT**（或创意 LUT）加载 `65x65x65/` 中的 `.cube` 文件；序列色彩空间设为标准 `Rec.709`。

### 3. 外置监视器与尼康 ZR 机内监看（推荐 `33×33×33`）
- **外置监视器**（Atomos / SmallHD / Portkeys 等）：将 `33x33x33/` 拷入监视器 SD/USB 导入；确保相机 HDMI 输出为干净的 `REDWideGamutRGB / Log3G10` 信号且关闭监视器自带 Log 转换，拍摄时按监视器画面正常曝光（此时机身实际已向右过曝 `+1.7 EV`）。
- **尼康 ZR 机内加载**：将 `33x33x33/` 中的 `.cube` 放入存储卡，进入自定义菜单 `g15`（`3D LUT → Import CUBE File`）导入即可监看。

---

## 色彩科学说明与边界

1. **完整转换链路**：`RWG/Log3G10` → RED Rev C 闭式解码至场景线性 RWG (D65) → Bradford D65→D50 色适应矩阵至场景线性 ProPhoto RGB (D50) → 线性 `-1.7 EV` 曝光补偿 → `filmlab-host.exe` 81 波长物理胶片+相纸模拟（关闭颗粒/光晕/眩光等空间算子，保留纯光学与化学色彩响应）→ Bradford D50→D65 至 Rec.709 原色 → 纯 `Gamma 2.4`（BT.1886）编码。
2. **与 RED 官方 IPP2 交叉核验**：已对照 RED 官方 IPP2 v1.13（`NO_CONTRAST` / `MEDIUM_CONTRAST` × `R_2_Medium` / `R_3_Soft`）验证了主色方向、白点、`0.333333` vs `0.442306` 灰点关系及灰轴单调性。
3. **两项物理特征提示**：
   - **柔和相纸白点（$D_{\min}$）**：因为物理暗房相纸反射率上限在线性约 `0.70—0.73`（BT.1886 编码约 `0.85—0.88`），高光自然收束在温润的相纸白而非刺眼纯白 `1.0`；如需后期顶到 100 IRE，可在 LUT 后轻微拉高 Gain 即可。
   - **注 1（CineStill 800T 与 Vision3 500T）**：物理上 CineStill 800T 是去除防光晕层的 Vision3 500T，在 3D LUT 无法包含空间红光晕的前提下二者色彩查找表一致，两文件均保留便于工程整理；在达芬奇中叠加 Halation 节点即可还原 CineStill 800T 标志性红光晕。

---

## 致谢与开源许可

本仓库 `.cube` 3D LUT 为基于以下开源项目与胶片配置数据生成的直接衍生物，遵循 **CC BY-SA 4.0** 协议发布（完整许可文本见 [SPEKTRAFILM_LICENSE.txt](SPEKTRAFILM_LICENSE.txt)）：

- **原始胶片物理模型与 28 款实测配置**：**Andrea Volpato** — [andreavolpato/spektrafilm](https://github.com/andreavolpato/spektrafilm)（**CC BY-SA 4.0**）
- **原生渲染引擎与 Windows 移植上游**：[JamesQiu2005/SpektraLab](https://github.com/JamesQiu2005/SpektraLab)（GPL-3.0）→ [trouble123456/Film-Simulation](https://github.com/trouble123456/Film-Simulation)（GPL-3.0）→ [baigeili341-dev/Film-Simulation](https://github.com/baigeili341-dev/Film-Simulation)（GPL-3.0）

---

## English Summary

**29 physical film-emulation 3D LUTs** (58 `.cube` files: both **`65×65×65`** grading and **`33×33×33`** monitoring lattices) mapping **`REDWideGamutRGB / Log3G10`** (RED R3D & Nikon R3D NE) directly to **`Rec.709 / BT.1886 (Gamma 2.4)`** with a **built-in `-1.7 EV` linear exposure offset** for ETTR (`+1.7 EV`) shooting:

- Built by sampling all 274,625 `65³` lattice points through the 81-wavelength spectral film/paper engine [spektrafilm](https://github.com/andreavolpato/spektrafilm) / [Film-Simulation](https://github.com/baigeili341-dev/Film-Simulation) in true scene-linear ProPhoto RGB (preserving full HDR highlight roll-off).
- An 18% gray card overexposed by `+1.7 EV` in-camera (`Log3G10 = 0.442306`) maps back accurately to each stock's 0 EV reference gray point.
- Includes 10 cinema stocks (Vision3 50D/200T/250D/500T × Kodak 2383 & 2393, CineStill 800T, Verita 200D), 11 classic still color negatives, 4 slide films, and 4 B&W stocks.
- Licensed under **CC BY-SA 4.0** (full attribution to Andrea Volpato / `andreavolpato/spektrafilm`, see [SPEKTRAFILM_LICENSE.txt](SPEKTRAFILM_LICENSE.txt)).