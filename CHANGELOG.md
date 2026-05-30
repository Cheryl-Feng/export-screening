# Changelog

## [2.0.0] - 2025-05-30

### Added
- 中日双语界面 (Chinese-Japanese bilingual UI)
- 支持上传 Excel (.xlsx/.xls/.csv) 批量查询实体 (Batch screening via Excel upload)
- 支持下载 Excel 筛查模板 (Downloadable Excel template)
- 查询结果导出为 Excel (Export results to .xlsx)
- 运行日志显示与下载 (Runtime log display and download)
- 可配置 API 请求间隔，避免限流 (Configurable request delay)
- Node.js 后端代理 (server.js) + PowerShell 原生后端代理 (server.ps1) 双方案
- 内置 10 类管制清单代码参考表 (10 category CSL reference table)
- API Key 安全代理，密钥不暴露到前端 (API key proxied via backend, never exposed to browser)
- 自动处理 301/302 重定向 (Automatic redirect handling)
- 429 限流自动重试 (Auto-retry on 429 rate limit)
- 模糊名称匹配 (Fuzzy name matching via API parameter)

### Technical
- 前端: Vanilla JS + XLSX (SheetJS) 库
- 后端: Node.js HTTP server / PowerShell HttpListener
- API: U.S. Department of Commerce Consolidated Screening List (CSL) API v1
