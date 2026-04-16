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

> **注意**：请不要使用 GitHub 的 Fork 按钮——Fork 出来的仓库会是公开的，你的任务数据也会公开。请按以下步骤创建私有仓库：

1. 在 GitHub 上 **新建一个 Private 仓库**（例如 `my-tracker`）
2. 下载本项目的代码（点击 Code → Download ZIP，或 `git clone`）
3. 打开 `index.html`，修改顶部的配置：
   ```js
   const PT_REPO = "你的用户名/my-tracker";  // ← 替换成你的 GitHub 用户名/仓库名
   ```
4. 把代码推送到你的私有仓库：
   ```bash
   cd my-tracker
   git init && git add -A && git commit -m "init"
   git remote add origin https://github.com/你的用户名/my-tracker.git
   git push -u origin main
   ```
5. **部署**：开启 GitHub Pages（Settings → Pages → Source: main），或者直接在浏览器打开 `index.html`
6. 首次打开时会提示配置云同步的 GitHub Token（可选——不配也能纯本地使用）

## 默认密码

默认密码是 `password`，进入后可通过右上角 🔑 按钮修改。

## 技术栈

单个 `index.html` 文件。React 18 + Babel（从 CDN 加载）。无需构建。数据保存在 `localStorage` + 可选 GitHub API 同步。

## 开源协议

MIT
