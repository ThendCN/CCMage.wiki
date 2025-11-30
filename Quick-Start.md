# 快速开始

本指南将帮助你在 5 分钟内完成 CCMage 的安装和配置。

## 📋 前置要求

在开始之前，请确保你的系统已安装：

- **Node.js** >= 16.0.0
- **npm** >= 7.0.0
- **Git**

检查版本：
```bash
node --version
npm --version
git --version
```

## 🚀 安装步骤

### 1. 克隆项目

```bash
git clone https://github.com/ThendCN/CCMage.git
cd CCMage
```

### 2. 安装依赖

```bash
# 同时安装前端和后端依赖
npm run install:all
```

### 3. 配置 AI 引擎（推荐）

CCMage 支持多引擎 AI，建议先配置后再创建项目。

#### 方式一：图形界面配置（推荐）

1. 启动应用（见步骤 4）
2. 点击右上角 ⚙️ **设置**按钮
3. 填入 API Key：
   - `ANTHROPIC_API_KEY` - 用于 Claude Code
   - `OPENAI_API_KEY` - 用于 Codex
4. 选择默认 AI 引擎
5. 保存配置

#### 方式二：手动配置文件

```bash
# 复制配置模板
cp .env.example .env

# 编辑 .env 文件
nano .env
```

在 `.env` 文件中添加：
```bash
# AI 引擎配置
ANTHROPIC_API_KEY=sk-ant-xxx      # Claude Code
OPENAI_API_KEY=sk-xxx              # Codex（可选）
ANTHROPIC_BASE_URL=https://api.husanai.com  # 可选，使用代理

# 项目配置
PROJECT_ROOT=../..                 # 项目根目录
PORT=9999                          # 后端端口
```

#### 获取 API Key

- **Claude Code**:
  - [虎三小破站](https://api.husanai.com/register?aff=c34V)（推荐，国内快）
  - [Anthropic Console](https://console.anthropic.com/)
- **Codex**: [OpenAI Platform](https://platform.openai.com/)

> 💡 **提示**: 可以只配置一个引擎，也可以同时配置多个自由切换

### 4. 启动开发服务

```bash
# 同时启动前后端
npm run dev

# 或者分别启动:
# 前端 (http://localhost:5173)
npm run dev:frontend

# 后端 (http://localhost:9999)
npm run dev:backend
```

### 5. 访问应用

打开浏览器访问 http://localhost:5173

## 🎯 创建第一个项目

### 方式一：使用 AI 创建（推荐）🌟

1. 点击 **"✨ AI 创建项目"** 按钮
2. 输入项目描述，例如：
   ```
   一个博客系统，使用 React 和 Node.js，支持文章管理和评论功能
   ```
3. 选择 AI 引擎（Claude Code 或 Codex）
4. 点击"开始创建"，AI 会自动：
   - 创建项目目录和代码
   - 安装依赖
   - 启动开发服务器
   - 添加到项目列表
5. 创建成功后，项目会自动出现在列表中！

### 方式二：添加已存在的项目

编辑 `.claude/projects.json` 配置文件：

```json
{
  "projects": {
    "my-app": {
      "path": "my-app",                    // 相对路径
      "tech": ["React", "Node.js"],        // 技术栈
      "status": "active",                  // 状态
      "port": 3000,                        // 端口号
      "description": "我的应用",           // 描述
      "startCommand": "npm run dev"        // 启动命令（可选）
    }
  },
  "external": {
    "external-project": {
      "path": "/absolute/path/to/project", // 绝对路径
      "tech": ["Vue"],
      "status": "production",
      "port": 8080,
      "description": "外部项目"
    }
  }
}
```

## 🎨 开始使用

现在你可以：

- 🤖 **使用 AI 创建新项目** - 一句话描述，AI 自动创建
- 📊 **查看所有项目状态** - Git 状态、依赖状态、运行状态
- 🚀 **一键启动项目服务** - 自动检测启动命令
- ✨ **使用 AI 智能拆分任务** - 复杂任务自动拆解
- 💬 **与 AI 协作编程** - 实时对话，流式输出
- 🔄 **在不同 AI 引擎间自由切换** - Claude Code ↔ Codex

## 📚 下一步

- 阅读 [[AI Features|AI 功能详解]] 了解如何充分利用 AI 助手
- 查看 [[Project Management|项目管理]] 学习任务管理功能
- 探索 [[API Reference|API 参考]] 进行自定义开发

## 🐛 遇到问题？

- 查看 [[FAQ|常见问题]]
- 访问 [[Troubleshooting|故障排查]]
- 在 [GitHub Issues](https://github.com/ThendCN/CCMage/issues) 提问
