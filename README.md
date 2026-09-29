# SKILLS来源

- [skill-creator](https://github.com/anthropics/skills/tree/main/skills/skill-creator)
- [ui-ux-pro-max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/tree/main/.claude/skills/ui-ux-pro-max)
- [smart-docs](https://github.com/sopaco/deepwiki-rs/tree/main/skills/smart-docs)
- [docs-seeker](https://github.com/mrgoonie/claudekit-skills/tree/main/.claude/skills/docs-seeker)
- [document-skills](https://github.com/mrgoonie/claudekit-skills/tree/main/.claude/skills/document-skills)
- [mermaidjs-v11](https://github.com/mrgoonie/claudekit-skills/tree/main/.claude/skills/mermaidjs-v11)
- [problem-solving](https://github.com/mrgoonie/claudekit-skills/tree/main/.claude/skills/problem-solving)
- [repomix](https://github.com/mrgoonie/claudekit-skills/tree/main/.claude/skills/repomix)
- [d3-viz-js](https://github.com/chrisvoncsefalvay/claude-d3js-skill)
- [remotion](https://github.com/remotion-dev/skills)
- [zustand-5](https://github.com/prowler-cloud/prowler/blob/master/skills/zustand-5/SKILL.md)
- [algorithmic-art](https://github.com/aiskillstore/marketplace/tree/main/skills/algorithmic-art)
- [zod-validation-patterns](https://github.com/aiskillstore/marketplace/tree/main/skills/barnhardt-enterprises-inc/zod-validation-patterns)
- [react-19-patterns](https://github.com/aiskillstore/marketplace/tree/main/skills/barnhardt-enterprises-inc/react-19-patterns)
- [typescript-strict-guard](https://github.com/aiskillstore/marketplace/tree/main/skills/barnhardt-enterprises-inc/typescript-strict-guard)
- [excalidraw](https://github.com/ooiyeefei/ccc/tree/main/skills/excalidraw)
- [react-dev](https://github.com/softaworks/agent-toolkit/tree/main/skills/react-dev)
- [react-useeffect](https://github.com/softaworks/agent-toolkit/tree/main/skills/react-useeffect)
- konvajs: 根据[konvajs-docs](https://github.com/konvajs/site)生成
- [infographic-creator](https://github.com/antvis/Infographic/blob/main/.skills/infographic-creator/SKILL.md)
- [infographic-syntax-creator](https://github.com/antvis/Infographic/blob/main/.skills/infographic-syntax-creator/SKILL.md)
- [productivity](https://github.com/mattpocock/skills/tree/main/skills/productivity)
- [documentation-and-adrs](https://github.com/addyosmani/agent-skills/blob/main/skills/documentation-and-adrs/SKILL.md)
- [eli5](https://github.com/anthropics/claude-plugins-community/blob/main/eli5/skills/eli5/SKILL.md)
- [glab](https://github.com/gitlabhq/gitlabhq/blob/master/.claude/skills/glab/SKILL.md)
- [archify](https://github.com/tt-a1i/archify/tree/main/archify)

## 使用

依次拷贝下述文件或目录至`~/.config/opencode/`或工作项目`pwd`下，合理进行合并或者替换。

```txt
opencode.jsonc
.opencode/oh-my-opencode.json
.opencode/skill/*
.opencode/command/*
.opencode/agent/*
```

### 命令行

#### 在PowerShell中使用

```powershell
$env:OPENCODE_CONFIG="E:/AI-projects/opencodecfg/opencode.jsonc"; $env:OPENCODE_CONFIG_DIR="E:/AI-projects/opencodecfg/prod"; opencode
```

#### 在Cmd中使用

```cmd
set "OPENCODE_CONFIG=E:\AI-projects\opencodecfg\opencode.jsonc" && set "OPENCODE_CONFIG_DIR=E:\AI-projects\opencodecfg\prod" && opencode
```

#### 在Bash (Git Bash / WSL) 中使用

```bash
export OPENCODE_CONFIG="E:/AI-projects/opencodecfg/opencode.jsonc"
export OPENCODE_CONFIG_DIR="E:/AI-projects/opencodecfg/prod"
opencode
```

#### 注意

在使用`oh-my-opencode`插件时，会导致自定义的配置目录`OPENCODE_CONFIG_DIR`失效，无法识别到该目录下的 skills。

#### models

- zai-coding-plan/glm-4.7
- opencode/minimax-m2.1-free
