# MarkView

单文件 Markdown 编辑器。左侧输入源码，右侧实时预览。所有依赖都内嵌在 `index.html` 中，可离线使用。

## 使用方法

1. 下载 [index.html](index.html)，用浏览器打开。
2. 在左侧粘贴 Markdown，或点击「打开文件」导入本地文档。首次粘贴会替换示例内容。
3. 编辑完成后，点击「导出 MD」保存文件。关闭或刷新页面前请先保存。

支持表格、任务列表、代码高亮、同步滚动和深色模式。小屏幕上编辑区和预览区上下排列。

## 部署到 Cloudflare Pages

在 Cloudflare Pages 中连接 GitHub 仓库，选择 `main` 分支，框架预设选 `None`，构建命令填 `exit 0`，构建输出目录填 `/`，然后点击「保存并部署」。
