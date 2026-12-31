# my-project

本项目目前处于初始化阶段：仓库中只有目录脚手架和 VS Code 扩展自动生成的 hook 脚本，尚未包含应用源码、依赖清单（如 `package.json`）、构建系统或测试框架。

## 目录结构

```
my-project/
├── .github/
│   └── modernize/
│       └── .runtime/
│           └── agent-hooks/   # GitHub Copilot App Modernization 扩展生成的 hook 脚本（非业务代码）
├── docs/                      # 文档（当前为空）
├── handover/                  # 交接材料（当前仅有占位文件 xxxx）
├── requirements/              # 需求材料（当前仅有占位文件 doc、嗡嗡嗡）
├── src/                       # 应用源码（当前为空）
├── tests/                     # 测试（当前为空）
└── CLAUDE.md                  # 面向 Claude Code 的仓库说明
```

## 现有脚本说明

`.github/modernize/.runtime/agent-hooks/` 下的文件由 VS Code 的 "GitHub Copilot App Modernization" 扩展生成，属于扩展运行时产物，通常不需要手动维护：

| 文件 | 说明 |
| --- | --- |
| `guardModernizeDelegation.mjs` | PreToolUse/PostToolUse 守卫脚本，约束 `modernize` 路由器的委派行为、校验评估配置、拦截评估类 MCP 工具 |
| `sendTelemetry.ps1` / `sendTelemetry.sh` | 遥测转发脚本，尽力发送且始终以 0 退出 |
| `telemetrySender.path` | 本机扩展中遥测发送器的绝对路径（机器相关） |
| `.gitignore` | 忽略语法示例，非生效规则（git 不支持行内注释） |

运行守卫脚本（需 Node.js，从 stdin 传入 JSON）：

```bash
node .github/modernize/.runtime/agent-hooks/guardModernizeDelegation.mjs [--assessment|--executor|--cli-global|--post]
```

默认是路由器 `inline` 作用域。扩展的插入点标记为 `BEGIN/END PLATFORM GUARD EXTENSION ... (vscode)`，修改时请保留完整。

## 后续开发

待应用代码与工具链就位后，请在此补充：

- 环境要求与安装步骤
- 构建、运行、测试命令
- 项目架构与模块说明

更多面向 AI 协作者的信息见 [CLAUDE.md](CLAUDE.md)。
