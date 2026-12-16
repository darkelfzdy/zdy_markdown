# MarkView

单文件 Markdown 编辑器。左侧输入源码，右侧实时预览。所有依赖都内嵌在 `index.html` 中，可离线使用。

## 使用方法

1. 下载 [index.html](index.html)，用浏览器打开。
2. 在左侧粘贴 Markdown，或点击「打开文件」导入本地文档。首次粘贴会替换示例内容。
3. 编辑完成后，点击「导出 MD」保存文件。关闭或刷新页面前请先保存。

支持表格、任务列表、代码高亮、同步滚动和深色模式。小屏幕上编辑区和预览区上下排列。

## 图表和数学公式

使用新版浏览器打开即可离线预览。Mermaid 首次使用时会解压内嵌资源，需要浏览器支持 `DecompressionStream`。如果图表语法有误，预览区会保留源码，鼠标悬停在错误提示上可查看详情。导出 MD 时保留原始写法。

````markdown
```mermaid
flowchart LR
  A[编写] --> B[预览] --> C[导出]
```

行内公式用单个美元符号包裹，例如 $a^2 + b^2 = c^2$。

$$
\sum_{i=1}^{n} i = \frac{n(n+1)}{2}
$$

```svg
<svg viewBox="0 0 100 40" width="200" height="80">
  <circle cx="50" cy="20" r="18" fill="#e85b23"/>
</svg>
````

`mermaid` 代码块也支持时序图、甘特图、类图等。`math`、`tex` 和 `latex` 代码块按 KaTeX 独立公式处理。`svg` 代码块以图片形式显示。需要展示这些语法的源码时，可以使用 `text` 代码块。

## 部署到 Cloudflare Pages

在 Cloudflare Pages 中连接 GitHub 仓库，选择 `main` 分支，框架预设选 `None`，构建命令填 `exit 0`，构建输出目录填 `/`，然后点击「保存并部署」。
