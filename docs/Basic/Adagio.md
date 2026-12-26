# 准备工作

## 工作流程

偶遇一首激发了你创作欲的音乐，到谱面完成、上架 [Cytoid 社区](https://cytoid.io)，有哪些步骤？

- 获取音频，测定 BPM，处理音频，以得到正确的文件格式和长度。
- 准备一张合适的曲绘，记录音频和曲绘的 metadata (作者、发布路径等)。
- 使用制谱器创作谱面。*~~这听起来很轻松~~*
- 打包和发布谱面。

## 工作环境

在这里，我会列出你可能需要的大部分软件，你需要提前准备好这些软件以及其运行环境，并对软件的使用有一定程度的了解。

几乎所有相关软件的使用文档或教程视频都能够在互联网上获取。一部分软件资源可以在 Cytoid 官方群群文件找到。

### 音频工具

免费开源的 [Audacity](https://www.audacityteam.org/) 或 FL Studio、Adobe Audition 等，可以使用[格式工厂](http://www.pcfreetime.com/formatfactory/CN/index.html)辅助格式转换。

### BPM 工具

[MixMeister BPM Analyzer](https://www.mixmeister.com/bpm-analyzer.html) 或其他可以测定 BPM 的软件、网站（如 [TimingAnlyz](https://osu.ppy.sh/users/126198)、[BPM 查询器](https://vocalremover.org/zh/key-bpm-finder)）。

### 制谱工具

**Cylheim**（支持 Windows、macOS 与 Linux，从[官方网站](https://cylheim.horiztar.com/)或 [GitHub Releases](https://github.com/Horiztar/Cylheim-Desktop/releases) 获取，[Microsoft Store](https://www.microsoft.com/zh-cn/p/cylheim/9pcczswg973k) 渠道仅有旧版；使用方法参见 [wiki](https://github.com/Horiztar/Cylheim-Windows/wiki) 和[视频教程](https://www.bilibili.com/video/BV1Ly4y1m7Np)；macOS 用户若遇到安全隔离提示，可参考官网提供的终端命令处理）

![image-20230316114102079](Adagio.assets/image-20230316114102079-1715617193050-1.png)

## 音频处理

### 格式

获取的音频文件通常为 MP3 或 FLAC 格式，推荐在制作谱面和打包时使用 **OGG** 格式的音频文件。

WAV 格式的音频同样适用于制作谱面，但由于其较高的空间占用，不建议在打包发布时使用。基于同样的理由，打包时应避免使用高码率的音频。

!!! warning "关于 MP3 格式"
    请注意，MP3 格式的音频文件很可能导致延迟变化，在 Cylheim 和 Cytoid 中的表现不稳定，**请勿使用**。

### BPM

先测出音乐的 BPM（beats per minute）。你可以使用 MixMeister BPM Analyzer，也可以参考 [sdvx.in](https://sdvx.in/) 等网站提供的信息，或从 BMS 谱面中获取 BPM（推荐 [BMS SEARCH](https://bmssearch.net/) 和 [iBMSC](https://www.cs.mcgill.ca/~ryang6/iBMSC/) ）。

你也可以手动测量 BPM，具体操作是在音频处理软件中测算音乐小节的长度，然后换算到对应的 BPM 值。如果音乐中存在变化的 BPM，你可以查找其他音游相关谱面的 BPM 表，或者手动测量。

请不要使用错误或误差较大的 BPM 制作谱面。

!!! info "BPM 及相关概念"
    相关定义可参阅 [Cytus II 谱面格式详解](https://cytoid.wiki/zh/charting/chart-json.html)。

    - BPM：Beats Per Minute，每分钟的拍数。
    - Tick：谱面中用来定位音符、页面和事件的时间单位。
    - TimeBase：时基，表示一拍的 Tick 数，默认为 480。
    - Tempo：一拍的时长，单位为微秒。每分钟有 60,000,000 微秒，所以 $\text{Tempo}=\frac{60\,000\,000}{\text{BPM}}$。
    - Pagesize：页长，表示一页的 Tick 数。
    - Scanline：线速。我们把扫描线走完一页所用的时间，换算成一页两拍时对应的 BPM。默认时基下，两拍为 960 Tick，线速的计算公式为

    $$
    \text{Scanline}=\text{BPM}\times\frac{960}{\text{Pagesize}}
    $$

### 重拍对齐

以常见的 4/4 拍为例，四分音符为一拍。默认时基下，一小节有 1920 Tick。页长取 960 Tick 时，一小节正好占两页，这个小节的前一页从第一拍开始，后一页从第三拍开始。小节线落在页面边缘，小节中间也会翻页。

处理音频时，我们要让第一个完整小节的**第一拍**落在页面边缘。这个步骤也叫对齐起拍点。

在开头的线速保持不变时，每页的时长为

$$
\frac{120}{\text{Scanline}}\ \text{秒}
$$

在音频处理软件中找到第一个完整小节的第一拍，通过增减开头的空白，让它出现的时间恰好是每页时长的整数倍。Cytus II 扫描线的出现动画需要一整页，请确保第一个音符在第二页或之后出现。

- 音乐的第一个音可能落在弱拍上，不是完整小节的开始（参阅：[弱起小节](https://zhuanlan.zhihu.com/p/89747708)），你需要向后寻找一个可参考的重拍，可以考虑节奏鲜明的鼓。同理，如果你在音乐的开头找不到良好的参照，也可以向后寻找重拍。计算时需要留意第一个音的位置。
- **不推荐** 调整页长或速度来代替音频处理的做法。
- Cylheim 播放设置中的“音频校准”仅供播放预览使用，不写入谱面属性，使用它来调整延迟会导致最终产出的谱面有严重的延迟问题。
- 导出音频时请注意格式。
- 参考[视频教程](https://www.bilibili.com/video/BV1a94y1L7jn/)

!!! info "重拍对齐"
    假设一首 4/4 拍的歌，BPM 为 120，时基为 480。正常线速下，页长为 960 Tick，线速为 120，一页正好 1 秒。

    如果以半速开始，BPM 仍然是 120，页长加倍到 1920 Tick，线速就减半到 60，一页需要 2 秒。假设音乐从第一拍开始，想把这一拍放在第二页开头，音频开头就需要留出 2 秒。

    遇到 3/4 拍，也可以直接按一页的拍数来算。以四分音符为一拍，页长 720 Tick 对应一拍半，1440 Tick 对应三拍。用每拍的时长（60 除以 BPM，单位为秒）乘以一页的拍数，就能得到每页的时长。

### 剪歌

音游曲的长度一般介于 90 秒和 180 秒，过长或过短的音频会影响谱面的创作和游玩体验。

不同于重拍对齐，剪歌时你可以剪去一些段落，在不影响音乐结构的情况下减少长度。重复段或复现的段落都可以作为剪歌的切入点，也可以通过叠加过渡音轨的方式减弱拼接感。

剪歌是相对困难的，需要你对音乐有一定理解，这里我不详细展开。

可供参考的实例：Arcaea 对 Tempestissimo 的处理（[cut](https://www.bilibili.com/video/BV1tt4y1C7BG/) / [uncut](https://www.bilibili.com/video/BV1Yy4y1v7jC/)）

### 其他注意事项

- 打包发布时需要一段 15 秒左右的预览音频，建议截取较突出的段落，可以加上淡入和淡出。
- 不是所有的音乐都适合 Cytus II 谱面的表现形式，请自行甄别。
- 请避开有版权问题的音乐，如 Cytus、Cytus II 收录曲、Arcaea 版权曲等。部分曲师不允许使用他们的作品进行自制。如果你已经完成了谱面，请不要在社区公开。
- [CYTOID BLACKLIST/WHITELIST](https://docs.google.com/spreadsheets/d/1tWktIWXCcCo9_qyo-TJMNVeuYrFFPL71BL0zB5ve-5U/edit#gid=0)

## 文件汇总

为你的谱面选择一张 JPG 或 PNG 格式背景图，推荐 4:3 或 16:9 的长宽比，分辨率适中。图片可以是单曲或专辑的封面，也可以是题材相关的内容（也可以是完全无关的东西）。

请记录画师、曲绘 URL 等信息，稍后你需要在 metadata 中填写这些信息。

现在，检查你的工程文件夹，现在你应该有一份对齐了起拍点、有 BPM 信息的 OGG 格式音频，有一张曲绘，可能有一份预览音频。你可以进入 Cylheim，按照教程中介绍的方法新建一个项目（建议保存项目时直接以曲名命名 `.cyl` 文件），新建一个谱面并填写相关信息。你的项目文件结构如下：

```bash
.
├─ CylheimProject.cyl.d/     // Cylheim 项目的内部数据目录（名称与 .cyl 文件对应）
│  ├─ backups/               // 谱面自动保存与手动保存备份目录
│  ├─ cytoid-export/         // Cytoid 关卡导出配置目录
│  └─ workspace-tabs.json    // 工作区标签页与时间轴位置记录
├─ CylheimProject.cyl        // Cylheim 项目文件（若后续重命名，需同步重命名对应的 .cyl.d 目录）
├─ Chaos.json                // 谱面文件
├─ bg.png                    // 背景图片文件
├─ music.ogg                 // 音频文件
├─ pre.ogg                   // 预览文件（可选）
└─ ...
```
