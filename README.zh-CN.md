# vs2019-extension-dev-skill

**[English](README.md) | [中文](README.zh-CN.md)**

一个 **Visual Studio 2019 VSIX 编辑器扩展开发** 的 AI 技能（Claude Code SKILL.md 格式），内容全部来自实战——开发流程、关键编辑器 API、离线构建、VSIX 打包、安装部署、调试方法、测试与发布流程，以及完整的实测避坑清单。

## 安装

克隆或下载本仓库后，把 `SKILL.md` 复制到以下任一位置：

- **用户级**（所有项目可用）：`~/.claude/skills/vs2019-extension-dev/SKILL.md`
- **项目级**：项目内的 `.claude/skills/vs2019-extension-dev/SKILL.md`

Claude Code 及兼容的 Agent 会通过 frontmatter（`name: vs2019-extension-dev`）自动识别该技能。

## 内容概览

- 环境前提检查（VS2019 / MSBuild / Roslyn / targeting pack / 网络）
- 开发流程（API 调研 → 离线工程搭建 → 最小冒烟 → 迭代）
- 离线 VSIX 打包（OPC zip 规则、PowerShell 打包坑）
- 编辑器扩展关键实现要点（margin、滚动事件、outlining、分类器、缩放语义）
- 逐像素几何对齐（TranslatePoint、DPI 陷阱）
- 测试清单、调试方法、GitHub 发布流程
- 避坑清单 B1–B5：VSIXInstaller 17.14 与 VS2019 的兼容问题、API 细节、离线构建、权限、PowerShell 编码

## 参考项目

本技能沉淀自 [vs2019-sticky-scroll](https://github.com/CJ-tpub/vs2019-sticky-scroll)（VS2019 粘滞滚动扩展，含离线构建脚本）。

## 许可证

MIT — 见 [LICENSE](LICENSE)。
