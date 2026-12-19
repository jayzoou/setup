# 个人配置

记录我日常使用的编辑器、主题、字体、插件以及其他个性化设置。

目前主要使用 macOS 和 Visual Studio Code，随着使用习惯的变化持续更新。

[编辑器](#编辑器) · [主题与字体](#主题与字体) · [扩展插件](#扩展插件) · [配置参考](#配置参考)

## 编辑器

| 编辑器 | 说明 |
| --- | --- |
| [Visual Studio Code](https://code.visualstudio.com/) | 日常使用 |
| [Visual Studio Code Insiders](https://code.visualstudio.com/insiders) | 预览版本 |

以下记录以 VS Code 稳定版为主。

## 主题与字体

目前的编辑器外观比较简单，基本沿用 VS Code 和 macOS 自带的配置。

| 项目 | 当前选择 |
| --- | --- |
| 配色主题 | Dark 2026 |
| 文件图标 | Seti |
| 产品图标 | Default |
| 编辑器字体 | Menlo |
| 字体大小 | 12px |
| 字体粗细 | Normal |
| 字体连字 | 关闭 |
| 字符间距 | 0 |

### 配色主题

**Dark 2026**

VS Code 内置的深色主题，无需额外安装。

### 文件图标

**Seti**

使用 VS Code 内置的 Seti 文件图标主题，产品图标保持默认。

### 编程字体

**Menlo**

使用 macOS 自带的等宽字体，保留 VS Code 默认字体回退顺序。

```text
Menlo, Monaco, 'Courier New', monospace
```

## 扩展插件

以下按照使用场景整理当前的扩展，方便后续恢复环境或按需安装。

### Python

| 扩展 | 用途 |
| --- | --- |
| [Python](https://marketplace.visualstudio.com/items?itemName=ms-python.python) | Python 开发支持 |
| [Pylance](https://marketplace.visualstudio.com/items?itemName=ms-python.vscode-pylance) | 代码补全、类型检查与语言服务 |
| [Python Debugger](https://marketplace.visualstudio.com/items?itemName=ms-python.debugpy) | 断点与调试 |
| [Python Environments](https://marketplace.visualstudio.com/items?itemName=ms-python.vscode-python-envs) | Python 环境与包管理 |

### Web 开发

| 扩展 | 用途 |
| --- | --- |
| [Live Server](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer) | 启动本地开发服务器，实时预览网页 |
| [JS CodeFormer](https://marketplace.visualstudio.com/items?itemName=cmstead.js-codeformer) | JavaScript、TypeScript 重构与代码操作 |
| [node-snippets](https://marketplace.visualstudio.com/items?itemName=chris-noring.node-snippets) | Node.js 代码片段 |

### Markdown

| 扩展 | 用途 |
| --- | --- |
| [Markdown All in One](https://marketplace.visualstudio.com/items?itemName=yzhang.markdown-all-in-one) | 编辑快捷键、目录生成与排版辅助 |
| [Markdown Preview Enhanced](https://marketplace.visualstudio.com/items?itemName=shd101wyy.markdown-preview-enhanced) | 增强预览、图表与文档导出 |

### 配置文件

| 扩展 | 用途 |
| --- | --- |
| [YAML](https://marketplace.visualstudio.com/items?itemName=redhat.vscode-yaml) | YAML 补全、格式化与校验 |

### 历史扩展

| 扩展 | 说明 |
| --- | --- |
| [JS Refactor](https://marketplace.visualstudio.com/items?itemName=cmstead.jsrefactor) | 作者已停止原版本的维护，现由 JS CodeFormer 替代 |

## 配置参考

- [settings.json](./vscode/settings.json) · 编辑器外观与语言检测设置
- [extensions.json](./vscode/extensions.json) · 按需安装的扩展清单，不含历史扩展

下面是当前编辑器外观对应的 `settings.json` 配置。

其中部分设置属于 macOS 下的默认值，这里显式列出，方便参考和复现。

```json
{
  "workbench.colorTheme": "Dark 2026",
  "workbench.iconTheme": "vs-seti",
  "workbench.productIconTheme": "Default",

  "editor.fontFamily": "Menlo, Monaco, 'Courier New', monospace",
  "editor.fontSize": 12,
  "editor.fontWeight": "normal",
  "editor.fontLigatures": false,
  "editor.letterSpacing": 0,

  "workbench.editor.languageDetection": false
}
```

### 如何使用

在 VS Code 中打开命令面板：

- macOS：`⌘ + Shift + P`
- Windows / Linux：`Ctrl + Shift + P`

搜索并执行：

```text
Preferences: Open User Settings (JSON)
```

根据需要将配置合并到自己的 `settings.json` 中。

不同操作系统的默认字体可能有所不同，使用其他系统时可以替换为本机已有的等宽字体。

## 相关链接

- [Visual Studio Code](https://code.visualstudio.com/)
- [VS Code Themes](https://code.visualstudio.com/docs/configure/themes)
- [VS Code Extension Marketplace](https://marketplace.visualstudio.com/vscode)
- [我的 Codex 工作约定](../ai/codex/README.md)
- [日常在用](../uses/README.md)

---

[返回 Setup](../README.md)
