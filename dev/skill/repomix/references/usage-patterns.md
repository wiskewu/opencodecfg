# 使用模式

在不同场景下使用 Repomix 的实用工作流和模式。

## AI 分析工作流

### 完整仓库

```bash
repomix --remove-comments --style markdown -o full-repo.md
```

**用途：** 新代码库、架构审查、完整的 LLM 上下文、规划
**提示：** 移除注释、使用 markdown、检查Token限制、分享前审查

### 聚焦模块

```bash
repomix --include "src/auth/**,src/api/**" -o modules.xml
```

**用途：** 功能分析、调试特定区域、有针对性的重构
**提示：** 只包含相关文件、保持在Token限制内、对 AI 使用 XML

### 增量分析

```bash
git checkout feature-branch && repomix --include "src/**" -o feature.xml
git checkout main && repomix --include "src/**" -o main.xml
```

**用途：** 功能分支审查、变更影响、前后对比、迁移规划

### 跨仓库

```bash
npx repomix --remote org/repo1 -o repo1.xml
npx repomix --remote org/repo2 -o repo2.xml
```

**用途：** 微服务、库一致性检查、一致性检查、集成分析

## 安全审计

### 第三方库

```bash
npx repomix --remote vendor/library --style xml -o audit.xml
```

**工作流：** 打包库 → 启用安全检查 → 审查漏洞 → 检查可疑模式 → AI 分析
**检查：** API 密钥、硬编码凭证、网络调用、混淆、恶意模式

### 部署前

```bash
repomix --include "src/**,config/**" --style xml -o pre-deploy-audit.xml
```

**检查清单：** 无敏感数据、无测试凭证、环境变量正确、安全实践、无调试代码

### 依赖审计

```bash
repomix --include "**/package.json,**/package-lock.json" -o deps.md --style markdown
repomix --include "node_modules/suspicious-package/**" -o dep-audit.xml
```

**用途：** 可疑依赖、安全公告、许可证合规性、漏洞评估

### 合规性

```bash
repomix --include "src/**,LICENSE,README.md,docs/**" --style markdown -o compliance.md
```

**包含：** 源代码、许可证。**排除：**、文档、配置 测试数据、依赖

## 文档

### 文档上下文

```bash
repomix --include "src/**,docs/**,*.md" --style markdown -o doc-context.md
```

**用途：** API 文档、架构文档、用户指南、入职引导
**提示：** 包含现有文档、包含源代码、使用 markdown

### API 文档

```bash
repomix --include "src/api/**,src/routes/**,src/controllers/**" --remove-comments -o api-context.xml
```

**包含：** 路由、控制器、Schema、中间件
**工作流：** 打包 → AI → OpenAPI/Swagger → 端点文档 → 示例

### 架构

```bash
repomix --include "src/**/*.ts,*.md" -i "**/*.test.ts" --style markdown -o architecture.md
```

**重点：** 模块结构、依赖、设计模式、数据流

### 示例

```bash
repomix --include "examples/**,demos/**,*.example.js" --style markdown -o examples.md
```

## 库评估

### 快速评估

```bash
npx repomix --remote owner/library --style markdown -o library-eval.md
```

**评估：** 代码质量、架构、依赖、测试、文档、维护

### 功能对比

```bash
npx repomix --remote owner/lib-a --style xml -o lib-a.xml
npx repomix --remote owner/lib-b --style xml -o lib-b.xml
```

**对比：** 功能、API 设计、性能、包大小、依赖、维护

### 集成可行性

```bash
npx repomix --remote vendor/library --include "src/**,*.md" -o library.xml
repomix --include "src/integrations/**" -o our-integrations.xml
```

分析目标库与您的集成点之间的兼容性

### 迁移规划

```bash
repomix --include "node_modules/old-lib/**" -o old-lib.xml
npx repomix --remote owner/new-lib -o new-lib.xml
```

对比当前库与目标库，分析使用模式

## 工作流集成

### CI/CD

```yaml
# GitHub Actions
- name: Generate Snapshot
  run: |
    npm install -g repomix
    repomix --style markdown -o release-snapshot.md
- name: Upload Artifact
  uses: actions/upload-artifact@v3
  with: {name: repo-snapshot, path: release-snapshot.md}
```

**用途：** 发布文档、合规存档、变更跟踪、审计跟踪

### Git Hooks

```bash
#!/bin/bash
# .git/hooks/pre-commit
git diff --cached --name-only > staged-files.txt
repomix --include "$(cat staged-files.txt | tr '\n' ',')" -o .context/latest.xml
```

### IDE（VS Code）

```json
{"version": "2.0.0", "tasks": [{"label": "Package for AI", "type": "shell", "command": "repomix --include 'src/**' --remove-comments --copy"}]}
```

### Claude Code

```bash
repomix --style markdown --copy  # 然后粘贴到 Claude
```

## 语言特定模式

### TypeScript

```bash
repomix --include "**/*.ts,**/*.tsx" --remove-comments --no-line-numbers
```

**排除：** `**/*.test.ts`、`dist/`、`coverage/`

### React

```bash
repomix --include "src/**/*.{js,jsx,ts,tsx},public/**" -i "build/,*.test.*"
```

**包含：** 组件、hooks、工具、公共资源

### Node.js 后端

```bash
repomix --include "src/**/*.js,config/**" -i "node_modules/,logs/,tmp/"
```

**重点：** 路由、控制器、模型、中间件、配置

### Python

```bash
repomix --py,requirements.txt,*.md"include "**/*. -i "**/__pycache__/,venv/"
```

**排除：** `__pycache__/`、`*.pyc`、`venv/`、`.pytest_cache/`

### Monorepo

```bash
repomix --include "packages/*/src/**" -i "packages/*/node_modules/,packages/*/dist/"
```

**考虑：** 包特定模式、共享依赖、跨包引用、工作区结构

## 故障排除

### 输出过大

**问题：** 超过 LLM Token限制
**修复：**

```bash
repomix -i "node_modules/**,dist/**,coverage/**" --include "src/core/**" --remove-comments --no-line-numbers
```

### 缺少文件

**问题：** 预期的文件未包含
**调试：**

```bash
cat .gitignore .repomixignore  # 检查忽略模式
repomix --no-gitignore --no-default-patterns --verbose
```

### 敏感数据警告

**问题：** 安全扫描程序标记了密钥
**操作：** 审查文件 → 添加到 `.repomixignore` → 移除敏感数据 → 使用环境变量

```bash
repomix --no-security-check  # 对误报谨慎使用
```

### 性能问题

**问题：** 大仓库上速度慢
**优化：**

```bash
repomix --include "src/**/*.ts" -i "node_modules/**,dist/**,vendor/**"
```

### 远程访问

**问题：** 无法访问远程仓库
**修复：**

```bash
npx repomix --remote https://github.com/owner/repo  # 完整 URL
npx repomix --remote https://github.com/owner/repo/commit/abc123  # 特定提交
# 对于私有仓库：先克隆，然后在本地运行
```

## 最佳实践

**规划：** 定义范围 → 识别文件 → 检查Token限制 → 考虑安全性

**执行：** 从宽泛开始，收窄到精确 → 使用适当的格式 → 启用安全检查 → 监控Token

**审查：** 验证无敏感数据 → 检查完整性 → 验证格式 → 用 LLM 测试

**迭代：** 优化模式 → 调整格式 → 优化Token → 记录模式
