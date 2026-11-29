# dsh-plugin-clawd-run · Clawd 快跑

**DeepSeek Harness 侧边栏横版像素跑酷：控制 Clawd 跳过倒地机箱、滑铲穿过激光门并收集金币甩开达里奥，一局 1–3 分钟。**

[![license](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![dsh](https://img.shields.io/badge/dsh-%3E%3D0.1.5--rc.2-4f8ef7.svg)](#开发与隐私)
[![npm](https://img.shields.io/npm/v/dsh-plugin-clawd-run.svg)](https://www.npmjs.com/package/dsh-plugin-clawd-run)
[![开放插件市场](https://img.shields.io/endpoint?url=https%3A%2F%2Fdshopen.org%2Fbadge%2Fdsh-plugin-clawd-run.json)](https://dshopen.org/zh/plugins/dsh-plugin-clawd-run/)

> A pixel side-scrolling runner for the DeepSeek Harness sidebar. Jump fallen server crates, slide under laser gates, grab tokens to keep Dario off your tail, and sprint through cycling data-center sectors.

## 界面预览

| 开始页 | 奔跑跳跃 | 被追上结算 |
|---|---|---|
| ![开始](docs/preview-ready.png) | ![在跑](docs/preview-play.png) | ![结算](docs/preview-over.png) |

## 玩法与操作

- **跑酷躲避**：跳过地面黄色服务器机箱，滑铲穿过上方红色安全激光门；空中按 `↓` 可快速落地。
- **追逐压力**：达里奥在身后紧追，撞到障碍会大幅拉近距离；拾取金色 Token 可加分并甩开距离，距离归零则结束。
- **分区变化**：每 300m 切换服务器区、冷却区与核心区场景，速度随里程逐步提升。
- **随时暂停**：切走面板或标签页自动暂停并保留当前对局快照。

| 操作 | 按键 / 方式 |
|---|---|
| 开始 / 跳跃 | `Space` / `↑` / `W` |
| 滑铲 / 快速下落 | `↓` / `S` |
| 暂停 / 继续 | `P` / `Esc` |
| 全屏 / 静音 | 画面底部工具按钮 |

## 安装

**从 npm 或开放插件市场安装：**

```bash
dsh plugin --profile <profile> add dsh-plugin-clawd-run
```

也可从本地目录安装（离线或调试时）：

```bash
dsh plugin --profile <profile> add /path/to/dsh-plugin-clawd-run
```

若同时安装 `dsh-plugin-arcade`，入口会自动收纳进小游戏厅。

## 开发与隐私

- **纯本地与存档**：零网络请求，不读写会话或工作区；状态仅存 `localStorage`（`dshclawd.game.v1`、`dshclawd.best.v1`、`dshclawd.sound.v1`）。
- **测试**：运行 `npm test` 执行规则、插件外壳与像素图集自检。
- **许可与素材**：代码采用 [MIT](LICENSE) © 2026 JJJACKsong；角色动画源自本地参考 GIF 素材。
