# 奶蛙 2048 本地版

双击 `index.html` 即可游玩。

- 方向键 / WASD / 触控滑动：移动方块
- 相同奶家人合并后进入下一档
- `assets/tile-manifest.json` 记录了 11 个角色的 ID、数值和切图路径
- `assets/tiles/` 中包含 2 个用户指定角色资源，以及 9 个来自奶家族谱的透明切图（文件名带 `ref-`）；原始生成版本仍保留为同名不带 `ref-` 文件
- `assets/milk-family-spritesheet.png` 是原始 11 格生成切图总表；`assets/reference-cuts.json` 记录了后 9 个族谱切图的源图片坐标

角色映射：

| ID | 数值 | 切图 |
| --- | ---: | --- |
| 奶蛋 | 2 | `assets/tiles/01-奶蛋.png` |
| 奶豆 | 4 | `assets/tiles/02-奶豆.png` |
| 小奶蛙 | 8 | `assets/tiles/ref-03-小奶蛙.png` |
| 奶鼠 | 16 | `assets/tiles/ref-04-奶鼠.png` |
| 奶猫 | 32 | `assets/tiles/ref-05-奶猫.png` |
| 奶狗 | 64 | `assets/tiles/ref-06-奶狗.png` |
| 奶鸡 | 128 | `assets/tiles/ref-07-奶鸡.png` |
| 奶兔 | 256 | `assets/tiles/ref-08-奶兔.png` |
| 豆奶 | 512 | `assets/tiles/ref-09-豆奶.png` |
| 奶蛙 | 1024 | `assets/tiles/10-奶蛙.png` |
| 西格玛奶蛙 | 2048 | `assets/tiles/11-西格玛奶蛙.png` |




资源说明：
- `assets/reference-crops/` 保存族谱参考图的原始裁片。
- 去背景透明切图位于 `assets/tiles/ref-03-小奶蛙.png` 至 `ref-09-豆奶.png`，并记录在 `assets/reference-cuts.json`。
- 1024/2048 使用完整生成版 `10-奶蛙.png` 与 `11-西格玛奶蛙.png`，以免族谱截图中角色被文字区域截断。



素材更新：2026-12-21，11 个角色资源已按最新奶家族参考图重新生成，游戏仍使用 assets/tiles/ 下的独立 PNG。
