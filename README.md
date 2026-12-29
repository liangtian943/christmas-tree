<div align="center">

![粒子圣诞树 · Particle Christmas Tree](assets/banner.svg)

# 🎄 粒子圣诞树 · Particle Christmas Tree

一棵由 2600 颗粒子组成的圣诞树：挂装饰、写许愿星、调风力，看雪落下来，最后把作品存成一张图。

A Christmas tree made of 2,600 particles — hang ornaments, write wish stars, control the wind, watch the snow fall, then save your artwork as a picture.

![single file](https://img.shields.io/badge/single--file-HTML-17492e) ![canvas](https://img.shields.io/badge/render-Canvas%202D-17492e) ![mobile](https://img.shields.io/badge/mobile-friendly-d3ac55) ![no build](https://img.shields.io/badge/build-none-8fa895)

</div>

---

## 功能 / Features

| | |
|---|---|
| 🎄 **粒子圣诞树** | 2600 颗粒子组成旋转的锥形树身，金色螺旋彩带缠绕，顶部星星呼吸发光，月亮与落雪作背景。<br>2,600 particles form a rotating cone wrapped in a golden garland, with a glowing top star, moon and falling snow. |
| 🔴 **点击挂装饰** | 在底部选一种装饰（彩球 / 小星 / 礼物 / 铃铛 / 拐杖糖 / 彩灯 / 雪花 / 爱心），点一下树就挂上去，彩球颜色随机，挂上时有星光迸溅；装饰会随风轻轻摇晃。<br>Pick an ornament (bauble / star / gift / bell / candy / light / snowflake / heart), tap the tree to hang it with a sparkle burst. Bauble colors are random; ornaments sway in the wind. |
| ⭐ **许愿星** | 写下愿望，它会变成一颗发光的星星挂上树；点星星（或右上角愿望条）可重读愿望，也可摘下。<br>Write a wish and it becomes a glowing star on the tree. Tap the star (or its chip) to read it again or take it down. |
| 📷 **保存作品图** | 点「保存作品」，当前圣诞树、全部装饰和每一颗许愿星的愿望文字会合成一张 PNG 海报下载（1080px 宽，愿望越多图越长），不带操作面板，可直接发朋友圈或存相册。<br>Tap “Save artwork” to composite the current tree, every ornament and every wish into a downloadable PNG poster (1080px wide, taller with more wishes) — no UI panel in the picture. |
| 🌬️ **风力滑杆** | 左右拖动控制风向与风力：树身弯曲、装饰摇摆、雪花斜飞，全部实时响应；保存作品图时也会按当前风力定格。<br>Drag the wind slider to bend the tree, swing the ornaments and slant the snowfall — all in real time, and frozen into the saved picture. |
| 🎵 **铃儿响叮当** | WebAudio 现场合成的小曲，无音频文件。<br>A WebAudio-synthesized jingle, no audio files. |
| 🌐 **中英双语** | 右上角一键切换，作品图标题与落款跟随当前语言。<br>One-tap ZH/EN toggle; the saved picture follows the current language. |
| 💾 **自动保存** | 装饰、愿望、风力、语言都存在 `localStorage`，刷新不丢失；🧹 一键清空重挂。<br>Ornaments, wishes, wind and language persist in `localStorage`; 🧹 clears everything. |

## 使用 / Usage

直接用浏览器打开 `index.html` 即可，无需安装、无需联网。手机触摸操作已适配，也可以「添加到主屏幕」当 App 用。

1. 选一种装饰，点树挂上；
2. 点「⭐ 许愿星」写愿望；
3. 装饰好了点「📷 保存作品」，PNG 自动下载。

Just open `index.html` in any browser — no install, no network needed. Touch-friendly on mobile; add it to your home screen to use it like an app.

1. Pick an ornament and tap the tree;
2. Tap “⭐ Wish star” to write a wish;
3. Tap “📷 Save artwork” and the PNG downloads.

## 数据与隐私 / Data & Privacy

愿望与装饰只保存在你浏览器的 `localStorage`（键名 `christmas_tree_v3`），不上传任何服务器；作品图在本地合成、直接下载，同样不经过服务器。

Wishes and ornaments live only in your browser's `localStorage` (key `christmas_tree_v3`). Nothing is uploaded — the artwork PNG is composed and downloaded locally.

## 技术 / Tech

单文件 HTML + Canvas 2D + 原生 JavaScript，零依赖、零构建。装饰位置以归一化坐标存储，换屏幕尺寸也不会错位；保存作品图时按同一套归一化坐标在离屏 Canvas 上重绘成海报。`assets/banner.svg` 只是本 README 的横幅图，应用本身仍是单个 `index.html`。

Single-file HTML + Canvas 2D + vanilla JS. Zero dependencies, zero build step. Ornament positions are stored in normalized coordinates, so they stay put on any screen size; saving redraws them from the same coordinates onto an off-screen poster canvas. `assets/banner.svg` is only this README's banner — the app itself is still a single `index.html`.
