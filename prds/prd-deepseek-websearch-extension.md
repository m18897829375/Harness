# PRD: DeepSeek 专家模式 Web 搜索扩展

## 概述

DeepSeek 的专家模式（DeepThink/R1）不支持内置网页搜索功能——切换至专家模式后搜索开关被隐藏。本 Chrome 扩展在 DeepSeek 聊天页面注入一个「Web 搜索」按钮，通过 Exa API 获取搜索结果，将格式化的搜索上下文自动拼接到用户输入中发送，使专家模式也能获得网络搜索增强。

## 目标

- 为 DeepSeek 专家模式添加可用的 Web 搜索能力
- 搜索结果格式与 DeepSeek 快速模式原生搜索保持一致
- 用户手动触发搜索，完全控制何时使用
- 通过 Exa API 获取高质量、结构化的搜索结果
- 轻量、无侵入、仅作用于 chat.deepseek.com

## 用户故事

### US-001: 在 Expert 模式下注入 Web 搜索按钮

**描述：** 作为 DeepSeek 用户，当我在专家模式下聊天时，我希望在输入区域看到一个「Web 搜索」按钮，以便我能主动触发网络搜索。

**验收标准：**
- [ ] 当用户选择 Expert（R1）模型时，输入框旁边出现「🔍 Web 搜索」按钮
- [ ] 当用户切换到 Instant 模式时，按钮隐藏（因为原生搜索已可用）
- [ ] 按钮样式与 DeepSeek 原生 UI 风格一致（复用 `.ds-toggle-button` 样式）
- [ ] 按钮在 DeepSeek SPA 路由切换后仍能正确显示（使用 MutationObserver）
- [ ] 类型检查通过
- [ ] 在浏览器中通过 dev-browser skill 验证 UI 显示

### US-002: Exa API 搜索调用

**描述：** 作为用户，当我点击搜索按钮后，扩展应通过 Exa API 执行搜索并返回结构化结果。

**验收标准：**
- [ ] 点击按钮后，提取 textarea 中的文本作为搜索查询
- [ ] 通过 Chrome Extension message passing 将查询发送至 background service worker
- [ ] Background 调用 Exa API (`https://api.exa.ai/search`)，携带 `x-api-key` header
- [ ] 请求参数：`query`(用户输入), `numResults`(默认5), `type`("auto")
- [ ] 解析响应中的 `results[]` 数组，每项含 `title`, `url`, `text`(摘要)
- [ ] 错误处理：API 不可用时显示友好错误提示而非静默失败
- [ ] 类型检查通过

### US-003: 搜索结果格式化注入

**描述：** 作为用户，我希望搜索结果以 DeepSeek 原生搜索相同的格式注入到输入框中，使得 Expert 模式下的搜索体验与快速模式一致。

**验收标准：**
- [ ] 搜索结果以 DeepSeek 快速模式搜索的格式拼接到 textarea
- [ ] 格式包含：搜索到的网页数量说明 + 每个结果的标题、URL、摘要
- [ ] 原始用户问题保留在搜索上下文之后
- [ ] 用户可以在注入后编辑完整内容再发送
- [ ] 类型检查通过
- [ ] 在浏览器中通过 dev-browser skill 验证注入格式与 DeepSeek 原生搜索一致

### US-004: API Key 配置

**描述：** 作为用户，我需要配置我的 Exa API Key 才能使搜索功能正常工作。

**验收标准：**
- [ ] 扩展弹出窗口（popup）提供 API Key 输入框
- [ ] API Key 通过 `chrome.storage.sync` 安全存储
- [ ] 未配置 API Key 时，搜索按钮显示为禁用态，tooltip 提示"请先配置 Exa API Key"
- [ ] Popup 显示 API Key 配置状态（已配置/未配置）
- [ ] 提供「获取 Exa API Key」链接指向 https://exa.ai
- [ ] 类型检查通过

### US-005: 搜索状态反馈

**描述：** 作为用户，我希望在搜索过程中看到清晰的状态反馈，了解当前搜索进度。

**验收标准：**
- [ ] 点击搜索按钮后，按钮变为加载态（spinner + "搜索中..."）
- [ ] 搜索完成后恢复按钮正常状态
- [ ] 搜索结果拼接完成后，输入框有短暂的高亮闪烁提示
- [ ] 搜索失败时按钮显示错误态（红色 + "搜索失败"），3秒后恢复
- [ ] 类型检查通过
- [ ] 在浏览器中通过 dev-browser skill 验证状态转换

## 功能需求

- **FR-1:** 扩展仅在 `chat.deepseek.com` 域名下激活
- **FR-2:** 检测当前模型模式（Instant/Expert），仅在 Expert 模式下显示搜索按钮
- **FR-3:** 搜索按钮注入到 DeepSeek textarea 的工具栏区域
- **FR-4:** 点击按钮后提取 textarea 当前文本作为搜索查询
- **FR-5:** 搜索查询为空时按钮不可点击
- **FR-6:** 通过 Exa API 执行搜索，默认返回 5 条结果
- **FR-7:** 搜索结果格式与 DeepSeek 快速模式搜索格式一致
- **FR-8:** 搜索结果拼接到 textarea 内容前端，原始问题保留在后方
- **FR-9:** 支持通过 popup 配置 Exa API Key
- **FR-10:** 搜索请求超时时间 15 秒
- **FR-11:** DeepSeek SPA 页面切换（新对话、历史对话）后按钮自动重新注入

## 非目标（范围外）

- 不修改 DeepSeek 模型回复内容
- 不自动触发搜索（始终由用户手动点击）
- 不支持 Exa 以外的搜索引擎（保持简洁）
- 不缓存搜索结果（每次点击重新搜索）
- 不支持文件上传 + 搜索的组合场景（保持简单）
- 不在 Instant 模式下显示（原生搜索已覆盖）
- 不提供搜索历史记录

## 技术方案

### 架构

```
chrome-extension/
├── manifest.json          # MV3 声明
├── content/
│   └── content.js         # 内容脚本：注入按钮、检测模式、拼接结果
├── background/
│   └── service-worker.js  # Service Worker：Exa API 调用
├── popup/
│   ├── popup.html         # 弹出窗口：API Key 配置
│   └── popup.js
├── utils/
│   └── search-format.js   # 搜索结果格式化（与 DeepSeek 原生格式一致）
└── assets/
    └── icons/             # 扩展图标
```

### 关键技术点

| 关注点 | 方案 |
|--------|------|
| 模型检测 | 通过 DOM 中 `div[role="radio"]` 的 `aria-checked` 状态判断当前模式 |
| 按钮注入位置 | 搜索 toggle 按钮旁边（`.ds-toggle-button` 第二个元素后） |
| SPA 路由处理 | `MutationObserver` 监听 DOM 变化，路由切换后重新注入 |
| API Key 存储 | `chrome.storage.sync`（跨设备同步） |
| 消息通信 | `chrome.runtime.sendMessage`（content ↔ background） |
| Exa API | `POST https://api.exa.ai/search`，`x-api-key` header 鉴权 |

### 搜索结果格式（参考 DeepSeek 原生搜索）

```
以下是与问题相关的网络搜索结果：

[1] <网页标题>
来源: <URL>
摘要: <网页内容摘要>

[2] <网页标题>
来源: <URL>
摘要: <网页内容摘要>

---
我的问题是：<用户原始输入>
```

### 依赖

- **Exa API**: 需要用户自行获取 API Key（https://exa.ai）
- **Chrome 浏览器**: Manifest V3，最低版本 Chrome 88+
- **无外部 npm 依赖**: 纯 vanilla JS 实现，无需构建工具

## 成功指标

- 用户在 Expert 模式下点击搜索按钮后 2 秒内看到格式化的搜索结果
- 搜索结果格式与 DeepSeek 快速模式原生搜索无法区分
- 按钮在模型切换、页面切换后不消失
- 零侵入：不影响 DeepSeek 原有功能

## 开放问题

- Exa API 免费额度是否满足日常使用？（每月 100 次免费搜索）
- 是否需要支持用户自定义搜索结果条数？（当前固定 5 条）
- DeepSeek 未来版本如果在 Expert 模式原生支持搜索，此扩展如何优雅降级？
