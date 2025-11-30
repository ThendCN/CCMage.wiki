# 系统架构

本文档详细描述 CCMage 的系统架构、设计决策和实现细节。

## 📐 整体架构

### 三层架构

```
┌─────────────────────────────────────────────────┐
│                  前端层 (Frontend)               │
│  React 18 + TypeScript + Vite                   │
│  - 组件层: UI 组件                               │
│  - API 客户端层: HTTP + SSE 通信                │
│  - 状态管理: React Hooks                        │
└────────────┬────────────────────────────────────┘
             │ HTTP / SSE
┌────────────▼────────────────────────────────────┐
│                  后端层 (Backend)                │
│  Node.js + Express                              │
│  - 路由层: RESTful API                          │
│  - 服务层: 业务逻辑处理                         │
│  - 数据访问层: 文件系统 + 数据库                │
└────────────┬────────────────────────────────────┘
             │ File System / Child Process
┌────────────▼────────────────────────────────────┐
│              系统资源层 (Resources)              │
│  - 文件系统: 配置文件、数据库                   │
│  - 进程管理: 子进程控制                         │
│  - AI SDK: Claude Agent SDK                     │
└──────────────────────────────────────────────────┘
```

### 核心模块

#### 前端模块
- **ProjectCard** - 项目卡片展示
- **AiDialog** - AI 对话界面
- **TodoManager** - 任务管理器
- **LogViewer** - 日志查看器
- **MarkdownRenderer** - Markdown 渲染

#### 后端模块
- **server.js** - Express 主服务器
- **processManager.js** - 进程生命周期管理
- **claudeCodeManager.js** - AI 对话管理
- **startupDetector.js** - 启动命令检测
- **database.js** - 数据库服务层

## 🔧 技术选型

### 前端技术栈

#### React 18
**选择原因**：
- 成熟的生态系统
- Hooks 提供简洁的状态管理
- 虚拟 DOM 提升性能
- 强大的社区支持

**关键特性**：
- 函数式组件
- Hooks（useState, useEffect, useRef）
- 组件化开发

#### TypeScript
**选择原因**：
- 类型安全，减少运行时错误
- 更好的 IDE 支持
- 代码可维护性强

**使用方式**：
- 严格模式
- 接口定义所有 Props 和 State
- 避免使用 `any`

#### Vite
**选择原因**：
- 极快的冷启动
- HMR（热模块替换）
- 开箱即用的 TypeScript 支持
- 优化的生产构建

### 后端技术栈

#### Node.js + Express
**选择原因**：
- JavaScript 全栈统一
- 非阻塞 I/O 适合并发请求
- 丰富的中间件生态

#### SQLite + better-sqlite3
**选择原因**：
- 轻量级，无需独立服务器
- 事务支持，数据可靠
- 同步 API，代码简洁
- 适合单机应用

#### Claude Agent SDK
**选择原因**：
- 官方 SDK，稳定可靠
- 完整的 TypeScript 类型
- 流式输出支持
- 内置工具调用

## 🏗️ 核心模块详解

### 1. 进程管理模块（processManager.js）

#### 设计模式
使用 **EventEmitter** 模式管理进程生命周期。

```javascript
class ProcessManager extends EventEmitter {
  constructor() {
    this.processes = new Map()  // 进程映射
    this.logs = new Map()       // 日志缓存
  }

  start(name, command, cwd) {
    const proc = spawn(command, { cwd, shell: true })

    // 监听输出
    proc.stdout.on('data', (data) => {
      this.emit(`log:${name}`, { type: 'stdout', content: data })
    })

    // 保存进程
    this.processes.set(name, proc)
  }
}
```

#### 关键特性
- **进程隔离**：每个项目独立进程
- **日志缓存**：内存缓存最近 1000 条日志
- **实时推送**：通过 EventEmitter 实时分发日志
- **优雅关闭**：SIGTERM 信号处理

### 2. AI 管理模块（claudeCodeManager.js）

#### 核心流程

```javascript
async execute(projectName, projectPath, prompt, sessionId) {
  // 1. 加载 SDK
  const sdk = await this.loadSDK()

  // 2. 创建 query
  const queryInstance = sdk.query({
    prompt,
    options: {
      cwd: projectPath,
      systemPrompt: { type: 'preset', preset: 'claude_code' },
      maxTurns: 50
    }
  })

  // 3. 处理消息流
  for await (const message of queryInstance) {
    const logEntry = this.messageToLogEntry(message, sessionId)
    this.emit(`ai-output:${sessionId}`, logEntry)
  }
}
```

#### 消息处理
- **SDKAssistantMessage** - AI 回复
- **SDKUserMessage** - 工具结果
- **SDKResultMessage** - 执行总结
- **SDKSystemMessage** - 系统消息

### 3. 启动检测模块（startupDetector.js）

#### 检测逻辑

```javascript
function detect(projectPath, project) {
  // 1. 用户自定义命令优先
  if (project.startCommand) {
    return { command: project.startCommand, detected: false }
  }

  // 2. 检测 package.json
  if (hasFile('package.json')) {
    const pkg = readPackageJson()
    if (pkg.scripts.dev) return { command: 'npm run dev' }
    if (pkg.scripts.start) return { command: 'npm start' }
  }

  // 3. 检测 Python 项目
  if (hasFile('requirements.txt')) {
    return { command: 'python app.py' }
  }

  return null
}
```

### 4. 数据库模块（database.js）

#### 单例模式

```javascript
class Database {
  constructor() {
    if (Database.instance) {
      return Database.instance
    }

    this.db = new BetterSqlite3('project-manager.db')
    this.initSchema()

    Database.instance = this
  }

  static getInstance() {
    if (!Database.instance) {
      Database.instance = new Database()
    }
    return Database.instance
  }
}
```

#### 数据模型

**Projects** - 项目信息
```sql
CREATE TABLE projects (
  name TEXT PRIMARY KEY,
  path TEXT NOT NULL,
  tech TEXT,
  status TEXT,
  port INTEGER,
  description TEXT
)
```

**Todos** - 任务管理
```sql
CREATE TABLE todos (
  id INTEGER PRIMARY KEY,
  project_name TEXT,
  title TEXT NOT NULL,
  status TEXT,
  priority TEXT,
  type TEXT,
  estimated_hours REAL,
  actual_hours REAL,
  due_date TEXT,
  completed_at TEXT
)
```

## 📡 数据流设计

### 项目状态查询流程

```
用户操作
    ↓
ProjectCard 组件
    ↓ GET /api/projects/:name/status
后端路由
    ↓
checkProjectStatus()
    ↓ execPromise (git, file system)
系统资源
    ↓ 状态数据
后端路由
    ↓ JSON Response
ProjectCard
    ↓ setState
UI 更新
```

### AI 对话流程

```
用户输入 Prompt
    ↓
AiDialog 组件
    ↓ POST /api/projects/:name/ai
后端路由
    ↓
claudeCodeManager.execute()
    ↓
Claude Agent SDK
    ↓ Async Generator
Message Stream
    ↓ EventEmitter
SSE 路由
    ↓ text/event-stream
EventSource (前端)
    ↓ onmessage
MarkdownRenderer
    ↓
实时 UI 更新
```

### 进程管理流程

```
启动按钮点击
    ↓
ProjectCard
    ↓ POST /api/projects/:name/start
后端路由
    ↓
startupDetector.detect()
    ↓
processManager.start()
    ↓
spawn (child_process)
    ↓ stdout/stderr
EventEmitter
    ↓ log:${name} 事件
SSE 路由监听
    ↓ text/event-stream
EventSource
    ↓ onmessage
LogViewer
    ↓
日志显示
```

## 🔌 API 设计

### RESTful 原则

1. **资源导向** - URL 表示资源，动词表示操作
2. **无状态** - 每个请求独立
3. **统一接口** - 使用标准 HTTP 方法
4. **分层系统** - 前端不关心后端实现

### 设计模式

**项目资源**：
```
GET    /api/projects              # 获取所有项目
GET    /api/projects/:name/status # 获取项目状态
PUT    /api/projects              # 更新配置
POST   /api/projects/:name/action # 执行操作
```

**进程资源**：
```
POST   /api/projects/:name/start       # 启动服务
POST   /api/projects/:name/stop        # 停止服务
GET    /api/projects/:name/running     # 获取状态
GET    /api/projects/:name/logs/stream # SSE 日志流
```

**AI 资源**：
```
POST   /api/projects/:name/ai                  # 创建会话
GET    /api/projects/:name/ai/stream/:sessionId # SSE 输出流
POST   /api/projects/:name/ai/terminate/:sessionId # 终止会话
GET    /api/projects/:name/ai/history          # 历史记录
```

## 🔐 安全设计

### 1. 文件系统安全

**路径验证**：
```javascript
function isPathSafe(projectPath, allowedRoot) {
  const resolved = path.resolve(projectPath)
  return resolved.startsWith(allowedRoot)
}
```

**敏感信息保护**：
- `.gitignore` 排除 `.env`, `ai-history.json`
- 不提交 API 密钥
- 用户配置文件不上传

### 2. CORS 配置

```javascript
// 开发环境
app.use(cors())

// 生产环境建议配置白名单
app.use(cors({
  origin: 'https://yourdomain.com'
}))
```

### 3. 输入验证

```javascript
// 验证项目名称
if (!name || typeof name !== 'string') {
  return res.status(400).json({ error: '无效的项目名称' })
}

// 验证命令
if (action && !ALLOWED_ACTIONS.includes(action)) {
  return res.status(400).json({ error: '不允许的操作' })
}
```

## ⚡ 性能优化

### 前端优化

**组件优化**：
```typescript
// 避免不必要的重新渲染
const MemoizedComponent = React.memo(Component)

// 防抖处理
const debouncedSearch = debounce(searchProjects, 300)
```

**懒加载**：
```typescript
// Vite 自动代码分割
const AiDialog = lazy(() => import('./components/AiDialog'))
```

### 后端优化

**并发处理**：
```javascript
// 批量状态检查使用 Promise.all
const statusPromises = projectNames.map(name =>
  checkProjectStatus(name)
)
const results = await Promise.all(statusPromises)
```

**日志缓存**：
```javascript
// 限制缓存大小
if (this.logs.get(name).length > 1000) {
  this.logs.get(name).shift()
}
```

### 网络优化

**SSE 连接复用**：
- 一个会话一个 SSE 连接
- 连接断开自动清理

**响应压缩**：
```javascript
const compression = require('compression')
app.use(compression())
```

## 🔄 状态管理

### 前端状态

使用 React Hooks：
```typescript
// 本地状态
const [projects, setProjects] = useState<Project[]>([])

// 副作用
useEffect(() => {
  loadProjects()
}, [])

// 引用
const outputRef = useRef<HTMLDivElement>(null)
```

### 后端状态

**进程状态**：
```javascript
// 使用 Map 存储进程信息
this.processes = new Map()
// key: projectName
// value: ChildProcess
```

**AI 会话状态**：
```javascript
// 使用 Map 存储会话
this.sessions = new Map()
// key: sessionId
// value: { query, logs, startTime, projectName }
```

## 🚀 扩展性设计

### 插件系统（规划中）

```javascript
class PluginManager {
  plugins = []

  register(plugin) {
    this.plugins.push(plugin)
    plugin.init(this.context)
  }

  executeHook(hookName, ...args) {
    this.plugins.forEach(plugin => {
      if (plugin.hooks[hookName]) {
        plugin.hooks[hookName](...args)
      }
    })
  }
}
```

### 多项目类型支持

通过配置化实现：
```javascript
const PROJECT_TYPES = {
  'node': {
    detector: (path) => hasFile(path, 'package.json'),
    startCommand: 'npm run dev'
  },
  'python': {
    detector: (path) => hasFile(path, 'requirements.txt'),
    startCommand: 'python app.py'
  }
}
```

## 📊 数据库设计

### ER 图

```
Projects
  ├─ Todos (1:N)
  ├─ Milestones (1:N)
  └─ Time Entries (1:N)

Todos
  ├─ Labels (N:M)
  ├─ Comments (1:N)
  └─ Activity Logs (1:N)
```

### 索引优化

```sql
CREATE INDEX idx_todos_project ON todos(project_name)
CREATE INDEX idx_todos_status ON todos(status)
CREATE INDEX idx_activity_project ON activity_logs(project_name)
```

## 🔍 监控和日志

### 日志级别

```javascript
const logger = {
  debug: (msg) => console.log(`[DEBUG] ${msg}`),
  info: (msg) => console.log(`[INFO] ${msg}`),
  warn: (msg) => console.warn(`[WARN] ${msg}`),
  error: (msg) => console.error(`[ERROR] ${msg}`)
}
```

### 性能监控

```javascript
// 请求耗时统计
app.use((req, res, next) => {
  const start = Date.now()
  res.on('finish', () => {
    const duration = Date.now() - start
    console.log(`${req.method} ${req.path} - ${duration}ms`)
  })
  next()
})
```

## 📚 相关文档

- [[API 参考|API-Reference]]
- [[开发指南|Development-Guide]]
- [[项目管理|Project-Management]]

## 🎯 未来优化

### 短期（1-3 个月）
- [ ] 添加单元测试
- [ ] 添加 E2E 测试
- [ ] 优化错误处理
- [ ] 添加日志级别控制

### 中期（3-6 个月）
- [ ] 插件系统
- [ ] Docker 支持
- [ ] 多语言支持（i18n）
- [ ] 性能监控面板

### 长期（6-12 个月）
- [ ] 分布式部署支持
- [ ] 云端配置同步
- [ ] 团队协作功能
- [ ] 项目模板市场
