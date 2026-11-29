# SCP-001：破晓之时（When Day Breaks）— 失控应急广播纪录片 × 实景 Web 动画

> **在线观看 / Live Demo**：https://maoyuna145.github.io/scp-001-when-day-breaks/

一部基于 **SCP-001（S. D. Locke 的提案《破晓之时 / When Day Breaks》）** 创作的单文件 HTML 模拟恐怖 Web 动画（总时长 `02:28 / 148.0s`，WebGL Shader + Canvas 2D + Web Audio API）。

## 核心特性

- **100% 单文件离线运行**：全部样式、动画逻辑、7 幕 1990s 模拟胶片人物与灾变实景（内嵌 WebP Data URI）及全程序化声音引擎均封装于 [`index.html`](./index.html) 中，零外部 CDN 依赖。
- **混合实景人物 × 全程有机 Web 动画**：
  - **WebGL 亮度驱动活体热蜡着色器**：受光区与暖色区实时发生粘稠热蜡垂流位移，暗部阴影保持稳固，并支持无 WebGL 环境自动降级至 Canvas 2D。
  - **全幕动态物理叠加**：涵盖破晓体积光柱与失重坠落飞鸟、满月林道飘雾与手腕融蜡滴落 + `390–700nm` 光学测谱框、B5 室 2 秒旋转应急灯扫光与 33.8s 火柴火星/柔焦青烟、隧道口变形虫伪足蠕动推进与周期性徒劳手臂、观察窗下滑融蜡流痕与光学灼烧低语、室外枪口冲击波与硝烟、防爆门横向光瀑与红闸高压电弧、114.0s CRT 断电辉光坍缩、门底暗影拖曳以及实时 **Site-46 B1–B5 地下层深渗透雷达**。
- **权威音频主时钟驱动**：严格以 `AudioContext.currentTime` 为唯一权威时间源，配合预编排时间戳表（`TIMELINE_CUES`）精准触发视听节点，不依赖实时 FFT 卡点或 `performance.now()`。
- **全程序化 Web Audio API 应急广播音景（零外部音频素材）**：包含 EAS 双音警戒脉冲、三层暗黑低频 Drone、磁带嘶声与短波静电、窄带电子管失真总线、程序化混凝土混响、火柴划燃、粘稠凝胶气泡滑音、复古失谐 AM 无线电童谣合唱、枪响与耳鸣、高压电弧、断电掉速、门外拖曳脚步与心跳，并支持顶部一键切换 `VOICE: FORMANT / HYBRID`。

---

## 版权与署名声明（CC BY-SA 3.0）

本作品基于 SCP 基金会文档创作，依据 **[Creative Commons Attribution-ShareAlike 3.0 (CC BY-SA 3.0)](https://creativecommons.org/licenses/by-sa/3.0/)** 协议发布：

- **英文原文**：*S. D. Locke's Proposal — "When Day Breaks"* by **S. D. Locke**  
  https://scp-wiki.wikidot.com/shaggydredlocks-proposal
- **中文译文**：*S. D. Locke的提案 — 破晓之时*，译者 **Freedom Koo**  
  https://scp-wiki-cn.wikidot.com/shaggydredlocks-proposal
