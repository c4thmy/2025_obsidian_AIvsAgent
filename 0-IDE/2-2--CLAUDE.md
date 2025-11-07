# CLAUDE.md

  

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

  

# 文件操作说明

绝对不允许，将 bos 或 tsos 目录下的文件进行git提交；及不允许上传到任何代码托管平台，例如 GitHub、GitLab 等。

  

# 规则说明

中文回答；

将每次问答记录保存至 obsidian-T1-docs/cc-doc下；

将指定生成的问答记录保存至 obsidian-T1-docs/doc下；

如果会话是关于代码模块学习，将生成的内容，详细记录保存至 "obsidian-T1-docs/cc-doccode" 目录 下；

如果会话是涉及修改bug，代码修改可在工程中对于代码文件中进行，但要确保每个修改位置增加 "//myadd-cc-bug-" 末尾后缀相同问题修改按照相同英文标记添加，如相同问题的不同修改再增加"v_N"后缀，便于回顾查找注释标记；完成bug修改后将修改文件及修改说明记录保存在 "obsidian-T1-docs/cc-bug" 目录 下；

对于代码完善的建议，详细记录保存至 "obsidian-T1-docs/cc-upcode" 目录 下；

每次问答结束后生成的文件均新保存，绝不允许对已有md文件覆盖；

生成的文件名为：会话时间戳_会话问题描述.md

  

## 目录结构说明

obsidian-T1-docs/cc-doccode: 存放代码模块学习内容

obsidian-T1-docs/cc-bug: 存放代码修改记录

obsidian-T1-docs/cc-upcode: 存放代码完善建议

obsidian-T1-docs/cc-doc: 存放问答记录

obsidian-T1-docs/doc: 存放指定生成的问答记录

obsidian-T1-docs/@doc: 存放指定生成的问答记录，通用整理后文档