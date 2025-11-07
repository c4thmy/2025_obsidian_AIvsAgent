# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 项目概述

这是一个Obsidian知识库项目,用于记录和整理AI开发工具、Claude Code相关技术文档、学习笔记和最佳实践。

## 核心规则

### 语言要求
- **所有回复必须使用中文**

### 文件操作约束
- **严禁**将 `bos` 或 `tsos` 目录下的文件进行git提交
- **严禁**上传这些目录到任何代码托管平台(GitHub、GitLab等)
- **严禁**覆盖已有的markdown文件,所有新内容必须创建新文件

### 文件命名规范
所有生成的文件统一使用命名格式:
```
YYYYMMDD_HHMMSS_问题描述.md
```
示例: `20251108_143022_Claude-Code-安装指南.md`

### 内容分类保存

根据会话类型,将内容保存到相应目录:

| 会话类型 | 保存目录 | 说明 |
|---------|---------|------|
| 代码模块学习 | `obsidian-T1-docs/cc-doccode/` | 代码分析、架构学习等详细记录 |
| Bug修复 | `obsidian-T1-docs/cc-bug/` | 包含修改文件列表和修改说明 |
| 代码完善建议 | `obsidian-T1-docs/cc-upcode/` | 代码优化、重构建议 |
| 一般问答记录 | `obsidian-T1-docs/cc-doc/` | 技术问答、使用说明 |
| 指定生成内容 | `obsidian-T1-docs/doc/` | 用户明确指定保存的内容 |
| 通用整理文档 | `obsidian-T1-docs/@doc/` | 经过整理的通用参考文档 |

### Bug修改标记规范

修改代码中的bug时,必须添加特殊注释标记:
```
//myadd-cc-bug-问题标识
```

同一问题的多次修改版本标记:
```
//myadd-cc-bug-auth-error
//myadd-cc-bug-auth-error_v2
//myadd-cc-bug-auth-error_v3
```

## 项目结构

```
2025-obsidian-proj/
├── .obsidian/              # Obsidian配置文件
├── 0-IDE/                  # IDE和开发工具相关文档
│   ├── 1--win10_11-wsl2/  # WSL2相关文档
│   ├── 2--AICodeAgent-ClaudeCode/ # Claude Code配置文档
│   └── 3--claudecode router/ # 模型切换相关文档
├── obsidian-T1-docs/
│   ├── cc-doccode/        # 代码学习记录
│   ├── cc-bug/            # Bug修复记录
│   ├── cc-upcode/         # 代码优化建议
│   ├── cc-doc/            # 问答记录
│   ├── doc/               # 指定内容
│   └── @doc/              # 通用文档
└── *.md                   # 各类技术文档
```

## 现有重要文档

- [2-2--CLAUDE.md](0-IDE/2-2--CLAUDE.md): 项目专用的Claude Code工作规则
- [2--AICodeAgent-ClaudeCode.md](0-IDE/2--AICodeAgent-ClaudeCode.md): Claude Code安装配置指南
- [3--claudecode router.md](0-IDE/3--claudecode router.md): OpenRouter模型切换完整指南
- [5--anthropic-claude-skills-mcp-sdk-subagent.md](5--anthropic-claude-skills-mcp-sdk-subagent.md): Claude Code功能详解

## 开发环境

### 必需工具
- Obsidian: 知识库管理工具
- Claude Code: AI编程助手
- Node.js: 运行Claude Code Router等工具

### 环境变量配置
```bash
ANTHROPIC_AUTH_TOKEN=<your-key>
ANTHROPIC_API_KEY=<your-key>
ANTHROPIC_BASE_URL=https://code.ppchat.vip
```

### 常用命令
```bash
# 启动Claude Code
claude

# 启动Claude Code Router(用于切换模型)
ccr code

# 在会话中切换模型
/model openrouter,qwen/qwen3-coder
/model openrouter,minimax/minimax-m2
```

## 工作流程最佳实践

1. **问答记录工作流**:
   - 每次对话结束后,自动生成带时间戳的markdown文件
   - 根据内容类型分类保存到对应目录
   - 文件名清晰描述对话主题

2. **代码修改工作流**:
   - 在代码中添加统一的注释标记
   - 在 `cc-bug/` 目录创建修改说明文档
   - 记录修改文件路径、原因和解决方案

3. **学习记录工作流**:
   - 深入学习某个模块时记录到 `cc-doccode/`
   - 包含架构图、关键代码片段、理解要点
   - 使用Obsidian的双向链接关联相关文档

## 注意事项

- 本项目是文档库,不是代码项目,重点在于知识整理和记录
- 所有API密钥信息仅作示例,实际使用时应存储在环境变量中
- Obsidian的 `.obsidian` 目录包含个人配置,通常不需要共享
- 使用Markdown格式时充分利用Obsidian的特性(双链、标签、嵌入等)
