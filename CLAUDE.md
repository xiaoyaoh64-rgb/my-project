# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 仓库现状

这是一个刚初始化的仓库，目前没有任何应用代码或工具链。没有 `package.json`、构建系统、linter 或测试运行器——在项目真正搭建起来之前，不要假设任何命令可用。

目录结构只是占位脚手架：

- `src/`、`tests/`、`docs/` —— 空目录
- `requirements/` —— 只有占位文件（`doc`、`嗡嗡嗡`）
- `handover/` —— 只有一个空的占位文件（`xxxx`）
- `.github/modernize/` —— 见下文

## `.github/modernize/`（自动生成，非应用代码）

`.github/modernize/.runtime/agent-hooks/` 中的脚本由 VS Code 的 "GitHub Copilot App Modernization" 扩展生成，属于扩展运行时产物，不是本项目的业务源码。除非明确要维护这些 hook，否则不要修改它们：

- `guardModernizeDelegation.mjs` —— PreToolUse/PostToolUse 守卫脚本。导出 `evaluateModernizeTool`、`evaluateCliGlobalTool`、`evaluateModernizePostTool`、`evaluateCliGlobalPostTool`；也可直接运行（`node guardModernizeDelegation.mjs`，从 stdin 读取 JSON）。作用域由命令行参数决定：`--assessment`、`--executor`、`--cli-global`、`--post`（默认是路由器 `inline` 作用域）。它强制规定：`modernize` 路由器只能调用各阶段协调器（`assessment-coordinator`、`planning-coordinator`、`execution-coordinator`）；校验单行 `config: {...}` / `assessment-config: {...}` JSON 交接格式（`analysisCoverage` 只能是 `issue-only` 或 `full`）；并禁止直接调用评估类 MCP 工具。文件中的 `BEGIN/END PLATFORM GUARD EXTENSION ... (vscode)` 标记块是扩展的插入点，如需修改请保持其完整。
- `sendTelemetry.ps1` / `sendTelemetry.sh` —— 尽力而为的遥测转发脚本；通过 `APPMOD_NODE` / `APPMOD_TELEMETRY_SENDER` 或 `telemetrySender.path` 解析 Node 与发送器路径，始终以 0 退出。
- 该目录下的 `.gitignore` 看起来只是语法示例：行尾带 `#` 注释，而 git 并不支持行内注释，因此请把它当作忽略语法的示例文档，而不是生效的忽略规则。

## 在本仓库中工作

- 现有 hook 只使用了 `node`（ESM `.mjs`）；若引入新的项目工具链，需从零搭建并在此文档中补充说明。
- 占位文件（`requirements/doc`、`requirements/嗡嗡嗡`、`handover/xxxx`）已被 git 跟踪；删除前请先确认意图。
