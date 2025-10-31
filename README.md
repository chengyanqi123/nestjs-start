## 简介

这是一个从零开始学习NestJS的开源项目，旨在帮助开发者系统地学习和掌握NestJS框架的核心概念、最佳实践和开发技巧。

本项目采用Monorepo架构，使用pnpm workspace进行管理，便于组织和维护多个相关模块。项目主要用于NestJS学习和实践，包含各种示例代码、装饰器示例和学习文档。

## 目录结构

```txt
├── docs/                 # 文档目录
├── parts/                # 每一章节的代码存放目录
├── shared/               # 共享代码目录
├── .gitignore            # Git忽略文件
├── package.json          # 项目配置和依赖
├── pnpm-workspace.yaml   # pnpm workspace配置
└── README.md             # 项目说明文档
```

## 技术栈

采用`Monorepo`架构，使用`pnpm`作为包管理工具，管理多个相关模块。包含`NestJS`、`TypeScript`、`PostgreSQL`、`TypeORM`、`Redis`、`JWT`、`Nginx`、`Docker`等相关技术。

## 学习路径

### 前置知识

必须

- 熟悉基本的`JavaScript`
- 熟悉`Node.js`

更好

- 了解基本的[Monorepo](./docs/monorepo.md)相关知识
- 了解`TypeScript`的装饰器`(Decorators)`
- 了解或使用过`Express`、`Koa`、`Egg.js`等框架或者有过其它语言相关的后端开发经验
- 了解设计模式（如MVC、DI、AOP、依赖反转、依赖注入等）

### 第一阶段：基础概念

- [x] TypeScript基础
- [x] 装饰器(Decorators)理解
- [ ] NestJS核心概念（模块、控制器、服务）
- [ ] 依赖注入(DI)