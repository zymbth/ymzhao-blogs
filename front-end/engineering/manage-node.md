---
description: node环境管理，node作为现代前端框架的必备运行环境，对它的全局、项目内运行时与包管理器管理是必须掌握的一项技能
head:
  - - meta
    - name: keywords
      content: node,npm,pnpm,volta,nvm,多版本
created: '2024-07-17'
---

# node环境管理

## 一、前言

对于由现代前端框架搭建的项目，都需要先装node环境，npm作为默认的包管理器

由于node版本在快速迭代中，几年前的老系统适用的运行环境可能远远落后于新系统，同时开发维护时，node版本的切换是很有必要的。

## 二、包管理器

yarn / pnpm 都是很优秀的包管理器，它们的优缺点及性能对比这里不提。目前来看，个人更推荐pnpm。

## 三、npm镜像

可通过npm命令手动设置镜像地址，提高在国内网络下的下载速度

```bash
> npm config get registry
https://registry.npmjs.org/
> npm config set registry https://registry.npmmirror.com/
```

也可借助 `nrm` 查看、切换npm镜像地址

```bash
> npm install -g nrm
> nrm ls
* npm ---------- https://registry.npmjs.org/
  yarn --------- https://registry.yarnpkg.com/
  tencent ------ https://mirrors.tencent.com/npm/
  cnpm --------- https://r.cnpmjs.org/
  taobao ------- https://registry.npmmirror.com/
  npmMirror ---- https://skimdb.npmjs.com/registry/
  huawei ------- https://repo.huaweicloud.com/repository/npm/
> nrm use taobao
 SUCCESS  The registry has been changed to 'taobao'.
```

## 四、node版本管理

### 1. nvm

一个简洁、古老的 Node.js 版本管理工具，支持 unix, macOS。Windows系统可安装[NVM for Windows](https://github.com/coreybutler/nvm-windows)。

使用 `nvm` 命令自行安装、切换本地 Node.js 版本。

### 2. volta⭐

[VOLTA](https://volta.sh/) 是一种无需繁琐操作即可管理 JavaScript 命令行工具的工具。它允许你将 node 及包管理器的版本锁定在项目中，无需手动切换，减轻一项心智成本。

::: details 注意

- 安装使用 volta 前，需移除已安装的 node, nvm 等，移除相关的 node 环境变量路径
- volta 对 pnpm 的支持有限，且需要按官网描述添加环境变量以开启对 pnpm 的支持
- pnpm 的全局安装目前不被允许，但可以通过 `volta run --pnpm <version> <COMMAND>...` 执行（例如：`volta run --pnpm 10.15.0 pnpm create vite test-pm --template vue`）
- 指定版本(pin)时，先 pin node，再 pin pnpm

打印 Volta 管理的工具链：

```pwsh
> volta list
⚡️ Currently active tools:

    Node: v20.20.2 (default)
    Yarn: v1.22.22 (default)
    Tool binaries available:
        pnpm, pnpx (default)
         (default)
```

在 Volta 中，pnpm 是作为工具包而不是包管理器，这解释了它对 pnpm 的有限支持

Volta 已经不再支持 uninstall 命令了，卸载需手动删除相关资源，例如 pnpm@11.28.2：

- 运行时目录: C:\Users\<your-name>\AppData\Local\Volta\tools\image\pnpm\11.28.2
- 对应安装包: C:\Users\<your-name>\AppData\Local\Volta\tools\inventory\pnpm\pnpm-11.28.2.tgz

:::

- 对比 nvm

假设有两个项目，volta 仅需要在 package.json 中添加一个配置属性 volta 即可自动切换工具链

::: code-group

```json [Project1]
{
  "volta": {
    "node": "22.21.1",
    "pnpm": "10.15.0"
  }
}
```

```json [Project2]
{
  "volta": {
    "node": "16.20.2",
    "pnpm": "8.15.9"
  }
}
```

:::

### 3. mise

Volta 已经不再维护了，官方建议当发现 volta 已经跟不上变化时，迁移到 [`mise`](https://mise.jdx.dev/)。

> [!IMPORTANT]
> **Volta is unmaintained.** Everything that works today should continue to do so for the foreseeable future, so if it is working for you, there is no particular _urgency_ to migrate to another tool, but we will not be able to address breakages from new OS releases or other changes in the ecosystem, so you should put it on your maintenance roadmap at some point. We recommend migrating to [`mise`](https://mise.jdx.dev/). See [issue #2080](https://github.com/volta-cli/volta/issues/2080).

Volta 功能已经足够了，暂未体验 mise。mise 是 volta 的超集，在工具版本管理上的区别：

- mise 可以管理 node, pnpm, deno, bun, java, python, uv 等等
- mise 会创建额外的配置文件，而不是将配置放在 package.json 中

### 4. pnpm⭐

pnpm 不仅仅是包管理器，它很早就内置了 Node 版本管理。

内容过多，详见下面单独章节

### 5. Corepack

Node 默认分发的一个工具，随 Node 分发的区间是 **14.19.0 起、到 25.0.0 之前**，之后仍可 `npm i -g corepack` 单独安装。

它的作用在于根据 `packageManager` 属性管理包管理器及版本，但无法管理 Node 版本。新版 Corepack 也会读 `devEngines.packageManager`，并在缺少顶层 `packageManager` 时以它为准；其 `onFail` 语义为 `ignore` 静默 / 未设或 `error` 报错 / `warn` 及其它值仅警告 —— 不实现 `download`。

### 对比

| 工具     | 主要功能                                          | 缺陷                                                                  |
| -------- | ------------------------------------------------- | --------------------------------------------------------------------- |
| nvm      | 全局 node 版本管理                                | 跨项目需手动切换node版本；不管理包管理器版本                          |
| ⭐volta   | 全局 & 项目级 node 版本、包管理器及其它工具链管理 | 不支持全局安装 pnpm                                                   |
| ⭐pnpm    | 全局 & 项目级 node 版本、pnpm 版本管理            | 旧版 pnpm（<v10.14）不支持；非 pnpm 项目用不上 |
| corepack | 项目级包管理器管理                                | 用途窄；Node 25 起需自行安装                                          |

可以组合使用，nvm & pnpm, volta & pnpm

::: details 各工具接管 Node 路径的原理差异

| 工具  | 接管机制                 | 路径与生效方式                                                                 |
| ----- | ------------------------ | ------------------------------------------------------------------------------ |
| nvm   | 软链接 / 改写 PATH       | 修改系统软链接（Windows）或 Shell `PATH`（Unix），直接指向目标版本目录         |
| volta | Shim 垫片代理            | `PATH` 指向 Volta 垫片程序，执行时读取当前目录配置并动态转发给目标版本         |
| pnpm  | `PNPM_HOME` + 子进程注入 | 全局将 `node` 放入 `PNPM_HOME` 依赖 `PATH` 顺序生效；项目级仅在 `pnpm` 子进程内生效 |

:::

## 五、pnpm

pnpm 很早就内置了 Node 版本管理（`pnpm env use --global <version>`），v10.14 起进一步支持以 `devEngines.runtime` 声明式地安装、锁定运行时，在项目指定使用 pnpm 作为包管理器时是最推荐的选择之一。

v12 起 `pnpm env` 已废弃，改用 `pnpm runtime`（pnpm 11.25 中已可用）：

```bash
pnpm runtime set node 26 -g   # 全局安装并切换，支持 node / deno / bun
pnpm runtime set node 26      # 默认 -D，写入 devEngines.runtime；-P 写入 engines.runtime
```

注意，使用 pnpm 全局安装的 node 与使用 nvm / volta 安装的 node 不同

前者是纯 node 二进制运行时，不会接管全局 npm / npx / corepack（pnpm 的设计理念是由 pnpm 自身完全替代 npm）

### 核心配置

package.json 中版本管理相关的核心配置

| 配置项 | npm | pnpm |
| --- | --- | --- |
| [engines](https://docs.npmjs.com/cli/v12/configuring-npm/package-json#engines) | 指定适用的 node/npm 版本 | 除 `engines.node` 外还会处理 `engines.pnpm` |
| [devEngines](https://docs.npmjs.com/cli/v12/configuring-npm/package-json#devengines) | 指定开发环境下适用的工具，包括 `cpu`, `os`, `libc`, `runtime`, `packageManager`。每个属性可以是对象或对象数组。对象必须包含 `name`，可选地可以指定 `version` 和 `onFail`。`onFail` 可以是 `error(默认)/warn/ignore` | `onFail` 可以设置为 `download`，表示**自动下载并使用** |
| packageManager | 声明项目期望使用的包管理器及版本，由 Corepack 使用 | pnpm 读到后的默认行为是**下载并切换**到该版本（`pmOnFail` 默认为 `download`）；与 `devEngines.packageManager` 不能并存 |

各字段被 pnpm 解析的起始版本并不相同：

| 字段                        | pnpm 起始版本 |
| --------------------------- | ------------- |
| `devEngines.runtime`        | v10.14        |
| `devEngines.packageManager` | v11.0.0       |
| `engines.runtime`           | v10.21        |

::: details 安装严格检查

npm 自定义设置使用 [.npmrc](https://docs.npmjs.com/cli/v12/configuring-npm/npmrc) 文件，与版本约束相关的是 `engine-strict`。

pnpm 自定义设置使用 [pnpm-workspace.yaml](https://pnpm.io/zh/settings) 文件，例如 `engineStrict`、`pmOnFail`、`runtimeOnFail`、`nodeDownloadMirrors`。自 v11 起，pnpm 仅从 `.npmrc` 中读取 auth/registry 设置，且不再读取 `package.json` 中的 `pnpm` 字段。

npm 项目中，创建 .npmrc 文件，添加: `engine-strict=true`

pnpm 项目中，创建 pnpm-workspace.yaml 文件，添加：`engineStrict: true`

:::

### devEngines

npm（>=10.9.0，随 Node.js 22.9+ / 24+ 内置）和 pnpm 原生支持 `devEngines`，是更现代的管理运行时与包管理器的方式。

示例：

```json
{
  "devEngines": {
    "runtime": {
      "name": "node",
      "version": "^26.0.0",
      "onFail": "download"
    },
    "packageManager": {
      "name": "pnpm",
      "version": "^11.0.0",
      "onFail": "download"
    }
  }
}
```

上例中，devEngines.packageManager 指定的 pnpm 版本与项目当前生效的 pnpm 版本不符合时，会**下载**合适的版本并启用，无论是升级还是降级。

> 假设当前为 `11.25`，声明 `^12`，下载 pnpm 12 并交由它执行；声明 `~10.34`，下载 pnpm 10.34.x 并交由它执行。只是，升降级后 lockfile 可能会被重写，workspace配置也存在差异。
>
> pnpm 自 v12.0.0-rc.6 起支持安装其他包管理器，包括 npm、Yarn Classic、Yarn Berry、Yarn 6 (yarnpkg/zpm) 和 Bun。详见 [pnpm 12 - 命名软件包管理器](https://pnpm.io/zh/blog/whats-different-in-pnpm-12)

::: details devEngines 每个属性可以是对象或对象数组

数组的判定逻辑见 [npm-install-checks/lib/dev-engines.js](https://github.com/npm/npm-install-checks/blob/main/lib/dev-engines.js)：

- `const invalid = depErrors.length === dependencies.length` —— **全部不匹配才算失败**，即数组是“或”关系，可以实现 name 的“放宽”（`version` 里的 `||` 只能放宽版本，放宽不了 name）；
- 失败时采用的 `onFail` 取自 `dependencies[dependencies.length - 1].onFail`，即**数组最后一个元素**，而不是逐项各用各的。

但 pnpm 的处理有些差异，onFail=download 时，官方示例中，对 runtime 数组的用法是“都装”。

:::

::: tip

node, pnpm 都在快速迭代中，标准与配置随版本也在不断更新

:::

### volta & pnpm

> 如果使用 Volta，不要通过 npm 全局安装 pnpm

#### 1. 通过 Volta 安装管理 pnpm

参照官网，开启 Volta 对 pnpm 的支持，安装管理 pnpm 版本。Volta 管理用户全局及项目级 node、pnpm 版本，package.json 中添加 volta 配置即可，全局与各个项目环境彼此独立、共存、互不影响

在 pnpm < 12.0.0 时一切正常，但 pnpm12 的新入口是 bin/pnpm.mjs，移除了 bin/pnpm.cjs，后者才是 volta 脚本中指定的入口。

推荐使用 pnpm11，在 devEngines 中指定 pnpm12 即可，pnpm 自 v11后可以在项目中自己下载一个 pnpm12 二进制包，并指定它作为项目的包管理器：

```json
{
  "devEngines": {
    "runtime": {
      "name": "node",
      "version": "^26",
      "onFail": "download"
    },
    "packageManager": {
      "name": "pnpm",
      "version": "^12",
      "onFail": "download"
    }
  },
  "volta": {
    "node": "24.22.1",
    "pnpm": "11.25.0"
  }
}
```

输出验证：

```bash
> pnpm -v
12.16.1 # pnpm 管理的包管理器
> node -v                 
v24.22.1 # volta 提供的系统 node
> pnpm exec node -v
v26.13.0 # pnpm 管理的运行时
```

::: details 另外两种方案可行但不推荐

- 在 bin/pnpm.mjs 同级目录下新建一个 pnpm.cjs 文件，内部引入 mjs 文件即可

> C:\Users\<your-name>\AppData\Local\Volta\tools\image\pnpm\<version>\bin

```js
#!/usr/bin/env node
import('./pnpm.mjs')
```

- 更改 Volta 脚本 bin\pnpm.cmd：

```bash
@echo off
node "%~dp0\pnpm.mjs" %*
```

重新安装该版本时脚本可能会被覆盖

:::

#### 2. 独立安装 pnpm⭐

参照 pnpm 官网独立安装 pnpm（>=11.0.0），且关闭 Volta 对 pnpm 的支持（默认就是关闭的）

这样一来，对于 pnpm 项目，使用 devEngines 接手项目运行时与包管理器的管理，Volta 仅意味着全局 node 版本。Volta 仍可用于管理其它非 pnpm 项目的运行时与包管理器。

> 若希望完全由 volta / mise 接管版本、禁止 pnpm 自作主张，在 `pnpm-workspace.yaml` 中设 `pmOnFail: ignore` 与 `runtimeOnFail: ignore`。

### 实例

为了保证团队使用同样的运行时与包管理器版本，不能寄希望于所有人都自己知道需要配置的环境。

假设限定 node26 & pnpm12：

::: code-group

```ini [.npmrc]
engine-strict=true
```

```yaml [pnpm-workspace.yaml]
engineStrict: true
```

```json [package.json]
{
  "engines": {
    "node": ">=22.9.0",
    "pnpm": ">=11.0.0"
  },
  "devEngines": {
    "runtime": {
      "name": "node",
      "version": "^26",
      "onFail": "download"
    },
    "packageManager": {
      "name": "pnpm",
      "version": "^12",
      "onFail": "download"
    }
  }
}
```

:::

> 上例中，`engines` 的版本限制跟项目无关，满足支持 `devEngines` 特性即可
>
> devEngines 是包管理器（npm >= 10.9.0 / pnpm >= 10.14）解析的特性

- `engine-strict` 开启 npm/pnpm 严格版本限定
- `engines.node` >=22.9.0，拦老版本 node。自 Node 22.9.0 起内置的 npm 版本升到了 10.9.0+
- `engines.pnpm` >=11.0.0，拦截老版本 pnpm。自 pnpm 11.0.0 启用 `packageManager.onFail: download`，否则，devEngines 无法自动下载，会直接无视（静默跳过）
- `devEngines` 精确切换与自动下载，指定 node26 & pnpm12

::: warning 注意

使用 pnpm + devEngines.runtime 管理项目 Node 版本时，该 Node 版本仅在 pnpm 进程上下文内生效。因此项目内的 Git Hooks（如 .husky/pre-commit、.husky/commit-msg）应当统一使用 pnpm run / pnpm exec 调用，避免使用 npm / npx 触发系统全局 Node 导致 EBADDEVENGINES 报错。

:::
