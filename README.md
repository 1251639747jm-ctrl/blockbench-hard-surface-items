# Blockbench 硬表面物品建模

用可编辑的 Cube 制作道具、载具和机械外壳。先沿参考图勾出外轮廓、开孔和材质分界，再填实面板、核对接缝，最后用有限色阶画出折面和高光。**这个技能只适合硬表面物品，不适用于人物、动物或其他生物建模。**

## 安装到 Codex 项目

在要做模型的项目根目录打开终端，运行以下命令。Git 会把技能和配套脚本放进项目的技能目录。

```sh
git clone https://github.com/1251639747jm-ctrl/blockbench-hard-surface-items.git .agents/skills/blockbench-hard-surface-items
```

也可以从本页的 **Code → Download ZIP** 下载，解压后将含有 `SKILL.md` 的文件夹改名为 `blockbench-hard-surface-items`，放入项目的 `.agents/skills/`。安装后应能直接打开 `.agents/skills/blockbench-hard-surface-items/SKILL.md`。用 Codex 打开该项目，输入 `$blockbench-hard-surface-items` 即可选择技能。[Codex 技能文档](https://developers.openai.com/codex/skills/)

脚本需要 Python 3.10 或更高版本。在同一个项目根目录运行环境检查。制作纹理、面板和减块时，可在所用的 Python 环境中安装下列依赖。

```sh
python -m pip install numpy Pillow "shapely>=2,<3"
python .agents/skills/blockbench-hard-surface-items/scripts/colorwork.py doctor
```

只检查共边时，Python 标准库就够用。要在 Blockbench 桌面版中调用原生插件或自动截取视图，还需要 Node.js 22 或更高版本。插件适配、输入格式和各命令的完整示例见[工具接口](references/tools.md)。

## 第一次使用

把物品参考图放进项目。如果要精修已有模型，把认可的 `.bbmodel` 一起放入，并写明要改的部位。下面两段可以直接发给 Codex，把文件名换成自己的即可。

**从参考图制作物品**

> 用 $blockbench-hard-surface-items 按「圆盾正面.png」制作可编辑的圆盾。用 Cube 做出同心环和中央五角星，让星尖两侧沿折脊分明暗。背面厚度按侧视图确定。输出「圆盾.bbmodel」、32×32 贴图和一张斜视近景。如果缺少侧视图，标出厚度是推断值。

**精修已有模型**

> 用 $blockbench-hard-surface-items 打开「跑车.bbmodel」，只修左前翼子板和车门之间的亮缝。沿用原有配色和贴图尺寸，在副本中核对接头两端。另存工程，并用同一机位给出修前、修后的对照图。

有块数、色数、纹理尺寸或游戏导出格式要求时，直接写在请求里。新建贴图默认使用 32×32 图集。只想检查接缝、减块或调整光影时，可以只指定那个步骤。[完整建模流程](SKILL.md)

## 示例物品

以下 10 件物品共 11 张建模截图。橙色跑车的两张图展示同一模型的闭合与开启状态。点击图片可查看原图。

### 载具

**橙色跑车 · 闭合**　车门合上时，前翼子板的折线顺着橙色侧面延伸。

[![橙色跑车 · 闭合](examples/orange-supercar.png)](examples/orange-supercar.png)

**橙色跑车 · 开启**　车门抬起后，可以看清座椅、门槛和门板内侧。

[![橙色跑车 · 开启](examples/orange-supercar-open.png)](examples/orange-supercar-open.png)

**黄色楔形跑车**　低平车头、细窗框和内凹的侧面进气口勾出车身轮廓。

[![黄色楔形跑车](examples/yellow-wedge-car.png)](examples/yellow-wedge-car.png)

**沙色履带战车**　车身侧裙沿轮组分段，深灰色块将履带与沙色外板分开。

[![沙色履带战车](examples/sand-tank.png)](examples/sand-tank.png)

### 道具与饰件

**星纹圆盾**　同心色环围住蓝色盾心，星尖两侧的灰白折面表现出隆起的星脊。

[![星纹圆盾](examples/star-shield.png)](examples/star-shield.png)

**结纹方锤**　锤头的大块灰面衬出细线结纹，握柄的螺旋纹延续到尾环。

[![结纹方锤](examples/engraved-hammer.png)](examples/engraved-hammer.png)

**高频村雨 · 朱红冷钢**　整刀斜视展示红色刃面的高光，下方两张近景可对照握柄正背面的嵌片。

[![高频村雨 · 朱红冷钢](examples/murasame.png)](examples/murasame.png)

**炽线蓝芯**　暖色刃缘围住石墨色内面，中央菱形与蓝色外壳划出两处视觉重心。

[![炽线蓝芯](examples/blue-core-blade.png)](examples/blue-core-blade.png)

**金银螺旋长饰件**　金色螺旋与银色长带沿中轴交错，从空隙可以读出前后层次。

[![金银螺旋长饰件](examples/spiral-prop.png)](examples/spiral-prop.png)

**白金科幻长枪**　白色外壳围出镂空轮廓，蓝色嵌片与金边沿侧面延伸。

[![白金科幻长枪](examples/white-gold-rifle.png)](examples/white-gold-rifle.png)

**蓝白金环饰科幻枪**　金环叠在蓝白纹样前方，细金线贯穿侧面并连接前后装饰。

[![蓝白金环饰科幻枪](examples/ornamental-blaster.png)](examples/ornamental-blaster.png)

## 版权

© 2026 1251639747jm-ctrl。保留所有权利（All Rights Reserved，ARR）。安装与使用说明面向已获授权的使用者。授权范围见[版权声明](LICENSE)。
