# VA-11 Hall-A · After Hours

一张双面的酒吧通行证。正面是吧台边的 Jill，背面是她调好的 Moonblast 和下班后的小公寓。黑色阻焊留出夜色，白色丝印画出人物与陈设，金色来自铜面开窗后的沉金。

![Jill 与 Moonblast 的双面 Gerber 回渲](images/after-hours.png)

[下载嘉立创 EDA 专业版工程](hardware/VA11-After-Hours.epro2?raw=true) · [下载 Gerber ZIP](hardware/VA11-After-Hours-Gerber.zip?raw=true) · [查看高清图](images/after-hours.png)

**当前版本已做离线几何检查，尚未实物打样。** 图中为 Gerber 回渲，金属反光和油墨颜色仅供参考。纯装饰板，无需焊接和供电。

## 下班以后

背面左上角的摇酒壶和配方区的成品杯分别对应调制和上桌。再往下，Fore 蜷在暖桌边，Jill 在看平板，墙上挂着 Dana 的 BEST BOSS 海报。

![公寓局部，左侧晾衣架和窗外灯光，中间的 Jill 与 Fore，右侧海报、绿植和冰箱](images/apartment.png)

## 工程与制板

| 项目 | 规格 |
| --- | --- |
| 外接尺寸 | 49.87 × 99.87 mm |
| 建议板材 | FR-4 双层板，厚 1.6 mm，外层铜厚 1 oz |
| 表面 | 双面黑色阻焊、白色丝印、沉金 ENIG |
| 挂孔 | 2 个 Ø3.56 mm 非金属化圆孔 |
| 挂槽 | 24.13 × 2.832 mm，位于板框层 |
| 文件 | 两面各有铜层、阻焊开窗和丝印，另有板框与非金属化钻孔 |

1. 在嘉立创 EDA 专业版导入 `.epro2`，打开 PCB1。平板单独放在底层丝印，可独立选择。
2. 预览双面效果，检查背面文字方向、边框和通孔。Gerber 已按板上坐标导出，背面无需另行镜像。
3. 制板时只上传上面的 Gerber ZIP。修改工程后请重新导出，并在下单前核对原生 DRC 和板厂生产稿，尤其是像素标题、细发丝、平板黑缝和挂绳槽。

## 校验记录

从工程和 Gerber 分别读回六个图层，核对轮廓、开窗、板框和钻孔。铜面图形与对应的阻焊开窗一致。下表为本版图形的离线测量值，单位为 mm。

| 测量项 | 正面 | 背面 |
| --- | --- | --- |
| 丝印到开窗的最小距离 | 0.2107 | 0.2078 |
| 图案到板边或孔槽的最小距离 | 0.4161 | 0.4161 |

平板与周围图形的最小间距为 0.224 mm。图形通过了 0.20 mm 的离线宽度和间隔筛查。文件完整性可对照 [SHA256SUMS](SHA256SUMS)。

## 致谢与来源

[VA-11 Hall-A](https://waifubartending.com/) 是 Sukeban Games 的作品。本项目为非官方同人创作，游戏名称、人物、原画和界面素材的权利归各自权利人所有。仓库仅包含 PCB 设计成果和预览，未附原始插画或游戏素材包。

板框沿用已有嘉立创工程，外形和挂槽参考 [observer0703 的牧濑红莉栖沉金通行证](https://github.com/observer0703/-kurisu-enig-pcb/tree/main/kurisu-enig-pcb)。人物分层参考了 [shiroha777 的鸣濑白羽 · 濑户内船票](https://github.com/shiroha777/shiroha-ferry-pcb)。本项目使用脚本和 AI 辅助整理轮廓、像素图案及制板文件。
