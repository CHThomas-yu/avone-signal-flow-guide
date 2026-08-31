# AV ONE Signal Flow Guide

这是一个用于梳理 Yealink AV ONE 音频、网络与中控链路逻辑的个人技术知识库。

## 内容目录

### 🎙 音频链路

- [CM50 + 手持麦完整音频链路](audio/cm50-handheld-audio-flow.html)
  - AP08 / CM50 / Shure 手持麦
  - Dante Input / Output
  - 本地扩声与远端发送
  - AEC Reference
  - Auto Mixer / Mix Out / Priority

### 🌐 网络与中控

- [AV ONE 网络与中控交互复盘](network/avone-network-control-guide.html)
  - PC 网卡 / DHCP / 169.254 Link-local
  - RCH240 管理 IP
  - IGMP Snooping / Querier
  - AVHub
  - CT200 / CT300
  - Room Designer
  - Touch / Room Control

### 📚 参考文档目录

- [Yealink CM50 推荐实践文档清单](docs/cm50-reference-docs.md)

## 说明

本仓库主要用于个人学习、项目复盘和技术链路梳理。HTML 页面中的项目型配置、端口编号与 Routing 关系应以实际项目的 YRD、Dante Controller、AP08 Matrix 以及对应官方文档为最终依据。
