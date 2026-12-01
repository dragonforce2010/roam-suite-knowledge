> **Superseded by [Roam Suite: Living Mindmap & PDF](https://github.com/dragonforce2010/roam-suite-living-mindmap)** — an editable mind map inside your page and PDF export with real text. This v0.1 extension is no longer developed.
>
> **已由 [Roam Suite: Living Mindmap & PDF](https://github.com/dragonforce2010/roam-suite-living-mindmap) 取代**，本 v0.1 扩展不再维护。

# Roam Suite: Knowledge

**为 [Roam Research](https://roamresearch.com) 带来脑图、标签浏览器、表格编辑器和真正的 PDF 导出，移植自四个受欢迎的 Logseq 插件。**

![Knowledge：把页面变成脑图](docs/media/hero.webp)

**▶ 在 YouTube 观看 2 分 40 秒演示视频**（本扩展从 0:38 开始）：[https://youtu.be/ux15_PK0hUc?t=38](https://youtu.be/ux15_PK0hUc?t=38)

[![Roam Suite 演示视频](docs/media/video-thumbnail.webp)](https://youtu.be/ux15_PK0hUc?t=38)

[English](README.md)

## 亮点

- **任意页面或块生成脑图。** 标题、嵌套块、块引用、表格和 KaTeX 公式都能渲染。可折叠分支、聚焦子树、跳回源块，并把当前视图导出为 SVG。
- **标签浏览器。** 列出图谱中每个 `#标签` 及使用次数，可搜索、排序。代码块、转义的 # 和 URL 片段不计入。
- **表格编辑器。** 用网格编辑 Markdown 表格（或 Roam 原生 `{{table}}`）：增删行列、设置对齐、从表格软件粘贴。表格前后的文字逐字节保留。
- **PDF 导出。** 预览页面或块，下载真正的多页 PDF：链接可点、带页码，支持图片、代码、公式和中日韩文字。
- **中英文界面。** 扫描和预览都是只读；只有“保存表格”会写入图谱。

## 安装

1. 在 Roam 左侧栏打开 **Roam Depot**。
2. 搜索 **Roam Suite: Knowledge**，点击 **Install**。
3. 按 `Cmd/Ctrl + P`，输入 **Roam Suite** 查看命令。

## 使用

### 脑图

![脑图](docs/media/mindmap.gif)

1. 运行 **[Roam Suite] Mindmap: open page or block**（脑图：打开页面或块）。
2. 输入页面标题（或粘贴块 UID），点击 **加载脑图**。
3. 点节点圆圈折叠/展开；滚轮缩放、拖动平移，或用 **放大 / 缩小 / 适应视图**。
4. 用下拉框聚焦某个子树，点 ↗ 打开源块，**导出 SVG 图片** 保存当前视图。

### 标签

![标签浏览器](docs/media/tags.gif)

运行 **[Roam Suite] Tags: browse and count**（标签：浏览与统计）。输入文字过滤，在“按使用次数 / 按名称”之间切换，点击 **打开标签页**。编辑后点 **刷新** 重新扫描。

### 表格编辑器

![表格编辑器](docs/media/table.gif)

1. 复制含表格的块的 UID（块菜单 → *Copy block ref*，去掉括号）。
2. 运行 **[Roam Suite] Table: edit Markdown or native table**（表格：编辑 Markdown 或原生表格），粘贴 UID，点击 **加载表格**。一个块里有多个表格时可选择其中一个。
3. 直接编辑单元格；使用 **在下方插入行 / 在右侧插入列 / 删除当前行 / 删除当前列** 和列对齐菜单。粘贴制表符分隔文本或 HTML 表格会填入网格。
4. 点击 **保存表格**。只有表格改变，前后文字不动。原生表格的删除会先列出来让你确认。

**复制 Markdown / 复制 TSV** 只导出，不保存。

### PDF 导出

![PDF 导出](docs/media/pdf.gif)

1. 运行 **[Roam Suite] Export: configurable PDF**（导出：可配置 PDF）。
2. 输入页面标题或块 UID，选择纸张、方向、页边距、字号、是否保留圆点和页码。
3. 点击 **加载预览**，再点 **生成 PDF**。长页面在空白行处分页，不会切断文字行、图片或表格行。

PDF 中的链接仍可点击。中日韩文字使用浏览器字体，也可以加载本地字体文件。

## 写入了什么

只有 **保存表格** 会修改块，其他功能只读。设置保存在扩展自己的设置里。

## 致谢

改编自以下 MIT 许可项目（完整声明见 `licenses/`）：

- [logseq-plugin-mark-map](https://github.com/vipzhicheng/logseq-plugin-mark-map)，作者 鸿则；使用 Gerald 的 [markmap](https://github.com/markmap/markmap)
- [logseq-plugin-tags](https://github.com/gidongkwon/logseq-plugin-tags)，作者 Gidong Kwon
- [logseq-plugin-markdown-table](https://github.com/haydenull/logseq-plugin-markdown-table)，作者 Hayden Chen
- [logseq-pdf-export](https://github.com/sawhney17/logseq-pdf-export)，作者 Aryan Sawhney

内置库：markmap、KaTeX、jsPDF、html2canvas（许可见 `licenses/dependencies/`）。

**Roam Suite** 系列：[Navigation](https://github.com/dragonforce2010/roam-suite-navigation) · [Knowledge](https://github.com/dragonforce2010/roam-suite-knowledge) · [Tasks](https://github.com/dragonforce2010/roam-suite-tasks) · [Metrics](https://github.com/dragonforce2010/roam-suite-metrics) · [Graph Health](https://github.com/dragonforce2010/roam-suite-graph-health) · [Audio](https://github.com/dragonforce2010/roam-suite-audio)

## 从源码构建

Roam Depot 会运行仓库根目录的 `build.sh`，从 `source/` 构建 `extension.js`（未压缩）。本地复现：

```bash
./build.sh
shasum -a 256 extension.js   # 与 build.json 中的 sha256 一致
```
