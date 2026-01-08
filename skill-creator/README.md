# Skill Creator - OpenCode Compatible

Create and manage OpenCode-compatible skills with ease.

## Overview

Skill Creator is a toolkit for creating effective skills. Skills are modular, self-contained packages that extend AI agent capabilities by providing specialized knowledge, workflows, and tools.

## Features

✨ **OpenCode Compatible** - Full support for OpenCode SKILL system
📦 **One-Click Initialization** - Generate compliant skill templates instantly
✅ **Automatic Validation** - Validate structure, naming, and frontmatter
🔄 **Backward Compatible** - Existing Claude Skills work without changes
📚 **Comprehensive Docs** - Migration guides and best practices included

## Quick Start

### 1. Create a New Skill

```bash
python scripts/init_skill.py my-skill --path /output/path
```

This creates a skill directory with:

```
my-skill/
├── SKILL.md              # Main skill file
├── scripts/              # Executable code
│   └── example.py
├── references/           # Reference docs
│   └── api_reference.md
└── assets/               # Asset files
    └── example_asset.txt
```

### 2. Edit the Skill

Edit the generated `SKILL.md` file.

### 3. Validate

```bash
python scripts/quick_validate.py my-skill
```

### 4. Install to OpenCode

**Method 1: Direct Copy (Recommended)**

```bash
# Project-level
cp -r my-skill /path/to/project/.opencode/skill/

# Global
cp -r my-skill ~/.config/opencode/skill/
```

**Method 2: Package and Install (Optional)**

```bash
python scripts/package_skill.py my-skill
unzip my-skill.skill -d /path/to/project/.opencode/skill/my-skill
```

## Documentation

- **README_CN.md** - Chinese quick start guide
- **SKILL.md** - Complete skill creation guide
- **references/workflows.md** - Workflow patterns
- **references/output-patterns.md** - Output patterns

## License

See [LICENSE.txt](LICENSE.txt) for complete terms.
