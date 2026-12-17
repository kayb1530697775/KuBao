# KuBao

<img src="docs/images/icon.png" alt="KuBao Logo" width="80" />

KuBao 是一款把表结构、ER 图、SQL 编辑器和 AI Agent 放在同一个工作区的数据库工具。

[访问 KuBao 官网](https://www.mindforgeworks.cn/) · [前往 GitHub Releases 下载桌面版](https://github.com/kayb1530697775/KuBao/releases)

## 什么是 KuBao？

KuBao 桌面版和 Web 版均可免费使用，无需注册。你可以在同一个工作区查看表结构和 ER 图、执行 SQL、使用 AI Agent。Web 版可打开 SQLite 文件或内置示例库。

## 产品截图

### 数据库工作台

[![数据库工作台](docs/images/workspace.png)](docs/images/workspace.png)

### AI Agent 与 SQL 编辑器

<p align="center">
  <a href="docs/images/agent.png"><img src="docs/images/agent.png" alt="AI Agent" width="32%" /></a>
  <a href="docs/images/sql-editor.png"><img src="docs/images/sql-editor.png" alt="SQL 编辑器" width="64%" /></a>
</p>

### ER 图

[![ER 图](docs/images/er-diagram.png)](docs/images/er-diagram.png)

## 核心功能

- **数据库工作台**支持按表名搜索并查看表结构。桌面版可保存连接，可手动填写表单或用受支持的连接字符串填充。
- **SQL 编辑器**支持语法高亮、格式化、执行多条语句、查看执行历史和收藏常用 SQL。每次执行产生一个批次，保留最近 10 批结果。结果可导出为 XLSX、CSV、JSON、SQL（`INSERT INTO`）和 XML。
- **ER 图**根据数据库外键绘制表关系，支持全量、分组和单表视图。可按表名或字段名搜索，定位并高亮命中表，命中折叠字段时会展开该字段。支持手动移动表与重新布局。
- **AI Agent**支持用自然语言描述查询需求或表结构变更，并根据当前连接的 Agent 指南生成 SQL。你可以将 SQL 应用到编辑器，审阅后再执行。

## 支持的数据库

| 版本 | 支持范围 |
| --- | --- |
| 桌面版 | MySQL、PostgreSQL、本地 SQLite 文件 |
| Web 版 | 本地 SQLite 文件、内置 SQLite 示例库 |

## 下载与安装

安装包以 GitHub Releases 为准。macOS 选 `.dmg`（Apple Silicon 选 `arm64`，Intel 选 `x64`），Windows 选 `x64` 的 `.exe`。

打开 [KuBao 官网](https://www.mindforgeworks.cn/)，点击「在线体验 SQLite」进入 Web 版。

## 快速开始

1. **打开数据库。** 桌面版点击「新建连接」，填写连接信息或选择 SQLite 文件，保存后打开连接。Web 版选择数据库文件，或点击「试用示例库」。
2. **查询数据。** 在左侧找到要查询的表，在 SQL 编辑器输入语句，点击「执行」或按 `⌘/Ctrl + Enter`，在结果区查看数据。
3. **查看表关系。** 点击「ER 图」，选择查看范围，也可按表名或字段名在画布中定位。

## 最佳实践

### 用 `@` 给 Agent 指定上下文

在对话里输入 `@`，可从菜单引用当前数据库的表、已保存的分组或编辑器里的 SQL。例如，选中 `orders` 表后问「按月统计订单数」，或选中一条 SQL 后问「这条查询可以怎么改？」。引用分组时，Agent 会收到分组里的表名，适合围绕同一业务模块提问。

[![Agent 对话的引用菜单](docs/images/agent-mentions.png)](docs/images/agent-mentions.png)

### 按分组查看 ER 图

在左侧结构栏点击「分组」，把经常一起看的表保存为一组，例如订单、订单明细和商品。进入 ER 图后用工具栏的「分组」打开它，集中查看组内的表与外键关系。

[![ER 图分组查看](docs/images/er-group-view.png)](docs/images/er-group-view.png)

### 从单表探索外键关系

在 ER 图工具栏点击「单表」，例如从 `orders` 开始。选中表后，可用「展开 1 级」查看直接关联表，或用「展开 2 级」继续查看这些表的关联。展开后也可以选中另一张表，从它继续探索。

[![ER 图单表探索](docs/images/er-single-table-view.png)](docs/images/er-single-table-view.png)

## AI 模型配置

**桌面版**在「模型设置」中选用 OpenAI、DeepSeek、通义千问等内置提供商，或添加兼容 OpenAI API 的自定义接口。按提供商要求填写 API Key，可添加模型 ID、设为默认模型，也可在对话中切换。

**Web 版**在 Agent 区域配置提供商、模型 ID 和 API Key（按接口要求）。自定义提供商需填写 API Base URL，接口需允许浏览器跨域请求。

KuBao 不收取 Agent 使用费。如果你配置的模型 API 按量计费，费用由模型提供商按其规则收取。

## 反馈与交流

欢迎在 [GitHub Issues](https://github.com/kayb1530697775/kubao_web/issues) 提交问题和功能建议。报告问题时请附上版本、操作系统、数据库类型和复现步骤，并移除截图或日志里的连接密码、API Key 和业务数据。

开发者微信 `KuBaoMain`，欢迎交流使用体验和功能建议。
