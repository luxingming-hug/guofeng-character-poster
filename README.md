# 国风人物插画海报

把一个主题变成一张原创国风人物插画。适合角色海报、故事场景和节气主题。默认输出约 1:2 的无字竖版，结合动漫化五官、传统服饰造型、细线与大色块，以及有层次的前中后景。

## 安装与调用

将本仓库放到 Codex 的个人技能目录：

```sh
git clone https://github.com/luxingming-hug/guofeng-character-poster.git "${CODEX_HOME:-$HOME/.codex}/skills/guofeng-character-poster"
```

在支持图像生成的 Codex 环境中，输入 Skill 名称和主题：

```text
$guofeng-character-poster 化为人形的锦鲤少女坐在池边撑伞，水里有小鱼，四周飘落花瓣
```

主题是唯一必填项。也可以加上景别、季节、配色或文案，例如「银发少年站在积雪的古代庭院，远景，全身入画」。若要微调已有图，可以指定基于哪一版，以及要调整的局部。

Skill 会先确定人物动作、道具、景层、色盘与主光，再调用环境中的图像生成工具，检查人物焦点、画面层次、五官、手部及道具关系。[查看完整规则与验收条件](SKILL.md) · [查看五张参考图的逐张观察](observations.md)

## 效果示例

| 锦鲤听春 | 雪庭 |
| --- | --- |
| <img src="koi-maiden.png" width="300" alt="锦鲤少女在池边撑伞，水里有小鱼，四周散落粉色花瓣"> | <img src="snow-courtyard.png" width="300" alt="全身入画的银发少年立在雪地中，周围有古代木廊、红梅和灯笼"> |
| 红伞框住脸部，手势把视线引向青色池水中的游鱼。 | 拉远镜头，脚印通向人物，红梅与暖灯点缀冷色雪景。 |
