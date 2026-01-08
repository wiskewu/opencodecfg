# OpenCode SKILL 项目

此项目包含兼容 OpenCode 的 SKILL 创建工具。

## 项目结构

```
.
├── .opencode/                 # OpenCode 配置目录
│   ├── skill/                 # 技能定义
│   │   └── skill-creator/   # 技能创建工具
│   ├── agent/                 # 自定义代理（空）
│   └── command/               # 自定义命令（空）
├── skill-creator/             # 原始技能创建工具（参考）
├── opencode.jsonc            # OpenCode 配置
└── LICENSE.txt               # 许可证
```

## OpenCode 技能发现

OpenCode 自动从以下位置发现技能：

- **.opencode/skill/<name>/SKILL.md** - 项目级
- **~/.config/opencode/skill/<name>/SKILL.md** - 全局
- **.claude/skills/<name>/SKILL.md** - Claude 兼容（自动检测）

## 快速开始

### 1. 创建新技能

```bash
cd .opencode/skill/skill-creator
python scripts/init_skill.py my-skill --path .
```

### 2. 验证技能

```bash
python scripts/quick_validate.py my-skill
```

### 3. 打包技能（可选）

```bash
python scripts/package_skill.py my-skill
```

### 4. 安装技能

技能已经在 `.opencode/skill/skill-creator/` 中，OpenCode 会自动发现。

或者创建新技能：

```bash
# 在项目根目录创建
mkdir -p .opencode/skill/my-new-skill
cd .opencode/skill/my-new-skill
# 创建 SKILL.md 和其他资源
```

## 技能创建工具

### init_skill.py

创建新的技能模板。

```bash
python scripts/init_skill.py <skill-name> --path <output-path>
```

### quick_validate.py

验证技能结构和字段。

```bash
python scripts/quick_validate.py <skill-directory>
```

### package_skill.py

将技能打包为 .skill 文件（ZIP 格式）。

```bash
python scripts/package_skill.py <skill-directory> [output-directory]
```

## 文档

- **.opencode/skill/skill-creator/README_CN.md** - 中文快速入门指南
- **.opencode/skill/skill-creator/README.md** - 英文快速入门指南
- **.opencode/skill/skill-creator/SKILL.md** - 完整的技能创建教程
- **.opencode/skill/skill-creator/references/workflows.md** - 工作流程模式
- **.opencode/skill/skill-creator/references/output-patterns.md** - 输出模式参考

## 依赖

```bash
pip install -r .opencode/skill/skill-creator/requirements.txt
```

主要依赖：
- `pyyaml>=6.0` - YAML 解析

## 测试

所有功能已测试通过：

```bash
# 创建技能
python scripts/init_skill.py test-skill --path .

# 验证技能
python scripts/quick_validate.py test-skill

# 打包技能
python scripts/package_skill.py test-skill

# 清理
python -c "import shutil; shutil.rmtree('test-skill')"
```

## 技能规范

### 前端字段（Frontmatter）

**必需字段：**
- `name`: 技能标识符，1-64 字符，小写字母数字和连字符
- `description`: 技能描述，1-1024 字符，不能包含尖括号

**可选字段：**
- `license`: 许可证信息
- `compatibility`: 平台兼容性（如 `opencode`）
- `metadata`: 字符串到字符串的映射

### 示例

```yaml
---
name: my-awesome-skill
description: "我的技能描述，说明何时使用此技能"
license: MIT
compatibility: opencode
metadata:
  version: "1.0.0"
  author: "张三"
  tags: "example,skill"
---

# 我的技能

## 功能描述

描述技能的主要功能...

## 使用场景

- 场景 1：...
- 场景 2：...
```

## 注意事项

### 编码问题

已修复 Windows 系统的编码问题：

- 所有文件使用 UTF-8 编码
- 验证脚本支持 UTF-8 编码
- 模板使用 ASCII 兼容字符（用 `->` 替代 `→`）

### 目录结构

```
skill-name/
├── SKILL.md              # 必需：主技能文件
├── scripts/              # 可选：可执行代码
│   └── example.py
├── references/           # 可选：参考文档
│   └── api_reference.md
└── assets/               # 可选：资源文件
    └── example_asset.txt
```

## 许可证

完整的许可证条款请参阅 LICENSE.txt。

---

**让 AI 智能体更强大，从创建技能开始！** 🚀
