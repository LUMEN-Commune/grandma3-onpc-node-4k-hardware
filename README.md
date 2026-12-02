# 复刻grandMA3 onPC 4Port / 8Port Node 4k硬件

本仓库收录 grandMA3 onPC 4Port / 8Port Node 4k 的 PCB 硬件复刻工程，由 LUMEN-Commune 发布。

## 8Port 外壳与硬件实拍

**外壳正面 · LUMEN 白色丝印**

![8Port V22 外壳正面，带白色 LUMEN 灯泡标志和菜单丝印](./docs/images/01-node-8port-v22-silkscreen-front.png)

| 外壳前右侧 | 开盖后的零件装配 |
| --- | --- |
| ![8Port V22 外壳前右侧，可见前面板、顶盖和右侧板](./docs/images/02-node-8port-v22-silkscreen-side.png) | ![8Port V22 内部装配与接口安装位置](./docs/images/03-node-8port-v22-internal-assembly.png) |

**外壳背面 · 接口与白色丝印**

![8Port V22 外壳完整后视图，可见接口位置与后面板丝印](./docs/images/06-node-8port-v22-silkscreen-rear.png)

**背面铭牌 · 丝印放大图**

![背面铭牌丝印图样，含白色 LUMEN、TÜV、CE 和 Made in China](./docs/images/07-node-8port-v22-rear-nameplate-detail.png)

**主板 PCB 布局**

![仓库所附硬件工程的主板 PCB 布局](./docs/images/04-onpc-node-mainboard-pcb-layout.webp)

**样机上电实拍**

![工作台上的主板与显示屏，屏幕显示 node-r4 和版本 2.5.1.1](./docs/images/05-onpc-node-prototype-power-on.jpg)

## 关键配件参数

| 部件 | 工程型号 | 选购时核对的参数 | 淘宝型号搜索 |
| --- | --- | --- | --- |
| 市电电源模块（PSAC1） | 海凌科 HLK-30M12C | PCB 插装式 AC/DC 模块，额定输入 100–240 V AC，输出 12 V DC、2.5 A（30 W）。外形 57.5 × 33.5 × 23.8 mm。 | [HLK-30M12C](https://s.taobao.com/search?q=HLK-30M12C) |
| 前面板液晶屏 | 绘晶 TFT39002C40-H | 3.9 英寸，480 × 128 像素，NV3047E 驱动，3 线 SPI 配置、18 位 RGB 显示接口。模组外形 103.20 × 34.85 mm，有效显示区 95.04 × 25.34 mm；V22 装配采用 3.50 mm 本体厚度。 | [TFT39002C40-H](https://s.taobao.com/search?q=TFT39002C40-H) |
| 后面板网口（JLAN1） | Neutrik NE8FBH | 1 个带锁 etherCON / RJ45 母座，CAT5e，B 型面板开孔，水平焊接到 PCB，允许面板厚度最大 3 mm。板载 AR8031-AL1B-R PHY 支持 10/100/1000 Mbit/s。 | [NE8FBH](https://s.taobao.com/search?q=Neutrik%20NE8FBH) |
| 网口隔离变压器（T1601） | G2423S | 单口 1000BASE-T 网络变压器，绕组比例 1CT:1CT，与 JLAN1 分开安装。 | [G2423S](https://s.taobao.com/search?q=G2423S) |
| 前面板旋转编码器 | 福华 Forward DC12S，图号 DC12SV31D50K | 立式，带按压开关和共阳 RGB 灯；轴径 6 mm、18 齿，安装面至轴端 25.3 mm，本体 14 × 13.2 mm。尺寸、脚位及 LED 电气参数见下方原图。 | [福华 DC12S](https://s.taobao.com/search?q=Forward%20DC12S) |

器件资料：[海凌科电源模块](https://item.szlcsc.com/datasheet/HLK-30M12C/19363326.html) · [Neutrik 网口](https://www.neutrik.com/en/product/ne8fbh) · [G2423S 网络变压器](https://item.szlcsc.com/datasheet/G2423S/5712020.html) · [福华 DC12S 系列](https://www.fwd.com.tw/en/product.php?act=view&id=73)

### 编码器原图与脚位

福华量产图《DC12S－立式－三色 LED》，版次 3.3，图号为 **DC12SV31D50K-□□□**。图纸中的 18 齿指旋钮轴的机械齿形。尾码三格留空，每圈脉冲数和机械定位数均未标注。

| 项目 | 图纸标注 |
| --- | --- |
| 安装 | 本体 14 × 13.2 mm，轴径 Ø6 mm，衬套 Ø7 mm，安装面至轴端 25.3 mm。适配图示 PCB 厚度 1.4 mm。 |
| 旋转与按压 | 旋转端子从图示方向依次为 A、C、B。按压开关闭合时接通 ③ 与 ⑤，行程 0.5 mm（+0 / −0.3 mm）。 |
| RGB 灯脚位 | ① 红色阴极、② 绿色阴极、④ 蓝色阴极，⑤ 为三色公共阳极。PCB 孔位图按元件插入侧观察。 |
| LED 正向电压 | 在 20 mA 测试条件下，红色最小／典型／最大值为 1.7／2.0／2.4 V；绿色和蓝色均为 2.7／3.3／3.7 V。见原图上半部分《LED-08》1.3 版。 |

[查看完整分辨率原图](./docs/images/08-forward-dc12s-encoder-drawing-rev3-3.jpg)

![福华 DC12S 编码器完整原图，上半部分为三色 LED 电气规格，下半部分为机械尺寸、安装孔和脚位](./docs/images/08-forward-dc12s-encoder-drawing-rev3-3.jpg)

## 打开工程

下载 [嘉立创 EDA 专业版工程](./复刻grandMA3%20onPC%204Port%20／%208Port%20Node%204k硬件.epro2)，在嘉立创 EDA 专业版中导入该文件，即可查看和编辑设计。

## 8Port 外壳

[下载 V22 外壳设计完整资料包（LUMEN 白色丝印版）](./enclosure/8Port/NODE-V22-20261120.zip)，内含 FreeCAD 源文件、STEP 装配体与零件、加工图、BOM 和正背面丝印。

## 开源许可

本项目的硬件设计源文件采用 [CERN-OHL-S-2.0](./LICENSE)。分发修改后的设计时，请保留原有声明，注明修改日期和内容，并按许可证提供修改后的源文件。分发基于该设计制作的硬件时，请向接收者提供完整源文件或其获取地址。
