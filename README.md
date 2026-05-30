# 美国出口管制筛查工具 / U.S. Export Control Screening Tool

[中文](#中文) | [English](#english)

---

## 中文

基于 Web 的美国商务部 **综合筛查清单 (Consolidated Screening List, CSL)** 批量查询工具。上传 Excel 文件，自动逐条检索实体是否落入美国出口管制清单，并将结果导出为 Excel。

本工具覆盖以下 10 类管制清单：

| 代码 | 清单名称 | 管辖机构 |
|------|----------|----------|
| DPL | 被拒人员清单 (Denied Persons List) | BIS (商务部) |
| EL | 实体清单 (Entity List) | BIS (商务部) |
| UVL | 未经核实清单 (Unverified List) | BIS (商务部) |
| MEU | 军事最终用户清单 (Military End-User List) | BIS (商务部) |
| DTC | AECA/ITAR 禁止清单 | DDTC (国务院) |
| ISN | 防扩散制裁清单 | ISN (国务院) |
| SDN | 特别指定国民清单 | OFAC (财政部) |
| FSE | 外国制裁规避者清单 | OFAC (财政部) |
| SSI | 行业制裁识别清单 | OFAC (财政部) |
| CMIC | 中国军工企业清单 (Non-SDN CMIC) | OFAC (财政部) |

### 功能

- **Excel 批量查询** — 上传 Excel (.xlsx/.xls/.csv)，自动读取实体信息并逐条检索
- **API 密钥安全** — API Key 仅存储在服务端，前端不可见，避免泄露
- **模糊匹配** — 默认开启 `fuzzy_name=true`，支持近似名称匹配
- **结果导出** — 筛查结果一键导出为格式化的 Excel 文件
- **运行日志** — 实时显示查询过程，支持日志下载
- **中日双语界面** — 全界面中日双语对照，方便中日用户使用
- **模板下载** — 内置标准模板，一键下载填写
- **限流保护** — 可配置请求间隔，自动重试 429 限流
- **双后端方案** — 提供 Node.js 和 PowerShell 两种服务器方案，Windows 用户无需安装 Node.js

### 快速开始

#### 前提条件

- 已从 [developer.trade.gov](https://developer.trade.gov/) 注册并获取 CSL API 密钥
- 方案 A（Node.js）：已安装 [Node.js](https://nodejs.org/)（v14+）
- 方案 B（PowerShell）：Windows 7+ 自带 PowerShell，无需额外安装

#### 方案 A：Node.js 启动

```bash
# 1. 进入项目目录
cd export-screening

# 2. 安装依赖
npm install

# 3. 启动服务
node server.js

# 4. 浏览器访问
# http://localhost:3000
```

双击 `启动筛查工具.bat` 亦可一键启动（使用项目自带的 `node.exe`）。

#### 方案 B：PowerShell 启动（无需 Node.js）

```bash
# Windows PowerShell 中执行
.\server.ps1
```

或双击 `启动筛查工具-ps.bat` 一键启动。

### 使用步骤

1. **输入 API Key** — 从 [developer.trade.gov](https://developer.trade.gov/) 获取 CSL API 密钥，粘贴到页面输入框
2. **下载模板** — 点击「下载 Excel 模板」，获取标准格式的 Excel 文件
3. **填写数据** — 按模板填写待筛查实体信息（中文名、英文名、地址、类型等）
4. **上传文件** — 上传填写好的 Excel 文件，预览确认数据
5. **执行筛查** — 点击「开始筛查」，工具将逐条调用 CSL API 进行检索
6. **下载结果** — 筛查完成后下载结果 Excel 和运行日志

#### 模板字段说明

| 字段 | 必填 | 说明 |
|------|------|------|
| 序号 No. | 否 | 行号，仅用于标识 |
| 实体中文名 | 否 | 中文名称 |
| 实体英文名 / Entity Name | **是** | 英文名称，API 查询的主检索字段 |
| 中文地址 | 否 | 中文地址 |
| 英文地址 / Address | 否 | 英文地址，用于辅助匹配 |
| 实体类型 / Type | 否 | Entity 或 Individual，用于精确筛选 |
| 备注 / Notes | 否 | 自由备注 |

### 架构

```
浏览器 (HTML/JS)
    │
    │  localhost:3000
    ▼
┌──────────────────┐
│   Node.js 服务器  │  ← server.js (或 server.ps1)
│   (API 代理层)    │     仅代理 /api/* 请求
│                  │     其他请求返回静态文件
└──────┬───────────┘
       │  HTTPS
       ▼
┌──────────────────────────────┐
│  data.trade.gov              │
│  CSL API v1                  │
│  /consolidated_screening_list│
└──────────────────────────────┘
```

- 前端直接调用本地服务器的 `/api/` 端点
- 服务端将 API Key 注入 `subscription-key` 请求头，转发至 trade.gov
- API Key 永不暴露到浏览器端

### 常见问题

**Q: API Key 无效或无权限？**
A: 请在 [developer.trade.gov](https://developer.trade.gov/) 确认已注册 CSL API 产品订阅，并将 Primary Key 或 Secondary Key 粘贴到输入框。

**Q: 查询返回 429 错误？**
A: 请求过于频繁，工具会自动重试一次。如持续出现，请增大请求间隔（建议 300–500ms）。

**Q: 查询结果为「未被管制」但实际实体在清单上？**
A: 请检查英文名称拼写是否准确。API 使用模糊匹配，但名称差异过大可能导致漏检。可尝试精简名称（如仅用核心词）重新查询。

### 免责声明

本工具仅作为 CSL API 的便捷查询前端，不构成法律意见。出口管制合规决策应咨询专业法律顾问。API 数据以 trade.gov 返回为准，本工具不对查询结果的准确性、完整性做任何保证。

---

## English

A web-based batch screening tool for the U.S. Department of Commerce **Consolidated Screening List (CSL)**. Upload an Excel file, automatically screen entities against U.S. export control lists, and export results to Excel.

### Features

- **Batch Excel Screening** — Upload .xlsx/.xls/.csv, auto-parse and screen each entity
- **Secure API Key Handling** — API key stored server-side only, never exposed to browser
- **Fuzzy Name Matching** — `fuzzy_name=true` enabled by default
- **Result Export** — One-click download of formatted Excel results
- **Runtime Logging** — Real-time query log with download option
- **Bilingual UI** — Full Chinese-Japanese bilingual interface
- **Template Download** — Built-in standard template for data entry
- **Rate Limit Handling** — Configurable request delay, auto-retry on 429
- **Dual Backend** — Node.js and PowerShell server options available

### Quick Start

#### Prerequisites

- CSL API key from [developer.trade.gov](https://developer.trade.gov/)
- Option A (Node.js): [Node.js](https://nodejs.org/) v14+
- Option B (PowerShell): Windows 7+ (PowerShell built-in)

#### Option A: Node.js

```bash
cd export-screening
npm install
node server.js
# Open http://localhost:3000
```

Or double-click `启动筛查工具.bat` (bundled `node.exe` required, available in GitHub Releases).

#### Option B: PowerShell (no Node.js required)

```powershell
.\server.ps1
```

Or double-click `启动筛查工具-ps.bat`.

### Usage

1. **Enter API Key** — Paste your CSL API key from developer.trade.gov
2. **Download Template** — Click "Download Template" for the standard Excel format
3. **Fill Data** — Enter entity info (English name required; address and type optional)
4. **Upload File** — Upload the completed Excel, preview to confirm
5. **Run Screening** — Click "Start Screening", the tool queries each entity against CSL API
6. **Download Results** — Export results as Excel and download the log

### Architecture

```
Browser (HTML/JS)
    │  localhost:3000
    ▼
┌──────────────────┐
│   Node.js Server  │  ← server.js (or server.ps1)
│   (API Proxy)     │     Proxies /api/* requests
│                   │     Serves static files otherwise
└──────┬───────────┘
       │  HTTPS
       ▼
┌──────────────────────────────┐
│  data.trade.gov              │
│  CSL API v1                  │
└──────────────────────────────┘
```

### Disclaimer

This tool is a convenience frontend for the CSL API and does not constitute legal advice. Export control compliance decisions should be made in consultation with qualified legal counsel. The tool makes no warranty regarding the accuracy or completeness of screening results.

---

## License

[MIT](LICENSE)
