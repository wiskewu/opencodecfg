# Skill Creator - OpenCode 兼容版

源代码来源：<https://github.com/anthropics/skills/tree/main/skills/skill-creator>

帮助您创建和管理与 OpenCode 兼容的 SKILL 工具集。

## 简介

Skill Creator 是一个用于创建有效技能（Skills）的工具包。Skills 是模块化、自包含的软件包，通过提供专门知识、工作流程和工具来扩展 AI 智能体的能力。

## 主要特性

✨ **OpenCode 兼容** - 完全支持 OpenCode SKILL 系统
📦 **一键初始化** - 快速生成符合规范的技能模板
✅ **自动验证** - 验证技能结构、命名规范和前端字段
🔄 **向后兼容** - 现有 Claude Skills 无需修改即可使用
📚 **完整文档** - 包含迁移指南和最佳实践

## 快速开始

### 1. 创建新技能

```bash
python scripts/init_skill.py my-skill --path /output/path
```

这将创建一个包含以下结构的技能目录：

```
my-skill/
├── SKILL.md              # 主技能文件
├── scripts/              # 可执行代码
│   └── example.py
├── references/           # 参考文档
│   └── api_reference.md
└── assets/               # 资源文件
    └── example_asset.txt
```

### 2. 编辑技能

编辑生成的 `SKILL.md` 文件：

```yaml
---
name: my-skill
description: "简要描述技能的功能和使用场景"
license: MIT
compatibility: opencode  # 指定兼容 OpenCode
metadata:
  version: "1.0.0"      # 可选：版本信息
  tags: "example,skill"  # 可选：标签
---

# 我的技能

## 功能说明

描述技能的主要功能...

## 使用场景

- 场景 1：...
- 场景 2：...
```

### 3. 验证技能

```bash
python scripts/quick_validate.py my-skill
```

### 4. 安装到 OpenCode

**方法 1：直接复制（推荐）**

```bash
# 项目级
cp -r my-skill /path/to/project/.opencode/skill/

# 全局
cp -r my-skill ~/.config/opencode/skill/
```

**方法 2：打包后安装（可选）**

```bash
# 打包
python scripts/package_skill.py my-skill

# 解压到 OpenCode 目录
unzip my-skill.skill -d /path/to/project/.opencode/skill/my-skill
```

## 技能结构

每个技能包含：

| 组件 | 必需 | 说明 |
|------|------|------|
| `SKILL.md` | ✅ | 主技能定义，包含前端元数据和说明 |
| `scripts/` | ❌ | 可执行代码（Python/Bash 等） |
| `references/` | ❌ | 参考文档和详细说明 |
| `assets/` | ❌ | 输出时使用的文件（模板、图标等） |

## 前端字段说明

### 必需字段

- **name** (1-64 字符)：技能标识符，小写字母数字和连字符
  - 示例：`git-release`, `docx-editor`, `my-skill`

- **description** (1-1024 字符)：描述技能的功能和使用场景
  - 必须说明"何时使用"此技能
  - 示例："用于创建一致的版本发布和变更日志。在准备标记版本时使用此技能。"

### 可选字段

- **license**：许可证信息
  - 示例：`MIT`, `Apache-2.0`

- **compatibility**：平台兼容性
  - 示例：`opencode`, `claude`

- **metadata**：字符串到字符串的映射，用于附加信息
  ```yaml
  metadata:
    version: "1.0.0"
    author: "张三"
    category: "工具"
  ```

## OpenCode 技能发现

OpenCode 自动从以下位置发现技能：

- **项目级**：`.opencode/skill/<name>/SKILL.md`
- **全局**：`~/.config/opencode/skill/<name>/SKILL.md`
- **Claude 兼容**：`.claude/skills/<name>/SKILL.md`（自动检测）
- **Claude 兼容全局**：`~/.claude/skills/<name>/SKILL.md`（自动检测）

## 验证规则

### 名称验证
- 1-64 个字符
- 小写字母、数字和连字符
- 不能以连字符开头或结尾
- 不能包含连续连字符

### 描述验证
- 1-1024 个字符
- 不能包含尖括号 `<` 或 `>`

### 兼容性字段（可选）
- 如果存在，必须是字符串
- 小写字母数字和连字符

### 元数据字段（可选）
- 如果存在，必须是字典
- 所有键和值必须是字符串

## 工具使用

### init_skill.py - 初始化技能

```bash
python scripts/init_skill.py <技能名称> --path <输出路径>
```

**示例：**
```bash
python scripts/init_skill.py pdf-editor --path .
python scripts/init_skill.py data-analyzer --path ~/projects
```

### quick_validate.py - 验证技能

```bash
python scripts/quick_validate.py <技能目录>
```

**验证内容：**
- ✅ SKILL.md 是否存在
- ✅ YAML 前端格式是否正确
- ✅ 必需字段是否完整
- ✅ 命名规范是否符合要求
- ✅ 可选字段格式是否正确

### package_skill.py - 打包技能

```bash
python scripts/package_skill.py <技能目录> [输出目录]
```

**示例：**
```bash
python scripts/package_skill.py my-skill
python scripts/package_skill.py my-skill ./dist
```

生成的 `.skill` 文件是一个 ZIP 格式的压缩包，包含技能的所有文件。

## 最佳实践

### 1. 保持简洁

- 描述要具体但简洁
- 详细信息放在 `references/` 文件中
- SKILL.md 不超过 500 行

### 2. 渐进式披露

```markdown
# SKILL.md

## 快速开始

基本使用方法...

## 高级功能

详细功能见 [ADVANCED.md](references/ADVANCED.md)
```

### 3. 使用元数据

```yaml
---
metadata:
  version: "1.2.0"
  author: "您的名字"
  tags: "文档,pdf"
  category: "工具"
---
```

### 4. 组织资源

- **scripts/**：重复执行的代码
- **references/**：需要参考的文档
- **assets/**：输出时使用的模板或资源

## 从 Claude Skills 迁移

大多数现有的 Claude Skills 已经兼容 OpenCode！迁移步骤：

### 简单迁移（无需修改）

```bash
# 直接复制到 OpenCode 目录
cp -r my-skill .opencode/skill/
```

### 添加 OpenCode 字段（可选）

```yaml
---
name: my-skill
description: "现有描述"
license: MIT
compatibility: opencode  # 添加此行
---
```

详细的迁移指南请参考 [MIGRATION_GUIDE.md](MIGRATION_GUIDE.md)。

## 文档资源

- **README.md** - 本文件，快速入门指南
- **MIGRATION_GUIDE.md** - Claude Skills 到 OpenCode 迁移指南
- **CHANGELOG.md** - 变更日志
- **SUMMARY.md** - 详细变更总结
- **SKILL.md** - 技能创建完整指南
- **references/workflows.md** - 工作流程模式
- **references/output-patterns.md** - 输出模式

## 安装依赖

```bash
pip install -r requirements.txt
```

主要依赖：
- `pyyaml>=6.0` - YAML 解析

## 示例技能

查看生成的示例技能：

```bash
python scripts/init_skill.py example --path .
cd example
```

查看 `SKILL.md` 了解如何编写技能内容，或删除示例文件开始创建自己的技能。

## 常见问题

### Q: 我的技能在哪里被使用？

A: 将技能放置在 `.opencode/skill/` 或 `~/.config/opencode/skill/` 目录中，OpenCode 会自动发现并使其可用。

### Q: 必须打包技能吗？

A: 不需要。对于 OpenCode，直接将技能目录放置在指定位置即可。打包主要用于分发。

### Q: 如何确保我的技能兼容 OpenCode？

A: 运行 `quick_validate.py` 验证技能。大多数 Claude Skills 已经兼容。

### Q: `compatibility` 字段是必需的吗？

A: 不是。它是可选的，但建议添加以明确标记技能的平台兼容性。

### Q: 可以同时支持 OpenCode 和 Claude 吗？

A: 可以。OpenCode 会自动发现 `.claude/skills/` 目录中的技能，无需重复放置。

## 许可证

完整的许可条款请参阅 [LICENSE.txt](LICENSE.txt)。

## 贡献

欢迎贡献改进建议和错误报告！

## 联系方式

如有问题或建议，请通过项目仓库联系。

---

**让 AI 智能体更强大，从创建技能开始！** 🚀
