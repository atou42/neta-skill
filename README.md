# Neta Skill

让你的本地 AI 助手（Codex、Claude Code 等）直接调用 **[Neta](https://neta.art)** 的创作与发布能力——不需要切换网页或离开当前开发环境，在聊天里就能生成素材、搭建世界、发布可分享的在线作品。

## 你能用它做什么

- **生成多模态素材**：直接生成或编辑图片、视频、语音、音乐和 3D 模型，并保存到本地项目。
- **把本地项目发布成在线网页**：把做好的 HTML、小游戏或前端网站一键发布到公网，拿到可直接分享的链接；改完代码随时原地更新。
- **创作世界与互动作品**：搭建世界观、角色、场景、互动剧情（Roleplay）等结构化内容，也可以从 [Neta Studio](https://neta.art) 的公开模板起步。
- **给网页加上在线 AI 能力**：需要时，可以为你的网页接入访客实时生成、AI 对话、登录授权、云端存储或将本地项目同步到云端继续协作。

## 快速开始

### 1. 安装 Neta CLI 并登录

要求本地已安装 Node.js 24 或更高版本：

```bash
npm install -g @neta-art/neta-cli
neta auth login
```

按终端提示在浏览器中完成登录后，可运行下面的命令确认登录成功：

```bash
neta auth whoami
```

### 2. 安装本 Skill

**方式一：一行命令安装**

```bash
npx skills add atou42/neta-skill
```

**方式二：手动复制到本地 Skill 目录**

```bash
git clone https://github.com/atou42/neta-skill.git

# Codex
cp -R neta-skill/skills/neta ~/.codex/skills/neta

# Claude Code / ~/.agents
cp -R neta-skill/skills/neta ~/.agents/skills/neta
```

### 3. 直接对你的 AI 助手说你想做什么

安装完成后，像平时一样在终端或对话里提需求即可，例如：

- “帮我生成 3 张水彩风格的角色立绘，放到 `./assets` 目录里。”
- “把我当前项目的 `dist/` 目录发布成一个公开网页，给我一个可以分享的链接。”
- “基于这个故事大纲，帮我建一个包含主要角色和场景的互动世界。”
- “帮我把这个本地项目同步到云端，方便后面在网页里继续。”

## 仓库内容

```text
skills/neta/
├── SKILL.md                 # Skill 主入口
├── version.json             # 版本信息
└── references/
    ├── 生成.md              # 生成图片、视频、音频、音乐与 3D
    ├── 发布.md              # 发布与更新网页/应用、批量上传
    ├── 发布体验.md          # 发布前后的页面体验与分享预览检查
    ├── 发布卡.md            # 发布完成后的标准交付信息模板
    ├── 本地接入.md          # 本地目录与会话的云端同步
    └── app-developer.md     # 为网页接入在线 AI、授权与商业化能力
```

## 相关链接

- **Neta Studio**（作品与世界模板）：https://neta.art
- **Cohub**（空间与应用托管）：https://cohub.live
- **Neta CLI**：https://www.npmjs.com/package/@neta-art/neta-cli

## License

[MIT](LICENSE)
