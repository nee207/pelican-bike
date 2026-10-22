<div align="center">

# 🚲 鹈鹕骑车 · Pelican on a Bike

**一只围着围巾的鹈鹕，骑着蓝色自行车穿过昼夜交替的公路。**

单文件 · 零依赖 · 纯 SVG + 原生 JavaScript · 约 60 FPS

[![demo](https://img.shields.io/badge/demo-live-ff7a3c)](https://nee207.github.io/pelican-bike/)
![dependencies](https://img.shields.io/badge/dependencies-0-2ea44f)
![build](https://img.shields.io/badge/build-none-2f6fd0)
![license](https://img.shields.io/badge/license-MIT-f5a623)

[**🌐 在线预览**](https://nee207.github.io/pelican-bike/) · [预览](#-预览) · [特性](#-特性) · [操作](#-操作) · [实现要点](#-实现要点) · [迭代记录](docs/01-process.md) · [会话统计](docs/02-session-stats.md) · [模型与环境](docs/03-model-and-tools.md)

</div>

## 🎬 预览

![动态预览](docs/assets/preview.gif)

| ☀️ 白天 | 🌙 夜晚 |
|:---:|:---:|
| ![白天](docs/assets/day.png) | ![夜晚](docs/assets/night.png) |

<p align="center"><img src="docs/assets/mobile.png" alt="手机竖屏" width="300"></p>

## ✨ 特性

- **全联动运动学**：曲柄 → 踏板 → 双骨 IK 腿脚 → 牙盘 / 飞轮 / 链条 → 车轮。传动比 20:9，路面滚动速度与轮胎线速度一致，脚不会"打滑"。
- **有生命的角色**：随机眨眼、随踩踏点头、尾羽摆动、喉囊呼吸、围巾随风飘动、翅膀始终握在车把上。
- **昼夜循环**：天空 / 远山 / 近丘 / 路面 / 云 / 树木颜色逐帧插值，太阳、月亮、星空交叉淡入；入夜自动点亮车头灯、尾灯、路灯光锥与萤火虫，骑手同步压暗。
- **实时合成音效**：WebAudio 生成踏板咔哒、风声与双响车铃，不依赖任何音频文件。
- **响应式**：动态 `viewBox`，横屏、竖屏、超宽屏都不裁切主体、不留黑边；适配刘海安全区。
- **可访问**：键盘操作、ARIA 标签、`<title>/<desc>`、`prefers-reduced-motion` 支持。
- **一个文件**：`index.html` 即完整应用，双击即可运行，无需安装、构建或联网。

## 🚀 快速开始

**在线体验**：<https://nee207.github.io/pelican-bike/>（GitHub Pages，无需安装）

本地运行：

```bash
git clone https://github.com/nee207/pelican-bike.git
cd pelican-bike
# 直接打开
open index.html        # macOS
start index.html       # Windows
xdg-open index.html    # Linux
```

也可以起一个本地静态服务器（可选）：

```bash
python3 -m http.server 8000
# 然后访问 http://localhost:8000
```

## 🎮 操作

| 控件 | 快捷键 | 说明 |
| --- | --- | --- |
| ⏸ / ▶ | `空格` | 播放 / 暂停（暂停时保持当前姿态） |
| 🌙 / ☀️ | `N` | 昼夜切换（约 2 秒平滑过渡） |
| 🔇 / 🔊 | `M` | 音效开关（首次开启时创建 AudioContext） |
| 🔔 | `B` | 按响车铃（若音效关闭会自动开启） |
| 速度滑杆 | 方向键 | 0.25× ~ 2×，实时显示 km/h |

> 速度按真实车轮半径 0.35 m 标定：曲柄 3.2 rad/s × 传动比 2.22 ≈ 9.0 km/h。

## 🛠 实现要点

### 1. 运动学联动

所有部件由同一个相位 `t` 驱动：

```js
const crankTravel = t * OM;                 // 曲柄累计角
const wheelTravel = crankTravel * GEAR;     // 车轮累计角（GEAR = 20/9）
const crankAngle  = crankTravel % TAU;      // 周期角用于三角函数
```

踏板位置由曲柄圆决定，脚踝锁定在踏板上，用**双骨 IK**（大腿 60 / 小腿 52）反解膝盖，并选择 `x` 较大的解，使膝盖始终朝车头方向。链条与路面虚线用 `stroke-dashoffset` 表达线位移，因此轮子转多少、路就走多少。

### 2. 昼夜系统

不是简单盖一层黑色遮罩，而是把天空渐变、远山、近丘、路面、云、树木、路灯等元素的颜色在「白天色 / 夜晚色」之间逐帧插值，并同步淡入太阳 / 月亮 / 星空 / 萤火虫。夜间再用 CSS `filter: brightness()` 把骑手整体压暗，使光源（车灯、路灯）自然突出。

### 3. 声音

三条合成链路，全部由 WebAudio 实时生成：

| 声音 | 合成方式 |
| --- | --- |
| 踏板咔哒 | 方波 230 Hz → 95 Hz 指数下滑 + 6 ms 包络 |
| 风声 | 白噪声 → 480 Hz 低通 → 随速度变化的增益 |
| 车铃 | 2100 / 3160 / 4720 Hz 正弦叠加，双击间隔 140 ms |

### 4. 响应式

`fitView()` 根据视口宽高比计算 `viewBox`：保证至少露出 330 个用户单位宽、高度不超过 720，同时把天空与路面的背景矩形画到视口之外，因此任何比例下都"填满且不切人"。

### 5. 性能

- 单条 `requestAnimationFrame` 循环，直接写 SVG 属性，无框架、无虚拟 DOM。
- 主题色只在夜间系数变化超过 0.002 时批量更新，稳态下几乎零开销。
- 重复的路边景物使用 CSS 变量着色，更新一次变量即可影响整层。
- 实测 Chromium 无头模式 **60.8 FPS**（1280×720）。

## 📁 项目结构

```
pelican-bike/
├── index.html                  # 完整动画（单文件，零依赖）
├── README.md                   # 本文件
├── CHANGELOG.md                # 版本变更
├── LICENSE                     # MIT
├── .gitignore
└── docs/
    ├── 01-process.md           # 迭代记录：每轮目标、问题、修复、验证
    ├── 02-session-stats.md     # 会话统计：时长、Token、缓存、TTFT、TPS
    ├── 03-model-and-tools.md   # 模型路由、推理深度、工具与 DSH 环境
    └── assets/                 # 截图与 GIF
```

## 📈 迭代与数据

| 轮次 | 版本 | 时间（UTC+8） | 模型 | 主要变化 |
| --- | --- | --- | --- | --- |
| 1 | v0.1.0 | 17:17–17:19 | qwen38gsq96 | 从零实现的 SMIL 初版 |
| 2 | v0.2.0 | 17:25–17:30 | qwen38gsq96 | 按附件重构为运动学联动 + 昼夜 / 音效 |
| 3 | v1.0.0 | 17:34–17:55 | deepseek-flash (max) | 角色与场景重制、响应式、可访问性 |
| 4 | v1.0.1 | 17:59–… | deepseek-flash (high) | 文档、统计、开源发布 |

- 每一轮做了什么、踩了哪些坑：[docs/01-process.md](docs/01-process.md)
- 真实的会话统计（Token / 缓存 / 延迟 / 吞吐）：[docs/02-session-stats.md](docs/02-session-stats.md)
- 模型、推理深度、工具与 DSH 运行环境：[docs/03-model-and-tools.md](docs/03-model-and-tools.md)

## 📦 部署

仓库根目录即站点根目录，`index.html` 可直接由 GitHub Pages（Deploy from a branch → `main` / `root`）托管。
推送到 `main` 后约 1 分钟自动更新在线预览。

## 🌐 浏览器支持

Chrome / Edge / Firefox / Safari 的近期版本（支持 CSS 变量、SVG `href`、WebAudio、`env(safe-area-inset-*)`）。
首次播放音效需要一次用户手势（浏览器自动播放策略）。

## 📄 License

[MIT](LICENSE) © 2026 nee207

---

## English

**Pelican on a Bike** — a single-file, dependency-free 2D animation: a scarf-wearing pelican rides a blue bicycle through a day/night cycle.

- Fully linked kinematics: crank → pedals → two-bone IK legs → chainring/cog/chain → wheels (20:9 gear ratio, no foot sliding).
- Living character: blinking, head bob, tail sway, breathing pouch, flowing scarf.
- Day/night: per-frame colour interpolation across sky, hills, road, clouds and trees; headlight, taillight, street lamps and fireflies at night.
- Procedural audio: pedal clicks, wind and a two-stroke bell, synthesized with WebAudio.
- Responsive `viewBox` for portrait / landscape / ultrawide, safe-area aware, keyboard accessible.

Open `index.html` and ride. Built with DeepSeek Harness — see [docs/03-model-and-tools.md](docs/03-model-and-tools.md).
