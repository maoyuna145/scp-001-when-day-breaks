# SCP-001：破晓之时（When Day Breaks）— 应急广播纪录片 Web 动画

> **在线观看 / Live Demo**：https://maoyuna145.github.io/scp-001-when-day-breaks/

一部基于 **SCP-001（S. D. Locke 的提案《破晓之时 / When Day Breaks》）** 创作的单文件 HTML 应急广播纪录片 Web 动画（总时长 `02:35 / 155.0s`，Canvas 2D + Web Audio API）。

## 特性概览

- **单文件离线可运行**：全部样式、逻辑、离线节拍表及 19 条 CC0 实录音频均内联在 [`index.html`](./index.html) 中。
- **离线节拍驱动（`pleco-xa`）**：配乐在构建阶段由 `pleco-xa` 离线提取节拍（`80.75 BPM`，194 拍，7 段 MFCC 结构边界），运行时以 `AudioContext.currentTime` 为唯一权威主时钟做时间戳查表同步，不使用运行时实时分析卡点。
- **应急广播介质质感**：全片模拟受损短波电台与地下 B5 终端回放，含持续短波底噪、磁带嘶声、窄频带滤波与失真、电离层衰落及强行频道切换。
- **零 AI 合成音轨**：全部配乐与环境/人声/呼吸/粘稠音效均为 Freesound 实录 **CC0 1.0 Universal** 素材。

---

## 版权与署名声明（CC BY-SA 3.0 & CC0 1.0）

### 原文与设定授权（CC BY-SA 3.0）

本作品基于 SCP 基金会文档创作，依据 **[Creative Commons Attribution-ShareAlike 3.0 (CC BY-SA 3.0)](https://creativecommons.org/licenses/by-sa/3.0/)** 协议发布：

- **英文原文**：*S. D. Locke's Proposal — "When Day Breaks"* by **S. D. Locke**  
  https://scp-wiki.wikidot.com/shaggydredlocks-proposal
- **中文译文**：*S. D. Locke的提案 — 破晓之时*，译者 **Freedom Koo**  
  https://scp-wiki-cn.wikidot.com/shaggydredlocks-proposal

### 音频素材来源（全部 CC0 1.0 Universal）

以下 19 条音频均获取自 Freesound（下载日期：`2026-11-28`），许可证均为 **[CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/)**：

| 用途 | Freesound ID | 标题与作者 | 链接 |
| :--- | :--- | :--- | :--- |
| 主配乐（155.0s, 80.75 BPM） | `474553` | *One Survivor Left* by Mr.Origami_839X | https://freesound.org/people/Mr.Origami_839X/sounds/474553/ |
| 短波无线电底噪 | `583363` | *Shortwave radio static & beeps* by nakkivene66 | https://freesound.org/people/nakkivene66/sounds/583363/ |
| 磁带嘶声底噪 | `867122` | *Blank Cassette Tape Hiss* by ganglyimp | https://freesound.org/people/ganglyimp/sounds/867122/ |
| 无线电调谐干扰 | `552160` | *Radio tuning-static-interference* by quantumriver | https://freesound.org/people/quantumriver/sounds/552160/ |
| 无线电扫频静电 | `881759` | *Radio Tuning Static* by Qvantor | https://freesound.org/people/Qvantor/sounds/881759/ |
| AM 静电爆音 | `812929` | *COMRadio_Static AM Transmission* by harrisonlace | https://freesound.org/people/harrisonlace/sounds/812929/ |
| 磁带机机械咬合声 | `635652` | *reel to reel tape machine engage click.flac* by kyles | https://freesound.org/people/kyles/sounds/635652/ |
| 失真广播残片 | `869187` | *Unknown_Broadcast_Signal_10* by SignatureSoundsOrg | https://freesound.org/people/SignatureSoundsOrg/sounds/869187/ |
| 短波失真人声 | `257881` | *Short Wave Radio Noise 5* by zmobie | https://freesound.org/people/zmobie/sounds/257881/ |
| 应急求救无线电人声 | `667409` | *radio_marine_regatta_medical_help.wav* by falisca | https://freesound.org/people/falisca/sounds/667409/ |
| 7.25 MHz 短波数字台 | `161693` | *Numbers Station SW 7.25MHz (0945 24 July 2012)* by mugwood | https://freesound.org/people/mugwood/sounds/161693/ |
| 女性急促呼吸 | `844097` | *heavy_breathing_female* by perspektywa_tn | https://freesound.org/people/perspektywa_tn/sounds/844097/ |
| 恐慌颤抖呼吸 | `534473` | *Woman breathing heavily - scared panic or sexual context 01* by khenshom | https://freesound.org/people/khenshom/sounds/534473/ |
| 喘息声 | `554928` | *gasps effort.wav* by jjxmf | https://freesound.org/people/jjxmf/sounds/554928/ |
| 女性疲惫叹息 | `663651` | *Woman Exasperated Sigh, Breathe Out* by monsterthing | https://freesound.org/people/monsterthing/sounds/663651/ |
| 火柴划燃声 | `423811` | *Match strike 03* by scalywhale | https://freesound.org/people/scalywhale/sounds/423811/ |
| 凝胶蠕动粘稠声 | `593990` | *Gel Squelches.wav* by mincedbeats | https://freesound.org/people/mincedbeats/sounds/593990/ |
| 泥泞沉重拖步声 | `508179` | *Walking through Mud* by Breviceps | https://freesound.org/people/Breviceps/sounds/508179/ |
| 多重回声低语 | `193818` | *Four_Voices_Whispering_6_wEcho.wav* by geoneo0 | https://freesound.org/people/geoneo0/sounds/193818/ |
