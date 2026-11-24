# neta-skill

轻量、低上下文占用的 Agent Skill，通过 [`@neta-art/neta-cli`](https://www.npmjs.com/package/@neta-art/neta-cli)（`neta` CLI）统一完成 **Neta World 世界创作** 与 **Cohub 操作**（多模态生成、Space 文件与 Runtime 管理、Web App 发布与 SDK 接入）。

- **渐进式按需加载**：常驻入口 `SKILL.md` 约 4.4 KiB，具体工作流拆分为 6 篇轻量 `references/` 文档，仅在执行对应任务时读取。
- **零防御性废话**：只保留真实命令、参数契约、路由表、Space ID 与关键坑点。

## 前置依赖

```bash
# Node.js >= 24
npm install -g @neta-art/neta-cli
neta auth login
neta auth whoami --json
```

## 安装 Skill

### 方式一：使用 `skills` CLI

```bash
npx skills add atou42/neta-skill
```

### 方式二：手动复制到本地 Skill 目录

```bash
git clone https://github.com/atou42/neta-skill.git

# Codex
cp -R neta-skill/skills/neta ~/.codex/skills/neta

# Claude Code / 通用 ~/.agents
cp -R neta-skill/skills/neta ~/.agents/skills/neta
```

## 目录结构

```text
skills/neta/
├── SKILL.md                      # 入口：身份检查、命令路由、Neta Studio 模板参考与只读创作来源表
├── version.json                  # Skill 元数据
└── references/
    ├── 生成.md                   # neta generate（image/video/audio/3d）与透传通用生成器
    ├── 发布.md                   # apps publish/get/ls/download 与大量小文件打包上传
    ├── 发布体验.md               # 按作品类型的发布验收与社交分享 OG 预览检查
    ├── 发布卡.md                 # 首次发布十项属性卡模板与更新交付格式
    ├── 本地接入.md               # neta runtime 绑定、日志与历史会话导入
    └── app-developer.md          # App SDK、结构化授权、.cohub/actions、商业化与 402 计费码
```

## 相关链接

- Neta Studio: https://neta.art
- Cohub: https://cohub.live
- `@neta-art/neta-cli`: https://www.npmjs.com/package/@neta-art/neta-cli

## License

[MIT](LICENSE)
