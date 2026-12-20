# GitHub Release Workflow Patterns

仅在实现对应步骤时读取和改写这些片段. 不要直接复制未替换的占位符.

本文件只放语言无关的骨架. 缓存机制, 版本校验命令, 版本注入步骤, 平台目标与二进制路径这些语言相关内容在 [langs/](langs/) 下的对应语言模块里, 按 SKILL.md 的分派表读取.

## 目录

- [GitHub Release Workflow Patterns](#github-release-workflow-patterns)
  - [目录](#目录)
  - [触发与并发](#触发与并发)
  - [CI, tag 与手动条件](#ci-tag-与手动条件)
  - [依赖与构建缓存](#依赖与构建缓存)
  - [平台与架构](#平台与架构)
  - [平台产物校验](#平台产物校验)
  - [发布说明与 annotated tag](#发布说明与-annotated-tag)
  - [校验和与数量检查](#校验和与数量检查)
  - [创建或更新 release](#创建或更新-release)
  - [滚动预发布 release](#滚动预发布-release)
  - [库分发的 notes-only release](#库分发的-notes-only-release)

使用前复核 action 引用, runner 可用性和仓库的版本固定策略. 不要假设每个 action 都有浮动主版本标签. 例如升级 `astral-sh/setup-uv@v7` 时, 优先使用已确认的完整版本号或 commit SHA.

## 触发与并发

普通 CI, tag 发布和手动触发共用 workflow 时, 保留 branch, PR, tag 和 `workflow_dispatch` 触发:

```yaml
on:
  push:
    branches:
      - "**"
    tags:
      - "v*"
  pull_request:
  workflow_dispatch:
    inputs:
      tag:
        description: "要发布的已有 tag, 留空时不创建 release"
        required: false
        type: string

permissions:
  contents: read

concurrency:
  group: ci-${{ inputs.tag != '' && format('refs/tags/{0}', inputs.tag) || github.ref }}
  cancel-in-progress: false
```

`v*` 按版本前缀调整. 若使用宽泛的匹配规则, 在正向规则后加 `!dev-build-*` 和 `!dev-latest` 排除滚动 tag. 手动触发只看 `tag` 输入, 留空时即使所选 ref 为 tag 也只运行 CI.

## CI, tag 与手动条件

先解析统一的 release context, 再让 branch, PR, tag 和手动触发都完成矩阵检查. 二进制/应用还要打包并上传 artifact. 只让版本 tag push 或带 tag input 的手动触发执行版本发布步骤:

```yaml
jobs:
  version:
    runs-on: ubuntu-latest
    outputs:
      is_release: ${{ steps.release_context.outputs.is_release }}
      tag_name: ${{ steps.release_context.outputs.tag_name }}
      source_ref: ${{ steps.release_context.outputs.source_ref }}
      version: ${{ steps.release_version.outputs.version }}
      build_version: ${{ steps.build_version.outputs.build_version }}
    steps:
      - name: 解析发布上下文
        id: release_context
        env:
          EVENT_NAME: ${{ github.event_name }}
          CURRENT_REF: ${{ github.ref }}
          CURRENT_REF_NAME: ${{ github.ref_name }}
          CURRENT_SHA: ${{ github.sha }}
          DISPATCH_TAG: ${{ inputs.tag }}
        shell: bash
        run: |
          set -euo pipefail
          is_release=false
          tag_name=""
          source_ref="$CURRENT_SHA"

          if [[ "$EVENT_NAME" == "push" && "$CURRENT_REF" == refs/tags/* ]]; then
            is_release=true
            tag_name="$CURRENT_REF_NAME"
            source_ref="$CURRENT_REF"
          elif [[ "$EVENT_NAME" == "workflow_dispatch" && -n "$DISPATCH_TAG" ]]; then
            git check-ref-format "refs/tags/$DISPATCH_TAG"
            is_release=true
            tag_name="$DISPATCH_TAG"
            source_ref="refs/tags/$DISPATCH_TAG"
          fi

          if [[ "$tag_name" == dev-build-* || "$tag_name" == dev-latest ]]; then
            echo "滚动 tag 不能用于版本发布" >&2
            exit 1
          fi

          echo "is_release=$is_release" >> "$GITHUB_OUTPUT"
          echo "tag_name=$tag_name" >> "$GITHUB_OUTPUT"
          echo "source_ref=$source_ref" >> "$GITHUB_OUTPUT"

      - name: 检出目标提交
        uses: actions/checkout@v7
        with:
          ref: ${{ steps.release_context.outputs.source_ref }}
          fetch-depth: 0
          fetch-tags: true

      - name: 准备 uv
        uses: astral-sh/setup-uv@v7
        with:
          enable-cache: false

      - name: 校验发布版本
        id: release_version
        if: steps.release_context.outputs.is_release == 'true'
        shell: bash
        run: |
          # 按语言模块给出的结构化 metadata 命令读取包版本, 并与解析后的 tag 名比较.
          # tag 是唯一版本来源的项目改为校验 tag 格式与 notes 文件存在性.

      - name: 解析构建版本
        id: build_version
        env:
          IS_RELEASE: ${{ steps.release_context.outputs.is_release }}
          RELEASE_VERSION: ${{ steps.release_version.outputs.version }}
        shell: bash
        run: |
          set -euo pipefail
          if [[ "$IS_RELEASE" == "true" ]]; then
            build_version="$RELEASE_VERSION"
          else
            # 按语言模块读取包版本, Go 用 0.0.0.
            package_version="$(PROJECT_PACKAGE_VERSION_COMMAND)"
            build_version="$(PROJECT_PACKAGE_VERSION="$package_version" uv run --no-project python scripts/build-version.py)"
          fi
          echo "build_version=${build_version:?构建版本为空}" >> "$GITHUB_OUTPUT"

  build:
    needs: version
    runs-on: ${{ matrix.runner }}
    env:
      PROJECT_BUILD_VERSION: v${{ needs.version.outputs.build_version }}
    strategy:
      fail-fast: false
      matrix:
        include: []
    steps:
      - name: 检出目标提交
        uses: actions/checkout@v7
        with:
          ref: ${{ needs.version.outputs.source_ref }}
          fetch-depth: 0
          fetch-tags: true

      - name: 准备 uv
        uses: astral-sh/setup-uv@v7
        with:
          enable-cache: false

      - name: 测试
        run: PROJECT_TEST_COMMAND

      - name: 构建
        run: PROJECT_BUILD_COMMAND

      - name: 打包构建产物
        run: PROJECT_PACKAGE_COMMAND

      - name: 上传构建产物
        uses: actions/upload-artifact@v7
        with:
          name: PROJECT-${{ needs.version.outputs.build_version }}-${{ matrix.platform }}-${{ matrix.arch }}
          path: EXPECTED_PACKAGE_PATH
          if-no-files-found: error
          retention-days: 14

  release:
    if: needs.version.outputs.is_release == 'true'
    needs: [version, build]
    runs-on: ubuntu-latest
    permissions:
      contents: write
    steps:
      - name: 检出发布 tag
        uses: actions/checkout@v7
        with:
          ref: ${{ needs.version.outputs.source_ref }}
          fetch-depth: 0
```

- 将 `matrix.include` 展开为项目的 `runner`, `platform`, `arch` 组合, 补齐工具链准备和校验步骤. 打包命令已包含构建时合并这两步. 每个使用 uv 的 job 单独准备 uv.
- 仅版本发布读取 `version`. 二进制/应用在所有触发下使用 `build_version` 命名并上传 artifact. 注入版本时将示例中的 `v` 换成项目的实际前缀.
- 库按测试需求配置矩阵, 移除 `build_version` 输出与计算, 版本注入, 打包, artifact 上传, 校验和及滚动预发布.
- `release` 检出目标版本 tag 后, 接入下文的说明校验和发布步骤. 二进制/应用另将 `prerelease` 作为同级 job, 直接复用 `build` 的 artifact.

## 依赖与构建缓存

构建或测试 job 应配置依赖与构建缓存, 但缓存只用于加速, 不能作为发布正确性来源. 优先使用该语言或工具链已验证的专用缓存机制, 具体 action 与输入见语言模块; 没有可用专用机制时才回退到通用缓存:

```yaml
- name: 恢复依赖与构建缓存
  uses: actions/cache@v6
  with:
    path: |
      PROJECT_DEPENDENCY_CACHE_PATH
      PROJECT_BUILD_CACHE_PATH
    key: ${{ runner.os }}-${{ matrix.arch }}-${{ hashFiles('PROJECT_LOCKFILE') }}
    restore-keys: |
      ${{ runner.os }}-${{ matrix.arch }}-
```

`actions/cache@v6` 的 path 要覆盖包管理器缓存和构建缓存, 不缓存发布产物; key 包含 runner 系统, 矩阵架构和 lockfile hash; restore-keys 用于 key 变化时的回退. 缓存 miss 或恢复失败不能导致构建失败, 干净环境必须能完整构建. 不同平台和架构的缓存必须隔离, 不要对同一路径同时配置专用缓存和通用缓存. 没有 lockfile 时使用稳定的依赖清单 hash 或跳过缓存, 不要只按分支名生成 key.

## 平台与架构

仅二进制/应用分发需要此归档矩阵. 库分发按项目现有测试需求覆盖平台, 不要为了发布归档去扩矩阵.

在使用前查阅 GitHub hosted runner 官方文档, 不要仅依赖此表. 各语言的 target 三元组, RID 与编译目标见语言模块. 常见原生 64 位平台与 runner 标签如下:

| 平台 | 架构 | runner 标签 | 常见归档 |
| --- | --- | --- | --- |
| Linux | x86_64 | `ubuntu-24.04` | CLI 使用 `.tar.gz`; 桌面应用安装版 `.tar.gz` (`-setup`), 可选便携版 `.tar.gz` (`-portable`) |
| Linux | aarch64 | `ubuntu-24.04-arm` | 同上 |
| Windows | x86_64 | `windows-2025` | CLI 使用 `.zip`; 桌面应用安装版 `.exe` (`-setup`, Inno Setup), 可选便携版 `.zip` (`-portable`) |
| Windows | aarch64 | `windows-11-arm` | 同上 |
| macOS | x86_64 | `macos-15-intel` | CLI 使用 `.tar.gz`, 桌面应用使用 `.dmg` |
| macOS | aarch64 | `macos-15` | CLI 使用 `.tar.gz`, 桌面应用使用 `.dmg` |

桌面应用默认只出安装版产物; 便携版产物只在该项目明确提供这一形态时才存在, 打包与安装布局的细节见 desktop-app-skill. 变体段与扩展名的完整规则见 SKILL.md 的产物命名小节.

动态链接的 Linux 产物通常会继承构建 runner 的 glibc 下限. 需要兼容旧发行版时, 明确评估较旧 runner, 静态链接方案或容器化 sysroot, 不要把普通 GNU 动态链接产物描述为通用静态二进制.

## 平台产物校验

仅二进制/应用分发需要本节. GUI 程序不适合通过 `--version` 启动时, 检查文件格式和必要路径. 各语言产物的路径模板与文件格式见语言模块.

Unix runner 示例:

```yaml
- name: 校验 Unix 二进制文件
  shell: bash
  run: |
    set -euo pipefail
    binary="PROJECT_BINARY_PATH"
    test -x "$binary"
    file "$binary" | grep -q 'EXPECTED_FORMAT'
```

Windows runner 示例:

```yaml
- name: 校验 Windows 二进制文件
  shell: pwsh
  run: |
    $binary = "PROJECT_BINARY_PATH"
    if (-not (Test-Path -LiteralPath $binary -PathType Leaf)) {
      throw "缺少 Windows 二进制文件: $binary"
    }
    $header = [System.IO.File]::ReadAllBytes($binary)
    if ($header.Length -lt 2 -or $header[0] -ne 0x4d -or $header[1] -ne 0x5a) {
      throw "PE 文件头无效: $binary"
    }
```

Linux 的 `EXPECTED_FORMAT` 使用 `ELF`, macOS 使用 `Mach-O`. 还需要检查应用包结构时, 在平台打包脚本返回后追加路径断言.

桌面应用产出的 macOS dmg 必须包含指向 `/Applications` 的符号链接, 例如 `Applications` -> `/Applications`, 让用户能直接把 `.app` 拖进该目录完成安装. dmg 需同时包含应用的 `.app` 包. 下面是在打包脚本返回后, 挂载 dmg 校验这两个路径的示例:

```yaml
- name: 校验 dmg 包含 Applications 替身与应用包
  shell: bash
  run: |
    set -euo pipefail
    dmg="release-artifacts/PROJECT.dmg"
    mount_point="$(mktemp -d)"
    hdiutil attach -nobrowse -readonly -mountpoint "$mount_point" "$dmg"
    trap 'hdiutil detach "$mount_point" >/dev/null 2>&1 || true' EXIT

    test -L "$mount_point/Applications"
    test -d "$mount_point/PROJECT.app"
```

`readlink "$mount_point/Applications"` 应解析到 `/Applications`. 如果项目打包脚本使用别名替身而不是符号链接 (例如 `ln -s` 之外的 alias 方式), 调整对应断言, 但必须确保该目录确实指向 `/Applications`.

桌面应用的 Windows 安装器要校验文件格式, 并在 runner 上用自动更新会用到的那套静默参数装到临时目录, 确认载荷里的主程序与随附 dll 都确实进了包 (只检查文件存在无法发现载荷漏打):

```yaml
- name: 校验 Windows 安装器能静默装出完整载荷
  shell: pwsh
  run: |
    $ErrorActionPreference = 'Stop'
    $installer = "release-artifacts/PROJECT-0.0.0-windows-x86_64-setup.exe"
    $bytes = [System.IO.File]::ReadAllBytes($installer)
    if ($bytes.Length -lt 2 -or $bytes[0] -ne 0x4d -or $bytes[1] -ne 0x5a) {
      throw "PE 文件头无效: $installer"
    }

    $target = Join-Path $env:RUNNER_TEMP "installer-check"
    $log = Join-Path $env:RUNNER_TEMP "installer-check.log"
    & $installer '/SP-' '/VERYSILENT' '/SUPPRESSMSGBOXES' '/NORESTART' '/NOICONS' "/DIR=$target" "/LOG=$log"
    if ($LASTEXITCODE -ne 0) { throw "安装器退出码: $LASTEXITCODE, 日志: $log" }

    foreach ($name in @("PROJECT.exe", "PROJECT.dll")) {
      $installed = Join-Path $target $name
      if (-not (Test-Path -LiteralPath $installed -PathType Leaf)) {
        throw "安装目录缺少: $installed"
      }
    }

    & (Join-Path $target "unins000.exe") '/VERYSILENT' '/SUPPRESSMSGBOXES' '/NORESTART'
    if ($LASTEXITCODE -ne 0) { throw "卸载器退出码: $LASTEXITCODE" }
```

Linux 安装包要校验容器结构, 并用 `--prefix` 指向临时目录跑一次静默安装, 确认可执行位, 桌面项与图标都落在指定前缀里:

```yaml
- name: 校验 Linux 安装包结构与静默安装
  shell: bash
  run: |
    set -euo pipefail
    setup="release-artifacts/PROJECT-0.0.0-linux-x86_64-setup.tar.gz"

    tar -tzf "$setup" | grep -qx 'install.sh'
    tar -tzf "$setup" | grep -q '^payload/'
    tar -tzf "$setup" | grep -q '^payload/PROJECT$'

    prefix="$(mktemp -d)"
    staging="$(mktemp -d)"
    tar -xzf "$setup" -C "$staging"
    "$staging/install.sh" --silent --prefix "$prefix" --log "$staging/install.log"

    test -x "$prefix/opt/PROJECT/PROJECT"
    test -s "$prefix/share/applications/PROJECT.desktop"
    grep -Fq "$prefix/opt/PROJECT/PROJECT" "$prefix/share/applications/PROJECT.desktop"
    test -f "$prefix/share/icons/hicolor/256x256/apps/PROJECT.png"
```

`install.sh` 必须支持 `--prefix`, 否则这条校验只能靠人工在真实 home 目录里跑; 便携版归档仍按上面的文件格式与可执行位检查, 并把变体段写进断言路径.

## 发布说明与 annotated tag

将 `docs/changelog/VERSION.md` 作为人工发布说明的唯一来源. 先提交版本号和说明文件, 再让 annotated tag 指向该 commit. 使用说明文件直接创建 tag:

```shell
git tag -a "v0.1.0" --cleanup=verbatim \
  -F "docs/changelog/0.1.0.md"
```

必须使用 `--cleanup=verbatim`, 否则 Git 默认的 `strip` 模式会删除 Markdown 中以 `#` 开头的标题. 不要再用 `-m` 维护另一份 tag 正文. Tag 已存在或已推送时不要直接覆盖.

Release job 按 `source_ref` 完整 checkout tags 后, 精确 refetch 远端 tag object, 提取 annotation, 并与版本化说明文件比较:

```yaml
- name: 重新获取 annotated tag object
  env:
    TAG_NAME: ${{ needs.version.outputs.tag_name }}
  shell: bash
  run: |
    set -euo pipefail
    git check-ref-format "refs/tags/$TAG_NAME"
    git fetch --force origin \
      "refs/tags/$TAG_NAME:refs/tags/$TAG_NAME"

- name: 校验 tag annotation
  env:
    TAG_NAME: ${{ needs.version.outputs.tag_name }}
    VERSION: ${{ needs.version.outputs.version }}
  shell: bash
  run: |
    set -euo pipefail
    tag_ref="refs/tags/$TAG_NAME"
    manual_notes="docs/changelog/$VERSION.md"

    if [[ ! -s "$manual_notes" ]]; then
      echo "缺少 release notes: $manual_notes" >&2
      exit 1
    fi

    tag_type="$(git cat-file -t "$tag_ref")"
    if [[ "$tag_type" != "tag" ]]; then
      echo "发布 tag 必须是 annotated tag: $TAG_NAME" >&2
      exit 1
    fi

    git cat-file tag "$tag_ref" | sed '1,/^$/d' > tag-notes.md
    if ! grep -q '[^[:space:]]' tag-notes.md; then
      echo "发布 tag 的 annotation 不能为空: $TAG_NAME" >&2
      exit 1
    fi

    if ! cmp -s "$manual_notes" tag-notes.md; then
      echo "发布 tag 的 annotation 与 $manual_notes 不一致" >&2
      diff -u "$manual_notes" tag-notes.md || true
      exit 1
    fi

- name: 生成 release notes
  env:
    GH_TOKEN: ${{ github.token }}
    TAG_NAME: ${{ needs.version.outputs.tag_name }}
    VERSION: ${{ needs.version.outputs.version }}
  shell: bash
  run: |
    set -euo pipefail
    manual_notes="docs/changelog/$VERSION.md"
    base_tag_file="docs/changelog/$VERSION-base.txt"
    api_args=(
      --method POST
      "repos/$GITHUB_REPOSITORY/releases/generate-notes"
      -f "tag_name=$TAG_NAME"
    )

    target_sha="$(git rev-parse HEAD)"
    api_args+=(-f "target_commitish=$target_sha")

    if [[ -s "$base_tag_file" ]]; then
      base_tag="$(<"$base_tag_file")"
      git check-ref-format "refs/tags/$base_tag"
      api_args+=(-f "previous_tag_name=$base_tag")
    fi

    gh api "${api_args[@]}" --jq '.body' > generated-notes.md
    cp "$manual_notes" release-notes.md

    if [[ -s generated-notes.md ]]; then
      printf '\n---\n\n' >> release-notes.md
      cat generated-notes.md >> release-notes.md
    fi
```

自动生成内容用 `---` 与人工正文分隔, 避免 PR 列表直接贴在人工正文后面.

`git cat-file tag` 保留原始 annotation, 去除 tag object header 后可以与 Markdown 文件做字节比较. 不要用 `for-each-ref --format='%(contents)'` 做这个比较, 因为它会额外附加换行. 手动发布必须使用 release context 输出的 `tag_name`, `github.ref_name` 通常只是触发 workflow 的 branch. Base tag 文件只处理自动推导不正确的版本, 不要为每个版本都创建.

## 校验和与数量检查

仅二进制/应用分发需要本节. 库分发的 notes-only release 跳过归档计数和 SHA256SUMS.

从空目录汇总归档, 并显式校验矩阵产物数量:

```yaml
- name: 下载版本发布产物
  uses: actions/download-artifact@v8
  with:
    path: release-artifacts
    merge-multiple: true

- name: 生成校验和
  shell: bash
  run: |
    set -euo pipefail
    shopt -s nullglob
    cd release-artifacts
    archives=(PROJECT-*.tar.gz PROJECT-*.zip PROJECT-*.exe PROJECT-*.dmg)

    if (( ${#archives[@]} != EXPECTED_ARCHIVE_COUNT )); then
      echo "预期 EXPECTED_ARCHIVE_COUNT 个归档, 实际找到 ${#archives[@]} 个" >&2
      exit 1
    fi

    sha256sum "${archives[@]}" > SHA256SUMS
```

限制 glob 只匹配预期归档, 避免 `SHA256SUMS` 被递归纳入自身. 上传前再校验 assets 总数为归档数加 1. 桌面应用同时提供安装版与便携版时, 每个矩阵项按项目实际提供的形态各计一份, 期望数量按矩阵展开后的总数填写, 不要沿用只算一种形态的旧值.

## 创建或更新 release

仅二进制/应用分发需要上传归档. 重跑时更新已存在的 release 并覆盖产物:

```yaml
- name: 创建或更新 GitHub Release
  env:
    GH_TOKEN: ${{ github.token }}
    TAG_NAME: ${{ needs.version.outputs.tag_name }}
    VERSION: ${{ needs.version.outputs.version }}
  shell: bash
  run: |
    set -euo pipefail
    shopt -s nullglob
    assets=(
      release-artifacts/PROJECT-*.tar.gz
      release-artifacts/PROJECT-*.zip
      release-artifacts/PROJECT-*.exe
      release-artifacts/PROJECT-*.dmg
      release-artifacts/SHA256SUMS
    )

    if (( ${#assets[@]} != EXPECTED_ASSET_COUNT )); then
      echo "预期 EXPECTED_ASSET_COUNT 个发布文件, 实际找到 ${#assets[@]} 个" >&2
      exit 1
    fi

    prerelease_args=()
    # 只认主版本之后的 - 段 (SemVer 预发布), 不要用 *-*: tag 前缀带 - 时会误判.
    if [[ "$VERSION" =~ ^[vV]?[0-9]+([.][0-9]+)*[-] ]]; then
      prerelease_args+=(--prerelease)
    fi

    if gh release view "$TAG_NAME" >/dev/null 2>&1; then
      gh release edit "$TAG_NAME" \
        --verify-tag \
        --title "PROJECT v$VERSION" \
        --notes-file release-notes.md \
        "${prerelease_args[@]}"
      gh release upload "$TAG_NAME" "${assets[@]}" --clobber
    else
      gh release create "$TAG_NAME" "${assets[@]}" \
        --verify-tag \
        --title "PROJECT v$VERSION" \
        --notes-file release-notes.md \
        "${prerelease_args[@]}"
    fi
```

在执行前将 `EXPECTED_ARCHIVE_COUNT` 和 `EXPECTED_ASSET_COUNT` 替换为矩阵对应的确定值, 不要保留未展开的占位符.

## 滚动预发布 release

仅二进制/应用启用. 每次成功的分支构建创建独立预发布, 全仓库保留最近两次. 构建, 平台校验和 artifact 上传仍走前面的片段, 这里只列高权限的发布 job.

```yaml
prerelease:
  name: 发布分支构建
  needs: [version, BUILD_AND_TEST_JOBS]
  if: >-
    github.event_name == 'push' && !github.event.deleted &&
    startsWith(github.ref, 'refs/heads/') && needs.version.outputs.is_release == 'false'
  runs-on: ubuntu-latest
  permissions:
    contents: write
  env:
    # 这个 job 不检出代码, gh 推断不出仓库, 必须显式指定.
    GH_REPO: ${{ github.repository }}
    ROLLING_TAG: dev-build-${{ github.run_id }}-${{ github.run_attempt }}
    ROLLING_MARKER: '<!-- rolling-prerelease -->'
  # 各分支共用保留名额, 串行发布和清理.
  concurrency:
    group: rolling-prerelease
    cancel-in-progress: false
  steps:
    - name: 确认提交仍是最新
      id: freshness
      env:
        GH_TOKEN: ${{ github.token }}
        BRANCH: ${{ github.ref_name }}
        COMMIT: ${{ github.sha }}
      shell: bash
      run: |
        set -euo pipefail
        # 用 commit 查"以它为 HEAD 的分支", 免得把分支名拼进 url.
        head_branches="$(gh api "repos/$GITHUB_REPOSITORY/commits/$COMMIT/branches-where-head" --paginate --jq '.[].name')"

        is_latest=false
        if grep -Fxq -- "$BRANCH" <<< "$head_branches"; then
          is_latest=true
        else
          echo "::notice::$BRANCH 的 HEAD 已不在 $COMMIT, 本次预发布让给更新的运行"
        fi
        echo "is_latest=$is_latest" >> "$GITHUB_OUTPUT"

    - name: 下载构建产物
      if: steps.freshness.outputs.is_latest == 'true'
      uses: actions/download-artifact@v8
      with:
        path: prerelease-artifacts
        merge-multiple: true

    - name: 生成校验和
      if: steps.freshness.outputs.is_latest == 'true'
      shell: bash
      run: |
        set -euo pipefail
        shopt -s nullglob
        cd prerelease-artifacts
        archives=(PROJECT-*.tar.gz PROJECT-*.zip PROJECT-*.exe PROJECT-*.dmg)

        if (( ${#archives[@]} != EXPECTED_ARCHIVE_COUNT )); then
          echo "预期 EXPECTED_ARCHIVE_COUNT 个归档, 实际找到 ${#archives[@]} 个" >&2
          exit 1
        fi

        sha256sum "${archives[@]}" > SHA256SUMS

    - name: 创建本次构建的预发布
      if: steps.freshness.outputs.is_latest == 'true'
      env:
        GH_TOKEN: ${{ github.token }}
        BRANCH: ${{ github.ref_name }}
        COMMIT: ${{ github.sha }}
        BUILD_VERSION: ${{ needs.version.outputs.build_version }}
      shell: bash
      run: |
        set -euo pipefail
        shopt -s nullglob
        assets=(
          prerelease-artifacts/PROJECT-*.tar.gz
          prerelease-artifacts/PROJECT-*.zip
          prerelease-artifacts/PROJECT-*.exe
          prerelease-artifacts/PROJECT-*.dmg
          prerelease-artifacts/SHA256SUMS
        )

        if (( ${#assets[@]} != EXPECTED_ASSET_COUNT )); then
          echo "预期 EXPECTED_ASSET_COUNT 个发布文件, 实际找到 ${#assets[@]} 个" >&2
          exit 1
        fi

        {
          echo "$ROLLING_MARKER"
          echo "分支 \`$BRANCH\` 的预发布构建, 仅保留最近两次构建."
          echo
          echo "- 提交: [\`${COMMIT:0:7}\`](${GITHUB_SERVER_URL}/${GITHUB_REPOSITORY}/commit/${COMMIT})"
          echo "- 构建版本: \`v$BUILD_VERSION\`"
        } > prerelease-notes.md

        # 随 create 传入资产, gh 先上传到草稿, 全部成功后再公开.
        gh release create "$ROLLING_TAG" "${assets[@]}" \
          --target "$COMMIT" \
          --title "PROJECT 分支构建 v$BUILD_VERSION" \
          --notes-file prerelease-notes.md \
          --prerelease \
          --latest=false

    - name: 保留本轮和上一轮滚动预发布
      if: steps.freshness.outputs.is_latest == 'true'
      env:
        GH_TOKEN: ${{ github.token }}
      shell: bash
      run: |
        set -euo pipefail
        # 先取完所有分页再删除, 避免列表变化导致漏项. 本轮尚不可见时推迟到下次清理.
        old_tags="$(gh api --paginate "repos/$GITHUB_REPOSITORY/releases?per_page=100" |
          jq -rs --arg marker "$ROLLING_MARKER" --arg current "$ROLLING_TAG" '
            [.[][] | select(.prerelease == true and .draft == false and .published_at != null)
              | select(.tag_name | test("^dev-build-[0-9]+-[0-9]+$"))
              | select((.body // "") | startswith($marker))]
            | select(any(.[]; .tag_name == $current))
            | map(select(.tag_name != $current))
            | sort_by(.published_at, .id) | reverse | .[1:][]
            | select(.immutable != true) | .tag_name
          ')"
        while IFS= read -r tag; do
          [[ -n "$tag" ]] || continue
          gh release delete "$tag" --cleanup-tag --yes
        done <<< "$old_tags"
```

- `needs` 里列出全部构建与测试 job, 任何一个失败都不更新滚动预发布. 该 job 只下载 artifact, 不构建, 不恢复缓存.
- `dev-build-*` 专供滚动预发布. 如有冲突, 同步调整 tag 名, 触发条件, 手动输入检查, 清理正则和 `build-version.py` 的排除规则. 不复用或自动删除旧 `dev-latest`, 迁移时检查指向它的下载链接.
- 清理步骤依赖上一步成功. 不可变发布及其 tag 受保护, 开启该功能的仓库会保留更多历史构建.
- 标题里的 `v` 前缀按项目版本样式调整. `BUILD_VERSION` 来自 `version` job, 非 tag commit 已包含短 hash.

## 库分发的 notes-only release

库分发不上传归档或 SHA256SUMS. `gh release create` 不带资产; 已存在时只用 `gh release edit` 更新标题和正文:

```yaml
- name: 创建或更新 GitHub Release
  env:
    GH_TOKEN: ${{ github.token }}
    TAG_NAME: ${{ needs.version.outputs.tag_name }}
    VERSION: ${{ needs.version.outputs.version }}
  shell: bash
  run: |
    set -euo pipefail

    prerelease_args=()
    # 只认主版本之后的 - 段 (SemVer 预发布), 不要用 *-*: tag 前缀带 - 时会误判.
    if [[ "$VERSION" =~ ^[vV]?[0-9]+([.][0-9]+)*[-] ]]; then
      prerelease_args+=(--prerelease)
    fi

    if gh release view "$TAG_NAME" >/dev/null 2>&1; then
      gh release edit "$TAG_NAME" \
        --verify-tag \
        --title "PROJECT v$VERSION" \
        --notes-file release-notes.md \
        "${prerelease_args[@]}"
    else
      gh release create "$TAG_NAME" \
        --verify-tag \
        --title "PROJECT v$VERSION" \
        --notes-file release-notes.md \
        "${prerelease_args[@]}"
    fi
```

不要为了形式上传空的 `SHA256SUMS`. 版本校验, annotated tag 比较和 generated notes 仍按前文步骤执行.
