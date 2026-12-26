# HandleSlamModel

为 Intel RealSense D435i 整理的三款支架模型：双手 Livox 改装、单手空间动捕架、MateBook 笔记本双夹。共 **14 份 STL + 14 份 STEP**，尺寸单位为毫米（mm）。

[选型与下载](#选型与下载) · [打印前确认](#打印前确认) · [来源与许可](#来源与许可)

## 选型与下载

| 适用场景 | 版本与主件尺寸（mm） | 打印文件 | 可编辑实体 |
| --- | --- | --- | --- |
| 双手握持，适配 Livox 手持架 | v1 · 109.1 × 51 × 74 | [STL](mounts/dual_hand_livox_v1/stl/) | [STEP](mounts/dual_hand_livox_v1/source/) |
| 单手握持，布置空间动捕点 | v2 · 154.4 × 157 × 20 | [STL](mounts/single_hand_spatial_v2/STL/) | [STEP](mounts/single_hand_spatial_v2/STEP/) |
| MateBook EMF-16 笔记本夹装 | B1 · 153.5 × 173 × 134 | [STL](mounts/laptop_b1/STL_PROTOTYPE/) | [STEP](mounts/laptop_b1/STEP/) |

## 打印前确认

- **用 STL 切片，用 STEP 改尺寸。** STL 已按打印姿态导出，STEP 保留装配坐标。同一零件的两种格式不需要各打印一遍。
- 文件数不等于装配件数。请按下方各款数量和文件名中的 `x2`、`x5` 等标记备料。提供试片的型号可先核对配合尺寸。
- 下方为 CAD 装配预览。灰色设备是示意包络，不是可打印零件；模型图不代表已经通过实物测试。

## 双手款：整体装配预览

[双手 Livox 改装 v1](mounts/dual_hand_livox_v1/) · 2026-09-30。包含 6 种新增件，含可选垫片和配合试片，不包含上游整机原件。实装版本尚未核对。

![双手 Livox 改装支架及 D435i 适配组件的装配预览](images/dual_hand_custom_parts.jpg)

## 单手款：空间动捕架 v2

[单手空间动捕架 v2](mounts/single_hand_spatial_v2/) · 2026-10-10。5 种零件共打印 9 件：框架、握柄、连接件、深度叉各 1 件，点座 5 件。空间点阵布局待实物验证。

![单手支架、握柄与空间动捕点座的 CAD 装配预览](images/single_hand_spatial_v2.jpg)

## 笔记本款：B1 双夹原型

[B1 双夹原型](mounts/laptop_b1/) · 2026-10-11。主件 1 件、压脚 2 件，另有可选试片。针对 MateBook EMF-16 设计，尚未完成实装精配。

![笔记本双夹支架主件与压脚的 CAD 预览](images/laptop_b1.jpg)

## 来源与许可

- [GPL-2.0-only](LICENSE) · [原始发布版本的参数化源文件](https://github.com/HITZY2002/HandleSlamModel/tree/8d42686b1fcbf6940ed3b2d7bd6f05b8320b2354/mounts)
- 双手款参考 Jiarong Lin / HKU MARS 的 [Livox_handheld](https://github.com/hku-mars/Livox_handheld/tree/31def48c50816932e5c5043d54c80a51fb80a6bf)。
