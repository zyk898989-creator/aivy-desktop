# Aivy — 你的 AI 智能体助手

Aivy 是一款基于 Electron 的桌面 AI 智能体应用，支持流式对话、多种交互模式、智能体管理、插件市场等功能。

## 下载安装

前往 [Releases](../../releases) 页面下载最新版本：

| 平台 | 文件 | 说明 |
|------|------|------|
| macOS (Apple Silicon) | `Aivy-1.0.0-arm64.dmg` | 推荐下载，双击安装 |
| macOS (Apple Silicon) | `Aivy-1.0.0-arm64-mac.zip` | 免安装版 |
| Windows (x64) | `Aivy-1.0.0-win-x64.zip` | 解压后运行 Aivy.exe |

### 系统要求

- macOS 11.0+（Apple Silicon 或 Intel）
- Windows 10/11 (x64)
- Node.js 18+（代理服务需要）

### 安装步骤

**macOS DMG：**
1. 下载 `Aivy-1.0.0-arm64.dmg`
2. 双击打开
3. 将 Aivy 拖入 Applications 文件夹
4. 首次打开：系统设置 → 隐私与安全 → 允许打开

**macOS ZIP：**
1. 下载 `Aivy-1.0.0-arm64-mac.zip`
2. 解压
3. 双击 Aivy 运行

**Windows ZIP：**
1. 下载 `Aivy-1.0.0-win-x64.zip`
2. 解压到任意目录
3. 双击 `Aivy.exe` 运行
4. 如被 SmartScreen 拦截，点击「仍要运行」

## 配置

首次运行前，设置环境变量：

```bash
export AIVY_GATEWAY_TOKEN="你的网关Token"
```

## 核心功能

- AI 流式对话，支持思考/处理状态显示
- 13+ AI 模型可选，默认 Auto Mode
- 4 种交互模式：对话、创作、规划、专家
- 用户登录注册系统
- 完全访问模式（本地权限控制）
- 语音输入（Web Speech API）
- 附件上传（图片/文件/截图/代码块/链接/拍照）
- 侧边栏会话管理（置顶/筛选/搜索/视图模式）
- 详情面板（生成文件/变更历史/内置浏览器）
- 完整设置页（模型参数/MCP/技能/记忆/数据导入导出）
- 通知系统
- 键盘快捷键
- 移动端响应式适配
- 深色/浅色主题

## 技术栈

- Electron 28
- 原生 HTML/CSS/JavaScript
- Node.js HTTP 代理服务
- WebSocket 流式通信

## License

MIT License - Copyright © 2026 Aivy Team
