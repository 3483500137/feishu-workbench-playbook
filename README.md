# 基于飞书搭建的工作台

[![Hermes Skill](https://img.shields.io/badge/Hermes-Skill-blue)](https://hermes-agent.nousresearch.com/docs)

在飞书/妙搭（Miaoda）平台搭建业务工作台的完整 Playbook，整理为 [Hermes Agent](https://hermes-agent.nousresearch.com/docs) 可加载的 Skill。

适用于将第三方 AI 服务、飞书多维表、本地/云端渲染等能力整合进一个可部署的全栈应用。

---

## 目录

- [快速开始](#快速开始)
- [Skill 内容概览](#skill-内容概览)
- [安装到 Hermes](#安装到-hermes)
- [使用方式](#使用方式)
- [文件说明](#文件说明)
- [许可证](#许可证)

---

## 快速开始

1. 克隆本仓库：

   ```bash
   git clone git@github.com:3483500137/feishu-workbench-playbook.git
   cd feishu-workbench-playbook
   ```

2. 在 Hermes 中加载 skill：

   ```bash
   hermes skills install https://raw.githubusercontent.com/3483500137/feishu-workbench-playbook/main/SKILL.md
   ```

3. 在会话中直接询问：

   > "帮我在飞书上搭建一个多页面的工作台"

---

## Skill 内容概览

本 Playbook 包含以下核心模块：

| 模块 | 说明 |
|------|------|
| **准备条件** | 飞书/妙搭应用、`lark-cli`、应用凭证、用户授权 |
| **目标架构** | NestJS + React + Vite + Tailwind 全栈方案 |
| **部署工作流** | `lark-cli` 配置、授权、Git 凭证、分支策略、数据库 migration、发布流程 |
| **后端架构** | 模块划分、数据库表设计、第三方服务集成 |
| **前端架构** | 页面拆分方法、推荐组件结构、UI 设计规范 |
| **常见问题** | 部署拒绝、在线环境限制、环境变量配置、多维表同步等 |
| **验证清单** | 本地验证与发布后验证步骤 |
| **工具命令速查** | 常用 `lark-cli` 命令快速参考 |

---

## 安装到 Hermes

### 从 GitHub URL 安装

```bash
hermes skills install https://raw.githubusercontent.com/3483500137/feishu-workbench-playbook/main/SKILL.md
```

### 从本地文件安装

```bash
hermes skills install /path/to/feishu-workbench-playbook/SKILL.md
```

### 临时加载（当前会话）

```bash
hermes chat -s miaoda-workbench-playbook
```

或在会话中输入：

```
/skill miaoda-workbench-playbook
```

---

## 使用方式

加载 skill 后，可以直接向 Hermes 提问：

- "帮我在飞书上搭建一个多页面的工作台"
- "妙搭应用怎么部署到 online 环境？"
- "工作台页面怎么从单页拆成多页？"
- "飞书多维表怎么接入 NestJS 后端？"
- "发布时数据库 migration 怎么做？"

Hermes 会根据本 playbook 中的流程、架构建议和常见问题给出操作步骤。

---

## 文件说明

```text
feishu-workbench-playbook/
├── SKILL.md      # Hermes skill 主文件（含完整 Playbook 内容）
├── README.md     # 本文件，面向人类读者的仓库说明
└── LICENSE       # MIT 许可证
```

---

## 许可证

MIT © Lin Zhiying
