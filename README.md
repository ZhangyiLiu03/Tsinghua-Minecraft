# 清华园 · 方块校园

从二校门出发，穿过大草坪去大礼堂，或沿六教的下沉庭院走到零层。这个单人世界收录了 **739 个校园传送点**，配有中文小地图、建筑题字和光影预设。

**[下载整合包（.mrpack）](https://github.com/ZhangyiLiu03/Tsinghua-Minecraft/releases/download/r4-steps-1.1.0/Tsinghua-R4-Steps-1.1.0.mrpack)**　·　[只下载地图（.zip）](https://github.com/ZhangyiLiu03/Tsinghua-Minecraft/raw/main/maps/Tsinghua-R4-Steps.zip)　·　[校验文件](https://github.com/ZhangyiLiu03/Tsinghua-Minecraft/releases/download/r4-steps-1.1.0/SHA256SUMS.txt)

![二校门前的实机画面。右上角橙色箭头指向六教 A 区，水平距离 555 米。](docs/navigation.png)

## 第一次进入

需要拥有 **Minecraft Java 版**的账号。整合包使用 **1.21.4、Java 21 和 Fabric Loader 0.20.1**，适用于电脑端单人游戏。首次安装需要联网。

1. 下载上方的 `.mrpack` 文件，保持原扩展名，无需解压。GitHub 的「Download ZIP」下载的是仓库文件。
2. 用 [Modrinth App](https://modrinth.com/app) 或 [Prism Launcher](https://prismlauncher.org/) 的本地整合包导入功能选择该文件，创建独立实例。首次安装时，启动器会下载模组和光影。
3. 启动实例，进入「单人游戏」，打开「清华园 · 书法精雕 | R4」。首次进入会出现在二校门外，右上角可见小地图。双击空格可切换创造模式飞行。

如果画面卡顿，先在视频设置的光影菜单中关闭光影。小地图和传送仍可使用。

## 在校园里找路

按 **M** 打开大地图，滚轮向下缩小地图，拖动查看其他区域。将鼠标移到紫色地点上可查看完整名称。

| 操作 | 效果 |
| --- | --- |
| 大地图上左键单击地点 | 直接传送到该处 |
| 大地图上右键单击地点 | 标记目的地。再次右键单击该点或空白处可取消 |
| **M** | 打开或关闭校园大地图 |
| **N** | 显示或隐藏小地图 |
| **=** / **−** | 放大或缩小小地图 |
| **F1** | 隐藏或恢复游戏界面，方便截图 |

小地图上北下南。青色箭头随玩家转动，橙色箭头指向视野外的目的地。下方显示坐标、朝向和到目标的水平直线距离。底图按本版校园生成，后续自行增建的建筑不会自动出现在底图上。可在「选项 → 控制 → 按键绑定 → 清华园导航」中改键。

### 推荐落脚点

也可以按 **T** 打开聊天框，粘贴游戏命令后按回车。

| 地点 | 适合从这里看什么 | 传送命令 |
| --- | --- | --- |
| 二校门 | 从门外向北看题额 | `/tp @s 0.5 64 16.5 180 -5` |
| 大礼堂 | 沿草坪中轴看正门 | `/tp @s 17.5 64 -257.5 180 -5` |
| 水木清华池 | 池畔水景 | `/tp @s -106.5 64 -295.5 0 -5` |
| 理科楼庭院 | 中庭与两侧入口 | `/tp @s -388.5 64 -533.5 0 -5` |
| 六教 A 区 | 裕元楼东南主门和石阶 | `/tp @s 537.5 64 -122.5 135 -5` |
| 清芬园 | 西门题字和中庭 | `/tp @s 320.5 64 -497.5 -90 -5` |

## 手动安装

已经导入整合包的玩家可以跳过本节。以下路径均以所选实例的游戏目录为起点。先退出游戏，如已有同名存档，建议另建实例，保留原来的进度。

**只游览地图**　将 [地图压缩包](maps/Tsinghua-R4-Steps.zip) 解压到 `saves/`。确认能够直接找到 `saves/Tsinghua-R4-Steps/level.dat`。保留同目录下的 `resources.zip`，匾额和楹联需要它。使用原版 Java 1.21.4 即可进入。

**加上校园导航**　在 [Fabric 安装器](https://fabricmc.net/use/installer/) 或启动器中选择 1.21.4 和 Loader 0.20.1。把下表前两项放入实例的 `mods/`。请保留存档目录名 `Tsinghua-R4-Steps`，导航模组通过它识别校园。

**加上光影**　按表中路径安装其余文件。光影 ZIP 保持压缩状态。如已有 Iris 配置，可以在游戏内手动选择 Complementary Reimagined。

| 文件 | 版本 | 放置位置 |
| --- | --- | --- |
| [清华园导航](https://github.com/ZhangyiLiu03/Tsinghua-Minecraft/raw/main/mods/campus.jar) | 1.1.0 | `mods/campus.jar` |
| [Fabric API](https://modrinth.com/mod/fabric-api/version/p96k10UR) | 0.119.4+1.21.4 | `mods/` |
| [Iris](https://modrinth.com/mod/iris/version/Ca054sTe) | 1.8.8，Fabric | `mods/` |
| [Sodium](https://modrinth.com/mod/sodium/version/c3YkZvne) | 0.6.13，Fabric | `mods/` |
| [Complementary Reimagined](https://modrinth.com/shader/complementary-reimagined/version/fokAwHpM) | r5.10.1 | `shaderpacks/` |
| [Iris 光影预设](config/iris.properties) | 默认开启光影 | `config/iris.properties` |

整合包内含全新存档、题字资源、导航模组和预设。其余四项由启动器按[依赖清单](modrinth.index.json)中的版本、下载地址和校验值获取。打包方式参见 [Modrinth 整合包格式说明](https://support.modrinth.com/en/articles/8802351-modrinth-modpack-format-mrpack)。

## 来源与说明

- 地图底图及部分建筑轮廓来自 © [OpenStreetMap 贡献者](https://www.openstreetmap.org/copyright)，相关数据适用 [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/)。校园为方块化复原，部分建筑细节经过推定，仅供游戏游览。
- 题字使用马善政楷书和霞鹜文楷生成的位图字形。字体许可随存档内的 `resources.zip` 提供，见 `OFL.txt` 与 `OFL-WenKai.txt`。各第三方模组和光影的作者及许可见上表链接。
- 本项目为非官方校园复建作品，与清华大学、Mojang 和 Microsoft 无隶属关系，未经其认可或赞助。不包含 Minecraft 客户端、账号或登录凭据。参见 [Minecraft 使用指南](https://www.minecraft.net/en-us/usage-guidelines)。
