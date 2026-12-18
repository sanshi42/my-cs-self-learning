# Agent 省 Token 最佳实践

## 概述

由于最近的一些 Agent 编程场景比较多，于是 Token 的消耗比较大，因此特意研究了一下如何节省 Token 的消耗。以下的内容主要针对 Codex。

## 基础原理

这里的省 Token 是指节省 Token 的实际消费金额，并不严格等于起具体的 Token 消耗量。

Token 总消费 =  Token1 价格 X Token1 消耗量 + Token2 价格 X Token2 消耗量 + ……

因此降低完成特定任务的总消费的主要手段是：**减少不必要的 Token 消耗，同时平衡不同种类的 Token 价格与消耗量，尽可能达到最优。**

对于同样的任务和输入提示词：

- 平衡不同种类的 Token 价格与消耗量主要靠对于任务的估计。
- 减少不必要的 Token 消耗主要采用额外安装的 skill 和插件。

以下先介绍如何平衡 Token 消耗，主要分为模型选择、推理强度和 Subagent。

## 基础常识

### Token 价格

![image-20260922165427196](/home/huanglei/.config/Typora/typora-user-images/image-20260922165427196.png)

Token 分类

- 输入：普通输入给模型的 Token 的内容，注意首写会有额外的收费（上表中没写，从 gpt-6 开始）
- 输出：模型输出的 Token。
- 缓存输入：如果短时间内（一般是30分钟以内）的 Token 一般会命中缓存，这部分模型计算的资源会少很多，因此价格会更低，一般采用前缀缓存（就是如果你输入的内容前面的都没怎么变化就算是命中）
- 写缓存：第一次建立缓存时的写入，相比普通的输入会有额外的收费。

不同类型的 Token 的耗费不一样。对于使用来说，主要是对大致的比例有印象即可：

- gpt-6 astra相比 gpt-5.6 sol大致是：**2.5 : 1**
- gpt-5.6 三档大致比例是：**20 : 10 : 1**
- 输入是否命中缓存：**10 : 1**
- 首次缓存写入相比普通写入**贵 25%**，但是后续读取缓存只要普通缓存的 **10 %**

### 模型选择

参照模型价格也可以知道：

- 如果任务比较简单，可以选择弱一点模型，比较划算，比如帮忙解释代码，一般使用 gpt-5.6-sol low 既可。
- 如果任务比较困难，使用最新的模型往往更加有效，因为虽然单价上升了，但总的 Token 消耗降低了不少。一般而言，在 Token 不紧张的情况下，使用 gpt-6 medium 的效果和 gpt-5.6-sol ultra 接近（没有严格验证）
- 如果 Token 紧张，使用 gpt-5.6 medium 一般能应付普通的日常工作。实际的消耗大约能在 $100 的每天限额下存活。

### 推理强度

如果任务比较难，可以直接使用最高档位，但是这样的话，token 消耗量比较大。

我的经验是：

- 如果是`仅读`任务，比如检查代码中某个功能是否实现，使用`轻度（low）`

- 如果是日常工作，比如写代码排查问题等涉及到`写入`，可以直接保持使用`中档（medium）`
- 如果是比较大的`复杂`任务，比如大规模代码的重构，可以从`高档（hight）`开始尝试
- 如果已经出现问题，比如代码写入出现明显错误，建议升级一档再试。
- 如果你觉得简单的任务却执行得很慢，建议降低档位试一下（我一般直接换成中档了，甚至低档，因为这种情况一般表明我认为问题并不难）。

### Subagent

由于目前的 codex 会悄悄地使用子智能体进行工作，如果这方面没有进行过配置的话，会默认使用和主对话相同的模型配置，因此如果任务比较大，同时主对话常用高级模型和高推理强度，**最好进行Subagent的专门的限制**。一个经验是使用**轻推理强度的上一代模型**，比如 GPT-5.6 Sol 轻，因为绝大部分情况下子智能体都是从事只读、测试等相关的工作的，类似下图，需要的推理强度和模型性能并不高。

![image-20260922141806059](/home/huanglei/.config/Typora/typora-user-images/image-20260922141806059.png)

如果愿意折腾，可以根据根据自定义 subagent，Agent 会自己根据 subagent 的描述自己选。而如果是不想折腾，可以直接在 ~/.codex/config.toml 里加如下配置：

```toml
[agents]
enabled = true
max_concurrent_threads_per_session = 4
default_subagent_model = "gpt-5.6-sol"
default_subagent_reasoning_effort = "low"
interrupt_message = true
```

## 减少额外消耗

### caveman

来源：https://github.com/JuliusBrussee/caveman

说明：让 Agent **少说废话**。主要是减少输出的解释性的 Token，因为输出 Token 是在太贵了。

安装：

```bash
# 普通安装（通过技能提示的方式减少不必要的消耗）
npx skills add JuliusBrussee/caveman -g
# 可选代理（使用了代理拦截减少，如果是使用 Sub2API 配置时可能出现不兼容）同时适用与 codex cli 和 ChatGPT
npm install -g @caveman-ai/cli && caveman setup --install
caveman codex
```

### Ponytail

来源：https://github.com/DietrichGebert/ponytail

说明：让 Agent **少写代码**。主要是减少写的代码，写得简单点对谁都有好处。

安装：

```markdown
codex plugin marketplace add DietrichGebert/ponytail
codex plugin add ponytail@ponytail
```

### Token Savior

- 来源：https://github.com/mibayy/token-savior

- 说明：**减少 Input Token**。通过 hook  还能减少不必要的提供给模型的输入。原理包括：符号导航、Bash优化、持久Memory。我的评价是牛逼。

- 安装：

  ```markdown
  uv tool install token-savior-recall
  ```

### 减少冗余AGENTS.md

- 这部分的内容是每次都会作为系统提示词提供给 Agent，如果写得啰嗦，简直会把 Agent 吵死。
- 如无必要，勿写入 Agents.md。
- 你可以通过索引提供给 Agent，让他在需要的时候才去写。
- 如果有兴趣可以看看：https://www.aihero.dev/a-complete-guide-to-agents-md 绝对不吃亏。

## 参考资料

- https://developers.openai.com/api/docs/guides/prompt-caching
- https://developers.openai.com/api/docs/guides/latest-model?utm_source=chatgpt.com
- https://www.aihero.dev/
