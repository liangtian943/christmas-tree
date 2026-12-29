# 🎄 粒子圣诞树 · Particle Christmas Tree

一棵由 2600 颗粒子组成的圣诞树：挂装饰、写许愿星、调风力，看雪落下来。
A Christmas tree made of 2,600 particles — hang ornaments, write wish stars, control the wind, and watch the snow fall.

![single file](https://img.shields.io/badge/single--file-HTML-green) ![canvas](https://img.shields.io/badge/render-Canvas%202D-blue) ![mobile](https://img.shields.io/badge/mobile-friendly-orange)

## 玩法 / Features

- **粒子圣诞树** — 2600 颗粒子组成旋转的锥形树身，金色螺旋彩带缠绕，顶部星星呼吸发光，月亮与落雪作背景。
  2,600 particles form a rotating cone wrapped in a golden garland, with a glowing top star, moon and falling snow.
- **点击挂装饰** — 在底部选一种装饰（彩球 / 小星 / 礼物 / 铃铛 / 拐杖糖 / 彩灯 / 雪花 / 爱心），点一下树就挂上去，彩球颜色随机，挂上时有星光迸溅动画；装饰会随风轻轻摇晃。
  Pick an ornament (bauble / star / gift / bell / candy / light / snowflake / heart), tap the tree to hang it with a sparkle burst. Bauble colors are random; ornaments sway in the wind.
- **⭐ 许愿星** — 写下愿望，它会变成一颗发光的星星挂上树；点星星（或右上角愿望条）可重读愿望，也可摘下。
  Write a wish and it becomes a glowing star on the tree. Tap the star (or its chip) to read it again or take it down.
- **🌬️ 风力滑杆** — 左右拖动控制风向与风力：树身弯曲、装饰摇摆、雪花斜飞，全部实时响应。
  Drag the wind slider to bend the tree, swing the ornaments and slant the snowfall — all in real time.
- **🎵 铃儿响叮当** — WebAudio 现场合成的小曲，无音频文件。A WebAudio-synthesized jingle, no audio files.
- **中英双语** — 右上角一键切换。One-tap ZH/EN toggle.
- **进度自动保存** — 装饰、愿望、风力、语言都存在 `localStorage`，刷新不丢失；🧹 一键清空重挂。
  Ornaments, wishes, wind and language persist in `localStorage`; 🧹 clears everything.

## 使用 / Usage

直接用浏览器打开 `index.html` 即可，无需安装、无需联网。手机触摸操作已适配，也可以「添加到主屏幕」当 App 用。

Just open `index.html` in any browser — no install, no network needed. Touch-friendly on mobile; add it to your home screen to use it like an app.

## 数据与隐私 / Data & Privacy

愿望与装饰只保存在你浏览器的 `localStorage`（键名 `christmas_tree_v2`），不上传任何服务器。

Wishes and ornaments live only in your browser's `localStorage` (key `christmas_tree_v2`). Nothing is uploaded.

## 技术 / Tech

单文件 HTML + Canvas 2D + 原生 JavaScript，零依赖、零构建。装饰位置以归一化坐标存储，换屏幕尺寸也不会错位。

Single-file HTML + Canvas 2D + vanilla JS. Zero dependencies, zero build step. Ornament positions are stored in normalized coordinates, so they stay put on any screen size.
