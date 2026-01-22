已创建的文件结构:
konvajs/
├── SKILL.md
├── README.md
├── references/
│   ├── core-concepts.md
│   ├── shapes.md
│   ├── styling.md
│   ├── events.md
│   ├── drag-drop.md
│   ├── animations.md
│   ├── filters.md
│   ├── transformer.md
│   ├── serialization.md
│   ├── performance.md
│   ├── frameworks.md
│   ├── nodejs.md
│   └── api/
│       ├── core-api.md          # Stage, Layer, Node, Container, Group
│       ├── shapes-api.md        # All shape types
│       ├── animation-api.md     # Animation, Tween, Easings
│       ├── transformer-api.md   # Transformer controls
│       ├── filters-api.md       # All filter functions
│       └── utilities-api.md     # Konva.Util, Transform, etc.

主文件:

- SKILL.md - 技能主文档，包含概述、快速开始、核心概念、形状、样式、事件、拖拽、动画、滤镜、Transformer、序列化、性能优化、框架集成和 Node.js 支持
References 文件夹 (13个参考文档):
- core-concepts.md - Stage、Layer、节点层次结构
- shapes.md - 所有形状类型（Rect、Circle、Line、Image、Text、Path等）
- styling.md - 填充、描边、阴影、不透明度
- events.md - 事件处理（鼠标、触摸、拖拽、键盘）
- drag-drop.md - 拖拽功能与边界控制
- animations.md - Konva.Animation 和 Konva.Tween 动画
- filters.md - 图像滤镜（Blur、Grayscale、Sepia等）
- transformer.md - 形状选择与变换
- serialization.md - JSON序列化、Undo/Redo
- performance.md - 缓存、图层管理、性能优化
- frameworks.md - React、Vue、Angular、Svelte 集成
- nodejs.md - 服务端渲染与图像生成
基于 konva-site 官方文档创建，包含所有官方示例代码和最佳实践。

API 文档包含:

1. core-api.md - Stage, Layer, Node, Container, Group, FastLayer 的完整方法和属性
2. shapes-api.md - 15种形状(Rect, Circle, Line, Image, Text, Path, Star, RegularPolygon, Arc, Wedge, Ring, Label, Tag, Sprite, Arrow)
3. animation-api.md - Konva.Animation, Konva.Tween, Konva.Easings
4. transformer-api.md - 形状选择、缩放、旋转控制
5. filters-api.md - 17种滤镜(Blur, Grayscale, Sepia, Noise, Pixelate, RGB, HSV, HSL, Threshold, Brighten, Contrast, Invert, Emboss, Enhance, Kaleidoscope, Mask, Posterize, RGBA)
6. utilities-api.md - Konva.Util, Konva.Transform, Konva.Context, Konva.Canvas, 全局设置
