# learn-agent · Agent 知识闯关

一个**交互式、闯关式**的网页教程 —— 用 10 个关卡，从零梳理 Agent 的核心工程流程：意图识别、RAG、Tool Use、Planner / ReAct、多轮状态、Human-in-the-loop、安全与评测。

> 在线体验：<https://songzhibin97.github.io/learn-agent/>

## 特点

- **纯静态、离线可用** —— 单个 `index.html`，双击即可在浏览器打开，无需安装、无需联网、无需 API key。
- **闯关式学习** —— 10 关循序渐进，每关若干小步骤 + 一道通关测验，答对解锁下一关、获得经验值。
- **概念 + 工程流程并重** —— 不只解释名词，也展示 router、orchestrator、RAG、tool runtime、ReAct loop、conversation state 如何流转。
- **可交互 Demo** —— Router、RAG、Tool Use、ReAct、状态机、HITL、综合链路推演等，全部离线模拟。
- 浅色 / 深色主题切换，学习进度本地保存。

## 10 个关卡

| 关卡 | 主题 |
|------|------|
| 1 | Agent vs Chatbot |
| 2 | Intent Router |
| 3 | Orchestrator 路由 |
| 4 | RAG |
| 5 | Tool Use |
| 6 | Planner vs ReAct |
| 7 | Conversation State |
| 8 | Human-in-the-loop |
| 9 | 安全、日志、评测 |
| 10 | 综合链路推演 |

## 本地使用

直接双击 `index.html` 即可。或启动一个本地服务器：

    python3 -m http.server 8000
    # 然后访问 http://localhost:8000

## 部署

推送到 `main` 分支后，GitHub Actions 会自动将站点部署到 GitHub Pages，配置见 [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml)。

首次部署前需在仓库 **Settings → Pages → Build and deployment → Source** 选择 **GitHub Actions**。

## 说明

本项目借鉴 `learn-pi` 的单页闯关教程形式，内容聚焦通用 Agent 工程知识。
