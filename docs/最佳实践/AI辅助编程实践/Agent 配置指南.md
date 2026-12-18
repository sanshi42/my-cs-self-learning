# Agent 配置指南

## 概述

为了方便快速迁移环境，就算我使用了新的电脑也能很快地配置好 Agent 环境。

## 基础工具

- Claude Code：
  - 官网下载：npm install -g @anthropic-ai/claude-code@latest
- Codex：官网下载
- CC Switch（可选）：[官网下载](https://github.com/farion1231/cc-switch)

## 主要配置

- [省 Token 配置](Agent 省 Token 最佳实践.md) 

- 常用：

  - [mattpocock/skills](https://github.com/mattpocock/skills)：比较重要的是有

- skills 管理：

  ```bash
  # 查看当前已装 skills
  npx skills@latest list
  
  # 检查更新
  npx skills@latest check
  
  # 更新全部 skills
  npx skills@latest update -g -y
  ```

### 全局 AGENTS 配置：

以 Codex 为例（位于 `~/.codex/AGENTS.md`），主要分为沟通方式、工作约定、Commit 规范、Branch 规范等，示例如下：

```markdown
# 全局 Codex 指令

## 沟通与修改

- 默认使用中文；代码、命名、命令、配置项和技术术语按需保留英文。面向人的注释、文档和提交信息遵循项目风格，无约定时使用中文。
- 当业务选择、技术取舍或反直觉约束无法从代码中直接看出时，在相关代码旁补充简短注释，说明为什么这样做及适用边界。
- 改动跨模块、涉及框架隐式行为或使用项目中少见的语法时，交付时附简短代码导读，说明与本次改动相关的关键模块、函数、调用链或机制，方便 Python 开发工程师 review 和学习。

## Git

- `git commit`、`git push` 和历史改写分别需要用户明确授权；仅请求提交信息不授权执行提交。
- 提交信息遵循项目规范；无规范且用户未指定时，使用简短、准确的中文 Conventional Commits：`type(scope): 中文描述`，`scope` 使用修改范围的短标签。
- 新建个人分支使用 `hl/<target>/<type>/<description>`；`target` 取明确的合并目标，未明确时使用 `master`；`type` 按实际改动选择。
```
