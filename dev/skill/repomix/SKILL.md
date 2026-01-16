---
name: repomix
description: 使用 Repomix 将整个代码仓库打包成单个 AI 友好文件。功能包括使用可自定义的包含/排除模式打包代码库，生成多种输出格式（XML、Markdown、纯文本），保留文件结构和上下文，通过Token计数优化 AI 消耗，按文件类型和目录筛选，添加自定义标头和摘要。用于为 AI 分析打包代码库、创建 LLM 上下文的仓库快照、分析第三方库、准备安全审计、生成文档上下文或评估不熟悉的代码库。
---

# Repomix 技能

Repomix 将整个仓库打包成单个 AI 友好的文件。非常适合将代码库提供给 Claude、OpenCode 和 Gemini 等 LLM 使用。

## 使用场景

适用于以下情况：

- 为 AI 分析打包代码库
- 为 LLM 上下文创建仓库快照
- 分析第三方库
- 准备安全审计
- 生成文档上下文
- 调查大型代码库中的 bug
- 创建 AI 友好的代码表示

## 快速开始

### 检查安装

```bash
repomix --version
```

### 安装

```bash
# npm
npm install -g repomix

# Homebrew (macOS/Linux)
brew install repomix
```

### 基本用法

```bash
# 打包当前目录（生成 repomix-output.xml）
repomix

# 指定输出格式
repomix --style markdown
repomix --style json

# 打包远程仓库
npx repomix --remote owner/repo

# 自定义输出并过滤
repomix --include "src/**/*.ts" --remove-comments -o output.md
```

## 核心功能

### 仓库打包

- 带有清晰分隔符的 AI 优化格式
- 多种输出格式：XML、Markdown、JSON、纯文本
- Git 感知处理（遵循 .gitignore）
- 用于 LLM 上下文管理的Token计数
- 敏感信息的安全检查

### 远程仓库支持

无需克隆即可处理远程仓库：

```bash
# 简写形式
npx repomix --remote yamadashy/repomix

# 完整 URL
npx repomix --remote https://github.com/owner/repo

# 指定提交
npx repomix --remote https://github.com/owner/repo/commit/hash
```

### 注释移除

从支持的语言中剥离注释（HTML、CSS、JavaScript、TypeScript、Vue、Svelte、Python、PHP、Ruby、C、C#、Java、Go、Rust、Swift、Kotlin、Dart、Shell、YAML）：

```bash
repomix --remove-comments
```

## 常见用例

### 代码审查准备

```bash
# 为 AI 审查打包功能分支
repomix --include "src/**/*.ts" --remove-comments -o review.md --style markdown
```

### 安全审计

```bash
# 打包第三方库
npx repomix --remote vendor/library --style xml -o audit.xml
```

### 文档生成

```bash
# 打包文档和代码
repomix --include "src/**,docs/**,*.md" --style markdown -o context.md
```

### Bug 调查

```bash
# 打包特定模块
repomix --include "src/auth/**,src/api/**" -o debug-context.xml
```

### 实现规划

```bash
# 完整的代码库上下文
repomix --remove-comments --copy
```

## 命令行参考

### 文件选择

```bash
# 包含特定模式
repomix --include "src/**/*.ts,*.md"

# 忽略额外模式
repomix -i "tests/**,*.test.js"

# 禁用 .gitignore 规则
repomix --no-gitignore
```

### 输出选项

```bash
# 输出格式
repomix --style markdown  # 或 xml, json, plain

# 输出文件路径
repomix -o output.md

# 移除注释
repomix --remove-comments

# 复制到剪贴板
repomix --copy
```

### 配置

```bash
# 使用自定义配置文件
repomix -c custom-config.json

# 初始化新配置
repomix --init  # 创建 repomix.config.json
```

## Token管理

Repomix 自动统计单个文件、整个仓库和每种格式输出的Token数。

常见的 LLM 上下文限制：

- Claude Sonnet 4.5：约 200K Token
- GPT-4：约 128K Token
- GPT-3.5：约 16K Token

## 安全注意事项

Repomix 使用 Secretlint 检测敏感数据（API 密钥、密码、凭证、私钥、AWS 密钥）。

最佳实践：

1. 始终在分享前审查输出
2. 对敏感文件使用 `.repomixignore`
3. 对未知代码库启用安全检查
4. 避免打包 `.env` 文件
5. 检查硬编码的凭证

如需禁用安全检查：

```bash
repomix --no-security-check
```

## 实现工作流程

当用户请求仓库打包时：

1. **评估需求**
   - 识别目标仓库（本地/远程）
   - 确定所需的输出格式
   - 检查敏感数据问题

2. **配置过滤器**
   - 为相关文件设置包含模式
   - 为不必要的文件添加忽略模式
   - 启用/禁用注释移除

3. **执行打包**
   - 使用适当选项运行 repomix
   - 监控Token计数
   - 验证安全检查

4. **验证输出**
   - 审查生成的文件
   - 确认没有敏感数据
   - 检查目标 LLM 的Token限制

5. **交付上下文**
   - 向用户提供打包的文件
   - 包含Token计数摘要
   - 注明任何警告或问题

## 参考文档

详细信息请参阅：

- [配置参考](./references/configuration.md) - 配置文件、包含/排除模式、输出格式、高级选项
- [使用模式](./references/usage-patterns.md) - AI 分析工作流、安全审计准备、文档生成、库评估

## 附加资源

- GitHub：<https://github.com/yamadashy/repomix>
- 文档：<https://repomix.com/guide/>
- MCP Server：可用于 AI 助手集成
