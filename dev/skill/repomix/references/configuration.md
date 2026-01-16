# 配置参考

Repomix 的详细配置选项。

## 配置文件

在项目根目录创建 `repomix.config.json`：

```json
{
  "output": {
    "filePath": "repomix-output.xml",
    "style": "xml",
    "removeComments": false,
    "showLineNumbers": true,
    "copyToClipboard": false
  },
  "include": ["**/*"],
  "ignore": {
    "useGitignore": true,
    "useDefaultPatterns": true,
    "customPatterns": ["additional-folder", "**/*.log", "**/tmp/**"]
  },
  "security": {
    "enableSecurityCheck": true
  }
}
```

### 输出选项

- `filePath`：输出文件路径（默认：`repomix-output.xml`）
- `style`：格式 - `xml`、`markdown`、`json`、`plain`（默认：`xml`）
- `removeComments`：剥离注释（默认：`false`）。支持 HTML、CSS、JS/TS、Vue、Svelte、Python、PHP、Ruby、C、C#、Java、Go、Rust、Swift、Kotlin、Dart、Shell、YAML
- `showLineNumbers`：包含行号（默认：`true`）
- `copyToClipboard`：自动复制输出（默认：`false`）

### 包含/忽略

- `include`：要包含的文件的 Glob 模式（默认：`["**/*"]`）
- `useGitignore`：遵循 .gitignore（默认：`true`）
- `useDefaultPatterns`：使用默认忽略模式（默认：`true`）
- `customPatterns`：额外的忽略模式（与 .gitignore 格式相同）

### 安全

- `enableSecurityCheck`：使用 Secretlint 扫描敏感数据（默认：`true`）
- 检测：API 密钥、密码、凭证、私钥、AWS 密钥、数据库连接

## Glob 模式

**通配符：**

- `*` - 除了 `/` 外的任何字符
- `**` - 包含 `/` 的任何字符
- `?` - 单个字符
- `[abc]` - 集合中的字符
- `{js,ts}` - 任一扩展名

**示例：**

- `**/*.ts` - 所有 TypeScript 文件
- `src/**` - 特定目录
- `**/*.{js,jsx,ts,tsx}` - 多个扩展名
- `!**/*.test.ts` - 排除测试

### CLI 选项

```bash
# 包含模式
repomix --include "src/**/*.ts,*.md"

# 忽略模式
repomix -i "tests/**,*.test.js"

# 禁用 .gitignore
repomix --no-gitignore

# 禁用默认模式
repomix --no-default-patterns
```

### .repomixignore 文件

为 Repomix 创建特定模式（与 .gitignore 格式相同）：

```
# 构建产物
dist/
build/
*.min.js
out/

# 测试文件
**/*.test.ts
**/*.spec.ts
coverage/
__tests__/

# 依赖
node_modules/
vendor/
packages/*/node_modules/

# 大文件
*.mp4
*.zip
*.tar.gz
*.iso

# 敏感文件
.env*
secrets/
*.key
*.pem

# IDE 文件
.vscode/
.idea/
*.swp

# 日志
logs/
**/*.log
```

### 模式优先级

顺序（从高到低）：

1. CLI 忽略模式（`-i`）
2. `.repomixignore` 文件
3. 配置中的自定义模式
4. `.gitignore`（如果启用）
5. 默认模式（如果启用）

### 模式示例

**TypeScript：**

```json
{"include": ["**/*.ts", "**/*.tsx"], "ignore": {"customPatterns": ["**/*.test.ts", "dist/"]}}
```

**React：**

```json
{"include": ["src/**/*.{js,jsx,ts,tsx}", "*.md"], "ignore": {"customPatterns": ["build/"]}}
```

**Monorepo：**

```json
{"include": ["packages/*/src/**"], "ignore": {"customPatterns": ["packages/*/dist/"]}}
```

## 输出格式

### XML（默认）

```bash
repomix --style xml
```

结构化 AI 消耗。特性：标签、层次结构、元数据、AI 优化的分隔符。
适用于：LLM、结构化分析、程序化解析。

### Markdown

```bash
repomix --style markdown
```

人类可读，带语法高亮。特性：语法高亮、标题、目录。
适用于：文档、代码审查、分享。

### JSON

```bash
repomix --style json
```

程序化处理。特性：结构化数据、易于解析、元数据。
适用于：API 集成、自定义工具、数据分析。

### 纯文本

```bash
repomix --style plain
```

简单连接。特性：无格式、最小开销。
适用于：简单分析、最小处理。

## 高级选项

```bash
# 详细模式 - 显示处理详情
repomix --verbose

# 自定义配置文件
repomix -c /path/to/custom-config.json

# 初始化配置
repomix --init

# 禁用行号 - 输出更小
repomix --no-line-numbers
```

### 性能

**工作线程：** 并行处理高效处理大型代码库（例如 facebook/react：快 29 倍，123s → 4s）

**优化：**

```bash
# 排除不必要的文件
repomix -i "node_modules/**,dist/**,*.min.js"

# 仅特定目录
repomix --include "src/**/*.ts"

# 移除注释，禁用行号
repomix --remove-comments --no-line-numbers
```
