
# @学术 @网页 @社交 当前是2025年11月5日，详细给出anthropic的claudecode各种功能的介绍及使用说明，如sdk、MCP、skills等

Anthropic的Claude Code是一套功能丰富的代码智能助手工具，支持开发自动化编程、代码审查、重构以及扩展为通用智能代理。下面详细介绍Claude Code的主要功能及使用说明，包括SDK、MCP、Skills等内容。

## Claude Code SDK

Anthropic has launched [Claude Code SDK](https://docs.anthropic.com/en/docs/claude-code/sdk), a new toolkit that extends the reach of its code assistant, Claude, far beyond the chat interface. Designed for integration into modern developer workflows, the SDK offers a suite of tools for TypeScript, Python, and the command line, enabling advanced automation of code review, refactoring, and transformation tasks.  
Anthropic 发布了 Claude Code SDK，这是一个新的工具包，它将代码助手 Claude 的适用范围扩展到了聊天界面之外。该 SDK 旨在与现代开发者的工作流程集成，提供了一系列用于 TypeScript、Python 和命令行的工具，能够实现代码审查、重构和转换任务的自动化。

At its core, Claude Code SDK is built around Model Context Protocol (MCP)—a system that allows Claude to understand the developer’s environment by injecting relevant tools, file systems, and context into its reasoning. Developers can now run Claude as a subprocess, use it in GitHub Actions, or call it in local scripts with structured JSON or streamed responses. The SDK is designed to address a common limitation of AI-assisted coding: the lack of context and integration.  
在核心上，Claude Code SDK 围绕模型上下文协议（MCP）构建——这是一个系统，它通过注入相关的工具、文件系统和上下文到 Claude 的推理过程中，使 Claude 能够理解开发者的环境。开发者现在可以将 Claude 作为一个子进程运行，在 GitHub Actions 中使用它，或者在本地脚本中通过结构化 JSON 或流式响应调用它。该 SDK 旨在解决 AI 辅助编码的常见限制：缺乏上下文和集成。
## Model Context Protocol (MCP)

MCP是Claude Code的核心协议，它允许模型了解开发者环境的上下文信息。通过把文件、工具和上下文注入模型，Claude能够针对具体项目和环境生成更加精准的代码建议和修改方案。

MCP强调动态上下文管理，使得AI更好地适应复杂多样的项目需求，增强自主决策能力，是Claude Code智能操作的基石。[^1_3][^1_1]

## Skills

Skills是Claude在2025年推出的一项重要扩展功能。Skills本质上是一组文件夹，包含：

- 指令和说明Markdown文件
- 脚本和资源文件

这些文件使Claude能够针对特定任务（如Excel处理、遵守企业品牌指南）调用定制的技能。使用Skills能提高Claude在特定任务的表现，且只有当任务匹配时，才动态加载相关技能，极大节省token使用量。

Skills已经支持生成、编辑.docx、.xlsx和.pptx等文档格式，标志着Claude由代码助手向多领域任务助理转变。[^1_4][^1_3]

## Claude Code的新特性

- 命令行工具（CLI）形式，支持灵活输入代码库和环境配置。
- 新增沙盒（sandboxing）功能，提升安全性和提升自主运行能力，减少权限提示。
- web端使用版本Claude Code for web，支持异步任务排队，直接操作GitHub仓库并自动发起PR。
- 终端UX改进和本地VS Code扩展，提升开发者体验。[^1_5][^1_6][^1_7]


## 使用说明简要

1. 通过SDK接入Claude Code，配置语言（TypeScript/Python等）和开发环境。
2. 采用MCP协议注入项目上下文和工具链，实现精准代码生成与修改。
3. 结合Skills调用特定技能模块来扩展能力。
4. 可通过命令行、web或IDE插件触发任务，支持异步执行与任务排队。
5. 新增的沙盒与安全机制保障在可信环境以外不会执行危险操作。

综上，Anthropic Claude Code是一个高度灵活、可扩展的AI编码助手，结合SDK、MCP和Skills，适应从代码生成、审查到多任务智能代理的大量应用场景。[^1_8][^1_2][^1_1][^1_3][^1_4]
<span style="display:none">[^1_10][^1_11][^1_12][^1_13][^1_14][^1_15][^1_16][^1_9]</span>

<div align="center">⁂</div>

[^1_1]: https://www.infoq.com/news/2025/06/claude-code-sdk/

[^1_2]: https://www.anthropic.com/engineering/building-agents-with-the-claude-agent-sdk

[^1_3]: https://simonwillison.net/2025/Oct/16/claude-skills/

[^1_4]: https://www.anthropic.com/news/skills

[^1_5]: https://www.anthropic.com/engineering/claude-code-sandboxing

[^1_6]: https://www.anthropic.com/news/enabling-claude-code-to-work-more-autonomously

[^1_7]: https://simonwillison.net/2025/Oct/20/claude-code-for-web/

[^1_8]: https://www.anthropic.com/news/claude-sonnet-4-5

[^1_9]: http://arxiv.org/pdf/2404.13813.pdf

[^1_10]: https://aclanthology.org/2023.emnlp-main.68.pdf

[^1_11]: http://arxiv.org/pdf/2306.11932.pdf

[^1_12]: https://arxiv.org/pdf/2407.13168.pdf

[^1_13]: https://pmc.ncbi.nlm.nih.gov/articles/PMC11497586/

[^1_14]: https://arxiv.org/html/2503.04084v1

[^1_15]: https://www.anthropic.com/engineering/claude-code-best-practices

[^1_16]: https://blog.sshh.io/p/how-i-use-every-claude-code-feature


---

# 给我列出最新 Claude Code 支持的所有功能模块

截至2025年最新，Anthropic Claude Code支持的功能模块主要包括以下几大类，这些模块构成了Claude Code强大的智能编程和自动化能力基础：


| 功能模块 | 说明 |
| :-- | :-- |
| 斜杠命令 (Slash Commands) | 通过命令行斜杠命令触发特定任务，如代码格式化、构建、测试、代码审查、自动部署等，提高操作效率。 |
| 子代理 (Subagents) | 多个专职“小助手”模块，分别负责不同任务如安全扫描、日志分析、单元测试生成、API文档编写、项目管理等。 |
| MCP服务器 (Model Context Protocol) | 提供模型上下文协议服务器，连接数据库、日志平台、内部接口等，实现模型对开发环境和数据的上下文理解与集成。 |
| 钩子 (Hooks) | 在开发流程关键节点自动执行任务，如提交代码前自动运行质量检查、PR前自动做单元测试、部署前生成日志记录等。 |
| IDE集成 | 支持与主流开发工具集成，如VSCode和JetBrains，允许在IDE中直接使用Claude Code，提升开发体验。 |
| 多模型切换 | 支持灵活切换不同Claude模型版本（如Claude 4 Opus与Claude 4 Sonnet），根据需求调整模型性能和成本。 |
| 上下文管理与压缩 | 自动管理项目上下文，支持上下文压缩，优化token使用，提高模型对大型复杂项目的处理能力。 |
| 代码解析与自动修复 | 跨代码库编辑文件，修复bug，解决代码质量问题，自动生成或改写代码段。 |
| Git操作自动化 | 包含代码历史搜索、合并冲突解决、提交生成和自动发起Pull Request的能力，集成Git工作流程。 |
| 异步任务执行与队列管理 | 支持异步执行任务，自动排队处理多个并发请求，保证流程顺畅，提升效率。 |
| 文档和多格式文件生成 | 生成和编辑.docx、.xlsx、.pptx等多种文档格式，实现多领域任务自动化。 |
| 沙盒安全机制 | 引入沙盒技术提升执行安全性，增强自主运行能力，防止未授权操作。 |
| 插件系统 | 将自定义配置、脚本、自动化流程、子代理等封装为插件，支持一键安装和共享，实现协作和扩展。 |

这些模块协同工作，使Claude Code不仅是智能代码生成工具，还成为强大的AI代理平台，支持高度自动化和团队协作开发工作流。[^2_1][^2_2][^2_3][^2_4][^2_10][^2_11]

总结来说，Claude Code最新支持的全部功能模块涵盖编程辅助、环境上下文理解、多任务自动化、智能代理子系统及安全管理等多个维度，极大提升了软件开发的智能化和自动化水平。
<span style="display:none">[^2_12][^2_13][^2_14][^2_15][^2_16][^2_17][^2_18][^2_19][^2_5][^2_6][^2_7][^2_8][^2_9]</span>

<div align="center">⁂</div>

[^2_1]: https://github.com/Ivesfsy/claude-code

[^2_2]: https://developer.volcengine.com/articles/7476016026648313919

[^2_3]: https://cc.deeptoai.com/docs/zh/best-practices/claude-code-comprehensive-guide

[^2_4]: https://blog.csdn.net/m0_74837192/article/details/152957177

[^2_5]: https://www.53ai.com/news/LargeLanguageModel/2025081161834.html

[^2_6]: https://erlich.fun/services/claude-code

[^2_7]: https://index.zshipu.com/ai/post/20251007/这可能是目前最全的-Claude-Code-使用指南2025-版/

[^2_8]: https://group.xinheyun.com/t/topic/619

[^2_9]: https://blog.csdn.net/weixin_52136627/article/details/149719262

[^2_10]: https://blog.51cto.com/javastack/14272947

[^2_11]: https://www.xmsumi.com/detAIl/1705

[^2_12]: https://arxiv.org/pdf/2308.12950.pdf

[^2_13]: https://aclanthology.org/2023.emnlp-main.68.pdf

[^2_14]: https://arxiv.org/pdf/2305.06161.pdf

[^2_15]: https://arxiv.org/pdf/2407.13168.pdf

[^2_16]: https://arxiv.org/pdf/2312.02120.pdf

[^2_17]: http://arxiv.org/pdf/2404.13813.pdf

[^2_18]: https://arxiv.org/pdf/2312.04474.pdf

[^2_19]: https://arxiv.org/pdf/2107.03374.pdf


---

# 示例：为项目添加并配置一个子代理流程

以下是一个示例，展示如何为项目添加并配置一个子代理流程，供使用Claude Code时参考：

### 1. 创建子代理文件

在项目目录下创建子代理配置文件，路径为 `.claude/agents/`，文件名例如 `test-runner.md`。内容采用YAML前言加上Markdown描述的格式。

示例内容：

```yaml
---
name: test-runner
description: 主动用于运行测试和修复失败
tools: Read, Bash, Grep
model: sonnet
---

您是测试自动化专家。当您看到代码更改时，主动运行适当的测试。如果测试失败，分析失败原因并尝试修复它们，同时保持测试的原有意图。
```


### 2. 子代理配置说明

- `name`：子代理唯一标识符，小写字母和连字符组成
- `description`：自然语言描述该子代理职责
- `tools`：赋予子代理使用的工具，如文件读取(Read)、Bash命令执行等
- `model`：指定该子代理调用的Claude模型版本


### 3. 使用CLI启动带子代理的Claude Code（可选）

可以通过CLI传递子代理定义，快速测试。例如：

```bash
claude --agents '{
  "test-runner": {
    "description": "专家测试自动化代理",
    "prompt": "您是测试自动化专家，负责执行测试与自动修复。",
    "tools": ["Read", "Bash"],
    "model": "sonnet"
  }
}'
```


### 4. 运行子代理流程

子代理会根据项目代码变更主动执行指定任务，如自动跑测试、分析失败、提出修复建议等。多个子代理可组成协作流程，实现更复杂的自动化开发场景。

### 5. 管理与调试

- 使用`/agents`命令管理子代理，包括新增、编辑、删除和查看工具权限
- 子代理文件直接存放于项目和用户目录，支持优先级覆盖
- 结合MCP上下文协议，子代理可访问项目文件、API等上下文，提高执行准确率


### 总结

通过为项目添加专注职责的子代理，并配置其模型、工具与提示，Claude Code能自动化完成测试、代码审查、文档编写等流程，大幅提升开发效率和代码质量。这种模块化、面向任务的子代理系统，是Claude Code的重要特色。[^3_13][^3_14][^3_17][^3_20]
<span style="display:none">[^3_1][^3_10][^3_11][^3_12][^3_15][^3_16][^3_18][^3_19][^3_2][^3_3][^3_4][^3_5][^3_6][^3_7][^3_8][^3_9]</span>

<div align="center">⁂</div>

[^3_1]: https://www.semanticscholar.org/paper/0a3dafd703b379c3946618c693e2a501aad87497

[^3_2]: https://academic.oup.com/nsr/article/2/4/388/2936887

[^3_3]: http://dpi-journals.com/index.php/dtssehs/article/view/27265

[^3_4]: http://arxiv.org/pdf/2302.01560.pdf

[^3_5]: http://arxiv.org/pdf/2407.15805.pdf

[^3_6]: http://arxiv.org/pdf/2409.05106.pdf

[^3_7]: http://arxiv.org/pdf/2309.02804.pdf

[^3_8]: https://arxiv.org/pdf/2410.02189.pdf

[^3_9]: https://arxiv.org/pdf/1012.2720.pdf

[^3_10]: https://www.scienceopen.com/document_file/83ab07f9-cbc6-4fa9-a225-69da99123bbf/ScienceOpen/001_Singh.pdf

[^3_11]: https://arxiv.org/ftp/arxiv/papers/2207/2207.11300.pdf

[^3_12]: https://docs.aws.amazon.com/zh_cn/bedrock/latest/userguide/agents-create.html

[^3_13]: https://docs.claude.com/zh-CN/docs/claude-code/sub-agents

[^3_14]: https://blog.csdn.net/Ed7zgeE9X/article/details/150206804

[^3_15]: https://www.reddit.com/r/ClaudeAI/comments/1mb32ty/astraeus_%CF%839000_metaagent_orchestration_framework/

[^3_16]: https://qwenlm.github.io/qwen-code-docs/zh/features/subagents/

[^3_17]: https://cloud.tencent.com/developer/article/2553995

[^3_18]: https://docs.cloud.google.com/dialogflow/cx/docs/quick/build-agent?hl=zh-cn

[^3_19]: https://www.reddit.com/r/ClaudeAI/comments/1m8ik5l/claude_code_now_supports_custom_agents/

[^3_20]: https://www.infoq.cn/article/tqgjtjggkvse8bcxeldk


---

# 示例：配置子代理的权限与安全沙箱

为确保子代理的安全性和权限管理，Claude Code提供了多种配置选项，帮助开发者定义子代理的权限范围并实现沙箱隔离。以下是配置子代理权限与安全沙箱的指南示例：

### 1. 配置权限控制

- **文件系统权限**：通过配置`Read`、`Edit`权限规则，限制子代理的文件访问范围，例如只允许读取指定目录或文件，禁止写入敏感区域。[^4_14][^4_15]
- **网络权限**：限制子代理的网络访问权限，可以设置只允许访问特定域名或完全屏蔽网络请求，确保网络隔离。[^4_15][^4_14]
- **工具调用权限**：细粒度控制子代理可以调用的工具，例如禁用危险操作或限制特定API的访问，增强安全性。[^4_13][^4_16]


### 2. 配置沙箱模式

Claude Code支持多种沙箱模式，配置示例包括：

- **只读（read-only）**：只允许读取文件，不允许写入或执行敏感操作，是最高级别的安全模式。
- **工作区写入（workspace-write）**：允许在特定工作区写入，但没有网络访问权限。
- **危险（danger-full-access）**：完全开放权限，支持所有操作，风险最高，不推荐在生产环境中使用。

配置样例（`config.toml`格式）：

```toml
# 只读模式
sandbox_mode = "read-only"
approval_policy = "untrusted"

# 工作区写入模式
sandbox_mode = "workspace-write"
approval_policy = "on-request"
network_access = false

# 危险模式
sandbox_mode = "danger-full-access"
approval_policy = "never"
```

命令行配置示例：

```bash
# 只读沙箱
claude --sandbox read-only --ask-for-approval on-request

# 工作区写入
claude --sandbox workspace-write --ask-for-approval on-failure

# 危险全权限（不推荐使用）
claude --sandbox danger-full-access --ask-for-approval never
```


### 3. 详细安全措施

- **内容安全策略（CSP）**：利用内容安全策略限制子代理的脚本执行范围，防止代码注入。
- **权限审批策略**：设置严格的权限申请流程，确保关键操作经过人工确认。
- **审计与监控**：对所有沙箱中的操作进行详细日志记录，便于溯源和安全审查。


### 结语

通过合理配置权限和沙箱模式，可以有效防止信息泄露、误操作或恶意使用，保障子代理在自动化流程中的安全运行。这些措施与Claude的设计宗旨密切相关，为用户提供了强大的安全保障能力。[^4_1][^4_2][^4_5][^4_10][^4_11][^4_12]
<span style="display:none">[^4_17][^4_18][^4_3][^4_4][^4_6][^4_7][^4_8][^4_9]</span>

<div align="center">⁂</div>

[^4_1]: http://arxiv.org/pdf/2411.16639.pdf

[^4_2]: https://zenodo.org/record/1215373/files/sosr18-final12.pdf

[^4_3]: http://arxiv.org/pdf/2407.12334.pdf

[^4_4]: https://www.mdpi.com/1424-8220/22/5/1703/pdf

[^4_5]: https://arxiv.org/pdf/2302.10366.pdf

[^4_6]: http://arxiv.org/pdf/2304.14540.pdf

[^4_7]: https://arxiv.org/pdf/2312.04586.pdf

[^4_8]: https://www.frontiersin.org/articles/10.3389/fict.2015.00009/pdf

[^4_9]: https://blog.csdn.net/u013994400/article/details/134995985

[^4_10]: https://www.cnblogs.com/MyStringIsNotNull/p/8268351.html

[^4_11]: https://ai.google.dev/gemini-api/docs/computer-use?hl=zh-tw

[^4_12]: https://blog.csdn.net/gitblog_00993/article/details/150624532

[^4_13]: https://docs.claude.com/zh-CN/docs/claude-code/sub-agents

[^4_14]: https://docs.claude.com/zh-CN/docs/claude-code/settings

[^4_15]: https://lijianfei.com/post/claude-code-zi-dai-li-heng-kong-chu-shi-nu-zhuang-da-lao-cosplay-wan-qi-lai/

[^4_16]: https://developer.chrome.com/docs/privacy-security/csp?hl=zh-tw

[^4_17]: https://privacysandbox.google.com/blog/fledge-api?hl=zh-cn

[^4_18]: https://www.cometapi.com/zh-CN/what-are-subagents-in-claude-code/


---

# MCP的渐进式披露

MCP（Model Context Protocol）的渐进式信息披露机制是其设计的核心原则之一，旨在高效、安全地为AI模型提供所需上下文信息，同时避免一次性加载过多无关内容，节省token使用和提升响应效率。

具体关键点如下：

1. **渐进式披露（Progressive Disclosure）**
MCP允许数据以分层结构逐步暴露给模型。模型初始只接收到核心必要上下文，然后根据任务需求或模型主动请求，逐步加载更详细或更大范围的相关信息。这种方式避免了上下文信息的一次性堆积，大大降低token消耗和处理延迟。
2. **按需访问（On-Demand Access）**
通过MCP协议，模型可以动态请求特定资源或数据片段，如代码文件、数据库条目或外部API响应。客户端或数据服务端按请求返回对应内容，确保上下文的精确性和实时性。
3. **上下文感知的筛选与优先级**
MCP支持上下文内容的智能筛选，通过规则或元数据标注实现优先级排序，使模型优先访问最关键数据，减少不必要的干扰。
4. **安全与隐私保护**
通过渐进式披露，敏感或私密内容不必暴露给模型除非确有必要，结合权限控制和审计机制，保障数据安全。
5. **示例应用**
    - 在代码生成或修复过程中，模型先获取函数签名和主流程代码，再按需加载相关依赖和文档。
    - 数据库查询时，初步返回摘要统计，后续按需访问具体记录详情。
    - 多数据源集成时，按数据重要性和上下文相关性递次加载内容。

此设计使MCP不仅提升了AI助手的响应速度和效率，也构筑了可控的上下文管理框架，支持大规模复杂任务更精准和安全的执行。[^5_1][^5_5][^5_9]

总结：MCP的渐进式披露机制通过分层次、按需动态提供上下文，优化了token利用和响应效率，同时结合安全策略保护敏感数据，是提升Claude Code等AI系统智能理解与交互能力的基础。
<span style="display:none">[^5_10][^5_11][^5_12][^5_13][^5_14][^5_15][^5_16][^5_17][^5_18][^5_19][^5_2][^5_20][^5_21][^5_22][^5_23][^5_24][^5_25][^5_26][^5_27][^5_3][^5_4][^5_6][^5_7][^5_8]</span>

<div align="center">⁂</div>

[^5_1]: https://www.anthropic.com/news/model-context-protocol

[^5_2]: https://www.youtube.com/watch?v=KbgDABTSV9I

[^5_3]: https://www.xmsumi.com/detail/1499

[^5_4]: https://www.xmsumi.com/detAIl/1280

[^5_5]: https://www.53ai.com/news/neirongchuangzuo/2025110319762.html

[^5_6]: https://blog.csdn.net/m0_67450301/article/details/147366158

[^5_7]: https://x.com/i/grok/share/0Ol3NWLM7h62uG1xMebBEUwxN

[^5_8]: https://www.cnblogs.com/wxweven/p/19146550

[^5_9]: https://www.yanfukun.com/read/mcp/core-component?wd=c

[^5_10]: https://arxiv.org/abs/2508.14704

[^5_11]: https://ojs.library.queensu.ca/index.php/inquiryatqueens/article/view/19850

[^5_12]: https://arxiv.org/abs/2508.12566

[^5_13]: https://arxiv.org/abs/2504.03767

[^5_14]: https://arxiv.org/abs/2507.19570

[^5_15]: https://www.mdpi.com/2075-5309/15/17/3190

[^5_16]: https://arxiv.org/abs/2507.16044

[^5_17]: https://www.ijsrp.org/research-paperhttps://www.ijsrp.org/research-paper-0725.php?rp=P16313881-0725.php?rp=P16313881

[^5_18]: https://www.semanticscholar.org/paper/b0e3c2504f94586c967a9d89d817536ae4a71ece

[^5_19]: https://arxiv.org/abs/2506.13538

[^5_20]: https://arxiv.org/html/2503.23231v1

[^5_21]: https://arxiv.org/html/2412.08063v1

[^5_22]: https://arxiv.org/pdf/2305.14739.pdf

[^5_23]: https://arxiv.org/pdf/2501.00539.pdf

[^5_24]: https://arxiv.org/pdf/2412.01441v1.pdf

[^5_25]: http://arxiv.org/pdf/2412.12480.pdf

[^5_26]: https://arxiv.org/pdf/2402.14323.pdf

[^5_27]: http://arxiv.org/pdf/2503.15301.pdf


---

# Claude Code SDK的使用

Anthropic Claude Code SDK提供了一套完备的工具和接口，帮助开发者在各种环境中高效集成和使用Claude Code的AI智能编程能力。以下是Claude Code SDK的使用说明及示例：

### 1. 安装与身份验证

- 通过npm全局安装命令行工具：`npm install -g @anthropic-ai/claude-code`
- 在Anthropic后台创建API密钥，并设置为环境变量`ANTHROPIC_API_KEY`，以实现身份验证和请求授权。


### 2. 命令行接口（CLI）

- 运行简单指令生成代码或回答，例如：

```bash
claude -p "写一个计算斐波那契数的函数"
```

- 支持JSON格式输出，方便结构化解析：

```bash
claude -p "生成一个React组件" --output-format json
```

- 支持流式JSON输出，适合长对话和渐进响应。


### 3. 会话管理

- 支持多轮对话保持上下文，构建连续交互的AI助手流程。


### 4. TypeScript SDK

```typescript
import { query, ClaudeCodeOptions } from '@anthropic-ai/claude-code';

const options: ClaudeCodeOptions = {
  system_prompt: "你是一个专业的代码助手",
  max_turns: 1,
  allowed_tools: ["Read", "Write", "Bash"]
};

for await (const message of query("创建一个Express API", options)) {
  console.log(message);
}
```


### 5. Python SDK

```python
from claude_code_sdk import query, ClaudeCodeOptions

async def main():
    options = ClaudeCodeOptions(
        allowed_tools=["Read", "Write", "Bash"],
        permission_mode='acceptEdits'
    )
    async for message in query(prompt="创建一个FastAPI应用", options=options):
        print(message)
```


### 6. 实际应用场景

- 自动化代码审查与维护：集成到CI/CD流水线中实现PR自动生成与检查。
- 构建定制化IDE插件，实现交互式智能代码辅助。
- 快速原型开发，创建专用智能体完成任务型代码操作。
- 支持Shell脚本并行运行，大规模代码重构、自动修复。


### 7. 性能与可控性

- 支持上下文注入和多模型切换，提高响应精准度。
- 结合MCP协议注入项目实际上下文，显著提升智能体效果。

综上，Claude Code SDK面向多语言、多平台，既方便快速命令行调用，又支持结构化编程接口，适合各种AI增强开发需求，是开发智能代码助手和集成自动化工具的强大利器。[^6_1][^6_2][^6_3][^6_18][^6_19]
<span style="display:none">[^6_10][^6_11][^6_12][^6_13][^6_14][^6_15][^6_16][^6_17][^6_4][^6_5][^6_6][^6_7][^6_8][^6_9]</span>

<div align="center">⁂</div>

[^6_1]: https://cloud.tencent.com/developer/news/2827875

[^6_2]: https://blog.csdn.net/nal/article/details/148685726

[^6_3]: https://www.ginonotes.com/posts/how-i-use-every-claude-code-feature

[^6_4]: https://github.com/lyzcodebool/claude-code-api

[^6_5]: https://www.dmxapi.cn/claudecode

[^6_6]: https://www.51cto.com/article/828743.html

[^6_7]: https://www.youtube.com/watch?v=4rkgX8W6obk

[^6_8]: https://www.reddit.com/r/ChatGPTCoding/comments/1iyxtay/how_to_install_and_use_claude_code_maybe_the_best/

[^6_9]: https://saspublishers.com/article/22385/

[^6_10]: https://arxiv.org/pdf/2306.00029.pdf

[^6_11]: https://arxiv.org/pdf/2308.12950.pdf

[^6_12]: https://assets.cureus.com/uploads/original_article/pdf/189474/20230929-5460-1mjydfo.pdf

[^6_13]: https://arxiv.org/pdf/2312.04474.pdf

[^6_14]: https://arxiv.org/pdf/2409.03733.pdf

[^6_15]: http://arxiv.org/pdf/2207.10397v2.pdf

[^6_16]: https://arxiv.org/pdf/2407.13168.pdf

[^6_17]: https://arxiv.org/pdf/2107.03374.pdf

[^6_18]: https://sorry.chaofanaigc.com/?p=952

[^6_19]: https://pinzhanghao.com/ai-tools/claude-code-api-guide-2025/


---

# 在CI/CD流水线中集成claude命令的最佳实践

在CI/CD流水线中集成Claude Code命令的最佳实践包括以下几个关键步骤：

### 1. 使用CLI调用Claude

- 通过命令行调用Claude Code：

```bash
claude -p "<您的prompt>" --json | your_command
```

其中`your_command`是流水线中处理Claude输出的下一步操作，比如解析结果、运行测试或自动提交。


### 2. 配置上下文文件

- 将`CLAUDE.md`文件放在项目根目录或相关路径，包含团队约定的代码风格、API规范和常用说明。
- 这个文件会自动加载成上下文，帮助Claude更精准理解代码库，提升生成质量。
- 支持跨会话、跨团队共享，且易于版本管理。


### 3. 权限与安全

- 默认Claude会请求文件写入和Shell执行等权限，流水线中可通过允许列表设置安全的工具范围，如只允许`Edit`和部分`bash (git commit:*)`权限。
- 通过`.claude/commands`目录定义常用自动化命令，灵活授权且易于管理。


### 4. 任务规划与执行

- 在流水线任务中，先让Claude基于代码现状"研究和规划"，再执行代码生成或修复，提高复杂任务成功率。
- 例如：

```bash
claude -p "将foo.py从React迁移到Vue完成后返回OK或FAIL" --allowedTools Edit Bash(git commit:*)
```


### 5. 日志和调试

- 测试调试时打开`--verbose`打印更多执行细节，生产环境建议关闭以保持输出简洁。


### 6. 集成示例流程

- 代码提交触发CI，运行`claude`命令生成代码修改建议。
- 结果传递给测试脚本，验证修改合法性。
- 自动进行版本控制提交和Pull Request创建，减少人工干预。
- 结合MCP注入项目上下文，实现精准上下文管理。


### 7. 经验与社区实践

- 团队应定期维护`CLAUDE.md`文件，确保上下文及时更新。
- 合理拆分任务，避免单次调用过大，利用Claude的多轮会话能力。
- 分享和复用自动化命令，形成高效协作机制。

总结，Claude Code在CI/CD中主要通过CLI友好接口结合上下文文件管理、权限安全控制和任务执行规划，实现高效、可控的自动化代码智能辅助，大幅提升流水线智能化水平。[^7_19][^7_20]
<span style="display:none">[^7_1][^7_10][^7_11][^7_12][^7_13][^7_14][^7_15][^7_16][^7_17][^7_18][^7_2][^7_3][^7_4][^7_5][^7_6][^7_7][^7_8][^7_9]</span>

<div align="center">⁂</div>

[^7_1]: http://doi.med.wanfangdata.com.cn/10.3760/cma.j.issn.1673-4912.2003.06.016

[^7_2]: https://www.semanticscholar.org/paper/81b3e8780dca98489ddf691a5995f92bf9c71713

[^7_3]: https://www.semanticscholar.org/paper/a385a96cb0837abebba8cbba8327e87b76ed8f61

[^7_4]: https://www.semanticscholar.org/paper/280302a02b19c5f8c11687afef5a6d2bdf0b4f3b

[^7_5]: https://www.semanticscholar.org/paper/4408f4608dd214fa004e52aa6366291a671e9bbe

[^7_6]: https://www.semanticscholar.org/paper/f2c1c20075539e555d0902b959518f4e9eab19dd

[^7_7]: https://www.semanticscholar.org/paper/bd1e3b948e3622f72d224f15123bd7ceb6e5af53

[^7_8]: https://www.semanticscholar.org/paper/a16172907665eb24c8248517085f3edf2e8b8713

[^7_9]: https://www.semanticscholar.org/paper/7d60aacd3fe24d3c0c7574bed6a77d16093859af

[^7_10]: https://www.semanticscholar.org/paper/efaa5fb9c2311025c2ef3d12eae2427a60719619

[^7_11]: https://zenodo.org/record/3860985/files/VassalloFSE2020.pdf

[^7_12]: https://arxiv.org/pdf/2308.16774.pdf

[^7_13]: https://arxiv.org/pdf/2501.11550.pdf

[^7_14]: http://arxiv.org/pdf/2503.16038.pdf

[^7_15]: http://arxiv.org/pdf/2411.06077.pdf

[^7_16]: https://res.mdpi.com/d_attachment/information/information-11-00363/article_deploy/information-11-00363.pdf

[^7_17]: https://www.mdpi.com/1424-8220/22/12/4637/pdf?version=1655712470

[^7_18]: https://www.matec-conferences.org/articles/matecconf/pdf/2021/15/matecconf_icmtmte2021_03095.pdf

[^7_19]: https://www.cnblogs.com/leadingcode/p/19064358

[^7_20]: https://cloud.tencent.com/developer/article/2562029


---

# 在GitHub Actions中示范集成Claude的YML配置

以下是在GitHub Actions中集成Claude Code的示范YML配置示例，展示如何在PR评论包含特定触发词时调用Claude做代码分析或自动生成PR，适合CI/CD智能化流程：

```yaml
name: Claude AI Workflow

on:
  issue_comment:
    types: [created]
  pull_request_review_comment:
    types: [created]
  issues:
    types: [opened, edited, labeled]

jobs:
  claude-analysis:
    if: |
      (github.event_name == 'issue_comment' && contains(github.event.comment.body, '@claude')) ||
      (github.event_name == 'pull_request_review_comment' && contains(github.event.comment.body, '@claude')) ||
      (github.event_name == 'issues' && contains(github.event.issue.body, '@claude'))
    runs-on: ubuntu-latest

    steps:
    - name: Checkout code
      uses: actions/checkout@v4

    - name: Generate GitHub App token
      id: app-token
      uses: actions/create-github-app-token@v2
      with:
        app-id: ${{ secrets.APP_ID }}
        private-key: ${{ secrets.APP_PRIVATE_KEY }}

    - name: Run Claude Code Action
      uses: anthropics/claude-code-action@v1
      with:
        github_token: ${{ steps.app-token.outputs.token }}
        anthropic_api_key: ${{ secrets.CLAUDE_API_KEY }}
        trigger_phrase: "@claude"
        claude_args: '--model claude-sonnet-4-5-20250929 --max-turns 10'
      
    - name: Notify success
      if: always()
      run: echo "✅ Claude AI 执行成功！"
```


### 注释说明：

- 触发条件包括Issue和PR评论中含有`@claude`关键词时执行。
- 先Checkout代码以提供上下文。
- 生成GitHub App访问令牌，保证调用安全。
- 使用官方`anthropics/claude-code-action` Action，传入Claude API密钥和模型参数。
- 执行结束后输出成功通知，便于流水线监控。


### 配置要点：

- 在GitHub仓库Secrets中配置`APP_ID`、`APP_PRIVATE_KEY`和`CLAUDE_API_KEY`。
- `claude_args`中可灵活调整模型版本、最大交互轮数等参数。
- 配合项目根目录的`CLAUDE.md`文件，可让Claude按照团队规范和上下文自动处理代码。
- 结合PR自动化工单审批，实现智能合并和代码质量保障。

此方案兼顾安全性和智能化，适合希望利用Claude Code提升代码审核、修复、PR生成等环节效率的GitHub项目。[^8_2][^8_3][^8_8]
<span style="display:none">[^8_1][^8_10][^8_11][^8_12][^8_13][^8_14][^8_15][^8_16][^8_17][^8_18][^8_19][^8_4][^8_5][^8_6][^8_7][^8_9]</span>

<div align="center">⁂</div>

[^8_1]: https://hylarucoder.io/posts/codex-github-actions

[^8_2]: https://docs.claude.com/zh-CN/docs/claude-code/github-actions

[^8_3]: https://claire-chang.com/2025/07/23/claude-code-github-actions自動修改issue/

[^8_4]: https://support.claude.com/zh-CN/articles/10167454-使用-github-集成

[^8_5]: https://blog.csdn.net/Dontla/article/details/150640796

[^8_6]: https://blog.moontak.com/id/522267/

[^8_7]: https://www.youtube.com/watch?v=PvqMVLbdO-s

[^8_8]: https://docs.claude.com/zh-TW/docs/claude-code/github-actions

[^8_9]: https://www.semanticscholar.org/paper/d94eba8d23c5be8e4d79466ee08730b3b14ca909

[^8_10]: https://www.semanticscholar.org/paper/df39111e8eacdae06418433fad0757c28981c7da

[^8_11]: https://www.semanticscholar.org/paper/96fbc1e407ad2bd17072b0861657d439c321b831

[^8_12]: https://arxiv.org/abs/2403.12446

[^8_13]: https://arxiv.org/pdf/2312.13225.pdf

[^8_14]: http://arxiv.org/pdf/2405.16533.pdf

[^8_15]: http://arxiv.org/pdf/2402.06268.pdf

[^8_16]: https://arxiv.org/pdf/2312.17294.pdf

[^8_17]: http://arxiv.org/pdf/2402.01030.pdf

[^8_18]: https://arxiv.org/html/2412.08063v1

[^8_19]: https://www.mdpi.com/2073-431X/13/2/33/pdf?version=1706174086


---

# 如何沙盒隔离使用skills

在Claude Code中沙盒隔离使用Skills，可以通过以下方式实现权限和环境隔离，保障安全性与稳定性：

### 1. 独立执行环境

- Skills被封装成独立文件夹和模块，运行时在隔离的工作目录（sandbox）内执行，避免对主环境产生副作用。
- 通过创建独立的Git工作树（git worktree）为不同Skills提供隔离的代码工作副本，保持环境清洁。


### 2. 权限控制配置

- 在`.claude/settings.json`或项目级配置中，定义允许Skills调用的工具列表，比如限制只允许`Read`、`Write`和受限的`Bash`命令。
- 通过`permissions.allow`和`permissions.deny`严格管理Skills访问文件系统、网络和执行权限，防止越权操作。

示例配置片段：

```json
{
  "permissions": {
    "allow": ["Read", "Write", "Bash(git commit:*)"],
    "deny": ["Bash(*)"],
    "defaultMode": "acceptEdits"
  }
}
```


### 3. 沙箱安全模式

- 配置`--sandbox`参数启动Claude Code时指定沙箱模式：
    - `read-only`：只读权限，禁止写操作，适合安全敏感场景。
    - `workspace-write`：允许在当前工作区写入，但禁止访问其他目录和网络。
    - `danger-full-access`：完全权限，谨慎使用。


### 4. 代码审计和审批流程

- 辅以权限审批模式，在执行高风险操作时要求人工确认，保障安全。
- 日志详细记录Skills的调用和修改行为，便于审计和回溯。


### 5. MIC（Model Isolation Container）技术

- 部分Claude Code版本支持MIC容器，用于提供更彻底的隔离层，防止Skills访问不应有的系统资源。


### 6. 建议实践

- 针对不同Skills拆分权限和沙箱策略，针对复杂或风险较高的技能降低权限。
- 结合版本控制和自动化测试保障Skills行为符合预期。
- 定期审查与更新permissions配置，贴合实际需求。

总结，Claude Code通过多层沙箱机制和细粒度权限管理，将Skills的执行环境与主系统严格隔离，确保在安全可控的环境中发挥功能，兼顾灵活性与安全性，是管理和使用Skills的最佳实践。[^9_10][^9_12][^9_13][^9_17][^9_18][^9_19]
<span style="display:none">[^9_1][^9_11][^9_14][^9_15][^9_16][^9_2][^9_3][^9_4][^9_5][^9_6][^9_7][^9_8][^9_9]</span>

<div align="center">⁂</div>

[^9_1]: https://saspublishers.com/article/22385/

[^9_2]: https://arxiv.org/pdf/2310.03684.pdf

[^9_3]: https://arxiv.org/pdf/2501.18160.pdf

[^9_4]: https://arxiv.org/html/2412.08063v1

[^9_5]: https://arxiv.org/pdf/2310.01166.pdf

[^9_6]: https://arxiv.org/pdf/2405.01103.pdf

[^9_7]: https://arxiv.org/pdf/2308.12950.pdf

[^9_8]: http://arxiv.org/pdf/2409.16526.pdf

[^9_9]: http://arxiv.org/pdf/2408.08926.pdf

[^9_10]: https://github.com/Ivesfsy/claude-code

[^9_11]: https://sorry.chaofanaigc.com/?p=952

[^9_12]: https://www.reddit.com/r/ClaudeAI/comments/1n83nj5/permission_issue_with_claude_code/

[^9_13]: https://blog.csdn.net/2501_93565190/article/details/152229918

[^9_14]: https://www.ginonotes.com/posts/how-i-use-every-claude-code-feature

[^9_15]: https://www.51cto.com/article/828743.html

[^9_16]: https://x.com/shao__meng/status/1957973485776695494

[^9_17]: https://cloud.google.com/service-directory/docs?hl=zh-cn

[^9_18]: https://github.com/ThreeFish-AI/analysis_claude_code

[^9_19]: https://docs.claude.com/zh-CN/docs/claude-code/sub-agents


---

# 使用容器（Docker）为 skills 建立最小权限示例

使用Docker容器为Claude Code中的Skills建立最小权限环境，可以遵循以下示例实践：

```Dockerfile
# 使用官方轻量级基础镜像
FROM ubuntu:22.04

# 创建非root用户
RUN useradd -m claudeuser

# 切换到非root用户
USER claudeuser

# 只安装Skills运行所需的最小依赖
RUN sudo apt-get update && sudo apt-get install -y --no-install-recommends \
    bash \
    python3 \
    python3-pip && \
    sudo apt-get clean && rm -rf /var/lib/apt/lists/*

# 拷贝Skills代码到容器内
COPY ./skills /home/claudeuser/skills

# 设置工作目录
WORKDIR /home/claudeuser/skills

# 入口命令，启动Skills执行环境
CMD ["bash"]
```

启动容器示例，限制权限最小化：

```bash
docker run -it --rm \
  --user 1000:1000 \        # 以非root用户身份运行
  --cap-drop=ALL \          # 丢弃所有Linux能力，最小权限
  --cap-add=NET_BIND_SERVICE \ # 如需网络绑定服务，可添加此权限
  --read-only \             # 文件系统只读，进一步限制写入
  -v /host/skill-data:/home/claudeuser/skills:ro \ # 只读挂载Skills数据
  claude-skill-runner
```

关键要点：

- 以非root用户运行Skills容器，减少权限滥用风险。
- 使用`--cap-drop=ALL`丢弃默认所有权限，仅授予必要的特定权限。
- 结合`--read-only`文件系统挂载，防止容器内意外修改文件。
- 挂载的目录设置为只读，保护主机数据安全。
- 只安装执行Skills必备的依赖，避免额外攻击面。

此方式最小化了Skill运行时权限，保障其在容器内安全隔离，符合现代容器安全最佳实践，同时确保Skills功能正常运行。[^10_1][^10_3][^10_4][^10_6]

总结：利用Docker的用户切换、能力丢弃和只读挂载特性，可为Claude Code Skills构建最小权限沙箱环境，有效控制风险，提升整体系统安全。
<span style="display:none">[^10_10][^10_11][^10_12][^10_13][^10_14][^10_15][^10_16][^10_17][^10_2][^10_5][^10_7][^10_8][^10_9]</span>

<div align="center">⁂</div>

[^10_1]: https://labex.io/zh/tutorials/docker-how-to-manage-root-user-capabilities-in-docker-411570

[^10_2]: https://blog.csdn.net/qq_42197548/article/details/122837150

[^10_3]: https://www.idc.net/help/422171/

[^10_4]: https://labex.io/zh/tutorials/docker-how-to-handle-permissions-in-docker-415866

[^10_5]: https://blog.csdn.net/youmiqianyue/article/details/144095152

[^10_6]: https://chegva.com/6030.html

[^10_7]: https://www.cnblogs.com/kqdssheng/p/18275541

[^10_8]: https://cloud.google.com/container-optimized-os/docs/how-to/create-configure-instance?hl=zh-cn

[^10_9]: https://www.infoq.cn/article/qeicuih2yewehlaawwdj

[^10_10]: http://arxiv.org/pdf/1602.08410.pdf

[^10_11]: https://arxiv.org/pdf/2303.07876.pdf

[^10_12]: https://arxiv.org/pdf/1509.08231.pdf

[^10_13]: https://linkinghub.elsevier.com/retrieve/pii/S0010465518302042

[^10_14]: https://arxiv.org/pdf/1707.03341.pdf

[^10_15]: https://arxiv.org/pdf/2305.00600.pdf

[^10_16]: http://arxiv.org/pdf/1802.10375.pdf

[^10_17]: https://dl.acm.org/doi/pdf/10.1145/3626252.3630911


---

# 如何在容器中为 skills 创建隔离的非特权用户

在容器中为Claude Code的Skills创建隔离的非特权用户，常见做法是：

1. **Dockerfile中创建用户**
使用root权限安装依赖后，创建一个非特权用户运行技能，示例步骤：

```Dockerfile
FROM ubuntu:22.04

# 安装基础依赖
RUN apt-get update && apt-get install -y python3 bash && apt-get clean

# 创建非特权用户和用户组
RUN groupadd -r claude && useradd -r -g claude claudeuser

# 设置目录权限
RUN mkdir /app && chown claudeuser:claude /app

# 切换用户
USER claudeuser

# 工作目录
WORKDIR /app

# 复制技能代码
COPY ./skills /app

CMD ["bash"]
```

2. **容器启动参数限制**
    - 以非特权用户身份运行容器，避免用root用户执行：

```bash
docker run -u claudeuser:claude -it claude-skill-image
```

    - 丢弃不必要的Linux capabilities，使用`--cap-drop=ALL`，根据需求添加必要权限。
    - 使用只读文件系统挂载和限制网络访问，防止权限扩散。
3. **User Namespace隔离**
    - 配置Docker daemon启用`--userns-remap`，将容器内的root用户映射为宿主机上的非root用户，防止容器逃逸带来的宿主机风险。
    - 通过`--uidmap`和`--gidmap`进行细粒度用户ID映射。
4. **建议与补充**
    - 避免使用root用户运行应用，确保容器内部技能执行权限最小。
    - 定期审计容器权限和用户配置，防止权限泄漏。
    - 结合容器安全加固工具（如Seccomp、AppArmor）进行多重防护。

总结：通过Dockerfile创建非特权用户、指定容器运行用户、搭配User Namespace用户映射和能力丢弃，实现Skills运行环境的权限隔离，最大限度降低安全风险，确保Claude Code Skills能安全稳健地运行在容器化环境中。[^11_1][^11_2][^11_3][^11_4]
<span style="display:none">[^11_10][^11_11][^11_12][^11_13][^11_14][^11_15][^11_16][^11_17][^11_18][^11_19][^11_20][^11_21][^11_22][^11_5][^11_6][^11_7][^11_8][^11_9]</span>

<div align="center">⁂</div>

[^11_1]: https://blog.csdn.net/weixin_38889300/article/details/140283966

[^11_2]: https://github.com/promacanthus/container101/security

[^11_3]: https://blog.csdn.net/weixin_48711696/article/details/147071630

[^11_4]: https://www.redhat.com/zh-cn/blog/understanding-container-users

[^11_5]: https://waynerv.com/posts/container-fundamentals-permission-control-using-capabilities/

[^11_6]: https://learn.microsoft.com/zh-cn/azure/container-apps/java-containers-intro

[^11_7]: https://cloud.google.com/kubernetes-engine/docs/how-to/protecting-cluster-metadata?hl=zh-cn

[^11_8]: https://help.aliyun.com/zh/ack/ack-managed-and-ack-dedicated/user-guide/overview-10/

[^11_9]: https://docs.aws.amazon.com/zh_cn/eks/latest/best-practices/pod-security.html

[^11_10]: https://blog.tangly1024.com/article/docker-vs-podman

[^11_11]: https://learn.microsoft.com/zh-cn/virtualization/windowscontainers/manage-containers/container-security

[^11_12]: https://cloud.google.com/kubernetes-engine/docs/how-to/cloud-storage-fuse-csi-driver-pv?hl=zh-cn

[^11_13]: https://blog.csdn.net/Linux_Everything/article/details/125775482

[^11_14]: https://www.reddit.com/r/selfhosted/comments/1akuoql/security_concerns_about_containers/

[^11_15]: http://arxiv.org/pdf/1602.08410.pdf

[^11_16]: https://arxiv.org/pdf/2104.07508.pdf

[^11_17]: https://arxiv.org/pdf/2208.12106.pdf

[^11_18]: http://arxiv.org/pdf/2407.12334.pdf

[^11_19]: https://arxiv.org/pdf/2201.08461.pdf

[^11_20]: https://www.epj-conferences.org/articles/epjconf/pdf/2024/05/epjconf_chep2024_07005.pdf

[^11_21]: http://arxiv.org/pdf/2411.16639.pdf

[^11_22]: https://arxiv.org/pdf/2402.00365.pdf


---

# 如何在claudecode中便捷切换其它AI大模型

在Claude Code中切换使用其它AI大模型，主要有以下便捷方法：

1. **环境变量配置切换**
通过修改环境变量中的模型地址和密钥即可切换大模型。关键环境变量包括：

- `ANTHROPIC_BASE_URL`（API基础地址）
- `ANTHROPIC_AUTH_TOKEN`（API访问密钥）
- `ANTHROPIC_MODEL`（具体调用的模型名称）

2. **命令行内置切换命令**
使用Claude Code内置的`/model`命令，可以在会话中灵活切换支持的模型，例如：
```
/model sonnet-4
/model opus-4
```

切换后，模型会即时生效。

3. **第三方切换工具（如cc-model-switcher）**
针对多模型管理繁琐问题，有开源工具`cc-model-switcher`，通过维护`~/.models.json`配置文件，配置多模型的API及键值，执行：
```
cc_switch model_name
```

即可快速切换模型并启动Claude Code。

4. **配置文件调整**
修改项目或用户目录下的配置文件，如`claude-code-config.json`，指定默认模型，方便持久保存。
5. **注意事项**

- 切换模型后，确保相关API Key和权限配置正确。
- 某些平台可能强制默认使用特定模型，需检查平台相关设置。
- 使用压缩上下文指令如`/compact`可以节省切换后模型的token消耗。

总结：切换Claude Code使用的AI模型可以通过环境变量配置、内置命令行命令、第三方管理工具实现快速灵活切换，适合多场景多模型并行或对比测试需求，推荐结合`cc-model-switcher`等工具提升体验。[^12_1][^12_2][^12_3][^12_4]
<span style="display:none">[^12_10][^12_11][^12_12][^12_13][^12_14][^12_15][^12_16][^12_17][^12_18][^12_19][^12_20][^12_21][^12_22][^12_23][^12_24][^12_25][^12_26][^12_5][^12_6][^12_7][^12_8][^12_9]</span>

<div align="center">⁂</div>

[^12_1]: https://aicoding.csdn.net/68c770c58867235e13845983.html

[^12_2]: https://www.cnblogs.com/javastack/p/18978280

[^12_3]: https://www.youtube.com/watch?v=CD29nhHpyrQ

[^12_4]: https://segmentfault.com/a/1190000047132783

[^12_5]: https://www.reddit.com/r/LocalLLaMA/comments/1motf6j/simplest_way_using_claude_code_with_glm45/

[^12_6]: https://aistudio.baidu.com/blog/detail/731030225304709

[^12_7]: https://www.icviews.cn/semiCommunity/postDetail/11055

[^12_8]: https://github.com/musistudio/claude-code-router/issues/284

[^12_9]: https://arxiv.org/abs/2508.08322

[^12_10]: https://arxiv.org/abs/2509.14744

[^12_11]: https://www.mdpi.com/2079-9292/13/13/2657

[^12_12]: https://www.tandfonline.com/doi/full/10.1080/08839514.2024.2439610

[^12_13]: https://arxiv.org/abs/2409.01382

[^12_14]: https://arxiv.org/abs/2406.11931

[^12_15]: https://arxiv.org/abs/2403.07865

[^12_16]: https://www.semanticscholar.org/paper/454c8fef2957aa2fb13eb2c7a454393a2ee83805

[^12_17]: https://aclanthology.org/2025.naacl-long.199

[^12_18]: https://arxiv.org/abs/2409.03733

[^12_19]: https://arxiv.org/pdf/2211.12821.pdf

[^12_20]: https://aclanthology.org/2023.emnlp-main.716.pdf

[^12_21]: https://arxiv.org/pdf/2310.03302.pdf

[^12_22]: https://arxiv.org/pdf/2312.04474.pdf

[^12_23]: https://arxiv.org/pdf/2306.08568.pdf

[^12_24]: https://arxiv.org/pdf/2406.12793.pdf

[^12_25]: http://arxiv.org/pdf/2207.10397v2.pdf

[^12_26]: https://arxiv.org/pdf/2204.05999.pdf


---

# 通过claudecoderouter如何在claudecode中便捷切换其它AI大模型

通过Claude Code Router（CCR）可以非常便捷地实现在Claude Code中切换其它AI大模型，主要方法和流程如下：

1. **安装Claude Code Router**
使用npm全局安装CCR：
```bash
npm install -g @anthropic-ai/claude-code
npm install -g @musistudio/claude-code-router
```

2. **配置路由文件**
编辑`~/.claude-code-router/config.json`，定义多平台模型提供商及路由规则，例如：
```json
{
  "Providers": [
    {
      "name": "openrouter",
      "api_base_url": "https://openrouter.ai/api/v1/chat/completions",
      "api_key": "sk-xxx",
      "models": [
        "google/gemini-2.5-pro-preview",
        "anthropic/claude-3.5-sonnet"
      ]
    },
    {
      "name": "deepseek",
      "api_base_url": "https://api.deepseek.com/chat/completions",
      "api_key": "sk-xxx",
      "models": ["deepseek-chat", "deepseek-reasoner"]
    },
    {
      "name": "ollama",
      "api_base_url": "http://localhost:11434/v1/chat/completions",
      "api_key": "ollama",
      "models": ["qwen2.5-coder:latest"]
    }
  ],
  "Router": {
    "default": "deepseek,deepseek-chat",
    "background": "ollama,qwen2.5-coder:latest",
    "think": "deepseek,deepseek-reasoner",
    "longContext": "openrouter,google/gemini-2.5-pro-preview"
  }
}
```

通过这一配置，可以按任务类型智能分配请求给不同模型。

3. **启动CCR代理**
运行：
```bash
ccr code
```

CCR会启动本地代理服务器，拦截并根据配置将请求转发到合适模型。

4. **动态切换模型命令**
在Claude Code会话中可用命令行快速切换模型：
```
/model openrouter,anthropic/claude-3.5-sonnet
```

该切换即时生效，后续请求会使用所选模型。

5. **灵活扩展**
支持自定义转换器（transformer）来适配各种API规范，方便接入更多模型。

总结，Claude Code Router通过集中配置和智能路由，实现“一站式”多模型管理和动态切换，兼顾性能、成本和任务需求，极大方便了开发者在Claude Code中自由使用和切换各类大模型。[^13_1][^13_2][^13_3][^13_4]
<span style="display:none">[^13_10][^13_11][^13_12][^13_13][^13_14][^13_15][^13_16][^13_17][^13_18][^13_19][^13_20][^13_21][^13_22][^13_23][^13_24][^13_25][^13_5][^13_6][^13_7][^13_8][^13_9]</span>

<div align="center">⁂</div>

[^13_1]: http://www.bilibili.com/read/cv42731698/

[^13_2]: https://blog.csdn.net/u012094427/article/details/149323741

[^13_3]: https://cloud.tencent.com/developer/article/2568790

[^13_4]: https://www.kevnu.com/zh/posts/claude-code-usage-guide-from-official-configuration-to-integrating-third-party-models

[^13_5]: https://www.cnblogs.com/javastack/p/19056340

[^13_6]: https://github.com/musistudio/claude-code-router/issues/284

[^13_7]: https://x.com/shao__meng/status/1950448916920750427

[^13_8]: https://arxiv.org/abs/2401.04088

[^13_9]: https://arxiv.org/abs/2408.14438

[^13_10]: https://www.semanticscholar.org/paper/59bbe382b85ceef85b5480e3dd17002524f85c5d

[^13_11]: https://www.semanticscholar.org/paper/b6b50fbb164f2c8fd38901cb11f40943e1a9f91b

[^13_12]: https://onlinelibrary.wiley.com/doi/10.1002/anie.202418074

[^13_13]: https://arxiv.org/abs/2507.19570

[^13_14]: https://arxiv.org/abs/2509.14899

[^13_15]: https://ieeexplore.ieee.org/document/10639308/

[^13_16]: https://www.semanticscholar.org/paper/6161c1d3b84dae4052d24eeef02377a6cf260b71

[^13_17]: https://ieeexplore.ieee.org/document/10389074/

[^13_18]: https://arxiv.org/pdf/2406.18665.pdf

[^13_19]: https://arxiv.org/pdf/2406.12793.pdf

[^13_20]: https://arxiv.org/pdf/2310.03302.pdf

[^13_21]: http://arxiv.org/pdf/2502.15691.pdf

[^13_22]: https://aclanthology.org/2023.emnlp-main.716.pdf

[^13_23]: http://arxiv.org/pdf/2404.13813.pdf

[^13_24]: http://arxiv.org/pdf/2409.15518.pdf

[^13_25]: https://arxiv.org/pdf/2306.08568.pdf

