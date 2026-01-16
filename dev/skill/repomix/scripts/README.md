# Repomix 脚本

使用 Repomix 批量处理仓库的实用脚本。

## repomix_batch.py

使用 repomix CLI 工具批量处理多个仓库（本地或远程）。

### 功能

- 在一条命令中处理多个仓库
- 支持本地和远程仓库
- 可配置的输出格式（XML、Markdown、JSON、Plain）
- 从多个 .env 文件位置加载环境变量
- 全面的错误处理
- 进度报告

### 安装

需要 Python 3.10+ 和 repomix CLI：

```bash
# 安装 repomix
npm install -g repomix

# 安装 Python 依赖（如果需要）
pip install pytest pytest-cov pytest-mock  # 用于运行测试
```

### 用法

**处理单个仓库：**

```bash
python repomix_batch.py /path/to/repo
```

**处理多个仓库：**

```bash
python repomix_batch.py /repo1 /repo2 /repo3
```

**处理远程仓库：**

```bash
python repomix_batch.py owner/repo1 owner/repo2 --remote
```

**从 JSON 文件：**

```bash
python repomix_batch.py -f repos.json
```

**带选项：**

```bash
python repomix_batch.py /repo1 /repo2 \
  --style markdown \
  --output-dir output \
  --remove-comments \
  --include "src/**/*.ts" \
  --ignore "tests/**" \
  --verbose
```

### 配置文件格式

使用仓库配置创建 `repos.json`：

```json
[
  {
    "path": "/path/to/local/repo",
    "output": "custom-output.xml"
  },
  {
    "path": "owner/repo",
    "remote": true
  },
  {
    "path": "https://github.com/owner/repo",
    "remote": true,
    "output": "repo-output.md"
  }
]
```

### 环境变量

按优先级顺序加载 .env 文件：

1. 进程环境（最高优先级）
2. `./repomix/.env`（技能特定）
3. `./skills/.env`（技能目录）
4. `./.claude/.env`（最低优先级）

### 命令行选项

```
位置参数：
  repos                  要处理的仓库路径或 URL

选项：
  -h, --help            显示帮助信息
  -f, --file FILE       包含仓库配置的 JSON 文件
  --style {xml,markdown,json,plain}
                        输出格式（默认：xml）
  -o, --output-dir DIR  输出目录（默认：repomix-output）
  --remove-comments     从源文件中移除注释
  --include PATTERN     包含模式（glob）
  --ignore PATTERN      忽略模式（glob）
  --no-security-check   禁用安全检查
  -v, --verbose         详细输出
  --remote              将所有仓库视为远程 URL
```

### 示例

**处理本地仓库：**

```bash
python repomix_batch.py /path/to/repo1 /path/to/repo2 --style markdown
```

**处理远程仓库：**

```bash
python repomix_batch.py yamadashy/repomix facebook/react --remote
```

**混合配置：**

```bash
python repomix_batch.py \
  /local/repo \
  --remote owner/remote-repo \
  -f additional-repos.json \
  --style json \
  --remove-comments
```

**仅 TypeScript 项目：**

```bash
python repomix_batch.py /repo1 /repo2 \
  --include "**/*.ts,**/*.tsx" \
  --ignore "**/*.test.ts,dist/" \
  --remove-comments \
  --style markdown
```

### 测试

运行带覆盖率的测试：

```bash
cd tests
pytest test_repomix_batch.py -v --cov=repomix_batch --cov-report=term-missing
```

当前覆盖率：99%

### 退出码

- `0` - 所有仓库处理成功
- `1` - 一个或多个仓库失败或发生错误

### 故障排除

**找不到 repomix：**

```bash
npm install -g repomix
```

**权限被拒绝：**

```bash
chmod +x repomix_batch.py
```

**超时错误：**

- 默认超时：每个仓库 5 分钟
- 使用 `--include` 模式缩小范围
- 使用 `--ignore` 排除大型目录

**未指定仓库：**

- 提供仓库路径作为参数
- 或使用 `-f` 标志和 JSON 配置文件
