---
name: create-github-release-flow
description: 创建或修改 GitHub Actions CI 和 tag 发布流程. 适用于仓库需要版本校验, 手动发布, 版本预发布, 分支滚动预发布, release notes, 多平台产物打包或 GitHub Release 自动发布时. 打 tag push 必读.
---

# 创建 GitHub Release 流

## 目标

先确认分发方式和现有 CI. 所有触发方式复用同一套构建与检查. 二进制/应用还要校验, 打包并上传 Actions artifact. 下表列出检查全部通过后对 GitHub Releases 的操作.

| 触发方式 | `is_release` | 二进制/应用 | 库 |
| --- | --- | --- | --- |
| PR 或手动运行时留空 `tag` | `false` | 不发布 | 不发布 |
| 分支 push | `false` | 为仍在分支 HEAD 的提交创建滚动预发布 | 不发布 |
| 版本 tag push 或手动指定已有版本 tag | `true` | 发布版本说明, 产物和校验和 | 仅发布版本说明 |

`is_release` 只表示版本发布, 包括正式版和版本预发布. 两者都用人工说明创建 annotated tag, 重跑时更新同一条 Release. 滚动预发布每轮新建, 全仓库默认保留最近两轮. 详见第 6 节.

任何构建, 校验或产物完整性检查失败时, 停止发布和清理. 有独立发布 workflow 的仓库可保留现有结构, 复用构建逻辑.

## 工作流程

### 1. 确认项目规则

先判断项目如何分发, 再读现有 CI 和脚本:

- 二进制/应用: 用户从 GitHub Release 或安装包获取 CLI, TUI, GUI 或预编译归档. 使用下文的运行时版本号显示, 跨平台打包和 artifact 规则.
- 库: 用户通过语言生态的包管理器获取, 也就是该语言的包形式 (crate, package, module 等). 不套用运行时版本号显示规则, 也不默认做跨平台二进制打包.
- 混合项目只对实际以二进制方式分发的部分套用版本显示和打包规则. 判断以用户获取方式为准, 不要只看构建清单里有没有 bin 或 lib target.

确定项目语言后读取对应模块. 版本读取命令, 版本注入机制, 依赖缓存, 平台目标与打包方式都在模块里, 不要凭记忆自行发明:

| 语言 | 判定文件 | 模块 |
| --- | --- | --- |
| Go | `go.mod` | [langs/go.md](references/langs/go.md) |
| Rust | `Cargo.toml` | [langs/rust.md](references/langs/rust.md) |
| Node.js / TypeScript | `package.json` | [langs/node.md](references/langs/node.md) |
| Python | `pyproject.toml`, `setup.py`, `requirements.txt` | [langs/python.md](references/langs/python.md) |
| C# / .NET | `*.csproj`, `*.fsproj`, `*.sln` | [langs/dotnet.md](references/langs/dotnet.md) |

- 混合项目按产物与业务边界分派: 客户端与服务端等独立产物各自按所在语言的模块处理并分别归档; 多语言通过库或依赖组合成单一最终产物时, 按产出该产物的语言处理, 其他语言只作为构建前置步骤.
- 模块未覆盖的语言按项目已有工具链确定以下规则, 在回复中说明关键选择.

阅读项目说明, 现有 CI, task runner 和打包脚本, 确认:

- tag 格式和版本来源.
- 正式构建或测试命令与 lockfile.
- 项目当前或可用的依赖与构建缓存机制, 包括专用缓存 action 和缓存路径.
- branch, PR 和 tag 当前执行的 job.
- release notes, changelog 和历史 release 的维护方式.
- 二进制/应用: 二进制, 应用包和归档的输出路径; 各平台的编译 target, runner 和运行时兼容要求; CLI, TUI, GUI 等展示版本号的交互位置及其版本信息的生成方式.
- 库: 包 metadata 中的版本字段, 现有测试矩阵, 以及是否已有该生态的发布方式, 具体入口见语言模块.

库使用包 metadata 中与版本 tag 对齐的版本号, 允许该生态支持的预发布版本. 不把构建 hash 写入包版本. 以下版本显示与打包脚本仅适用于二进制/应用.

#### 构建版本与本地打包

在 `--version`, About 对话框等位置自动显示构建版本. 解析时忽略滚动 tag.

- 构建 commit 恰好是某个版本 tag 时, 直接显示该 tag, 例如 `v1.2.3`.
- 构建处于非 tag commit 时, 在最近一个版本 tag 后追加 `-` 和 7 位短 hash, 例如 `v1.2.3-a1b2c3d`.
- HEAD 工作区有未提交改动时, 改用 `^` 分隔, 例如 `v1.2.3^a1b2c3d`.
- 基础版本号样式跟随最近一个版本 tag, 不要固定假设带 `v` 前缀或三段式 SemVer.
- 仓库还没有任何版本 tag 时 (首个 tag 之前), 基础版本号取包版本, Go 这类没有包版本的项目取占位版本 `0.0.0`, 见下文 `PROJECT_PACKAGE_VERSION` 的说明.
- 日常开发构建默认显示 `dev-build`, 不读取 `.git`, 避免每次提交都触发重编.

复制 [build-version.py](references/build-version.py), [archive.py](references/archive.py), [release_common.py](references/release_common.py), [output_encoding.py](references/output_encoding.py) 和语言模块的 `dist.py` 到项目 `scripts/`, 按文件开头的说明替换占位符.

- `PROJECT_PACKAGE_VERSION` 提供无版本 tag 时的基础版本. 本地 `dist.py` 和 CI 按语言模块读取同一份 metadata, Go 使用 `0.0.0`.
- `PROJECT_BUILD_VERSION` 用于注入显示版本, 保留项目的 tag 前缀. CI 为 `build_version` 补上前缀, 本地 `dist.py` 自动调用 `build-version.py --with-prefix`.
- 归档和 artifact 名使用去掉前缀的版本. `dist.py` 调用 `build-version.py --strip-prefix` 后交给 `archive.py` 打包, 保留可执行位.

优先调用项目已有的 task runner 或打包脚本. 平台专用打包包含应用目录, 图标, metadata 或签名准备时, 将逻辑放在项目脚本中, 不要把完整实现内联到 workflow.

仅在项目需要平台二进制打包, 并且需要新增 Just recipe 时, 统一提供 `just dist`. 该 recipe 根据当前运行平台执行相应构建, 必须不接受任何参数, 不要声明 `*args` 或位置参数, 也不要新增 `package-macos`, `package-windows` 等按平台命名的 recipe. 库分发不要为了走发布流程而新增 `just dist`.

桌面应用默认形态 (安装版) 就是 `just dist` 的产物. 只有当项目明确提供便携版形态时, 才额外新增同样不接受参数的 `just dist-portable`; 不要用参数或环境变量在两种形态之间切换, 也不要新增按平台命名的 recipe.

跨平台 recipe 只调用 `dist.py`. 需要 PyInstaller 等项目依赖时去掉 `--no-project`.

```justfile
# 根据当前平台生成发布产物.
dist:
    uv run --no-project python scripts/dist.py
```

### 2. 组织 CI, tag 与手动触发

按需读取 [workflow-patterns.md](references/workflow-patterns.md). 根据项目惯例匹配 `v1.2.3` 或 `1.2.3` 等版本 tag. 触发器排除滚动 tag, workflow 内仍要严格校验版本.

如果项目文件中保存版本号, 使用结构化 metadata 命令读取, 规范化 tag 后严格比较, 具体命令见语言模块, 不要用文本正则读取清单文件. 如果 tag 是唯一版本来源, 不要额外维护第二份版本状态.

添加 `workflow_dispatch` 和可选字符串 input `tag`. 留空时对所选 ref 运行 CI, 即使选中 tag 也不发布. 非空时用 `git check-ref-format "refs/tags/$TAG_NAME"` 校验并检出目标版本 tag. tag 不存在或属于滚动预发布时在构建前失败.

`version` job 的第一步解析触发上下文, 后续步骤检出代码, 校验版本并计算构建版本. 按以下约定输出给下游 job.

- `is_release`: 按开头的触发表判断是否为版本发布.
- `tag_name`: tag push 的 ref name 或手动输入的 tag.
- `source_ref`: tag 发布时为 `refs/tags/TAG`, 其他情况为当前事件的 `github.sha`.
- `version`: 仅版本发布校验成功后输出, 不含 tag 前缀.
- `build_version`: 仅二进制/应用需要, 所有触发方式都要输出. 版本发布时等于 `version`, 其他情况取 `build-version.py` 默认输出.

每个调用 uv 的 job 都要单独准备 uv. 只跑标准库脚本时关闭依赖缓存.

```yaml
- name: 准备 uv
  uses: astral-sh/setup-uv@v7
  with:
    enable-cache: false
```

固定 uv 工具版本用 `version` 或 `version-file`. Action 自身的版本按仓库策略选择实际存在的 tag 或完整 commit SHA.

构建和测试 job 依赖 `version`, 用 `source_ref` 检出代码. `release` 和 `prerelease` 两个 job 都依赖全部检查, 分别按触发表执行版本发布和滚动预发布.

为每个 ref 或手动输入 tag 设置 concurrency group, 并使用 `cancel-in-progress: false`, 防止同一 tag 的 push 和手动发布并发修改 release.

### 3. 构建, 校验并打包

测试与打包必须使用同一份构建档案 (profile), 否则增量构建缓存无法复用, 同一份代码会被编译两次: 测试跑发布档案, 例如 `cargo test --release` 与 `dotnet test -c Release`; 参与编译的版本注入 (`PROJECT_BUILD_VERSION`) 也要在测试步骤带同一个值.

构建或测试 job 应配置依赖与构建缓存, 但缓存只用于加速, 不能作为发布正确性来源:

- 优先使用该语言或工具链已验证的专用缓存 action, 例如 setup action 内置缓存或社区广泛使用的专用 cache action, 具体机制见语言模块.
- 没有可用专用机制时, 回退到 `actions/cache@v6`, 缓存路径覆盖包管理器缓存和构建缓存, 不缓存发布产物.
- `actions/cache@v6` 的 key 包含 runner 系统, 矩阵架构和 lockfile hash, 并使用 `restore-keys` 回退; 不同平台和架构必须隔离.
- 缓存 miss 或恢复失败不能导致构建失败, 干净环境必须能完整构建.
- 二进制/应用: 最终产物必须通过 artifact 汇总, 不依赖缓存保存发布文件.

库分发:

- 不要求 `--version` smoke test.
- CI 以测试, 类型检查和正式构建命令为主, 平台覆盖跟随项目现有测试需求.
- 不要新增跨平台二进制归档, 不要上传发布用 artifact, 不要生成 SHA256SUMS.
- 不要把自动生成的构建版本号写入包版本字段, 字段名与所在文件见语言模块.
- 若项目已有该生态的发布脚本或 recipe, 优先复用; 不要在高权限 release job 里内联一套新的发布实现, 也不要为了 GitHub Release 再打一份库归档.

跨平台归档矩阵, 产物命名, SHA256SUMS 和 `just dist` 只适用于二进制/应用. 默认覆盖以下构建矩阵:

| 平台 | 架构 | 常见归档 |
| --- | --- | --- |
| Linux | `x86_64` | CLI 使用 `.tar.gz`; 桌面应用安装版 `.tar.gz` (`-setup`), 可选便携版 `.tar.gz` (`-portable`) |
| Linux | `aarch64` | 同上 |
| Windows | `x86_64` | CLI 使用 `.zip`; 桌面应用安装版 `.exe` (`-setup`, Inno Setup), 可选便携版 `.zip` (`-portable`) |
| Windows | `aarch64` | 同上 |
| macOS | `x86_64` | CLI 使用 `.tar.gz`, 桌面应用使用 `.dmg` |
| macOS | `aarch64` | CLI 使用 `.tar.gz`, 桌面应用使用 `.dmg` |

桌面应用默认按安装版分发, 便携版只在项目明确提供该形态时才出产物. 安装布局, 安装器要求与自动更新落地方式见 desktop-app-skill.

在实现时查阅 GitHub 官方 runner 文档, 确认当前可用的 runner 标签和仓库资格. 默认使用对应系统和架构的原生 runner, 具体标签组合见语言模块.

交叉编译只对"工具链本身不依赖目标平台系统库"的项目开放. 典型是纯 Go 且没有 cgo 依赖的 CLI: 这类项目全部平台的产物可以在一个 runner 上交叉编译出来, 不必按平台拆 job, 构建耗时通常只有几十秒.

- 先确认确实没有 cgo 依赖 (Go 用 `go list -deps` 或 `go list -f '{{.CgoFiles}}'` 检查), 并固定 `CGO_ENABLED=0`. 一旦有 cgo, 产物就绑定构建机的系统库, 交叉编译出来的东西在目标平台可能根本跑不起来, 这类项目仍按原生 runner 矩阵构建.
- 交叉编译只能产出文件, 运行不了, 所以归档前的校验退化为四件事: 归档结构与条目数, 可执行文件头, 架构 token 与目标一致, 以及二进制里带着本次构建的版本号. 只有宿主平台那一份可以跑 `--version` 冒烟, 不要拿它冒充全部产物的验证.
- 测试无法交叉运行. `go test` 必须在本机跑, 因此测试仍按操作系统用原生 runner 覆盖 (Linux, Windows, macOS 各一份), 不要因为构建能交叉就把测试也压成一份, 那会丢掉平台分支的真实覆盖.
- 需要目标平台工具链的项目 (cgo, 签名, 安装器, 应用包目录) 不适用, 仍用原生矩阵.

无法原生构建时使用项目成熟的交叉编译工具链, 并明确 linker, sysroot 和系统库要求.

需要特定架构时使用明确的 runner 标签, 不从 `*-latest` 推断 CPU 架构.

每个平台使用正式构建命令和 lockfile. 在归档前选择适合产物类型的最小校验:

- 可安全启动的 CLI 运行 `--version` 或等价 smoke test.
- CLI 的 `--version` 输出需符合版本显示约定.
- 不适合在 CI 中启动的 GUI 或服务程序, 检查目标文件存在, 可执行权限和 ELF, PE 或 Mach-O 文件格式.
- 应用包或安装镜像检查目录结构, 主程序和必要资源.
- macOS 桌面应用 dmg 必须包含指向 `/Applications` 的符号链接和应用的 `.app` 包, 校验方式见 [workflow-patterns.md](references/workflow-patterns.md#平台产物校验).
- Windows 桌面应用安装器检查 PE 文件头, 并在 windows runner 上用自动更新同款的静默参数 (`/SP- /VERYSILENT /SUPPRESSMSGBOXES /NORESTART /NOICONS`) 装到临时目录, 断言主程序与随附 dll 都已就位, 再用该目录里的 `unins000.exe` 静默卸载. 这一步同时验证了自动更新要走的静默路径, 校验片段见 [workflow-patterns.md](references/workflow-patterns.md#平台产物校验).
- Linux 桌面应用安装包断言含 `install.sh` 与 `payload/` 下的主程序, 再用 `install.sh --silent --prefix <临时目录>` 装一次, 断言可执行位, desktop 项与图标都落在该前缀内; `install.sh` 因此必须支持 `--prefix`.
- 无法直接运行的交叉编译产物使用模拟器, 加载检查或文件格式检查; 同一平台上还要核对架构 (ELF `e_machine`, Mach-O `cputype`, PE `Machine`), 否则 amd64 与 arm64 的产物互换后光看文件头是看不出来的.

不要为了形式统一而强行执行会启动 GUI, 后台服务或交互流程的二进制.

产物名使用统一格式 (VERSION 段不带 `v` 前缀, 与二进制内显示的版本样式不同, 见第 1 节 `PROJECT_BUILD_VERSION` 的说明):

```text
PROJECT-VERSION-PLATFORM-ARCH[-VARIANT].EXT
```

VERSION 统一取 `build_version`, 例如 `project-1.2.3-linux-x86_64.tar.gz` 或 `project-1.2.3-a1b2c3d-linux-x86_64.tar.gz`. Actions artifact 名使用同一格式但不带扩展名, 例如 `project-1.2.3-a1b2c3d-linux-x86_64`.

VARIANT 按上表区分桌面应用形态. Windows 和 Linux 安装版用 `setup`, 便携版用 `portable`, 例如 `project-1.2.3-windows-x86_64-setup.exe` 和 `project-1.2.3-linux-x86_64-portable.tar.gz`. 对应的 Actions artifact 名也带形态段. CLI 和单一形态的 macOS dmg 省略该段. 安装器细节见 desktop-app-skill.

平台无关的托管运行时产物, 例如 .NET dll 程序集和 Java jar/war, 不强行添加 PLATFORM-ARCH 后缀, 直接命名为 PROJECT-VERSION.EXT, Actions artifact 名同理, 例如 `project-1.2.3.jar` 与 `project-1.2.3`.

构建 job 为每个矩阵项上传一个独立 artifact, 缺少文件时直接失败. 该步骤不限于 tag 或手动触发. 发布专用 artifact 可以设置较短 retention. 仅版本发布和滚动预发布 job 下载并合并发布用 artifact, 对预期扩展名生成统一的 `SHA256SUMS` 并创建 GitHub Release.

单 runner 交叉编译时没有矩阵, 那一个 job 一次性产出全部平台归档, 用一个 artifact 上传即可 (artifact 名带 `build_version` 而不带平台与架构). 此时的数量校验按展开后的归档数计, 例如六个平台仍然期望六个归档.

按平台, 架构和实际分发形态展开, 得到预期归档数 N. 生成校验和前确认有 N 个归档, 上传前确认包含 `SHA256SUMS` 在内共 N + 1 个文件. 数量不符立即失败.

### 4. 准备版本 tag 和 release notes

本节仅用于正式版和版本预发布. 人工说明的唯一来源是 `docs/changelog/VERSION.md`, VERSION 不含 tag 前缀. 先核对版本号, 说明文件和暂存范围. 已有 tag 不覆盖, 核对其 annotation 并报告差异. 手动发布已有 tag 时直接走工作流校验.

用户要求发布新版本时, 在一次提权中用 `&&` 串联以下 Git 操作. 提交版本号与说明后, 用同一份文件创建 annotated tag. `--cleanup=verbatim` 保留 Markdown 标题和换行, 不要另写 `-m` 作为 tag 正文.

```shell
git add PROJECT_VERSION_FILE PROJECT_LOCKFILE docs/changelog/0.1.0.md &&
git commit -m "chore(release): v0.1.0" &&
git tag -a "v0.1.0" --cleanup=verbatim -F "docs/changelog/0.1.0.md" &&
git push origin main &&
git push origin "v0.1.0"
```

- `git add` 只 stage 版本号改动和对应 notes 文件, 版本文件与 lockfile 按项目实际替换 (文件名与字段见语言模块); tag 是唯一版本来源时只 add notes 文件.
- commit message 跟随项目现有 release commit 风格, 不固定使用 `chore(release)`.
- 分支名和 tag 前缀按项目惯例替换.

#### 编写版本说明

读者是项目的使用者, 只记录相对上一个发布版本形成净变化的用户可见内容. 某个改动在区间内被加入后又移除, 或者先回退再重新启用, 只写最终结果, 不讲中间经过. 库分发侧重 API 与迁移; 没有安装包时, Upgrade Notes 写依赖版本和 API 迁移即可, 不要按二进制安装包的口吻写升级步骤. 文件缺失或为空时发布直接失败. 使用以下模板, 只保留实际有内容的 section, section 标题使用模板里的名字, 同一项目各版本保持一致:

```markdown
# PROJECT vVERSION

Date: YYYY-MM-DD

一句话说明本版本主题 (可选).

## Highlights

- 一句话概括最值得关注的变化, 细节写在下面的分类里.

## Breaking Changes

- 变更内容和影响范围. 迁移方式: 具体操作或文档链接.

## Upgrade Notes

1. 升级时必须执行的操作.

## Features

- 产品领域: 新增能力及对用户的意义.

## Bug Fixes

- 产品领域: 修复的现象及受影响场景.

## Performance

- 性能变化及可观察到的效果.

## Deprecations

- 废弃内容, 替代方案及计划移除版本.
```

除 `Highlights` 外, 每个事实在全文只出现一次:

- 导语可选, 最多一句, 只点明主题. 不预告 Highlights 的内容, 不写兼容声明, 不写 "请先阅读 Upgrade Notes".
- `Highlights` 最多 5 条, 每条一句话概括最值得关注的变化, 细节留在下面的分类里, 允许与分类条目重复. 改动很少 (例如全部条目只有几条, 或只有一个分类) 时省略 `Highlights`, 直接列分类.
- `Breaking Changes` 排在 `Upgrade Notes` 之前, 每条自带迁移方式; `Upgrade Notes` 不再复述已在这里写过的不兼容与迁移.

`Upgrade Notes` 只写读者升级时必须做的操作, 或者不知道就会出错的事 (例如需要先手动卸载旧版, 需要重新授权, 降级前必须备份); 没有这类内容时整节省略. 以下内容不要写:

- 没有操作的声明: "无需备份", "无需修改配置", "旧设置直接沿用", "协议兼容, 不必成对升级". 兼容是默认状态, 只在不兼容时写.
- 核对版本号的步骤, 例如 "About 页或 `--version` 显示 vX".
- 产物清单与文件数量, Release 页的 Assets 已经列出. 只在选择产物容易出错时写一句选择方法.
- 测试与验证范围, 构建方式, 开发构建的行为, 新增的构建依赖.

条目写法:

- 每条一到两句, 写用户能感知的结果. `Bug Fixes` 写现象和受影响场景; 根因只在读者需要靠它判断自己是否受影响时补半句. 不写内部类名, 函数名, 字段名与排查过程, 用户可见的配置项, 命令和 API 名除外.
- 不写 CI, workflow, 内部重构, 测试与 recipe 调整, 除非它改变了用户获取或运行产物的方式 (例如签名, glibc 下限, 安装形态).
- 篇幅跟随改动规模: patch 版本通常只有一个分类, 不要为了填满模板而扩写.
- 分类内可按产品领域组织, 例如 `CLI:`, `API:`, `插件:`; 同一领域条目较多时可用三级标题分组.
- 合并同一 PR 的 merge 与 squash 痕迹, 不要把提交列表抄入正文.
- 段落与列表项不要手动折行. GitHub Release 会把单个换行渲染成 `<br>`, 折行会让句子在页面上中途断开.
- 不要使用 agent 会话内部的称呼与约定 (例如用 `user` 指代用户), 按项目对读者的通常称呼写.
- 如果项目还维护根目录 `CHANGELOG.md`, 每个版本只放版本号, 日期, 摘要和指向 release 的链接, 不复制完整正文, 保持版本文件为唯一来源.

生成内容前检查上一个 release tag 到当前 tag 之间的 merged PR, 直接提交和实际 diff. Conventional Commits 中的 `feat`, `fix`, `perf`, `docs`, `build`, `ci`, `refactor`, `test`, `chore` 和 `revert` 可用于判断影响类型. 对非规范标题结合 PR metadata 和 diff 判断, 不要只根据措辞猜测.

不要编写自定义自动化脚本生成这份人工说明.

在 workflow 中调用 GitHub Releases API 的 `generate-notes` 接口生成补充内容, 用 `---` 分隔后追加到人工说明之后. Generated notes 用于补充贡献者, PR 列表和完整 diff 链接, 不替代人工说明. `target_commitish` 使用 release job 检出目标 tag 后的 `git rev-parse HEAD`, 不要在手动发布时直接使用触发分支的 `github.sha`.

比较基线应为上一个版本 tag, 跳过滚动预发布. 默认让 GitHub 自动选择. 如果自动选择了滚动 tag, 补发旧版本或发布序列有断点, 用以下可选文件指定基线.

```text
docs/changelog/VERSION-base.txt
```

读取后先用 `git check-ref-format` 校验, 再作为 `previous_tag_name` 传给 API. 不要在 workflow 中硬编码一次性的历史 tag.

Release workflow 必须在 checkout 后使用解析得到的 `tag_name` 精确 refetch 远端 tag ref, 再检查对象类型, 提取 annotation, 并与 `docs/changelog/VERSION.md` 做字节比较. `fetch-depth: 0` 不能代替精确 refetch. Lightweight tag, 空 annotation 或内容不一致时直接失败. 手动触发时不得使用指向触发分支的 `github.ref_name`. 具体步骤见 [workflow-patterns.md](references/workflow-patterns.md#发布说明与-annotated-tag).

### 5. 发布正式版和版本预发布

矩阵检查成功后, 使用 runner 自带的 `gh` CLI 发布. 只给版本发布和滚动预发布 job 设置 `contents: write`.

创建或更新 release 时:

- 使用 `--verify-tag` 确认 tag 已存在.
- 标题统一为 `PROJECT vVERSION`, 先移除版本中的可选 `v` 前缀.
- 按第 6 节判断是否标记为预发布.
- 二进制/应用: 找不到预期产物或校验和时直接失败. release 不存在时使用 `gh release create`. release 已存在时使用 `gh release edit` 更新标题和正文, 再用 `gh release upload --clobber` 覆盖产物. 需要提前创建 release 时先设为 draft, 产物完整后再公开.
- 库分发: 创建或更新 notes-only GitHub Release, 不要因为没有归档或 SHA256SUMS 而失败, 也不要上传空的 SHA256SUMS. release 不存在时 `gh release create` 不带资产; 已存在时只用 `gh release edit` 更新标题和正文.

### 6. 区分两种预发布

#### 版本预发布

复用第 5 节的工作流和命名规则. 用去掉 tag 前缀的 `version` 判断预发布, 创建与更新时都传 `--prerelease`. SemVer 的预发布段紧跟在 `MAJOR.MINOR.PATCH` 后. 例如 `v1.2.0-rc.1` 是预发布, `release-1.2.3` 是正式版. 采用 PEP 440 等其他版本方案时按对应生态调整判断条件.

#### 滚动预发布

仅二进制/应用启用. 每轮用新 tag 创建独立预发布, 让新构建出现在 Releases 列表前部. 后续发布仍可能排在前面. `Latest` 留给正式版.

- 只处理分支 push. 排除分支删除, PR, tag push 和 `workflow_dispatch`. 复用第 3 节的构建与校验, 发布 job 只下载 artifact, 核对数量并生成校验和.
- 所有分支共用一个 concurrency group, `cancel-in-progress: false`. 发布前用 `commits/<sha>/branches-where-head` 确认该提交仍是触发分支的 HEAD, 过期就跳过.
- 使用 `dev-build-<run_id>-<run_attempt>` 作为专用 lightweight tag, 重跑也有独立名称. 版本解析和版本发布触发器都要排除滚动 tag, 包括项目没有版本前缀的情况.
- 用 `gh release create` 一次传入全部资产, 指定 `--target <构建提交 SHA> --prerelease --latest=false`. 说明写分支, 提交链接和构建版本, 加上用于识别本流程的隐藏标记.
- 发布成功后全仓库保留最近两条滚动预发布, 方便上一轮继续下载. 仅清理同时匹配专用 tag 格式和隐藏标记的旧预发布及其 tag. 跳过草稿, 不可变发布, 正式版, 版本预发布和旧的 `dev-latest`. 发布失败时保留之前的构建.

具体 YAML 见 [workflow-patterns.md](references/workflow-patterns.md#滚动预发布-release).

### 7. 验证

#### 所有项目

- 用 YAML 解析器和项目已有的 action linter 检查 workflow. 按开头的表逐项模拟触发, 核对依赖, 写权限和 `source_ref`. 确认检查失败时不会发布.
- 在无缓存环境执行项目检查. 确认缓存路径不重复, 调用 uv 的 job 已准备工具, action 引用可解析.
- 覆盖正式版, 版本预发布, 非法或不存在的 tag 和版本不匹配. 手动发布的构建和说明都必须来自指定 tag.
- 精确 refetch 版本 tag 后检查 annotation 与已提交说明逐字节一致. 拒绝 lightweight tag, 空正文和内容差异. 检查可选 base tag, 自动说明分隔符, 标题和预发布标记.
- 验证版本发布首次创建, 重跑更新. 库只发布说明, 无归档依赖, 包版本保持与 metadata 一致.

#### 仅二进制/应用

- 检查精确版本 tag, 普通提交, 脏工作区和开发构建的版本显示. 只有滚动 tag 时与无 tag 时一样, `build-version.py` 和 `just dist` 应使用包版本加短 hash. 检查缺少兜底版本, 前缀不符和浅克隆时的诊断.
- 核对每种触发下的 `build_version`, 归档名和 artifact 名. 实跑 `dist.py` 和 `archive.py`, 至少覆盖一个 Unix 平台和 Windows, 校验产物格式, 架构和注入的版本. 桌面应用覆盖实际提供的每种形态.
- 两种发布 job 都要核对归档和校验和数量. 版本发布重跑覆盖同名资产, 滚动预发布串行执行, 跳过过期提交, 每轮新 tag 指向实际构建提交.
- 模拟三轮滚动预发布, 确认仅清理第一轮及其 tag. 上传失败或本轮尚不可见时不清理, 其他版本不受影响.

真实 runner 和发布权限的验证方法见 [pending-verification.md](references/pending-verification.md). 明确区分本地模拟和线上实测.

## 实现约束

- 遵循仓库现有的 action pinning 策略. 安全要求较高时使用完整 commit SHA.
- 对 tag, 版本和路径变量加引号.
- Bash 步骤使用 `set -euo pipefail`, 数组和 glob 同时处理空匹配.
- 发布脚本用 Python 实现, 只用标准库, 不要引入第三方依赖: 这类脚本要能在任意机器和任意 runner 上直接跑, 也不需要项目环境. 平台差异写成脚本内部的分支, 不要拆成两套脚本.
- 用 `uv run --no-project python <脚本>` 作为统一入口, 不要在 recipe 或 workflow 里按平台拼 `python3` / `python`: 解释器名不一致正是这套脚本原先要解决的问题之一. 例外是脚本需要项目环境里的工具时 (Python 项目的 `dist.py` 调 PyInstaller), 去掉 `--no-project`.
- 脚本之间互相调用 (`dist.py` 调 `build-version.py` 与 `archive.py`) 必须用 `sys.executable`, 保证子脚本与父脚本跑在同一个解释器里, 也让 uv 选中的解释器能透传下去.
- 脚本输出统一按 UTF-8 处理: 所有 Python 脚本 (含项目自有) 在 `main` 开头调用 `configure_output_encoding()`, 实现见 `scripts/output_encoding.py`.
- 平台无关的打包逻辑让 `archive.py` 负责: 产物命名, 扩展名, 可执行位都不要在项目自己的脚本里重复实现.
- PowerShell 步骤使用 `-LiteralPath` 并在缺少文件时抛出错误.
- PowerShell 字符串里拼接后缀要写成 `"${Name}.exe"`, 不要写 `"$Name.exe"`, 后者会被当成属性访问并静默得到空串.
- 项目确实需要自己的 PowerShell 脚本时 (安装器, 签名等), `param()` 必须是第一条语句, 前面只能有注释.
- 多行正文通过文件传递, 不要写入普通单行环境变量.
- `release` 检出版本 tag 读取说明并校验 annotation. `prerelease` 不检出项目. 两者都不构建, 不执行项目代码, 不读写构建缓存. 需要发布的产物只从低权限构建 job 的 artifact 获取.
- 不为项目额外生成发布操作文档或发布版本的 Just recipe.
