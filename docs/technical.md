# Timeline 技术文档

## 技术栈

| 类别 | 技术 |
|------|------|
| 语言 | Vanilla JavaScript（ES6+）、CSS3 |
| 扩展标准 | Chrome Extension Manifest V3 |
| 代码编辑器 | CodeMirror 5 |
| 代码高亮 | Highlight.js |
| Python 运行时 | Pyodide（WebAssembly）|
| Ruby 运行时 | Opal（JS 编译）|
| 图表渲染 | Mermaid.js |
| 公式渲染 | TeMML |
| Markdown 渲染 | marked.js |
| 国际化 | Chrome i18n API |
| 数据存储 | Chrome Storage API |
| 云同步 | Google Drive API v3 + OAuth2 |

---

## 项目结构

```
├── manifest.json              # 扩展配置（Manifest V3）
├── js/
│   ├── background.js          # Service Worker（OAuth2 + Google Drive）
│   ├── global/                # 全局基础设施
│   │   ├── constants.js       # 平台信息、全局配置
│   │   ├── dom-observer-manager/   # DOM 变化监听（防抖）
│   │   ├── url-change-monitor/     # URL 变化检测
│   │   ├── ai-state-monitor/       # AI 回复状态监控
│   │   ├── event-delegate-manager/ # 事件委托管理
│   │   ├── tooltip-manager/        # 全局 Tooltip 组件
│   │   ├── toast-manager/          # 全局 Toast 提示
│   │   ├── input-modal/            # 全局输入对话框
│   │   ├── dropdown-manager/       # 下拉菜单组件
│   │   └── popconfirm-manager/     # 确认弹窗组件
│   ├── timeline/              # 对话时间轴模块
│   ├── smartInputBox/         # 智能输入模块
│   ├── runner/                # 代码运行器模块
│   ├── panelModal/            # 设置面板模块
│   ├── sidebarStarred/        # 侧边栏收藏模块
│   ├── highlight/             # 文字标注模块
│   ├── quickAsk/              # 快捷追问模块
│   ├── formula/               # 公式处理模块
│   ├── mermaid/               # Mermaid 图表模块
│   └── scrollToBottom/        # 回到底部模块
├── styles/
│   └── variables.css          # 全局 CSS 变量
├── popup/
│   ├── guide.html             # 安装引导页
│   └── guide.js               # 引导页逻辑
├── _locales/                  # 国际化文案（42 种语言）
└── icons/                     # 扩展图标
```

---

## Manifest V3 配置要点

```json
{
  "manifest_version": 3,
  "permissions": ["storage", "unlimitedStorage", "identity", "activeTab"],
  "background": { "service_worker": "js/background.js" },
  "content_scripts": [{
    "matches": ["<all_urls>"],
    "run_at": "document_idle"
  }],
  "sandbox": {
    "pages": ["js/runner/languages/*/sandbox.html"]
  },
  "content_security_policy": {
    "sandbox": "sandbox allow-scripts; script-src 'self' 'unsafe-inline' 'unsafe-eval' 'wasm-unsafe-eval' https://cdn.jsdelivr.net https://cdn.opalrb.com"
  }
}
```

关键点：
- `<all_urls>` 匹配所有网站，但各模块内部通过平台检测决定是否激活
- `unlimitedStorage` 支持大量收藏数据存储
- `identity` 权限用于 Google OAuth2 流程
- `wasm-unsafe-eval` 允许 Pyodide（WebAssembly）在沙箱中运行
- 沙箱页面与主页面完全隔离，代码执行安全

---

## 核心架构

### 平台适配器模式

每个功能模块都有独立的适配器层，抽象各 AI 平台的 DOM 差异：

```
功能模块（Timeline / SmartInputBox / SidebarStarred / QuickAsk）
    └── AdapterRegistry（适配器注册表）
            ├── ChatGPTAdapter
            ├── GeminiAdapter
            ├── DeepSeekAdapter
            ├── ClaudeAdapter
            └── ... 其他平台
```

每个适配器实现统一接口，例如 Timeline 适配器需提供：
- `getConversationContainer()` — 获取对话容器 DOM
- `getUserTurns()` — 获取所有用户消息节点
- `getScrollContainer()` — 获取滚动容器

这样核心逻辑（`TimelineManager`）完全与平台解耦，新增平台只需添加一个适配器文件。

### 全局基础设施

所有模块共享以下基础设施，通过全局单例访问：

**DOMObserverManager**
统一管理 `MutationObserver`，各模块订阅 DOM 变化事件，内置防抖避免频繁触发。

**URLChangeMonitor**
监听 SPA 路由变化（`history.pushState` / `popstate`），各模块在 URL 变化时重新初始化或销毁。

**AIStateMonitor**
检测 AI 是否正在生成回复，供时间轴等模块在生成中暂停某些更新操作。

**EventDelegateManager**
统一的事件委托管理，避免在动态 DOM 上重复绑定事件。

---

## 模块详解

### Timeline 模块

**文件结构**
```
js/timeline/
├── index.js                  # 模块入口，初始化与生命周期
├── timeline-manager.js       # 核心类，UI 注入与交互
├── common.js                 # 工具函数
├── container-finder.js       # 滚动容器查找
├── chat-time-recorder.js     # 消息时间记录
├── adapters/                 # 各平台适配器
├── question-list/            # 提问列表子模块
├── notepad/                  # 闪记子模块
└── star-input-modal/         # 收藏输入弹窗
```

**TimelineManager 核心职责**
- 向页面注入时间轴 DOM（`timelineBar`、`track`、`trackContent`）
- 监听 DOM 变化，动态增删时间轴节点（`markers`）
- 处理点击、长按、键盘导航事件
- 虚拟渲染：使用 `IntersectionObserver` 只渲染可视区域节点
- 滚动同步：滚动页面时高亮当前激活节点
- 持久化：收藏和重点标记存储到 Chrome Storage

**节点 ID 策略**

部分平台（ChatGPT、Gemini、豆包）使用平台原生的稳定 ID（`data-message-id` 等），其他平台使用基于 DOM 位置的索引 ID。稳定 ID 保证页面刷新后收藏数据仍能正确关联。

**性能优化**
- `ResizeObserver` 监听容器尺寸变化，使用 `requestIdleCallback` 延迟重算
- 滚动事件使用 `requestAnimationFrame` 节流
- AI 生成中暂停 padding 更新，生成结束后统一处理（防抖 500ms）

---

### SmartInputBox 模块

**文件结构**
```
js/smartInputBox/
├── index.js
├── smart-enter-manager.js    # 智能回车逻辑
├── prompt-button-manager.js  # 提示词库按钮
├── constants.js              # 模块常量
├── adapters/                 # 各平台输入框适配器
└── animations/               # 电子宠物动画
    ├── snail/
    ├── zombie/
    ├── ant/
    └── wizard/
```

**智能回车实现**

监听输入框 `keydown` 事件，记录 Enter 按下时间戳：
- 第一次 Enter：阻止默认行为，插入换行符，记录时间
- 500ms 内第二次 Enter：触发发送按钮点击
- 超过 500ms：重置状态，保持换行

---

### Runner 模块（代码运行器）

**文件结构**
```
js/runner/
├── index.js
├── runner-manager.js         # 扫描代码块，注入运行按钮
├── core/base-runner.js       # 运行器基类
├── highlight/language-detector.js  # 语言检测
├── languages/                # 各语言运行器
│   ├── javascript/
│   │   ├── index.js
│   │   ├── sandbox-manager.js
│   │   ├── sandbox.html      # 沙箱页面
│   │   └── sandbox-script.js # 沙箱执行脚本
│   ├── python/               # 同上结构
│   ├── typescript/
│   ├── sql/
│   ├── lua/
│   ├── ruby/
│   ├── html/
│   ├── json/
│   ├── markdown/
│   └── mermaid/
├── components/
│   ├── runner-panel.js       # 运行结果面板
│   └── floating-runner.js    # 浮动运行器
└── codemirror/               # CodeMirror 编辑器
```

**沙箱执行流程**

```
用户点击"运行"
    ↓
SandboxManager 创建隐藏 iframe（指向 sandbox.html）
    ↓
通过 postMessage 发送代码到沙箱
    ↓
沙箱内执行代码：
    - 劫持 console.log/error/warn
    - 捕获所有输出
    - 超时控制（5 秒）
    ↓
通过 postMessage 返回结果
    ↓
RunnerPanel 渲染输出
```

沙箱页面通过 `content_security_policy` 允许 `unsafe-eval`，但与主页面完全隔离，无法访问主页面 DOM 和 Cookie。

**Python 运行**

Python 通过 Pyodide（WebAssembly）在沙箱中运行，首次使用时从 CDN 加载（`cdn.jsdelivr.net`），后续缓存在沙箱中。

**Ruby 运行**

Ruby 通过 Opal 编译为 JavaScript 后执行，Opal 运行时从 `cdn.opalrb.com` 加载。

---

### PanelModal 模块（设置面板）

**文件结构**
```
js/panelModal/
├── index.js                  # 面板容器，滑入/滑出动画
├── base-tab.js               # Tab 基类（定义 mounted/unmounted 接口）
├── tab-registry.js           # Tab 注册表
└── tabs/
    ├── starred/              # 收藏 Tab
    ├── timeline/             # 时间轴设置 Tab
    ├── prompt/               # 提示词库 Tab
    ├── smartInputBox/        # 智能输入 Tab
    ├── formula/              # 公式 Tab
    ├── runner/               # 代码运行器 Tab
    ├── animation/            # 动画 Tab
    ├── highlight/            # 标注 Tab
    ├── dataSync/             # 数据同步 Tab
    └── about/                # 关于 Tab
```

**Tab 生命周期**

每个 Tab 继承 `BaseTab`，实现：
- `mounted()` — Tab 激活时调用，初始化内容、绑定事件
- `unmounted()` — Tab 切换离开时调用，清理资源

---

### SidebarStarred 模块

将收藏列表注入到 AI 平台的原生侧边栏中，支持 ChatGPT、Gemini、DeepSeek、豆包、Kimi、Claude、千问。

适配器负责找到侧边栏容器的正确注入位置，`StarredTreeRenderer` 负责渲染收藏树（文件夹 + 条目）。

---

### Background Service Worker

**职责**
1. Google Drive OAuth2 认证流程
2. Google Drive 文件读写（备份 / 恢复）
3. 处理需要绕过 CORS 的请求

**OAuth2 流程**

```
1. 检查本地缓存的 access_token
2. 调用 tokeninfo 接口验证 token 有效性
3. token 无效时，通过 identity.launchWebAuthFlow 发起授权
4. 解析回调 URL 中的 access_token
5. 存储到 chrome.storage.local（key: gdriveToken）
```

**Google Drive 操作**

备份文件存储在用户 Drive 的 `AITimeline_Backup` 文件夹下，文件名为 `ait-backup.json`。

---

## 数据存储

### Chrome Storage 键

| 键 | 类型 | 说明 |
|----|------|------|
| `starredData` | Object | 收藏数据（文件夹树结构）|
| `timelinePlatformSettings` | Object | 各平台时间轴设置 |
| `highlightEnabled` | Boolean | 标注功能开关 |
| `gdriveToken` | Object | Google Drive access_token + 获取时间 |
| `promptList` | Array | 提示词库 |
| `smartEnterEnabled` | Boolean | 智能回车开关 |
| `animationType` | String | 电子宠物类型 |

### 收藏数据结构

```json
{
  "folders": [
    {
      "id": "folder-uuid",
      "name": "文件夹名称",
      "items": [
        {
          "id": "item-uuid",
          "title": "收藏标题",
          "note": "备注",
          "url": "https://chatgpt.com/c/xxx",
          "messageId": "msg-node-id",
          "platform": "chatgpt",
          "createdAt": 1700000000000
        }
      ]
    }
  ]
}
```

---

## CSS 架构

全局 CSS 变量定义在 `styles/variables.css`，支持浅色 / 深色主题自动切换：

```css
:root {
  --timeline-dot-color: #3b82f6;
  --timeline-active-color: #2563eb;
  --timeline-star-color: #f59e0b;
  /* ... */
}

html[data-timeline-theme="dark"] {
  --timeline-dot-color: #60a5fa;
  /* ... */
}
```

各模块的样式文件与模块代码并置，通过 manifest.json 统一注入。

---

## 国际化

使用 Chrome i18n API，文案文件位于 `_locales/{locale}/messages.json`。

```javascript
// 获取翻译文案
chrome.i18n.getMessage('extName')
```

支持 42 种语言，默认语言为英语（`default_locale: "en"`）。

---

## 新增平台适配指南

以 Timeline 模块为例，新增一个平台适配器：

1. 在 `js/timeline/adapters/` 创建 `{platform}.js`，继承 `BaseTimelineAdapter`
2. 实现必要方法：`getConversationContainer()`、`getUserTurns()`、`getScrollContainer()`
3. 在 `js/timeline/adapters/registry.js` 注册适配器
4. 在 `js/global/constants.js` 的 `SITE_INFO` 中添加平台信息（域名、名称、logo、功能开关）
5. 如需智能输入支持，同样在 `js/smartInputBox/adapters/` 添加对应适配器
6. 在 `manifest.json` 的 `content_scripts.matches` 中确认 `<all_urls>` 已覆盖（默认已覆盖）

---

## 调试

`js/global/constants.js` 中有全局调试开关：

```javascript
const GLOBAL_DEBUG = false; // 改为 true 开启所有模块的调试日志
```

开启后各模块会输出详细的初始化、DOM 变化、事件处理日志到浏览器控制台。

---

## 构建与发布

项目为纯静态文件，无需构建步骤。发布流程：

1. 更新 `manifest.json` 中的 `version`
2. 将项目目录打包为 `.zip`
3. 上传到 Chrome Web Store / Edge 应用商店 / Firefox AMO

Firefox 兼容性：代码中通过 `IS_FIREFOX` 标志区分 API 差异（`browser` vs `chrome`），`background.js` 中统一使用 `browserAPI` 变量。
