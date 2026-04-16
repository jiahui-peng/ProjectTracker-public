# ProjectTracker — 我的苗圃

一个自托管的单文件任务管理器，支持通过 GitHub API 云同步。

## 功能

- **项目 & 任务**：子任务、优先级（高/中/低）、4 种状态（待完成/完成中/已完成/失败）、重复任务、日期范围、标签
- **多视图**：主题（便利贴）、积累（AI 对话链接收集，自动识别 ChatGPT/Claude/Gemini/NotebookLM 等来源）、任务列表（今日/本周/日历）、项目总览、统计（每日变化对比、周柱状图、花园可视化）
- **云同步**：通过 GitHub Personal Access Token，数据存储在你自己 repo 的 `db` 分支
- **多设备**：设备列表、冲突检测
- **暗色主题**：一键切换
- **手机友好**：左右滑动切换页面、安全区适配、可安装为 PWA
- **回收站**：安全删除与恢复
- **密码保护**（客户端 SHA-256）

## 快速开始

1. **Fork** 这个 repo 到你自己的 GitHub 账号
2. 打开 `index.html`，修改顶部的配置：
   ```js
   const PT_REPO = "YOUR-USERNAME/ProjectTracker-public";  // ← 替换成你的 GitHub 用户名/仓库名
   ```
3. 通过 **GitHub Pages** 部署，或者直接在浏览器打开 `index.html`
4. 首次打开时会提示配置云同步的 GitHub Token（可选——不配也能纯本地使用）

## 默认密码

默认密码是 `password`，进入后可通过右上角 🔑 按钮修改。

## 技术栈

单个 `index.html` 文件。React 18 + Babel（从 CDN 加载）。无需构建。数据保存在 `localStorage` + 可选 GitHub API 同步。

## 开源协议

MIT
