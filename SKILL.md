---
name: miaoda-workbench-playbook
description: "在飞书/妙搭平台搭建业务工作台的完整流程，含部署、前后端架构、页面拆分与常见问题解决。"
version: 1.0.0
author: Lin Zhiying
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [feishu, miaoda, lark, workbench, nestjs, react, deployment]
    homepage: https://github.com/3483500137/feishu-workbench-playbook
    related_skills: [feishu-miaoda-app-deployment]
---

# 妙搭/飞书工作台搭建玩书

用于在飞书/妙搭（Miaoda）平台上快速搭建业务工作台。适用于将第三方 AI 服务、飞书多维表、本地/云端渲染等能力整合进一个可部署的全栈应用。

---

## 1. 准备条件

- 已有飞书/妙搭应用（HTML 或 full_stack）
- 已安装 `lark-cli`
- 已获取应用 `app-id` 和 `app-secret`
- 当前会话已获得用户同意（`user-default` 或更高级别）

---

## 2. 目标架构

### 2.1 技术栈

| 层 | 技术 |
|---|---|
| 前端 | React + TypeScript + Vite + Tailwind |
| 后端 | NestJS + TypeScript |
| 数据库 | 平台内置 PostgreSQL |
| 部署 | `lark-cli` + 妙搭/飞书平台 |
| UI 组件 | 建议使用 shadcn/ui 或平台内置组件 |
| 图标 | `lucide-react` |

### 2.2 目标页面结构

工作台应按业务流程拆分，避免单页堆码功能：

```text
/                 → 项目看板（Dashboard）
/base-setup       → 初始化配置（BaseSetup）
/script           → 剧本/策划（Script）
/storyboard       → 分镜/场景（Storyboard）
/generation       → 任务生成（Generation）
/assembly         → 成片/交付（Assembly）
/settings         → 设置（Settings）
```

---

## 3. 部署工作流

### 3.1 配置 lark-cli

```bash
lark-cli config init --app-id <app-id> --app-secret-stdin
printf '<app-secret>' | lark-cli config init --app-id <app-id> --app-secret-stdin
```

### 3.2 用户授权

1. 生成授权 URL（device flow）
   ```bash
   lark-cli auth login --no-wait --json --domain apps --domain base --domain drive
   ```
2. 生成二维码并展示给用户
   ```bash
   lark-cli auth qrcode '<verification-url>' --output ./auth-qr.png
   ```
3. 用户授权完成后，执行
   ```bash
   lark-cli auth login --device-code <device-code>
   ```

### 3.3 Git 凭证

```bash
lark-cli apps +git-credential-init --app-id <app-id> --as user
```

### 3.4 分支策略

- 开发分支：`sprint/default`
- 生产分支：`main`（平台保护，不允许直接 push）
- 代码推送到 `sprint/default`，平台会合并到 `main`

> 勿直接 `git push origin main`，会被 pre-receive hook 拒绝。

### 3.5 数据库 migration

- 在 dev 环境执行 SQL（online 环境禁止 DDL）
  ```bash
  lark-cli apps +db-execute --app-id <app-id> --env dev --file <migration.sql> --yes
  ```
- 创建 release 时，平台会将 schema 同步到 online

### 3.6 创建发布

```bash
lark-cli apps +release-create --app-id <app-id> --branch sprint/default --as user
```

查看发布状态：

```bash
lark-cli apps +release-list --app-id <app-id> --as user
lark-cli apps +release-get --app-id <app-id> --release-id <release-id> --as user
```

### 3.7 环境变量

`lark-cli` 没有环境变量推送命令，需要用户在妙搭/飞书后台手动配置。

常见需要配置的环境变量（示例）：

```env
THIRD_PARTY_API_KEY=
THIRD_PARTY_API_BASE=
FEISHU_APP_ID=
FEISHU_APP_SECRET=
FEISHU_BASE_APP_TOKEN=
```

---

## 4. 后端架构

### 4.1 推荐模块划分

```text
server/
  modules/
    pipeline/          → 业务流水线
      pipeline.module.ts
      services/
        config.service.ts
        pipeline-state.service.ts
        episode.service.ts
        storyboard.service.ts
        video-generation.service.ts
        feishu-sync.service.ts
        assembly.service.ts
        project.service.ts
        asset.service.ts
    workbench/         → 对外 facade
      workbench.controller.ts
      workbench.service.ts
      workbench.module.ts
  database/
    schema.ts
    migrations/
      001_pipeline_tables.sql
      002_projects.sql
```

### 4.2 数据库表设计原则

- 按业务阶段分表：项目/剧集/镜头/素材/任务/交付
- 任务表记录第三方任务 ID，支持轮询
- 交付表记录最终成片路径/链接

### 4.3 常见第三方集成

- **AI 文本生成**：通过 HTTP API 调用，生成剧本/分镜提示词
- **AI 视频生成**：批量提交任务，支持轮询和失败重试
- **飞书多维表**：使用 Base v3 API 进行记录读写
- **本地渲染**：ffmpeg 优先，MoviePy 作为备用

---

## 5. 前端架构

### 5.1 页面拆分方法

1. 识别业务流程阶段
2. 每个阶段对应一个路由页面
3. 同一页内保持一个主操作
4. 公共状态放入 Layout（顶部栏、侧边栏）

### 5.2 推荐组件

```text
components/
  Layout.tsx          → 应用外壳
  StatusBar.tsx       → 顶部状态
  Sidebar.tsx         → 流程导航
  StagePanel.tsx      → 阶段面板
  EpisodeSelector.tsx → 实体选择
  ShotCards.tsx       → 卡片网格
pages/
  Dashboard/
  BaseSetup/
  Script/
  Storyboard/
  Generation/
  Assembly/
  Settings/
types/
  workbench.ts
```

### 5.3 设计规范

- 与现有页面风格/配色保持一致，不引入新配色
- 使用统一图标/按钮组件
- 按钮文字禁止单字
- 同一功能入口不重复
- 每页只有一个主操作
- 状态栏常驻顶部
- 响应式时隐藏次要列

---

## 6. 常见问题与解决

| 问题 | 解决 |
|---|---|
| Windows git-bash 下 `NODE_ENV=production` 前缀报错 | 本地只跑 type:check 和 nest build，完整 build 交给平台 Linux 环境 |
| `git push origin main` 被拒绝 | 只 push 到 `sprint/default`，平台会合并到 main |
| 在线环境禁止 DDL | 在 dev 环境执行 migration，发布时自动同步 online schema |
| 环境变量无法通过 CLI 推送 | 在妙搭/飞书后台手动配置 |
| 单页功能过于聚合 | 按业务流程拆分为多页 |
| 飞书记录写入失败 | 确认使用 Base v3 API |
| 第三方 AI 调用失败 | 检查 endpoint/model 参数和 key 配置 |
| 表结构反复执行 | 在 migration 中加判断，避免重复建表 |

---

## 7. 验证清单

### 7.1 本地验证

```bash
npm run type:check
npx nest build
```

### 7.2 发布后验证

1. 打开应用 URL，确认页面渲染
2. 检查顶部状态栏连接状态
3. 测试各页面路由切换
4. 测试核心业务流程（创建 → 生成 → 同步 → 轮询 → 交付）

---

## 8. 参考文档

- `docs/pipeline-architecture.md` — 后端架构设计
- `docs/setup-pipeline.md` — 环境与配置
- `docs/deploy-to-miaoda.md` — 部署流程
- `docs/ui-ia-wireframes.md` — 前端信息架构

---

## 9. 工具命令速查

```bash
# 登录
lark-cli auth login --device-code <code>

# 初始化应用
lark-cli config init --app-id <app-id> --app-secret-stdin

# Git 凭证
lark-cli apps +git-credential-init --app-id <app-id> --as user

# 列表应用
lark-cli apps +list --as user

# 数据库
lark-cli apps +db-table-list --app-id <app-id> --env dev --as user
lark-cli apps +db-execute --app-id <app-id> --env dev --file <sql> --yes

# 发布
lark-cli apps +release-create --app-id <app-id> --branch sprint/default --as user
lark-cli apps +release-list --app-id <app-id> --as user
lark-cli apps +release-get --app-id <app-id> --release-id <id> --as user
```

---

## 10. 注意事项

- 不在代码中硬编码任何凭证，秘密只通过环境变量或 `lark-cli` 本地配置读取
- 通用 skill 文档中避免使用项目专属名称
- 作者/许可证署名使用 Lin Zhiying
