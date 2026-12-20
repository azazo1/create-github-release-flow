# 需要线上或目标平台验证的事项

## GitHub Actions

- 对照 [GitHub 托管 runner 文档](https://docs.github.com/actions/reference/runners/github-hosted-runners) 核实标签, 架构和仓库资格. 在实际运行中确认能排队, 拉取 action 并准备 uv 和平台工具链. 留意镜像迁移和工具链退役提示.
- 在 Windows runner 上检查中文日志是否有乱码或代码页警告.
- 通过版本 tag push 或手动指定已有版本 tag 验证 `release` 的写权限, annotation 比对, 自动说明拼接和创建或更新操作. 二进制/应用还需核对归档和 `SHA256SUMS`, 库只发布说明.
- 仅二进制/应用需要验证 `prerelease`. 观察 `commits/<sha>/branches-where-head` 是否能识别过期提交. 连续三轮成功发布后检查页面顺序, tag 指向, 产物和正式版的 `Latest` 标记. 确认只清理最早一轮滚动预发布及其 tag, 版本预发布与旧 `dev-latest` 不受影响. 留意不可变发布, tag 保护规则和列表同步延迟.

## 非 Windows 开发机验证 Windows 产物

1. 本地运行 `build-version.py`, `dist.py` 和 `archive.py`, 确认产物命名和版本注入. 可额外用 `TARGET_PLATFORM=windows TARGET_ARCH=x86_64` 和模拟文件单独验证 `archive.py` 的 Windows 命名与压缩格式.
2. 推送后检查 Windows runner 实际构建, 校验和打包结果.
3. 用 `gh run download` 取回 Windows artifact, 核对产物名称, PE 文件和归档内容.

仅做了本地模拟时, 汇报中注明 Windows 侧未实证.

## 首次发布和历史 tag

- 首次自动发布前, 确认目标提交已包含 workflow, 构建脚本和 `docs/changelog/<version>.md`, 再创建并推送 annotated tag.
- 新增 workflow 不会重放历史 tag push. 默认分支已有 `workflow_dispatch` 时, 可从包含工作流的分支发起运行, 在 `tag` 输入里指定历史版本. 目标提交仍须具备必要的构建脚本, 版本说明和匹配的 tag annotation. 缺失时报告差异, 不覆盖历史 tag.
