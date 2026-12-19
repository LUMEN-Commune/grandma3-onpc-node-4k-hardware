# 复刻grandMA3 onPC 4Port / 8Port Node 4k硬件

本仓库收录 grandMA3 onPC 4Port / 8Port Node 4k 的 PCB 硬件复刻工程，由 LUMEN-Commune 发布。

## 2026-12-18 更新 · 新增 TPM 认证模块

NODE 主板新增**英飞凌 SLB9670 TPM 2.0 认证模块**，用于后续软件验证与数据写入。模块通过 ECSPI2 的 CS0 连接核心板，已完成布局和布线。主板严格 DRC 为 0 项，实板通信及软件验证待测。

[打开含 TPM 的主板和编码器工程](./复刻grandMA3%20onPC%204Port%20／%208Port%20Node%204k硬件.epro2) · [查看第 35 页原理图、接线和文件校验值](./docs/updates/2026-12-18-node-tpm.md)

## 2026-12-12 更新 · 8Port V24 外壳与配套 PCB

主板按实板厚度 **1.60 mm** 校正装配高度。DMX 5–8 附属板的四个安装孔改为 **Ø3.20 mm**，孔中心距 **102 × 48 mm**。底壳后排两根焊柱同步向前移 10 mm，前排焊柱和后面板卡侬开孔保持原位。

| 文件 | 打开后查看 |
| --- | --- |
| [主板和编码器工程](./复刻grandMA3%20onPC%204Port%20／%208Port%20Node%204k硬件.epro2) | 主板 `PCB1_3`，去抖小板 `ENCODER_RC_1K_33NF_SW0R_DNP` |
| [DMX 5–8 附属板 R3 工程](./pcb/DMX5-8/CASE-V7-DMX58-AR8031-R3.epro2) | 只选 `DMX_5-8_AR8031_R3`。该文件内的主板和编码器为历史副本 |
| [8Port V24 外壳装配复核包](./enclosure/8Port/NODE-V24-1p60-102x48.zip) | 用 FreeCAD 打开 `NODE_V24_1p60_REVIEW.FCStd`。包内另有安装件与三板定位 STEP、孔位表和复核记录 |

**加工前请复核**编码器支架和沉头孔配合，并试装网口与卡侬座。V24 保留 BOOT 开孔和前沿 Z 形折边，当前模型用于装配复核。

[查看新旧孔位对照、附属板布局与文件校验值](./docs/updates/2026-12-12-node-v24.md)

## 2026-12-08 更新 · 编码器去抖

**测试案例视频**

https://github.com/user-attachments/assets/dce9f5f5-06c0-40cd-9869-ffda51dd3125

编码器小板增加去抖 RC 电路：A/B 两路各装 **1kΩ＋33nF**；按键装 **0Ω**，**33nF 留位暂不装（DNP）**。四个固定孔采用 **M3 镀铜接地孔（孔径 3.4 mm、铜环 6 mm、GND）**。

12 月 8 日导出时，主板与编码器小板的原生严格 DRC 均为 0 项。去抖效果仍需新板实测验证。

[查看去抖电路、装配要求与本次更新说明](./docs/updates/2026-12-08-encoder-debounce.md)

## 8Port V22 外观与样机实拍

以下外壳图片展示历史 V22 版。新版焊柱位置以 [V24 定位图](./docs/images/11-dmx58-102x48.png) 为准。

**外壳正面 · LUMEN 白色丝印**

![8Port V22 外壳正面，带白色 LUMEN 灯泡标志和菜单丝印](./docs/images/01-node-8port-v22-silkscreen-front.png)

| 外壳前右侧 | 开盖后的零件装配 |
| --- | --- |
| ![8Port V22 外壳前右侧，可见前面板、顶盖和右侧板](./docs/images/02-node-8port-v22-silkscreen-side.png) | ![8Port V22 内部装配与接口安装位置](./docs/images/03-node-8port-v22-internal-assembly.png) |

**外壳背面 · 接口与白色丝印**

![8Port V22 外壳完整后视图，可见接口位置与后面板丝印](./docs/images/06-node-8port-v22-silkscreen-rear.png)

**背面铭牌 · 丝印放大图**

![背面铭牌丝印图样，含白色 LUMEN、TÜV、CE 和 Made in China](./docs/images/07-node-8port-v22-rear-nameplate-detail.png)

**主板 PCB 布局 · 已增加 TPM 认证模块**

![含 SLB9670 认证模块的 NODE 主板 PCB 布局](./docs/images/04-onpc-node-mainboard-pcb-layout.webp)

**样机上电实拍**

![工作台上的主板与显示屏，屏幕显示 node-r4 和版本 2.5.1.1](./docs/images/05-onpc-node-prototype-power-on.jpg)

## Node 联机实测

grandMA3 onPC 2.5.1.1 的 Network 页面显示，`node-r4` 已加入会话，设备类型为 `onPC8Port`，状态为 `Connected`。

![grandMA3 onPC 网络列表中已连接的 node-r4](./docs/images/09-onpc-node-network-connected.jpg)

## i.MX6 主板与核心板

NODE 采用飞凌嵌入式 **FETMX6Q-C** 核心板，属于 FETMX6X-C 系列。项目实机使用 NXP i.MX6Quad 四核 Cortex-A9、1 GB DDR3 和 8 GB eMMC，在核心板上运行 Linux 和 NODE 程序。核心板尺寸为 70 × 40 mm，通过四组 80 针板对板连接器接入 NODE 自制载板。

[飞凌官方产品页](https://www.forlinx.com/product/imx6q-30.mhtml) · [FETMX6X-C 系列完整规格书（PDF）](https://www.forlinx.com/activity/FETMX6Q-C_FETMX6DL-C_Product_spec.pdf)

## 关键配件参数

点击参数截图或 PDF 链接可查看完整说明书。

| 配件与型号 | 关键参数 | 说明书局部截图 |
| --- | --- | --- |
| **市电电源模块**<br>海凌科 HLK-30M12C | 额定输入 100–240 V AC，输出 12 V DC / 2.5 A（30 W）。<br>[完整 PDF · 13 页](./docs/datasheets/hilink-hlk-30m12c.pdf) · [淘宝搜索](https://s.taobao.com/search?q=HLK-30M12C) | <a href="./docs/datasheets/hilink-hlk-30m12c.pdf"><img src="./docs/datasheets/hilink-hlk-30m12c-excerpt.png" width="360" alt="海凌科 HLK-30M12C 说明书参数节选"></a> |
| **前面板液晶屏**<br>绘晶 TFT39002C40-H | 3.9 英寸，480 × 128。外形 103.20 × 34.85 mm，有效显示区 95.04 × 25.34 mm。<br>[完整 PDF · 20 页](./docs/datasheets/huijing-tft39002c40-h.pdf) · [淘宝搜索](https://s.taobao.com/search?q=TFT39002C40-H) | <a href="./docs/datasheets/huijing-tft39002c40-h.pdf"><img src="./docs/datasheets/huijing-tft39002c40-h-excerpt.png" width="360" alt="绘晶 TFT39002C40-H 说明书参数节选"></a> |
| **后面板网口**<br>Neutrik NE8FBH | 带锁 etherCON / RJ45 母座，CAT5e，B 型开孔，PCB 水平安装，面板最大厚度 3 mm。<br>[完整 PDF · 3 页](./docs/datasheets/neutrik-ne8fbh.pdf) · [淘宝搜索](https://s.taobao.com/search?q=Neutrik%20NE8FBH) | <a href="./docs/datasheets/neutrik-ne8fbh.pdf"><img src="./docs/datasheets/neutrik-ne8fbh-excerpt.png" width="360" alt="Neutrik NE8FBH 说明书参数节选"></a> |
| **网口隔离变压器**<br>磁联达 G2423S | 单口千兆，绕组比例 1CT:1CT，与后面板网口分开安装。<br>[完整 PDF · 1 页](./docs/datasheets/cnd-tek-g2423s.pdf) · [淘宝搜索](https://s.taobao.com/search?q=G2423S) | <a href="./docs/datasheets/cnd-tek-g2423s.pdf"><img src="./docs/datasheets/cnd-tek-g2423s-excerpt.png" width="360" alt="磁联达 G2423S 说明书参数节选"></a> |
| **前面板旋转编码器**<br>福华 DC12S | 立式带按压、共阳 RGB 灯，轴径 6 mm、18 齿。安装面至轴端 25.3 mm。<br>[完整 PDF · 2 页](./docs/datasheets/forward-dc12s-rev3-3.pdf) · [淘宝搜索](https://s.taobao.com/search?q=Forward%20DC12S) · [完整原图](./docs/images/08-forward-dc12s-encoder-drawing-rev3-3.jpg) | <a href="./docs/datasheets/forward-dc12s-rev3-3.pdf"><img src="./docs/datasheets/forward-dc12s-rev3-3-excerpt.png" width="360" alt="福华 DC12S 说明书参数节选"></a> |

<details>
<summary>装配和接线参数</summary>

- **电源模块**　PSAC1 为 PCB 插装件，外形 57.5 × 33.5 × 23.8 mm。
- **显示屏**　NV3047E 驱动，3 线 SPI 配置、18 位 RGB 显示接口。V22 装配按本体厚度 3.50 mm 建模。
- **网口**　JLAN1 搭配 T1601 隔离变压器与 AR8031-AL1B-R PHY。工程设计速率为 10/100/1000 Mbit/s。

**编码器尺寸与脚位**

福华量产图《DC12S－立式－三色 LED》，版次 3.3，图号为 **DC12SV31D50K-□□□**。图纸中的 18 齿指旋钮轴的机械齿形。尾码三格留空，每圈脉冲数和机械定位数均未标注。

| 项目 | 图纸标注 |
| --- | --- |
| 安装 | 本体 14 × 13.2 mm，轴径 Ø6 mm，衬套 Ø7 mm，安装面至轴端 25.3 mm。适配图示 PCB 厚度 1.4 mm。 |
| 旋转与按压 | 旋转端子从图示方向依次为 A、C、B。按压开关闭合时接通 ③ 与 ⑤，行程 0.5 mm（+0 / −0.3 mm）。 |
| RGB 灯脚位 | ① 红色阴极、② 绿色阴极、④ 蓝色阴极，⑤ 为三色公共阳极。PCB 孔位图按元件插入侧观察。 |
| LED 正向电压 | 在 20 mA 测试条件下，红色最小／典型／最大值为 1.7／2.0／2.4 V；绿色和蓝色均为 2.7／3.3／3.7 V。见原图上半部分《LED-08》1.3 版。 |

</details>

## 打开工程

在嘉立创 EDA 专业版中分别导入[主板和编码器工程](./复刻grandMA3%20onPC%204Port%20／%208Port%20Node%204k硬件.epro2)及 [DMX 5–8 R3 工程](./pcb/DMX5-8/CASE-V7-DMX58-AR8031-R3.epro2)。请将两个工程分开保存，主板和编码器均以根目录工程为准。

## 8Port 外壳

[下载 V24 装配复核包](./enclosure/8Port/NODE-V24-1p60-102x48.zip)，配套本页的主板和 DMX 5–8 R3。请勿套用 V22 的支柱定位或加工图。

历史资料 · [V22 外壳设计完整资料包（LUMEN 白色丝印版）](./enclosure/8Port/NODE-V22-20261120.zip)，内含 FreeCAD 源文件、STEP 装配体与零件、加工图、BOM 和正背面丝印。

## 开源许可

本项目的硬件设计源文件采用 [CERN-OHL-S-2.0](./LICENSE)。分发修改后的设计时，请保留原有声明，注明修改日期和内容，并按许可证提供修改后的源文件。分发基于该设计制作的硬件时，请向接收者提供完整源文件或其获取地址。

## 交流群

[加入流民公社 Telegram 交流群](https://t.me/+mGVyv-TOj7k0YjM1)，固件只在交流群更新和发布，目前正在处理整机证书。
