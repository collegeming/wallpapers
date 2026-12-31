# 精选壁纸库

面向平板与桌面环境（Noctalia / Wayland）的个人静态壁纸合集，按风格与内容分类。

当前共 **41 张**，全部为静态图，长边不超过 3840 px。

![壁纸总览](previews/overview.jpg)

## 分类

| 分类 | 目录 | 数量 | 内容与风格 | 预览 |
| --- | --- | ---: | --- | --- |
| 夜景都市 | [`night-city/`](wallpapers/night-city/) | 8 | 霓虹雨夜、城市天际线、街巷与便利店 | [查看](previews/night-city.jpg) |
| 日式和风 | [`japanese/`](wallpapers/japanese/) | 4 | 富士山、寺社、鸟居、日本街巷与路边小店 | [查看](previews/japanese.jpg) |
| 自然风光 | [`nature/`](wallpapers/nature/) | 9 | 蓝紫暮色、青绿山谷、森林、湖泊与海岸 | [查看](previews/nature.jpg) |
| 动漫奇幻 | [`anime-fantasy/`](wallpapers/anime-fantasy/) | 11 | 动画/游戏感插画、发光森林、奇幻海岸与冒险远景 | [查看](previews/anime-fantasy.jpg) |
| 温馨生活 | [`cozy-life/`](wallpapers/cozy-life/) | 6 | 暮色小屋、河畔村落、咖啡馆、营火、树屋与深夜书桌 | [查看](previews/cozy-life.jpg) |
| 科幻赛博 | [`scifi-cyber/`](wallpapers/scifi-cyber/) | 1 | 雨夜高架、机械感都市与科幻载具 | [查看](previews/scifi-cyber.jpg) |
| 星空抽象 | [`space-abstract/`](wallpapers/space-abstract/) | 2 | 宇宙星云与蓝色抽象能量 | [查看](previews/space-abstract.jpg) |

## 近期新增与补充

这批偏「高饱和暮色自然 / 奇幻冒险」方向：

- `cottages_river`、`treehouse_haven`：暮色小屋、树屋与温暖灯光
- `emerald_valley`、`turquoise_cabin`：青绿山谷、河流与湖泊小屋
- `forest_rider`、`glow_forest`（原候选 `landscape2`）：森林骑行与发光幻想森林
- `mountains`：紫红暮色下的陡峭群山；`river`：阳光穿过密林的溪流
- `ember_city_night`：按用户确认重新收录的平滑版（3840×2160，去除像素块与白点）
- `dresden_moonlight`：按用户确认采用 High Fidelity 4×→3840×2160 清理版（减轻颗粒/脏感）
- `tree_nature_castleinsky`：高饱和青绿密林/巨树/花海；`futuristic_ancient_tree`：红橙古树/金黄草地/冷蓝雪山（均为 1920×1080 候选 AI 放大至 3840×2160）
  - 说明：`mountains`、`river` 上游只有 1920×1080，已用 Upscayl 4× 放大到 3840×2160（`mountains` 为 Digital Art、`river` 为 High Fidelity），并同步到仓库与两个容器。

## 收录原则

- 只收静态图；长边超过 3840 px 的等比缩到 3840；新处理/新增壁纸使用 WebP quality 90/92、method 6。
- 清晰度优先：过糊、黑屏的已剔除；会造成 MaliBridge/Zink 黑屏的超大纹理（6000×4000、8000×3838）已移除，保留的超大图压到 3840。`mountains`、`river` 已从 1080p 原图 AI 放大为 3840×2160，`dresden_moonlight` 已采用去颗粒版。
- 风格多样：粉灰/柔光粉紫插画已按反馈清理；`tiderift_shore` 是用户明确喜欢的青绿奇幻海岸，保留。
- 2026-12-31 按反馈移除 10 张：`japan_alley_night`、`blue_meadow`、`temple_dusk`、`mountain_valley_mist`、`fern_boardwalk`、`fantasy_town`、`twilight_cliff`、`underglow_valley`、`neon_monochrome_city`、`platform_rain`；随后按用户确认补回 `ember_city_night`。
- 每个文件只归入一个主要类别；逐文件的来源、尺寸、SHA-256 见 [manifest.json](manifest.json)，来源与许可见 [CREDITS.md](CREDITS.md)。

## 目录结构

```text
wallpapers/
  night-city/       夜景都市
  japanese/         日式和风
  nature/           自然风光
  anime-fantasy/    动漫奇幻
  cozy-life/        温馨生活
  scifi-cyber/      科幻赛博
  space-abstract/   星空抽象
previews/           分类预览图与总览
manifest.json       分类、尺寸、SHA-256、来源
CREDITS.md          署名与许可
```

## 使用

```bash
git clone https://github.com/collegeming/wallpapers.git
cp wallpapers/*/*.webp ~/图片/Wallpapers/
```

## 来源与许可

壁纸筛选自以下公开合集：`ech678/wallpaper-collection`、`AbegAshford/rice-walls`、`SleepyCatHey/CozyPixels`、`ind4skylivey/curated-wallpapers`、`D3Ext/aesthetic-wallpapers`。
原图版权归原作者/原仓库所有；CozyPixels 与 D3Ext 仓库标注 MIT，其余仓库未声明明确许可或标注 NOASSERTION，默认仅供个人桌面使用。完整来源见 [CREDITS.md](CREDITS.md)。
