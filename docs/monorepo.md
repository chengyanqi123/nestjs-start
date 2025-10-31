## Monorepo

`Monorepo`（Monolithic Repository，单体仓库）是一种项目代码管理方式，指将多个相关联的项目（或模块、包）的代码存储在同一个仓库中进行管理，而不是将每个项目拆分为独立的仓库（Multi-repo）。

`Monorepo` 的核心价值是简化多项目协作和代码共享，尤其适合规模较大、关联紧密的项目群。但它也并非银弹，随着仓库体积增长，可能需要解决构建性能、权限控制等问题，需根据团队规模和项目特点选择是否使用。

### 核心特点

1. 集中管理：所有相关项目（如前端应用、后端服务、共享组件库、工具函数等）的代码都在同一个仓库里。
2. 共享依赖与代码：不同项目可以直接共享代码（如公共组件、工具函数）或依赖包，避免重复开发和维护。
3. 统一工作流：使用统一的构建、测试、部署流程，便于团队协作和标准化。
4. 原子化变更：一次提交可以同时修改多个项目（例如，修改共享组件的同时更新依赖它的应用），保证变更的一致性。

### 适用场景

> 例如：大型前端项目（多个应用共享组件库）、企业内部工具集、框架源码（如 `React`、`Vue` 的仓库包含核心库、文档、示例等）。

1. 多个项目关联性强（如同一产品的前端、后端、组件库）。
2. 需要频繁跨项目共享代码或协同开发。
3. 团队希望统一规范（构建、测试、代码风格等）。

### 常用工具

1. 包管理工具：`pnpm workspace`、`yarn workspace`、`npm workspace`（支持 Monorepo 的依赖管理）。
2. 专用工具：`Nx`、`Turborepo`（增强型构建工具，支持任务缓存、依赖分析等）、`Lerna`（早期流行，现在多与 pnpm/yarn 配合使用）。

### 起步

- 初始化

```bash
# 1. 创建项目
mkdir monorepo-example && cd monorepo-example

# 2. 初始化
pnpm init

# 3. 创建workspace文件, 并指定子包目录, 如下:
# package:
#   - 'packages/**'
#   - 'shared/**'
touch pnpm-workspace.yaml
```

- 建立子包

以在`shared`目录创建一个`utils`包为例

```bash
# 1. 创建并初始化子包
mkdir -p shared/utils && cd shared/utils
pnpm init

# 或者
mkdir -p shared/utils && pnpm init --dir shared/utils


# 3. 根据实际情况修改package.json
# {
#   "name": "@your-org/utils",  // 子包名称（必须唯一）
#   "version": "1.0.0",
#   "main": "index.ts",  // 入口文件（根据实际情况修改）
#   ...
# }
```

- 依赖安装

1. 安装依赖到根目录（所有包共享）

`-w` 或 `--workspace-root` 表示安装到工作区根目录

```bash
# 安装开发依赖（如 eslint、typescript 等）
pnpm add -D <package-name> -w

# 安装生产依赖
pnpm add <package-name> -w
```

2. 安装依赖到特定子包

```bash
# 通过包名安装（package.json 中的 name 字段）
pnpm add <package-name> --filter <subpackage-name>

# 通过路径安装
pnpm add <package-name> --filter ./packages/<subpackage-dir>

# 安装开发依赖到特定子包
pnpm add -D <package-name> --filter <subpackage-name>
```

注意: `name` 是子包的唯一标识，后续其他包依赖它时会用到，一定要保持唯一

3. 安装本地子包作为依赖

```bash
pnpm add <subpackage-name>@workspace --filter <dependent-subpackage>
# 运行后会在依赖的子包 package.json 中添加类似 "@myorg/utils": "workspace:*" 的依赖
```
