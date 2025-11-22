# Next.js Template 配置说明

## 📦 已安装的依赖

### 核心依赖

- **Next.js 16.0.3** - React 框架
- **React 19.2.0** - UI 库
- **TypeScript 5** - 类型系统

### UI 相关

- **Tailwind CSS 4** - CSS 框架
- **shadcn/ui 相关**:
  - `class-variance-authority` - 样式变体管理
  - `clsx` - 类名合并
  - `tailwind-merge` - Tailwind 类名智能合并
  - `lucide-react` - 图标库

### 代码质量工具

- **ESLint 9** - 代码检查
  - `eslint-config-next` - Next.js ESLint 配置
  - `eslint-config-prettier` - Prettier 兼容配置
- **Prettier 3** - 代码格式化
  - `prettier-plugin-tailwindcss` - Tailwind CSS 排序插件

### Git 工作流工具

- **Husky 9** - Git hooks 管理
- **Lint-staged 16** - 暂存文件检查
- **Commitizen 4** - 规范化 commit 工具
  - `cz-conventional-changelog` - 常规提交格式
- **Commitlint 20** - Commit 信息校验
  - `@commitlint/config-conventional` - 常规提交规范

## 📝 配置文件说明

### 代码格式化

- **`.prettierrc`** - Prettier 配置
  - 使用单引号
  - 不使用分号
  - 2 空格缩进
  - 100 字符换行
  - 集成 Tailwind CSS 插件

- **`.prettierignore`** - Prettier 忽略文件

### Git Hooks

- **`.husky/pre-commit`** - 提交前运行 lint-staged
- **`.husky/commit-msg`** - 提交时校验 commit 信息
- **`.lintstagedrc.js`** - lint-staged 配置
  - 对 JS/TS 文件运行 ESLint 和 Prettier
  - 对其他文件运行 Prettier

### Commit 规范

- **`commitlint.config.js`** - Commitlint 配置
  - 支持的类型: feat, fix, docs, style, refactor, perf, test, chore, revert, build

### ESLint

- **`eslint.config.mjs`** - ESLint 配置
  - Next.js 推荐配置
  - TypeScript 支持
  - Prettier 兼容

### shadcn/ui

- **`components.json`** - shadcn/ui 配置
  - 风格: new-york
  - 使用 RSC (React Server Components)
  - 使用 CSS 变量
  - 基础色: zinc

- **`lib/utils.ts`** - 工具函数
  - `cn()` 函数用于合并类名

### Tailwind CSS

- **`tailwind.config.ts`** - Tailwind 配置
  - 支持暗色模式
  - shadcn/ui 颜色变量
  - 自定义圆角变量

- **`app/globals.css`** - 全局样式
  - shadcn/ui CSS 变量定义
  - 明暗主题颜色

### TypeScript

- **`tsconfig.json`** - TypeScript 配置
  - 路径别名: `@/*`
  - 严格模式开启
  - JSX: react-jsx

### VSCode

- **`.vscode/settings.json`** - VSCode 设置
  - 保存时自动格式化
  - ESLint 自动修复
  - Tailwind CSS 智能提示

- **`.vscode/extensions.json`** - 推荐扩展
  - ESLint
  - Prettier
  - Tailwind CSS IntelliSense

## 🚀 可用脚本

```bash
# 开发
npm run dev              # 启动开发服务器

# 构建
npm run build            # 构建生产版本
npm run start            # 启动生产服务器

# 代码质量
npm run lint             # 运行 ESLint
npm run lint:fix         # 运行 ESLint 并自动修复
npm run format           # 格式化所有文件
npm run format:check     # 检查文件格式

# Git 工作流
npm run commit           # 使用 Commitizen 提交（推荐）
npm run prepare          # Husky 安装 (自动运行)
```

## 📁 项目结构

```
next-template/
├── .husky/                    # Git hooks
│   ├── pre-commit            # 提交前检查
│   └── commit-msg            # 提交信息校验
├── .vscode/                   # VSCode 配置
│   ├── settings.json         # 编辑器设置
│   └── extensions.json       # 推荐扩展
├── app/                       # Next.js App Router
│   ├── layout.tsx            # 根布局
│   ├── page.tsx              # 首页
│   ├── globals.css           # 全局样式
│   └── favicon.ico           # 网站图标
├── components/                # React 组件
│   └── ui/                   # shadcn/ui 组件目录
├── lib/                       # 工具函数
│   └── utils.ts              # cn() 等工具函数
├── public/                    # 静态资源
├── .lintstagedrc.js          # lint-staged 配置
├── .prettierrc               # Prettier 配置
├── .prettierignore           # Prettier 忽略文件
├── commitlint.config.js      # Commitlint 配置
├── components.json           # shadcn/ui 配置
├── eslint.config.mjs         # ESLint 配置
├── next.config.ts            # Next.js 配置
├── package.json              # 项目依赖
├── postcss.config.mjs        # PostCSS 配置
├── tailwind.config.ts        # Tailwind CSS 配置
├── tsconfig.json             # TypeScript 配置
├── README.md                 # 项目说明
├── USAGE.md                  # 使用指南
└── TEMPLATE_INFO.md          # 本文件
```

## 🎯 使用此模板的优势

1. **开箱即用** - 所有工具已配置完成
2. **代码质量** - ESLint + Prettier 确保代码一致性
3. **Git 工作流** - Husky + Commitizen 规范团队协作
4. **类型安全** - TypeScript 提供类型检查
5. **现代 UI** - shadcn/ui 组件库随时可用
6. **最佳实践** - 遵循 Next.js 和 React 最佳实践

## 🔄 更新依赖

```bash
# 检查过期依赖
npm outdated

# 更新所有依赖到最新兼容版本
npm update

# 更新到最新版本（谨慎使用）
npx npm-check-updates -u
npm install
```

## 🤝 团队协作建议

1. **克隆项目后立即运行 `npm install`**
2. **安装推荐的 VSCode 扩展**
3. **使用 `npm run commit` 提交代码**
4. **遵循项目的代码规范**
5. **定期运行 `npm run lint` 检查代码**

## 📚 学习资源

- [Next.js 官方文档](https://nextjs.org/docs)
- [React 官方文档](https://react.dev/)
- [TypeScript 官方文档](https://www.typescriptlang.org/docs)
- [Tailwind CSS 官方文档](https://tailwindcss.com/docs)
- [shadcn/ui 官方文档](https://ui.shadcn.com/)
- [Conventional Commits 规范](https://www.conventionalcommits.org/)

## 🐛 常见问题

### Husky hooks 不工作

```bash
git init  # 确保是 Git 仓库
npm run prepare  # 重新安装 hooks
```

### shadcn/ui 组件无法导入

```bash
npx shadcn@latest add [component-name]  # 先添加组件
```

### 格式化冲突

确保 VSCode 使用 Prettier 作为默认格式化器，并且安装了 Prettier 扩展。

## 📄 License

MIT
