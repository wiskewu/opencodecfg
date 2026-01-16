---
name: ui-ux-pro-max
description: "UI/UX 设计智能。50 种样式，21 种配色方案，50 种字体搭配，20 种图表，8 种技术栈（React, Next.js, Vue, Svelte, SwiftUI, React Native, Flutter, Tailwind）。操作：计划、构建、创建、设计、实施、审查、修复、优化、增强、重构、检查 UI/UX 代码。项目：网站、落地页、仪表盘、管理面板、电子商务、SaaS、作品集、博客、移动应用、.html、.tsx、.vue、.svelte。元素：按钮、模态框、导航栏、侧边栏、卡片、表格、表单、图表。样式：玻璃拟态、黏土拟态、极简主义、野兽派、新拟态、Bento 网格、暗色模式、响应式、拟物化、扁平化。主题：配色方案、可访问性、动画、布局、字体排版、字体搭配、间距、悬停、阴影、渐变。"
---

# UI/UX Pro Max - 设计智能

可搜索的 UI 样式、配色方案、字体搭配、图表类型、产品推荐、UX 指南和技术栈特定最佳实践数据库。

## 前置条件

检查 Python 是否已安装：

```bash
python3 --version || python --version
```

如果 Python 未安装（空输出应视为未安装），请根据用户的操作系统安装：

**macOS：**

```bash
brew install python3
```

**Ubuntu/Debian：**

```bash
sudo apt update && sudo apt install python3
```

**Windows：**

```powershell
winget install Python.Python.3.12
```

---

## 如何使用此技能

当用户请求 UI/UX 工作（设计、构建、创建、实施、审查、修复、优化）时，请遵循以下工作流程：

### 第一步：分析用户需求

从用户请求中提取关键信息：

- **产品类型**：SaaS、电子商务、作品集、仪表盘、落地页等
- **风格关键词**：极简、有趣、专业、优雅、暗色模式等
- **行业**：医疗健康、金融科技、游戏、教育等
- **技术栈**：React、Vue、Next.js，或默认为 `html-tailwind`

### 第二步：搜索相关领域

多次使用 `search.py` 收集全面信息。持续搜索直到获得足够的上下文。

```bash
python scripts/search.py "<keyword>" --domain <domain> [-n <max_results>]
```

**推荐的搜索顺序：**

1. **产品** - 获取产品类型的风格建议
2. **风格** - 获取详细风格指南（颜色、效果、框架）
3. **字体排版** - 获取 Google Fonts 导入的字体搭配
4. **颜色** - 获取配色方案（主色、辅助色、CTA、背景、文字、边框）
5. **落地页** - 获取页面结构（如果是落地页）
6. **图表** - 获取图表建议（如果是仪表盘/分析）
7. **UX** - 获取最佳实践和反模式
8. **技术栈** - 获取技术栈特定指南（默认：html-tailwind）

### 第三步：技术栈指南（默认：html-tailwind）

如果用户未指定技术栈，**默认为 `html-tailwind`**。

```bash
python scripts/search.py "<keyword>" --stack html-tailwind
```

可用的技术栈：`html-tailwind`、`react`、`nextjs`、`vue`、`svelte`、`swiftui`、`react-native`、`flutter`

---

## 搜索参考

### 可用的领域

| 领域 | 用途 | 示例关键词 |
|------|------|------------|
| `product` | 产品类型推荐 | SaaS、电子商务、作品集、医疗健康、美妆、服务 |
| `style` | UI 样式、颜色、效果 | 玻璃拟态、极简主义、暗色模式、野兽派 |
| `typography` | 字体搭配、Google Fonts | 优雅、有趣、专业、现代 |
| `color` | 按产品类型的配色方案 | saas、电子商务、医疗健康、美妆、金融科技、服务 |
| `landing` | 页面结构、CTA 策略 | hero, hero-centric, testimonial, pricing, social-proof |
| `chart` | 图表类型、库推荐 | 趋势、比较、时间线、漏斗、饼图 |
| `ux` | 最佳实践、反模式 | 动画、可访问性、z-index、加载 |
| `prompt` | AI 提示词、CSS 关键词 | （样式名称） |

### 可用的技术栈

| 技术栈 | 重点 |
|--------|------|
| `html-tailwind` | Tailwind 工具类、响应式、a11y（默认） |
| `react` | 状态、钩子、性能、模式 |
| `nextjs` | SSR、路由、图像、API 路由 |
| `vue` | Composition API、Pinia、Vue Router |
| `svelte` | Runes、 stores、SvelteKit |
| `swiftui` | 视图、状态、导航、动画 |
| `react-native` | 组件、导航、列表 |
| `flutter` | 组件、状态、布局、主题 |

---

## 示例工作流程

**用户请求：** "为专业皮肤护理服务制作落地页"

**AI 应执行：**

```bash
# 1. 搜索产品类型
python scripts/search.py "beauty spa wellness service" --domain product

# 2. 搜索风格（基于行业：美妆、优雅）
python scripts/search.py "elegant minimal soft" --domain style

# 3. 搜索字体排版
python scripts/search.py "elegant luxury" --domain typography

# 4. 搜索配色方案
python scripts/search.py "beauty spa wellness" --domain color

# 5. 搜索落地页结构
python scripts/search.py "hero-centric social-proof" --domain landing

# 6. 搜索 UX 指南
python scripts/search.py "animation" --domain ux
python scripts/search.py "accessibility" --domain ux

# 7. 搜索技术栈指南（默认：html-tailwind）
python scripts/search.py "layout responsive" --stack html-tailwind
```

**然后：** 综合所有搜索结果并实施设计。

---

## 获得更好结果的技巧

1. **关键词要具体** - "医疗 SaaS 仪表盘" > "应用"
2. **多次搜索** - 不同关键词揭示不同见解
3. **组合领域** - 样式 + 字体排版 + 颜色 = 完整设计系统
4. **始终检查 UX** - 搜索 "动画"、"z-index"、"可访问性" 以了解常见问题
5. **使用技术栈标志** - 获取实施特定的最佳实践
6. **迭代** - 如果首次搜索不匹配，请尝试不同的关键词

---

## 专业 UI 的常见规则

这些是经常被忽视的问题，会使 UI 看起来不专业：

### 图标和视觉元素

| 规则 | 应该 | 不应该 |
|------|------|--------|
| **不要使用表情符号图标** | 使用 SVG 图标（Heroicons、Lucide、Simple Icons） | 使用表情符号如 🎨 🚀 ⚙️ 作为 UI 图标 |
| **稳定的悬停状态** | 悬停时使用颜色/不透明度过渡 | 使用会改变布局的缩放变换 |
| **正确的品牌标志** | 从 Simple Icons 研究官方 SVG | 猜测或使用错误的标志路径 |
| **一致的图标尺寸** | 使用固定的 viewBox（24x24）配合 w-6 h-6 | 随机混合不同的图标尺寸 |

### 交互和光标

| 规则 | 应该 | 不应该 |
|------|------|--------|
| **光标指针** | 为所有可点击/可悬停的卡片添加 `cursor-pointer` | 在交互元素上保留默认光标 |
| **悬停反馈** | 提供视觉反馈（颜色、阴影、边框） | 不指示元素是可交互的 |
| **平滑过渡** | 使用 `transition-colors duration-200` | 瞬间状态变化或太慢（>500ms） |

### 浅色/深色模式对比度

| 规则 | 应该 | 不应该 |
|------|------|--------|
| **浅色模式玻璃卡片** | 使用 `bg-white/80` 或更高不透明度 | 使用 `bg-white/10`（太透明） |
| **浅色模式文字对比度** | 文字使用 `#0F172A`（slate-900） | 正文文字使用 `#94A3B8`（slate-400） |
| **浅色模式辅助文字** | 最小使用 `#475569`（slate-600） | 使用 gray-400 或更浅 |
| **边框可见性** | 浅色模式使用 `border-gray-200` | 使用 `border-white/10`（不可见） |

### 布局和间距

| 规则 | 应该 | 不应该 |
|------|------|--------|
| **浮动导航栏** | 添加 `top-4 left-4 right-4` 间距 | 将导航栏固定在 `top-0 left-0 right-0` |
| **内容内边距** | 考虑固定导航栏高度 | 让内容隐藏在其他固定元素后面 |
| **一致的 最大宽度** | 使用相同的 `max-w-6xl` 或 `max-w-7xl` | 混合不同的容器宽度 |

---

## 交付前检查清单

交付 UI 代码前，请验证以下项目：

### 视觉质量

- [ ] 没有使用表情符号作为图标（使用 SVG 代替）
- [ ] 所有图标来自一致的图标集（Heroicons/Lucide）
- [ ] 品牌标志正确（从 Simple Icons 验证）
- [ ] 悬停状态不会引起布局偏移
- [ ] 直接使用主题颜色（bg-primary）而不是 var() 包装器

### 交互

- [ ] 所有可点击元素都有 `cursor-pointer`
- [ ] 悬停状态提供清晰的视觉反馈
- [ ] 过渡平滑（150-300ms）
- [ ] 键盘导航的焦点状态可见

### 浅色/深色模式

- [ ] 浅色模式文字有足够的对比度（最低 4.5:1）
- [ ] 玻璃/透明元素在浅色模式下可见
- [ ] 边框在两种模式下都可见
- [ ] 交付前测试两种模式

### 布局

- [ ] 浮动元素与边缘有适当的间距
- [ ] 没有内容隐藏在固定导航栏后面
- [ ] 在 320px、768px、1024px、1440px 下响应式
- [ ] 移动端没有水平滚动

### 可访问性

- [ ] 所有图片都有 alt 文字
- [ ] 表单输入有标签
- [ ] 颜色不是唯一的指示方式
- [ ] 尊重 `prefers-reduced-motion`
