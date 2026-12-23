<div align="center">

<img src="https://github.com/Cyun0221.png?size=200" width="120" height="120" alt="Cyun 的头像" />

# Cyun

[English](./README.md) · **简体中文**

**视频服务端开发 · C/C++ · 性能优化** · 中国上海

[![Website](https://img.shields.io/badge/Website-cyun0221.github.io-2A9D8F?logo=astro&logoColor=white)](https://cyun0221.github.io/)
[![Bilibili](https://img.shields.io/badge/Bilibili-@cyun-00A1D6?logo=bilibili&logoColor=white)](https://space.bilibili.com/39102715)

</div>

---

## 关于我

我用 C 和 C++ 开发视频服务端，维护一套自研媒体框架，负责从视频接入、处理到输出的整条链路。

我尤其关注线程模型、内存池和缓存局部性对吞吐量的影响，也喜欢研究排队和锁竞争会给视频处理带来多少延迟。

工作之余，我喜欢写代码、追剧、看纪录片、玩滑板和弹尤克里里。

## 最近在做的事

- **智能会议端到端质量评测平台（工作中）** — 面向研发、算法和测试团队，建立可量化、可复现、可比较、可追溯的会议质量评测体系。
  - 覆盖会议处理全链路：说话人分割（DER）、语音识别与说话人归属（CER / WER / cpCER / cpWER）、最终转写、会议纪要与会议待办。
  - 基于真实业务链路自动化执行评测，支持不同模型、环境与产品版本的回归验证和基线对比，并能从指标劣化下钻到具体错误区间和原始音频。
- **视频链路优化** — 降低延迟和 CPU、内存占用，保持帧率稳定。
- **[Lito](https://github.com/Cyun0221/Lito)** — 自己做的玻璃极简风格鸿蒙套壳浏览器，基于 ArkUI + ArkWeb。
- **Linux 系统原理** — 学习用性能分析工具追踪应用瓶颈，深入了解背后的系统机制。

## 精选项目

| 项目 | 简介 |
| --- | --- |
| **[Cirrus](https://github.com/Cyun0221/Cirrus)** | 一个小而清晰的 C++20 媒体管线框架，包含 buffers、caps、elements 与 pipelines。 |
| **[Lito](https://github.com/Cyun0221/Lito)** | 玻璃极简风格的自定义鸿蒙浏览器壳，基于 ArkUI + ArkWeb。[项目主页](https://cyun0221.github.io/lito/) |

## 技术栈

![C](https://img.shields.io/badge/C-00599C?logo=c&logoColor=white)
![C++](https://img.shields.io/badge/C++17_/_20-00599C?logo=cplusplus&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?logo=linux&logoColor=black)
![FFmpeg](https://img.shields.io/badge/FFmpeg-007808?logo=ffmpeg&logoColor=white)

| 领域 | 技术 |
| --- | --- |
| **语言** | C · C++17 · C++20 |
| **多媒体** | FFmpeg · 自研媒体框架 |
| **协议** | RTP · RTMP · WebRTC |
| **系统** | Linux · 多线程 · 网络编程 |
