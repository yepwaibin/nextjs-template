# Next.js Template

这是一个功能完整的 Next.js 项目模板，集成了现代前端开发的最佳实践。

## ✨ 特性

- ⚡ **Next.js 16** - React 框架，支持 App Router
- 🎨 **Tailwind CSS 4** - 实用优先的 CSS 框架
- 🧩 **shadcn/ui** - 可重用的高质量组件库
- 📝 **TypeScript** - 类型安全
- 🔧 **ESLint** - 代码检查
- 💅 **Prettier** - 代码格式化
- 🐶 **Husky** - Git hooks
- 📋 **Commitizen** - 规范化 commit 信息
- ✅ **Commitlint** - 校验 commit 信息
- 🚀 **Lint-staged** - 暂存区代码检查

## 🚀 快速开始

### 安装依赖

```bash
npm install
```

### 开发

```bash
npm run dev
```

在浏览器中打开 [http://localhost:3000](http://localhost:3000) 查看结果。

### 构建

```bash
npm run build
```

### 启动生产服务器

```bash
npm start
```

## 📝 可用脚本

- `npm run dev` - 启动开发服务器
- `npm run build` - 构建生产版本
- `npm run start` - 启动生产服务器
- `npm run lint` - 运行 ESLint 检查
- `npm run lint:fix` - 运行 ESLint 并自动修复问题
- `npm run format` - 格式化所有文件
- `npm run format:check` - 检查文件格式
- `npm run commit` - 使用 Commitizen 提交代码（推荐）

## 🎨 添加 shadcn/ui 组件

使用以下命令添加 shadcn/ui 组件：

```bash
npx shadcn@latest add button
npx shadcn@latest add card
npx shadcn@latest add dialog
# ... 等等
```

更多组件请访问 [shadcn/ui](https://ui.shadcn.com/)

## 📋 提交规范

本项目使用 Commitizen 和 Commitlint 来规范 commit 信息。

### 使用 Commitizen 提交（推荐）

```bash
git add .
npm run commit
```

### Commit 类型

- `feat`: 新功能
- `fix`: 修复 bug
- `docs`: 文档变更
- `style`: 代码格式（不影响代码运行的变动）
- `refactor`: 重构（既不是新增功能，也不是修改 bug 的代码变动）
- `perf`: 性能优化
- `test`: 增加测试
- `chore`: 构建过程或辅助工具的变动
- `revert`: 回滚
- `build`: 打包

### 示例

```bash
feat: 添加用户登录功能
fix: 修复页面加载错误
docs: 更新 README 文档
```

## 🔧 Git Hooks

项目配置了以下 Git hooks：

- **pre-commit**: 在提交前运行 lint-staged，自动格式化和检查代码
- **commit-msg**: 校验 commit 信息是否符合规范

## 📁 项目结构

```
.
├── app/                  # Next.js App Router 页面
├── components/           # React 组件
│   └── ui/              # shadcn/ui 组件
├── lib/                 # 工具函数
├── public/              # 静态资源
├── .husky/              # Git hooks
├── components.json      # shadcn/ui 配置
├── tailwind.config.ts   # Tailwind CSS 配置
├── tsconfig.json        # TypeScript 配置
└── package.json         # 项目依赖
```

## 🛠️ 技术栈

- [Next.js](https://nextjs.org/) - React 框架
- [React](https://react.dev/) - UI 库
- [TypeScript](https://www.typescriptlang.org/) - 类型系统
- [Tailwind CSS](https://tailwindcss.com/) - CSS 框架
- [shadcn/ui](https://ui.shadcn.com/) - 组件库
- [ESLint](https://eslint.org/) - 代码检查
- [Prettier](https://prettier.io/) - 代码格式化
- [Husky](https://typicode.github.io/husky/) - Git hooks
- [Commitizen](https://commitizen-tools.github.io/commitizen/) - Commit 规范化

## 📄 License

MIT
