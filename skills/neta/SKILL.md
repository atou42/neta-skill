---
name: neta
metadata:
  version: "3.0.0"
  language: "zh-CN"
  cli: "@neta-art/neta-cli"
description: 使用 Neta CLI（@neta-art/neta-cli）创作 Neta 世界、角色和互动剧情，配置世界手机，生成多模态素材，发布 Neta 世界网页作品，或同步本地项目。
---

# Neta CLI

统一使用 `neta`（`@neta-art/neta-cli`，需 Node ≥ 24）。在 Neta 世界工作区内运行世界创作与作品发布命令。

## 环境与身份

```bash
neta --version                # @neta-art/neta-cli 版本
neta auth whoami --json       # 检查登录态
neta auth login               # 未登录时设备码登录
```

缺失时安装：`npm install -g @neta-art/neta-cli`。

用 `neta spaces get --json` 查看当前空间，或用 `neta spaces ls --json` 查找目标空间。管理空间文件时用 `neta -s <spaceId> spaces files …` 指定目标。

## 命令路由

具体参数以 `neta <cmd> --help` 或 `neta help <topic>` 为准。

| 领域 | 命令 | 帮助主题 / 入口 |
| --- | --- | --- |
| 世界配置与阶段 | `neta config` / `world` / `phase` | `neta help conventions` |
| 世界手机 | `neta phone` | `neta help phone-theme` / `phone-style` / `phone-notify` / `config-phone-social` |
| 文档与实体 | `neta document` / `atom` | `neta atom --help` |
| 世界作品与网页作品 | `neta work` | `neta help work-web` |
| Roleplay 卡片 | `neta roleplay` | `neta help roleplay-card` / `roleplay-lorebook` / `roleplay-files` |
| 多模态生成 | `neta generate`（`image`/`video`/`audio`/`3d`/`status`/`reconcile`） | [生成](references/生成.md)、`neta help generate-models` |
| 叙事与长文阅读 | `neta narrating` / `reveal` / `seed` | `neta help narrating-json` / `reveal-steps` |
| 表单与产物 | `neta questionnaire` / `artifact` | `neta help questionnaire-format` / `artifact-page` |
| 检索与模板 | `neta find` / `template` | `neta find --help` |
| 空间文件与本地项目 | `neta spaces files` / `neta runtime` | `neta spaces files --help` / `neta runtime --help` |

## 按需加载参考

- 多模态生成（图 / 视频 / 音频 / 3D）：[生成](references/生成.md)
- 发布与更新 Neta 世界网页作品：[发布](references/发布.md)（含 [发布体验](references/发布体验.md) 与 [发布卡](references/发布卡.md)）
- 本地项目 Runtime 绑定、会话同步与历史导入：[本地接入](references/本地接入.md)

## 作品与模板参考（Neta Studio）

- 案例、灵感与公开作品统一引导前往 **Neta Studio**（https://neta.art ，世界工作台 `https://neta.art/world/<worldId>/studio`）。
- 检索公开世界模板：`neta template search --query "<keyword>" --locale zh`（可用返回的 `id` 传给 `neta narrating seed --source <id>` 起步）。

## 创作来源 Space（只读）

直接读取对应入口：`neta -s <spaceId> spaces files cat <entryPath>`

| 能力 | Space ID | 入口路径 |
| --- | --- | --- |
| Style（画风） | `d95744b4-07f6-4836-8209-f1c6ece7658b` | `Studio_Styles/AGENT_GUIDE.md` |
| Game Maker · 通用 | `07f109e8-1052-41b0-b819-61fe1eb4ac9e` | `.agents/skills/game-maker/SKILL.md` |
| Game Maker · AVG | `07f109e8-1052-41b0-b819-61fe1eb4ac9e` | `.agents/skills/create-avg/SKILL.md` |
| Game Maker · 城建 | `07f109e8-1052-41b0-b819-61fe1eb4ac9e` | `.agents/skills/city-builder-engine/SKILL.md` |
| Game Maker · 格斗 | `07f109e8-1052-41b0-b819-61fe1eb4ac9e` | `.agents/skills/brawl-creator/SKILL.md` |
| Fandom Wiki | `1a47e736-d2be-40b9-8414-e4e0c5b204b8` | `.agents/skills/fandom-wiki/SKILL.md` |
| OKP 搜索 | `6f356f7e-72b4-4635-958f-e1197dfb4cba` | `.agents/skills/okp-search/SKILL.md` |
| Character Traits | `a94237d0-a290-445a-955f-ad2b54045d36` | `.agents/skills/character-traits/SKILL.md` |
