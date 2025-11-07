<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" style="height:64px;margin-right:32px"/>

# @网页 @学术 @社交

[https://openrouter.ai/docs/quickstart](https://openrouter.ai/docs/quickstart) 根据openrouter.ai的官方文档，提供如何在claudecode中使用openrouter切换调用qwen3coder及minmax2等大模型的具体操作步骤

完美！现在我来生成最终的总结文档：

## 在Claude Code中使用OpenRouter切换Qwen3Coder和MiniMax M2的完整操作指南

根据OpenRouter官方文档和最新的实践案例，这是一份详细的操作步骤指南。

### 核心概念

**OpenRouter**是一个统一的AI模型API路由平台，通过单一接口聚合全球200+个模型。其核心优势在于提供统一的OpenAI兼容API接口，开发者只需修改model参数即可在不同模型间切换。[^1_1][^1_2][^1_3][^1_4]

**Claude Code Router（ccr）**则是一个增强工具，允许在Claude Code中动态配置和切换不同的模型提供商。[^1_5][^1_6]

***

### 第一步：获取OpenRouter API密钥

**步骤操作**：[^1_2][^1_7][^1_1]

1. 访问 `https://openrouter.ai` 并注册账户
    - 支持Google、GitHub或邮箱注册
2. 创建API密钥
    - 登录后点击右上角头像 → "API Keys"
    - 点击"Create new API key"
    - 为密钥命名（如"Claude-Code-Router"）
    - **重要**：立即复制并安全保存密钥，格式为 `sk-or-v1-xxxxxxxxxxxxxxxx`
    - 页面关闭后无法再次查看完整密钥
3. 充值信用额度（可选）[^1_7]
    - 访问 `https://openrouter.ai/credits`
    - OpenRouter提供免费模型，包括Qwen3Coder和MiniMax M2的免费端点

***

### 第二步：安装Claude Code和Router

```bash
# 安装Claude Code
npm install -g @anthropic-ai/claude-code

# 安装Claude Code Router
npm install -g @musistudio/claude-code-router
```

初始化配置文件：[^1_6]

```bash
ccr start
# 按Ctrl+C退出
```


***

### 第三步：配置Qwen3Coder模型

**Qwen3Coder信息**：[^1_8]

- **OpenRouter标识**：`qwen/qwen3-coder` 或 `qwen/qwen3-coder:free`
- **定价**：\$0.22/M input tokens，\$0.95/M output tokens
- **上下文长度**：262,144 tokens
- **特性**：编码任务优化，支持工具调用

**配置方法**：[^1_5][^1_6]

编辑 `~/.claude-code-router/config.json`（Linux/macOS）或 `C:/Users/[用户名]/.claude-code-router/config.json`（Windows）：

```json
{
  "LOG": false,
  "Providers": [
    {
      "name": "openrouter",
      "api_base_url": "https://openrouter.ai/api/v1/chat/completions",
      "api_key": "sk-or-v1-your-api-key-here",
      "models": [
        "qwen/qwen3-coder",
        "qwen/qwen3-coder:free"
      ],
      "transformer": {
        "use": ["maxtoken"],
        "maxtoken": {
          "max_tokens": 65536
        }
      }
    }
  ],
  "Router": {
    "default": "openrouter,qwen/qwen3-coder"
  },
  "HOST": "127.0.0.1",
  "PORT": 3456
}
```


***

### 第四步：配置MiniMax M2模型

**MiniMax M2信息**：[^1_9][^1_10]

- **OpenRouter标识**：`minimax/minimax-m2` 或 `minimax/minimax-m2:free`
- **性能特性**：[^1_11]
    - 230B总参数，仅激活10B（高效推理）
    - OpenRouter全球调用量前三
    - 执行速度比GLM快30%
    - 工具调用失敗率远低于同类模型
    - 支持Interleaved Thinking（交错思维链）

**配置方法**：[^1_5]

在config.json中添加MiniMax提供商配置：

```json
{
  "LOG": false,
  "Providers": [
    {
      "name": "openrouter",
      "api_base_url": "https://openrouter.ai/api/v1/chat/completions",
      "api_key": "sk-or-v1-your-api-key-here",
      "models": [
        "qwen/qwen3-coder",
        "qwen/qwen3-coder:free",
        "minimax/minimax-m2",
        "minimax/minimax-m2:free"
      ],
      "transformer": {
        "use": ["maxtoken"],
        "maxtoken": {
          "max_tokens": 65536
        }
      }
    }
  ],
  "Router": {
    "default": "openrouter,qwen/qwen3-coder",
    "coding": "openrouter,minimax/minimax-m2",
    "think": "openrouter,minimax/minimax-m2"
  }
}
```


***

### 第五步：启动和使用

**启动Claude Code Router**：[^1_5]

```bash
ccr code
```

**动态切换模型**：[^1_5]

在Claude Code运行时使用命令快速切换：

```bash
# 切换到Qwen3Coder
/model openrouter,qwen/qwen3-coder

# 切换到MiniMax M2（推荐用于编码）
/model openrouter,minimax/minimax-m2

# 使用免费版本
/model openrouter,qwen/qwen3-coder:free
/model openrouter,minimax/minimax-m2:free
```


***

### 第六步：Python代码调用示例

**使用OpenAI SDK**：[^1_3][^1_2]

```python
from openai import OpenAI
import os

client = OpenAI(
    base_url="https://openrouter.ai/api/v1",
    api_key=os.getenv("OPENROUTER_API_KEY", "sk-or-v1-your-key-here")
)

# 调用Qwen3Coder
response = client.chat.completions.create(
    model="qwen/qwen3-coder",
    messages=[
        {"role": "user", "content": "编写一个Python排序函数"}
    ],
    max_tokens=8192
)
print(response.choices[^1_0].message.content)

# 调用MiniMax M2
response = client.chat.completions.create(
    model="minimax/minimax-m2",
    messages=[
        {"role": "user", "content": "设计一个Web API架构"}
    ],
    max_tokens=8192
)
print(response.choices[^1_0].message.content)
```

**使用requests库**：[^1_12]

```python
import requests
import json
import os

def call_openrouter(model: str, prompt: str):
    headers = {
        "Authorization": f"Bearer {os.getenv('OPENROUTER_API_KEY')}",
        "Content-Type": "application/json",
        "HTTP-Referer": "https://example.com",
        "X-Title": "My App"
    }
    
    data = json.dumps({
        "model": model,
        "messages": [{"role": "user", "content": prompt}],
        "max_tokens": 8192
    })
    
    response = requests.post(
        "https://openrouter.ai/api/v1/chat/completions",
        headers=headers,
        data=data
    )
    
    return response.json()["choices"][^1_0]["message"]["content"]

# 使用示例
result = call_openrouter("qwen/qwen3-coder:free", "解释递归")
print(result)
```


***

### 实际测试对比[^1_13]

根据实际测试结果，MiniMax M2的优势明显：


| 指标 | MiniMax M2 | GLM等同类 |
| :-- | :-- | :-- |
| 执行速度 | 快30% | 标准基准 |
| 工具调用失败率 | 显著降低 | 较高 |
| 20分钟任务完成 | ✓ 稳定 | ✗ 中断 |
| 代码生成质量 | 高 | 中等 |


***

### 最佳实践建议

**环境变量管理**：[^1_7]

```bash
export OPENROUTER_API_KEY="sk-or-v1-your-key-here"
```

**路由规则设计**：[^1_6][^1_5]

- **default**：日常对话用Qwen3Coder
- **coding**：编码任务优先用MiniMax M2
- **think**：需要推理用MiniMax M2
- **free**：成本敏感任务用免费版本

**模型选择指南**：[^1_13]

- 代码生成和Agent任务 → **MiniMax M2**（快速、准确）
- 长上下文处理 → **Qwen3Coder**（262K tokens）
- 开发测试阶段 → **免费版本**（额度充足）

***
<span style="display:none">[^1_14][^1_15][^1_16][^1_17][^1_18][^1_19][^1_20][^1_21][^1_22][^1_23][^1_24][^1_25][^1_26][^1_27][^1_28][^1_29][^1_30][^1_31][^1_32][^1_33][^1_34][^1_35][^1_36][^1_37][^1_38][^1_39][^1_40][^1_41][^1_42][^1_43][^1_44][^1_45][^1_46][^1_47][^1_48][^1_49][^1_50][^1_51][^1_52][^1_53][^1_54][^1_55][^1_56][^1_57][^1_58][^1_59][^1_60][^1_61][^1_62][^1_63][^1_64]</span>

<div align="center">⁂</div>

[^1_1]: https://www.docfable.com/docs/platform/opentouterguide.html

[^1_2]: https://blog.csdn.net/Xianxiancq/article/details/147672946

[^1_3]: https://cloud.tencent.com/developer/news/2511353

[^1_4]: https://blog.csdn.net/m0_58581576/article/details/147712265

[^1_5]: https://blog.csdn.net/u012094427/article/details/149323741

[^1_6]: https://linux.do/t/topic/787270

[^1_7]: https://www.53ai.com/news/OpenSourceLLM/2025042390715.html

[^1_8]: https://openrouter.ai/qwen/qwen3-coder

[^1_9]: https://openrouter.ai/minimax/minimax-m2

[^1_10]: https://openrouter.ai/minimax/minimax-m2:free

[^1_11]: https://www.minimaxi.com/news/全球调用量前三交错思维链解锁m2的agent能力

[^1_12]: https://blog.csdn.net/qq_39232632/article/details/148194861

[^1_13]: https://tenten.co/learning/minimax-m2/

[^1_14]: https://ijrpr.com/uploads/V6ISSUE5/IJRPR45781.pdf

[^1_15]: https://ieeexplore.ieee.org/document/11134904/

[^1_16]: https://arxiv.org/abs/2504.15440

[^1_17]: https://www.semanticscholar.org/paper/6d27ef9ec1dc8f66eda5654cf2daa8f65c2c5e33

[^1_18]: https://www.semanticscholar.org/paper/bd89135cd11db957f81c4cab5a690788b685384a

[^1_19]: https://www.ijsat.org/research-paper.php?id=6306

[^1_20]: https://www.ijraset.com/best-journal/a-webbased-chatbot-with-advanced-voice-control-and-document-interaction-using-flask-and-javascript

[^1_21]: https://www.ijisrt.com/a-machine-learningbased-approach-for-personalized-calorie-expenditure-prediction-with-an-integrated-ai-fitness-chatbot

[^1_22]: https://ieeexplore.ieee.org/document/11081693/

[^1_23]: https://sol.sbc.org.br/index.php/wbots/article/view/36927

[^1_24]: http://arxiv.org/pdf/2303.13041.pdf

[^1_25]: https://arxiv.org/pdf/2402.05102.pdf

[^1_26]: https://arxiv.org/pdf/2501.16945.pdf

[^1_27]: https://arxiv.org/pdf/2303.13828.pdf

[^1_28]: https://joss.theoj.org/papers/10.21105/joss.01926.pdf

[^1_29]: http://arxiv.org/pdf/2410.03845.pdf

[^1_30]: https://arxiv.org/pdf/2307.04945.pdf

[^1_31]: https://arxiv.org/html/2412.06290v1

[^1_32]: https://blog.gitcode.com/37169c41bff8db524fca26f68c08b216.html

[^1_33]: https://xmsumi.com/detail/1290

[^1_34]: https://lobehub.com/zh/docs/usage/providers/openrouter

[^1_35]: https://www.reddit.com/r/ChatGPTCoding/comments/1m8cblr/qwen3_coder_free_is_now_available_on_openrouter/

[^1_36]: https://openrouter.ai/docs/quickstart

[^1_37]: http://arxiv.org/pdf/2404.19614.pdf

[^1_38]: https://arxiv.org/html/2504.07250v1

[^1_39]: https://arxiv.org/pdf/2404.07654.pdf

[^1_40]: https://dl.acm.org/doi/pdf/10.1145/3597503.3639137

[^1_41]: https://arxiv.org/pdf/2502.09766.pdf

[^1_42]: http://arxiv.org/pdf/2503.15173.pdf

[^1_43]: https://blog.csdn.net/qq_29929123/article/details/140942636

[^1_44]: https://czyt.tech/post/claude-code-usage-notes/

[^1_45]: https://www.bilibili.com/read/cv33397924/

[^1_46]: https://openrouter.ai/models

[^1_47]: https://openrouter.ai/)

[^1_48]: https://deepseek.csdn.net/67eb8b2b8393e26e265d9cc9.html

[^1_49]: http://ieeexplore.ieee.org/document/6089045/

[^1_50]: https://www.taylorfrancis.com/books/9781466572102/chapters/10.1201/b16521-6

[^1_51]: https://www.taylorfrancis.com/books/9781466572102/chapters/10.1201/b16521-8

[^1_52]: https://arxiv.org/pdf/1403.6207.pdf

[^1_53]: http://arxiv.org/pdf/2502.03261.pdf

[^1_54]: http://arxiv.org/pdf/2405.17272.pdf

[^1_55]: https://www.mdpi.com/2218-6581/10/4/122/pdf

[^1_56]: http://arxiv.org/pdf/2405.17976.pdf

[^1_57]: http://arxiv.org/pdf/2402.12399.pdf

[^1_58]: https://arxiv.org/pdf/2503.10657.pdf

[^1_59]: http://arxiv.org/pdf/2405.03908.pdf

[^1_60]: https://a2aprotocol.ai/blog/a2a-travel-planner-openrouter-zh

[^1_61]: https://blog.csdn.net/kof820/article/details/154016688

[^1_62]: https://www.reddit.com/r/LocalLLaMA/comments/1of7gcb/minimaxm2_info_from_openrouter_discord/

[^1_63]: https://blog.csdn.net/2501_90561511/article/details/147676023

[^1_64]: https://mcp.aibase.cn/server/1916341298245902337

