# 游戏源码与许可

| 游戏 | 上游仓库及固定提交 | 许可 |
| --- | --- | --- |
| 2048 | https://github.com/gabrielecirulli/2048/tree/478b6ec346e3787f589e4af751378d06ded4cbbc | MIT，见 `2048/LICENSE.txt` |
| 扫雷、数字华容道、数独、翻牌配对、四子棋、英语猜词 | https://github.com/JeffreyHamilton6399/arcadia/tree/d99ad13b0051b2f9e233c3b77e2a713fab27d16a | MIT，见 `ARCADIA-LICENSE.txt` |
| 人生重开模拟器 | https://github.com/VickScarlet/remake/tree/d20aa815cf2f92d489302e64ae13ba39d3d17d63 | MIT，见 `remake/LICENSE.txt` |
| 玄枢录 | https://github.com/pplmx/xian/tree/bd22c2c4cda7061b6292275b65e816edd45bd949 | MIT，见 `xian/LICENSE.txt`；字体为 SIL OFL 1.1，见 `xian/fonts/OFL.txt` |
| 放置修仙 | https://github.com/shanawakiminouso-hub/xiuxian-idle/tree/3f0309c0a998e93f8a635b9ad7110b30f731be3b | MIT，见 `xiuxian-idle/LICENSE` |
| 文字修仙 | https://github.com/th000cw02-afk/xiuxianguaji/tree/1310674dffe12af1301f630c32d428bd8e8e0ede | MIT，见 `xiuxianguaji/LICENSE`，math.js 及其依赖的声明位于同目录 |

放置修仙和文字修仙在离开游戏页面时调用上游保存逻辑。文字修仙使用上游 Web 资源和浏览器存档。

游戏逻辑沿用对应上游源码。2048 和 Arcadia 游戏的页面背景改为透明。2048 缩小页边距，并移除原站专属的推广文字与外链。翻牌配对和英语猜词调整了小窗口下的布局。两款文字游戏由上游源码构建为本地静态资源。游戏选择、返回和鼠标移出隐藏由 my-book 承载层负责。
