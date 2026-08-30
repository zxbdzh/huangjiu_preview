# 黄酒文化展示 Demo 项目

[English](README.en.md)

## 项目简介

这是一个基于 Vue 3 + TypeScript + Vite 的现代化古风Web应用，用于展示黄酒文化背景、产品介绍和Unity WebGL作品。项目采用响应式设计，具有优雅的古风UI界面和流畅的动画效果。

## 技术栈

### 核心框架
- **Vue 3.5.24** - 现代化前端框架
- **TypeScript** - 类型安全的JavaScript
- **Vite 7.2.4** - 快速构建工具
- **Vue Router 4.6.3** - 路由管理

### UI框架与样式
- **Element Plus 2.11.8** - Vue 3 UI组件库
- **Sass** - CSS预处理器
- **自定义古风设计系统** - 传统中国风配色与样式

### 动画与交互
- **GSAP 3.13.0** - 高性能动画库
- **ScrollReveal 4.0.9** - 滚动显示动画

### 状态管理
- **Pinia 3.0.4** - Vue状态管理库

### 开发工具
- **pnpm** - 包管理器
- **Vue TSC** - TypeScript编译检查

## 项目结构

```
huangjiu_preview/
├── public/                     # 静态资源
│   ├── unity/                  # Unity WebGL文件目录
│   └── favicon.ico
├── src/
│   ├── assets/                 # 资源文件
│   │   ├── styles/             # 样式文件
│   │   │   ├── variables.scss  # SCSS变量定义
│   │   │   └── base.scss       # 基础样式
│   │   └── main.ts             # 应用入口
│   ├── components/             # 组件目录
│   │   ├── common/              # 通用组件
│   │   │   ├── AppNavbar.vue   # 导航栏组件
│   │   │   └── AppFooter.vue   # 页脚组件
│   │   └── sections/           # 页面区块组件
│   │       ├── HeroSection.vue        # 首屏区域
│   │       ├── BackgroundSection.vue  # 背景介绍区域
│   │       ├── UnitySection.vue       # Unity作品展示区域
│   │       ├── ProductsSection.vue    # 产品展示区域
│   │       └── PurchaseSection.vue    # 购买区域
│   ├── router/                 # 路由配置
│   │   └── index.ts
│   ├── views/                  # 页面视图
│   │   └── HomeView.vue        # 主页面
│   └── App.vue                 # 根组件
├── index.html                  # HTML模板
├── package.json                # 项目配置
├── tsconfig.app.json          # TypeScript配置
├── tsconfig.json              # TypeScript基础配置
├── tsconfig.node.json         # Node.js TypeScript配置
├── vite.config.ts             # Vite配置
└── README.md                  # 项目文档
```

## 功能特性

### 🎨 古风UI设计
- 传统中国风配色方案（朱红、墨黑、金黄、青绿等）
- 优雅的字体和排版设计
- 现代化响应式布局
- 精美的视觉效果和过渡动画

### 🏠 页面区块
1. **导航栏** - 固定顶部导航，包含主要功能入口
2. **首屏区域** - 项目标题、简短介绍和主要按钮
3. **背景介绍** - 黄酒文化历史背景详细展示
4. **Unity作品** - 集成Unity WebGL作品展示区域
5. **产品展示** - 产品卡片网格布局，支持筛选和搜索
6. **购买区域** - 购买流程和联系表单
7. **页脚** - 版权信息和社交链接

### 🎯 交互特性
- GSAP动画效果，提供流畅的用户体验
- ScrollReveal滚动显示动画
- 响应式设计，适配各种设备
- 平滑滚动和页面过渡效果

### 🔧 技术特性
- TypeScript类型安全
- 模块化组件架构
- 现代化构建工具
- 代码规范和最佳实践

## 快速开始

### 环境要求
- Node.js 16+
- pnpm (推荐) 或 npm/yarn

### 安装依赖
```bash
pnpm install
```

### 开发模式
```bash
pnpm dev
```

### 构建生产版本
```bash
pnpm build
```

### 预览生产版本
```bash
pnpm preview
```

### TypeScript类型检查
```bash
pnpm vue-tsc -b
```

## Unity WebGL集成

### 文件结构
Unity WebGL文件应放置在 `public/unity/` 目录下：

```
public/unity/
├── Build/
│   ├── *.loader.js
│   ├── *.data
│   ├── *.framework.js
│   ├── *.memory.js
│   └── *.wasm
├── TemplateData/
│   ├── style.css
│   └── UnityProgress.js
└── index.html
```

### 配置说明
Unity作品的配置信息在 `src/components/sections/UnitySection.vue` 组件中进行设置，包括：
- Unity加载器路径
- 构建文件路径
- 画布尺寸和样式
- 错误处理和加载状态

## 样式系统

### 颜色变量
```scss
$primary-color: #c73e3a;    // 朱红色
$secondary-color: #f8b62d;  // 金黄色
$accent-color: #2c5f7c;     // 青绿色
$text-dark: #2c3e50;       // 深色文本
$text-light: #7f8c8d;      // 浅色文本
$bg-light: #faf8f3;        // 浅色背景
$bg-dark: #1a1a1a;         // 深色背景
```

### 字体设置
```scss
$font-family-chinese: 'Noto Sans SC', sans-serif;
$font-family-english: 'Georgia', serif;
$font-family-base: $font-family-chinese;
```

### 响应式断点
```scss
$breakpoint-xs: 480px;
$breakpoint-sm: 768px;
$breakpoint-md: 1024px;
$breakpoint-lg: 1280px;
$breakpoint-xl: 1536px;
```

## 组件说明

### AppNavbar
- 固定顶部导航栏
- 响应式菜单设计
- 平滑滚动到对应区块
- 古风样式设计

### HeroSection
- 首屏展示区域
- 项目标题和简介
- 主要操作按钮
- GSAP入场动画

### BackgroundSection
- 背景介绍区域
- 黄酒文化历史
- 图片和文字结合展示
- 滚动显示动画

### UnitySection
- Unity WebGL作品集成
- 加载状态显示
- 错误处理机制
- 响应式画布设计

### ProductsSection
- 产品卡片网格展示
- 产品筛选和搜索功能
- Element Plus组件集成
- 响应式布局设计

### PurchaseSection
- 购买流程区域
- 联系表单功能
- 步骤指示器
- 表单验证

### AppFooter
- 页脚信息展示
- 版权信息
- 社交媒体链接
- 网站地图

## 开发指南

### 代码规范
- 使用TypeScript进行类型检查
- 遵循Vue 3 Composition API最佳实践
- 使用Sass进行样式开发
- 组件命名采用PascalCase
- 文件命名采用kebab-case

### 提交规范
```bash
git add .
git commit -m "feat: 添加新功能"
git commit -m "fix: 修复bug"
git commit -m "docs: 更新文档"
git commit -m "style: 代码格式调整"
git commit -m "refactor: 代码重构"
git commit -m "test: 测试相关"
git commit -m "chore: 构建过程或辅助工具的变动"
```

## 项目状态与更新

### 当前版本状态
✅ **项目结构完整** - 所有组件文件已创建并配置  
✅ **导入路径修复** - 修复了HomeView.vue中的组件导入语句格式错误  
✅ **样式冲突解决** - 移除了重复的.background-pattern样式定义，统一背景容器结构  
✅ **Unity功能优化** - 修复了Unity全屏功能，改为向Unity实例发送postMessage消息  
✅ **滚动条隐藏** - 为Unity iframe添加了跨浏览器兼容的滚动条隐藏样式  
✅ **代码质量** - 通过TypeScript类型检查，无编译错误  

### 最新修复内容
- **组件导入路径**: 修复了所有组件的导入语句，使用正确的相对路径格式
- **背景样式统一**: 统一了所有组件的背景容器结构，避免样式冲突
- **Unity交互改进**: 全屏按钮现在通过postMessage与Unity实例通信，而不是直接全屏iframe
- **用户体验**: 隐藏了Unity iframe的滚动条，提供更沉浸的体验
- **UI布局优化**: 移除了HeroSection中的装饰性波浪分隔符，调整组件间距为更合理的3xl，并在App根容器添加底部间距彻底解决底部留白问题

### 🎨 动画系统升级 (最新)
- **背景色渐入适配**: 页面加载时背景色从深色(#424242)平滑过渡到目标色(#FFFFF0)，解决突兀感
- **交互式动画系统**: 
  - Section滚动显示动画，带渐进式延迟效果
  - 卡片悬停缩放和阴影动画(y: -8px, scale: 1.02)
  - 按钮点击涟漪效果，Material Design风格的交互反馈
  - 背景纹理和标题的视差滚动效果
- **响应式优化**: 移动端背景纹理透明度调整，确保性能和可读性
- **性能优化**: 使用GSAP ScrollTrigger实现高性能滚动动画，支持反向播放

### 技术债务清理
- 移除了重复的CSS样式定义
- 优化了组件结构和样式继承
- 确保了TypeScript类型安全
- 统一了代码格式和规范
- 移除了不必要的装饰性元素，简化页面结构
  +++++++ REPLACE

### 部署说明
1. 运行构建命令：`pnpm build`
2. 将 `dist` 目录部署到Web服务器
3. 确保服务器支持SPA路由（History API）
4. 配置HTTPS（推荐）
5. 优化静态资源缓存策略

## 浏览器支持

- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+

## 许可证

MIT License

## 贡献指南

1. Fork 本项目
2. 创建特性分支 (`git checkout -b feature/AmazingFeature`)
3. 提交更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 创建 Pull Request

## 联系方式

如有问题或建议，请通过以下方式联系：

- 项目Issues: [GitHub Issues](https://github.com/your-repo/issues)
- 邮箱: your-email@example.com

---

**注意**: 本项目为Demo展示项目，部分功能使用占位符，实际使用时请替换为真实内容和数据。
