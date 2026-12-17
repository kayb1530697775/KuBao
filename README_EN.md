# KuBao

<img src="docs/images/icon.png" alt="KuBao Logo" width="80" />

KuBao is a database tool that brings table schemas, ER diagrams, a SQL editor, and an AI Agent into one workspace.

[Visit the KuBao website](https://www.mindforgeworks.cn/) · [Download the desktop app from GitHub Releases](https://github.com/kayb1530697775/KuBao/releases)

## What is KuBao?

KuBao is free to use on desktop and on the web, with no account required. You can inspect table schemas and ER diagrams, run SQL, and use the AI Agent from the same workspace. The web app can open SQLite files or the built-in sample database.

## Product Screenshots

### Database Workspace

[![Database workspace](docs/images/workspace.png)](docs/images/workspace.png)

### AI Agent and SQL Editor

<p align="center">
  <a href="docs/images/agent.png"><img src="docs/images/agent.png" alt="AI Agent" width="32%" /></a>
  <a href="docs/images/sql-editor.png"><img src="docs/images/sql-editor.png" alt="SQL editor" width="64%" /></a>
</p>

### ER Diagram

[![ER diagram](docs/images/er-diagram.png)](docs/images/er-diagram.png)

## Core Features

- **Database workspace.** Search for tables by name and inspect their schemas. The desktop app can save connections. Enter connection details manually or fill in the form with a supported connection string.
- **SQL editor.** Use syntax highlighting and formatting, run multiple statements, view execution history, and save favorite queries. Each run creates a batch, and KuBao keeps the 10 most recent batches of results. Export results as XLSX, CSV, JSON, SQL (`INSERT INTO`), or XML.
- **ER diagrams.** View table relationships based on foreign keys across the full database, within a group, or starting from a single table. Search by table or column name to locate and highlight a matching table. If a matching column is hidden, KuBao expands the table to show it. Move tables by hand or rerun the layout.
- **AI Agent.** Describe a query or schema change in natural language. The Agent uses the current connection’s Agent Guide to generate SQL. Apply the SQL to the editor, review it, and run it when you’re ready.

## Supported Databases

| Edition | Supported databases |
| --- | --- |
| Desktop | MySQL, PostgreSQL, local SQLite files |
| Web | Local SQLite files, built-in SQLite sample database |

## Download and Installation

Check GitHub Releases for available installers. On macOS, choose a `.dmg` for your processor (`arm64` for Apple Silicon or `x64` for Intel). On Windows, choose the `x64` `.exe` installer.

Open the [KuBao website](https://www.mindforgeworks.cn/) and click **Try SQLite Online** to launch the web app.

## Getting Started

1. **Open a database.** On desktop, click **New Connection**. Enter the connection details or select a SQLite file, save the connection, and open it. On the web, choose a database file or click **Try Sample Database**.
2. **Query your data.** Find the table in the left sidebar, enter a statement in the SQL editor, and click **Run** or press `⌘/Ctrl + Enter`. The data appears in the results panel.
3. **Inspect table relationships.** Click **ER Diagram** and choose what to view. You can also search the canvas by table or column name.

## Best Practices

### Give the Agent context with `@`

Type `@` in the chat to reference a table in the current database, a saved group, or a statement from the SQL editor. For example, select the `orders` table and ask, “How many orders were placed each month?” Or select a statement and ask, “How can I improve this query?” When you reference a group, the Agent receives the names of the tables in that group, so you can ask about related tables together.

[![Reference menu in Agent chat](docs/images/agent-mentions.png)](docs/images/agent-mentions.png)

### View an ER diagram by group

Click **Groups** in the left sidebar and save the tables you often inspect together, such as orders, order items, and products. In the ER diagram toolbar, open **Groups** and select the saved group to see its tables and their foreign key relationships.

[![ER diagram filtered to a group](docs/images/er-group-view.png)](docs/images/er-group-view.png)

### Explore foreign keys from a single table

Click **Single Table** in the ER diagram toolbar and start with a table such as `orders`. Select the table, then expand one level to see directly related tables or two levels to follow their relationships. Select any table in the expanded view to continue exploring from there.

[![Exploring an ER diagram from a single table](docs/images/er-single-table-view.png)](docs/images/er-single-table-view.png)

## AI Model Configuration

**Desktop.** Open **Model Settings** and choose a built-in provider such as OpenAI, DeepSeek, or Qwen, or add a custom endpoint compatible with the OpenAI API. Enter an API key if the provider requires one. You can add model IDs, set a default model, and switch models in a conversation.

**Web.** In the Agent panel, configure the provider, model ID, and API key if required. For a custom provider, enter the API Base URL. The endpoint must allow cross-origin requests from the browser.

KuBao charges no fee for using the Agent. If your model API charges by usage, the model provider bills you according to its own pricing.

## Feedback and Contact

Use [GitHub Issues](https://github.com/kayb1530697775/kubao_web/issues) to report problems or suggest features. When reporting a problem, include your KuBao version, operating system, database type, and steps to reproduce it. Remove database passwords, API keys, and business data from screenshots or logs.

You can also share feedback and feature suggestions with the developer on WeChat at `KuBaoMain`.
