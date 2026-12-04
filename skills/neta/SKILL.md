---
name: neta
metadata:
  version: "3.1.1"
  language: "zh-CN"
  cli: "@neta-art/neta-cli"
description: 使用 Neta CLI（@neta-art/neta-cli）创作 Neta 世界、角色与互动剧情（Roleplay/酒馆卡），配置世界小手机，生成图/视频/音频/3D 素材，发布 Neta 世界网页作品，或通过 Runtime 同步本地项目。当用户提到 Neta、neta.art、world_... 世界、角色卡与世界观搭建、多模态素材生成、网页作品发布或 neta CLI 时触发。
---

# Neta CLI

统一使用 `neta`（`@neta-art/neta-cli`，需 Node ≥ 24）。操作前先区分命令运行的上下文边界：

1. **空间管理与本机直连命令**（`auth`、`spaces`、`models`、`tasks`、`runtime`、`run`、`prompt`，以及带前置 `-s` 的 `neta -s <target> generate`）：直接在本机运行，读取 `~/.config/cohub/auth.json` 登录态。`-s <target>` 与文件复制路径 `<target>:<path>` 同时支持 `world_...`（自动解析为该世界的 Space ID）、`<spaceId>`、`<owner>/<slug>` 与 `home`。
2. **世界工作区命令**（下表 `config`、`world`、`phase`、`phone`、`document`、`atom`、`work`、`roleplay`、`generate <media>`、`narrating`、`reveal`、`seed`、`questionnaire`、`artifact`、`find`）：读写世界目录（云端为 `/workspace`），且线上作品注册、封面截图、世界 slug 与世界作品生成依赖沙箱注入的 `COHUB_SPACE_ID` 和 `COHUB_EXECUTION_TOKEN`。
   - **已在世界云端沙箱内**：直接运行 `node /mods/neta/neta <cmd> …`。
   - **从本机操作远端 Neta 世界**：文件传输用 `neta -s <worldId|spaceId> spaces files …`；世界命令通过 `neta -s <worldId|spaceId> run -- node /mods/neta/neta <cmd> …` 在远端 `/workspace` 执行，勿在本机普通项目目录裸跑（否则只改本机目录且跳过线上注册）。

## 环境与目标空间

```bash
neta --version                        # @neta-art/neta-cli 版本（缺失时 npm install -g @neta-art/neta-cli）
neta auth whoami --json               # 检查登录态；未登录运行 neta auth login
neta spaces ls --json                 # 查找已有世界（名称形如 world_...）或空间
neta -s <target> spaces get --json    # 查看指定世界/空间详情（普通本地目录无默认空间，须传 -s）

# 本机每日最多一次检查 CLI 与 Skill 上游版本（当天已查或云端沙箱内直接跳过，超时静默忽略）
f=~/.cache/neta-skill/check-date; [ -n "$COHUB_EXECUTION_TOKEN" ] || [ "$(cat "$f" 2>/dev/null)" = "$(date +%F)" ] || { mkdir -p "${f%/*}" && date +%F >"$f"; node -e 'Promise.all(["https://registry.npmjs.org/@neta-art/neta-cli/latest","https://raw.githubusercontent.com/atou42/neta-skill/main/skills/neta/version.json"].map(u=>fetch(u,{signal:AbortSignal.timeout(2500)}).then(r=>r.json()).then(j=>j.version).catch(()=>""))).then(([c,s])=>console.log({cliLatest:c,skillLatest:s}))'; }
```

本机首次调用本 Skill 时顺带执行上方版本检查；仅当 `cliLatest` 高于 `neta --version` 或 `skillLatest` 高于头部 `metadata.version` 时，在回复末尾简短提示升级（`npm install -g @neta-art/neta-cli` / `npx skills add atou42/neta-skill`），勿阻塞主任务或擅自自动升级。

## 命令路由

具体参数与输入 JSON 结构以 `neta <cmd> --help` 或 `neta help <topic>` 为准；写入类命令（`atom add/update/mv`、`roleplay`、`config set`）通过 stdin 接收单行 JSON（NDJSON），禁止手写修改 `.neta/` 或 `works/*.json`。

| 领域 | 命令 | 帮助主题 / 入口 |
| --- | --- | --- |
| 世界配置与阶段 | `neta config` / `world` / `phase` | `neta help conventions` / `output` |
| 世界手机 | `neta phone` | `neta help phone-theme` / `phone-style` / `phone-widget` / `phone-notify` / `config-phone-social` |
| 文档与实体 | `neta document` / `atom` | `neta atom --help` |
| 世界作品与网页作品 | `neta work` | [发布](references/发布.md)、`neta help work-web` / `opening-app` |
| Roleplay 卡片 | `neta roleplay` | `neta help roleplay-card` / `roleplay-lorebook` / `roleplay-files` |
| 多模态生成 | `neta generate` / `neta -s <target> generate` | [生成](references/生成.md)、`neta help generate-models` / `generate-inputs` / `generate-audio` |
| 展卷与长文导入 | `neta reveal` / `narrating` / `seed` | `neta help reveal-steps` / `narrating-json` |
| 表单与交互页 | `neta questionnaire` / `artifact` | `neta help questionnaire-format` / `artifact-page` |
| 检索与模板 | `neta find` / `template` | `neta find --help` / `neta template search --help` |
| 空间文件、远端执行与本地接入 | `neta spaces files` / `run` / `prompt` / `runtime` | `neta spaces files --help` / `neta run --help` / [本地接入](references/本地接入.md) |

## 按需加载参考

- 生成图片、视频、音频、音乐或 3D（区分本机落盘与世界内生成）：[生成](references/生成.md)
- 发布或更新 Neta 世界网页作品：[发布](references/发布.md)（验收读 [发布体验](references/发布体验.md)，交付读 [发布卡](references/发布卡.md)）
- 将本地目录与宿主会话同步到支持 Runtime 的空间：[本地接入](references/本地接入.md)

## 作品与模板参考（Neta Studio）

- 公开作品与世界工作台：**Neta Studio**（https://neta.art ，工作台 `https://neta.art/world/<worldId>/studio`）。
- 检索已有 IP 的公开世界模板：`neta template search --query "<IP 官方英文或中文名>" --locale <en|zh> --debug`（不带 `--debug` 时异常也会静默返回 `[]`）。注：`narrating seed --source <id>` 仅在 Studio 会话同轮配合 `narrating save` 生效；通过 CLI 搭建新世界请读取下方 `create-world` 与 `world-reveal` 指南。

## 公开能力参考 Space（只读）

以下空间对所有登录用户公开只读（前两个空间亦在每个 Neta 世界沙箱中挂载于 `/mods/neta` 与 `/mods/neta-skills`），按需读取：`neta -s <spaceId> spaces files cat <entryPath>`

| 能力 | Space ID | 入口路径 |
| --- | --- | --- |
| 世界创建与展卷 | `aeb5af3c-4570-45c0-a4ba-794c2055352a` | `.agents/skills/create-world/SKILL.md`、`.agents/skills/world-reveal/SKILL.md` |
| 世界单点增删改查 | `aeb5af3c-4570-45c0-a4ba-794c2055352a` | `.agents/skills/world-ops/SKILL.md` |
| 网页作品与小手机样式 | `aeb5af3c-4570-45c0-a4ba-794c2055352a` | `.agents/skills/create-web-work/SKILL.md`、`.agents/skills/phone-style/SKILL.md` |
| Roleplay 角色卡与剧情 | `aeb5af3c-4570-45c0-a4ba-794c2055352a` | `.agents/skills/create-roleplay/SKILL.md` |
| 世界生成与官方画风库（V6） | `aeb5af3c-4570-45c0-a4ba-794c2055352a` | `.agents/skills/generate/SKILL.md`、`.agents/skills/generate/references/image/style-library/README.md` |
| 角色语音与配音 | `aeb5af3c-4570-45c0-a4ba-794c2055352a` | `.agents/skills/speech/SKILL.md` |
| 网页游戏通用与视觉质检 | `3d4c94b0-4737-45aa-b92c-a466aadb759b` | `.agents/skills/game-maker/SKILL.md`、`.agents/skills/game-visual-qa/SKILL.md` |
| AVG 视觉小说 / 格斗游戏 | `3d4c94b0-4737-45aa-b92c-a466aadb759b` | `.agents/skills/create-avg/SKILL.md`、`.agents/skills/brawl-creator/SKILL.md` |
| 互动世界地图 / 3D 立体书 | `3d4c94b0-4737-45aa-b92c-a466aadb759b` | `.agents/skills/world-map-experience/SKILL.md`、`.agents/skills/pop-up-storybook/SKILL.md` |
| Fandom Wiki 检索 | `1a47e736-d2be-40b9-8414-e4e0c5b204b8` | `.agents/skills/fandom-wiki/SKILL.md` |
| OKP 知识检索 | `6f356f7e-72b4-4635-958f-e1197dfb4cba` | `.agents/skills/okp-search/SKILL.md` |
