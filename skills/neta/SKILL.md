---
name: neta
metadata:
  version: "3.0.0"
  language: "zh-CN"
  cli: "@neta-art/neta-cli"
description: 通过本地 Neta CLI（@neta-art/neta-cli）进行 Neta World 创作与 Cohub 操作：世界/角色/作品/Roleplay/手机配置、多模态素材生成、Space 文件与 Runtime 管理、Web App 发布与 SDK 接入。
---

# Neta CLI（World & Cohub）

统一使用 `neta`（`@neta-art/neta-cli`，需 Node ≥ 24）。`neta` 原生处理 Neta World 命令，其余命令自动透传给内置 Cohub CLI，且 `-s` 和路径参数同时支持 Space ID、`<owner>/<slug>` 与 World ID（`world_...` / `world_...:path`）。

## 环境与身份

```bash
neta --version                # @neta-art/neta-cli 版本
neta version                  # 内置 Cohub CLI 版本
neta auth whoami --json       # 检查登录态（凭证位于 ~/.config/cohub/auth.json）
neta auth login               # 未登录时设备码登录
```

缺失时安装：`npm install -g @neta-art/neta-cli`。

Space 目标解析顺序：`-s/--space` > `COHUB_SPACE_ID` > 当前目录 Runtime 绑定 > Home Space。查询当前目标：`neta spaces get --json` / `neta spaces ls --json`。

## 命令路由

具体参数以 `neta <cmd> --help` 或 `neta help <topic>` 为准。

| 领域 | 命令 | 帮助主题 / 入口 |
| --- | --- | --- |
| 世界配置与阶段 | `neta config` / `world` / `phase` | `neta help conventions` |
| 世界手机 | `neta phone` | `neta help phone-theme` / `phone-style` / `phone-notify` / `config-phone-social` |
| 文档与实体 | `neta document` / `atom` | `neta atom --help` |
| 世界作品 & Web Work | `neta work` | `neta help work-web` |
| Roleplay 卡片 | `neta roleplay` | `neta help roleplay-card` / `roleplay-lorebook` / `roleplay-files` |
| 多模态生成 | `neta generate`（`image`/`video`/`audio`/`3d`/`status`/`reconcile`） | [生成](references/生成.md)、`neta help generate-models` |
| 叙事与长文阅读 | `neta narrating` / `reveal` / `seed` | `neta help narrating-json` / `reveal-steps` |
| 表单与产物 | `neta questionnaire` / `artifact` | `neta help questionnaire-format` / `artifact-page` |
| 检索与模板 | `neta find` / `template` | `neta find --help` |
| Cohub 透传 | `neta auth` / `spaces` / `apps`（或 `works`）/ `models` / `tasks` / `runtime` / `public` / `boards` / `prompt` / `run` | `neta help cohub` |

> 注意：`neta work` 是 Neta 世界作品命令；Cohub App 管理用 `neta apps`（或 `neta works`）。

## 按需加载参考

- 多模态生成（图 / 视频 / 音频 / 3D）：[生成](references/生成.md)
- 发布本地 HTML / 站点、更新 App、批量上传：[发布](references/发布.md)（含 [发布体验](references/发布体验.md) 与 [发布卡](references/发布卡.md)）
- 本地项目 Runtime 绑定、会话同步与历史导入：[本地接入](references/本地接入.md)
- App SDK 接入、Actions、访客授权、商业化与 402 计费码：[App 开发](references/app-developer.md)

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
| Cohub 源码与文档 | `cf327f11-5065-4f3a-bfe5-cdb0a70f3377` | `packages/cli/README.md`、`docs/product/zh/` |
