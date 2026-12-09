# SCUM 服饰防脏重置版

将地表造成的服饰脏污累积降为零，提供客户端与服务器配套 PAK，并附中文安装说明。

## 下载

- [下载社区分发包](https://github.com/shisanliuli/scum-clothes-never-dirty/releases/latest/download/SCUM_%E6%9C%8D%E9%A5%B0%E9%98%B2%E8%84%8F%E9%87%8D%E7%BD%AE%E7%89%88_%E7%A4%BE%E5%8C%BA%E5%88%86%E5%8F%91_20261209.zip)
- [浏览全部发布版本](https://github.com/shisanliuli/scum-clothes-never-dirty/releases)

压缩包中包含客户端 PAK、服务器 PAK 与安装使用说明。联机时，客户端和服务器需安装同一版本。

## 安装

请先阅读压缩包内的《安装与使用说明.md》，并使用当前社区服务器或模组加载器支持的 PAK 安装流程。不要同时安装其他覆盖 `PhysicalSurfacesData` 的模组。

## 效果范围

模组将 41 个地表 `DirtinessFactor` 设为 0，目标是阻止地表造成的服饰脏污累积。已有脏污和物品生成时预设的脏污状态由游戏原有逻辑管理。

## 兼容性

本次构建参考的可读资源快照来自 2026-11-05。本机 SCUM BuildID `27055356` 的对应原始资源因 PAK 索引加密未能读取，因此当前游戏版本兼容性和游戏内联机效果尚未实测。提交问题时请附上游戏 BuildID、客户端或服务器日志，以及复现步骤。
