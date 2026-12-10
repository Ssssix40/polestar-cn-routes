# 国服无限 Polestar 路线库

《魔兽世界：无限》国服中文任务路线。这里收录可直接粘贴到 [Polestar](https://github.com/fitzforge/polestar) 的导入串，同时保留逐步说明和可编辑 JSON。非官方项目，不包含插件本体。

## 选一条开始

| 分类 | 路线 | 适用角色 | 步数 | 文件 |
| --- | --- | --- | ---: | --- |
| 团本开门 | 奥妮克希亚：只跑龙火护符 | 联盟 60 级 | 21 | [导入串](routes/attunements/onyxia-alliance/Import.txt) · [说明](routes/attunements/onyxia-alliance/README.md) |
| 副本合跑 | 黑石深渊＋烈焰精华＋黑龙门 V0.5（只导入这一条即可合跑） | 联盟 60 级，按野德选装 | 35 | [导入串](routes/dungeons/blackrock-onyxia-alliance/Import.txt) · [说明](routes/dungeons/blackrock-onyxia-alliance/README.md) |
| 装备任务 | 烈焰精华：仅做肩膀时单独导入 | 联盟 60 级（路线定位） | 3 | [导入串](routes/gear/essence-of-the-flame/Import.txt) · [说明](routes/gear/essence-of-the-flame/README.md) |

已做部分任务不必从头重跑。导入之后以游戏任务日志为准，直接定位到还没完成的步骤；不要同时跟两份有重叠任务的路线。

## 导入

1. 打开表里的 `Import.txt`，用 **Raw** 查看并复制整行，保留开头的 `!PS1!`。
2. 在游戏里输入 `/polestar import`，粘贴并核对预览中的标题和步数。
3. 保存后在社区指南的已导入列表启用。若插件版本不提供字符串导入，先看 [上游导入说明](https://polestar.guide/docs/players/import-strings)。

晋升印章在国服本版本的门槛未实测，不当作必做前置；组队时确认队伍走黑上并打达基萨斯。

**验证状态：** 导入串已校验 PS1 结构、压缩回读、校验值及 JSON 一致性；未在国服客户端验证导入和自动推进。部分地图坐标来自社区数据，仅作定位。国服若出现同名任务分支，以 NPC 实际给出的任务为准。

## 目录和贡献

- `routes/attunements/`：以拿到团本门票为终点。
- `routes/dungeons/`：以同一批副本行程合做多条任务为主。
- `routes/gear/`：以单件装备或单条奖励线为主。
- 每条路线含 `README.md`、`Source.json` 和 `Import.txt`。修订请一起更新三份文件，并注明阵营、版本、任务 ID、分支条件及实测情况。
- 有问题可以报路线名、Polestar 版本、阵营、步骤号及实际任务 ID；截图请遮住角色和账号信息。

## 相关项目

- [Polestar](https://github.com/fitzforge/polestar)：插件上游，已有团本开门指引及[社区路线格式](https://polestar.guide/docs/authors/community-guide-format)。
- [Forever Dungeon Quests](https://github.com/creazy231/forever-dungeon-quests)：英文／巴西葡萄牙语 Polestar 副本合跑包。深渊涵盖公主、暗炉钥匙、烈焰精华与温德索尔，止于越狱，不含后续暴风城与龙火护符。
- [MittenQuest Guides](https://github.com/petllama/mittenquest-guides)：独立社区包，以 1–60 练级路线为主。
- [Every Quest](https://github.com/bmagic/every-quest)：为满级角色动态规划剩余任务，与本仓库的手工路线不同。

本仓库的原创路线按 [Apache License 2.0](../LICENSE) 提供；游戏内容及商标归其权利人所有。
