# dsh-plugin-index

DSH 插件市场（格式 1）的本地测试索引，用于在 DSH Web 的「插件 → 发现」中试用插件索引。

## 用法

在「发现」→「管理索引源…」中添加以下任一地址：

- raw：`https://raw.githubusercontent.com/<你的账号>/dsh-plugin-index/main/index.json`
- GitHub Pages：`https://<你的账号>.github.io/dsh-plugin-index/index.json`（需在仓库 Settings → Pages 里选择 `main` 分支的 `/ (root)`）

## 内容

`index.json` 符合 [插件市场索引格式 1](https://github.com/deepseek-ai/deepseek-harness)，包含：

| 插件 | 版本 |
|---|---|
| `@deepseek-ai/dsh-experimental-terminal-bundle` | 0.2.2-rc.5、0.2.2-rc.4 |
| `@deepseek-ai/dsh-experimental-session-search` | 0.2.2-rc.5、0.2.2-rc.4 |
| `@deepseek-ai/dsh-experimental-badge-skill-bundle` | 0.2.2-rc.5、0.2.2-rc.4 |

版本号和 `publishTimestamp` 取自 npm registry 的真实发布时间。

## 注意

索引是第三方内容：DSH 只校验文件格式，不验证其中的标题、作者与来源。安装前请核对确认框里的来源。
