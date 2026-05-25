# CircleSense · 朋友圈关系洞察

> 从朋友圈截图里找到自然、真诚的聊天切入点

## 这是什么？

CircleSense 是一个移动端优先的 H5 工具。用户上传对方的微信朋友圈截图（至少 5 张），AI 会分析截图中的兴趣线索、表达风格和话题偏好，生成一份结构化的洞察报告，并给出自然的破冰建议。

**核心定位：** 健康关系沟通助手，不是恋爱操控工具。

## 功能一览

| 功能 | 说明 |
|------|------|
| 📸 截图上传 | 支持拖拽 / 点击上传，5-20 张，自动压缩 |
| 🤖 AI 分析 | 调用你自己的 API Key，支持多家模型 |
| 🧠 心理观察框架 | 社交表达、情绪风格、关系互动、价值观四个维度 |
| 🎯 兴趣与话题 | 兴趣标签、推荐话题（附示例提问）、避雷话题 |
| 💬 破冰话术 | 自然 / 幽默 / 温柔 / 克制 四种风格，一键复制 |
| 🪜 关系推进建议 | 5 步渐进式建议，始终强调尊重边界 |
| 🎤 聊天话术生成 | 选话题 + 选语气，AI 生成 3 条候选消息（含风险等级） |
| 🔒 隐私优先 | 所有数据仅存本地，一键删除，API Key 不离开浏览器 |

## 支持的 AI 模型

| 提供商 | 推荐模型 | 图片理解 |
|--------|---------|---------|
| 🟠 Claude (Anthropic) | claude-sonnet-4-20250514 | ✅ 推荐 |
| 🟢 OpenAI | gpt-4o | ✅ |
| 🔵 DeepSeek | deepseek-chat | ⚠️ 部分支持 |
| 🟣 通义千问 | qwen-vl-max | ✅ |
| 🌙 月之暗面 | moonshot-v1-8k | ⚠️ 部分支持 |
| 🔷 智谱 GLM | glm-4v-flash | ✅ |
| 🔧 自定义 | 任意 OpenAI 兼容 API | 取决于模型 |

也支持不配置 API 的 **演示模式**（使用内置示例数据）。

## 快速开始

### 1. 直接打开

```bash
# 克隆仓库
git clone https://github.com/keselychen-dev/CircleSense.git
cd CircleSense

# 用浏览器打开即可
open index.html
```

无需安装任何依赖，无需后端服务，无需构建工具。

### 2. 配置 AI API

1. 打开页面，点击底部「⚙️ API 设置」
2. 选择你使用的 AI 提供商
3. 填入你的 API Key
4. 点击「测试连接」确认可用
5. 保存设置

你的 API Key 仅保存在浏览器 localStorage 中，不会发送到任何第三方服务器。

## 使用流程

```
首页 → 勾选合规声明 → 上传 5+ 张截图 → 补充背景信息 → AI 分析 → 查看报告 → 生成话术
```

## 安全与合规

- 用户上传前必须确认三项目合规声明
- 所有 AI 输出使用不确定性语言（"可能"、"倾向于"、"从当前截图看"）
- 不做确定性人格判断，不推断敏感属性
- 不提供操控、诱导、PUA 或骚扰建议
- 图片默认仅用于本次分析，不持久化存储
- 支持一键删除所有数据

## 技术细节

- **纯前端单文件**：一个 `index.html` 包含全部 HTML / CSS / JS
- **零依赖**：不依赖任何框架、库或 CDN
- **移动端优先**：针对 375px-428px 宽度优化
- **图片压缩**：上传时自动压缩至 1200px 宽，JPEG 质量 0.8
- **多模型适配**：自动区分 Claude 原生格式和 OpenAI 兼容格式
- **降级策略**：API 不可用时自动回退到示例数据

## 关于 CORS

部分 AI 提供商的 API 不支持浏览器直接调用（CORS 限制）。如果遇到网络错误：

- **Claude**：已添加 `anthropic-dangerous-direct-browser-access` 头，通常可直接使用
- **OpenAI**：通常可直接使用
- **国内模型**：如果被 CORS 拦截，可以：
  1. 使用提供商的代理地址填入 Base URL
  2. 通过浏览器 CORS 插件（如 [Allow CORS](https://chromewebstore.google.com/detail/allow-cors-access-control/lhobafahddgcelffkeicbaginigeejlf)）临时放行
  3. 部署时通过反向代理（Nginx）转发请求

## 项目结构

```
CircleSense/
├── index.html    # 完整应用（HTML + CSS + JS）
├── prd.md        # 产品需求文档
└── README.md     # 本文件
```

## 仓库地址

https://github.com/keselychen-dev/CircleSense

## License

MIT
