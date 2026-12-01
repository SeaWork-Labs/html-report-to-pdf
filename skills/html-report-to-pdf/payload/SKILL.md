---
name: "html-report-to-pdf"
display_name: "中文HTML报告转PDF"
display_name_en: "Chinese HTML to PDF Exporter"
description: "把已有的中文 HTML 报告/复盘/文档导出成高质量 A4 PDF（Windows，Chrome headless）。当用户说「做成 PDF」「导出 PDF」「生成 PDF」「HTML 转 PDF」「给我一份 PDF 版」「发出去要能直接打开」时使用。适用于单文件自包含 HTML（内联 CSS/SVG 的报告、复盘、方案、周报）。产出中文不乱码、卡片背景色保留、分页干净、页数紧凑的 A4 PDF。"
description_zh: "把中文单文件HTML报告导出为高质量A4 PDF，基于Windows端Chrome headless：中文不乱码、卡片背景色保留、分页干净，产出可直接微信发送。触发词：做成PDF、导出PDF、HTML转PDF。"
description_en: "Exports self-contained Chinese HTML reports to high-quality A4 PDFs via headless Chrome: no garbled text, preserved card backgrounds, and clean pagination."
category: "productivity"
version: "1.0.0"
author: "湖吞江河滚大海"
---

# 中文 HTML 报告 → A4 PDF

把已经写好的单文件 HTML（内联样式 + 内联 SVG 的那种）导出成可直接微信发送、任何设备打开都不乱码的 A4 PDF。

**为什么用 Chrome headless 而不是 weasyprint / wkhtmltopdf**：Chrome 对 CSS 变量、flex/grid、内联 SVG、`@media print` 的支持最完整，且会自动嵌入系统中文字体（Microsoft YaHei），不会出现方框或乱码。weasyprint 对 SVG 支持差（曲线图会丢），wkhtmltopdf 是旧 WebKit，CSS 变量直接失效。

---

## 步骤 1 · 先给 HTML 补打印样式

**关键**：这些规则必须写在 `@media print{}` 里（`@page` 除外，它天然只作用于打印），这样**屏幕显示零变化**。

```css
@page{ size:A4; margin:12mm 11mm 14mm 11mm; }
@media print{
  /* 保住卡片背景色、软色块、标签底色 —— 不加这条 PDF 会变成白底黑字 */
  *{-webkit-print-color-adjust:exact; print-color-adjust:exact;}

  body{background:#fff; padding:0; font-size:12.5px; line-height:1.62;}
  .wrap{max-width:none;}          /* 解除屏幕端的 max-width 限制，让内容铺满 A4 */

  /* 分页控制 */
  section{break-inside:auto;}     /* ★ 见下方说明 */
  header, footer, tr, .issue, .ev, .lead, .nice, .curve{break-inside:avoid;}
  h2,h3,h4{break-after:avoid;}    /* 防止标题孤零零留在页底 */

  /* 压缩间距与字号，把页数收紧 */
  p{margin:7px 0;} ul,ol{margin:7px 0;} li{margin:4px 0;}
  section{padding:17px 20px; margin-bottom:9px;}
  header{padding:20px 22px; margin-bottom:14px;}
  header h1{font-size:19px;}
  h2{font-size:16.5px; margin-bottom:14px; padding-bottom:10px;}

  /* 手机端专用的横向滚动容器在打印时必须放开，否则内容被裁掉 */
  .curve-scroll{overflow:visible;}
  .curve-hint{display:none !important;}
}
```

**★ `section{break-inside:avoid}` 是个坑，别用。** 表面上看"整节不跨页"很整齐，实际上只要某个 section 比一页还高，浏览器就把它整节推到下一页，**上一页留出大片空白**（实测出现一页只填 33.7%）。改成 `auto` 让内容连续流动，只对**内部小块**（卡片 `.issue`、时间线条目 `.ev`、表格行 `tr`）设 `avoid`，效果最好。

---

## 步骤 2 · 用 Chrome 无头模式打印

```bash
export PATH="/usr/bin:/bin:/c/Windows/System32:$PATH"
CHROME="/c/Program Files/Google/Chrome/Application/chrome.exe"   # 或 Edge: msedge.exe

# 中文路径必须 URL 编码，否则 Chrome 可能找不到文件
SRC="file:///D:/workbuddy%E4%BB%BB%E5%8A%A1/.../%E6%8A%A5%E5%91%8A.html"
OUT="D:/.../报告.pdf"

"$CHROME" --headless=new --disable-gpu --no-sandbox --no-first-run \
  --user-data-dir="C:/Users/<user>/AppData/Local/Temp/chrome_pdf_profile" \
  --no-pdf-header-footer \
  --print-to-pdf="$OUT" \
  "$SRC" 2>&1 | tail -3
```

要点：
- `--no-pdf-header-footer` **必加**，否则每页页脚会带上 URL 和日期。
- `--user-data-dir` 指向临时目录，避免和用户正在运行的 Chrome 抢 profile。
- `--print-to-pdf=` 后的路径**用正斜杠**，避免 Git Bash 反斜杠转义问题。
- 中文路径用 Python 生成 URL 编码：`python -c "import urllib.parse,sys;print(urllib.parse.quote(sys.argv[1]))" "路径"`，再拼到 `file:///` 后面。
- 生成成功时 Chrome 会打印 `NNNNN bytes written to file ...`。

---

## 步骤 3 · 校验（必做，不能只信"生成成功"）

Read 工具读不了超过 256KB 的 PDF，**必须渲染成图片来目视检查**：

```bash
V="C:/Users/<user>/.workbuddy/binaries/python/envs/default"
"$V/Scripts/python.exe" -m pip install PyMuPDF -i https://pypi.tuna.tsinghua.edu.cn/simple --trusted-host pypi.tuna.tsinghua.edu.cn
```

```python
import pymupdf, os
d = pymupdf.open(r"...pdf")
print("页数:", d.page_count, "| 尺寸:", [round(x) for x in d[0].rect[2:]], "pt")  # A4 = 595x842
for i, pg in enumerate(d):
    bl = pg.get_text("blocks")
    fill = max([b[3] for b in bl], default=0) / pg.rect.height * 100
    print(f"P{i+1}: 填充至 {fill:5.1f}%  字数={len(pg.get_text().strip())}")
    pg.get_pixmap(dpi=105).save(f"out/p{i+1}.png")
```

判读标准：
- **尺寸必须 595x842 pt**（A4）。若是 612x792（Letter），说明 `@page size` 没生效。
- **每页填充度 70%~95% 为健康**；某页低于 40% 说明分页规则有问题（多半就是 `section break-inside:avoid` 造成的）。
- 逐页用 Read 看 PNG，重点核对：**曲线图/SVG 是否完整**、中文是否乱码、表格有没有被切、最后一页是否只剩几行。

字体内嵌检查（可选）：PDF 二进制里搜 `/BaseFont` 应出现 `MicrosoftYaHei`、`/FontFile2` 计数 ≥1。

---

## 步骤 4 · 收尾

- 删除渲染用的 PNG 临时目录和 chrome profile。
- 用 `present_files` 展示 PDF。
- 若同时保留 HTML 母版：告知用户「HTML 是编辑母版（改了内容可重新导出），PDF 是发送版」。

---

## 常见坑速查

| 现象 | 原因 | 处理 |
|---|---|---|
| 中文变方框 | 缺字体 | 本机装了微软雅黑即可；Chrome 会自动嵌入 |
| PDF 白底、卡片颜色全丢 | 未设 `print-color-adjust:exact` | 加 `*{print-color-adjust:exact}` |
| 每页顶部/底部有网址和日期 | 未加参数 | 加 `--no-pdf-header-footer` |
| 尺寸是 Letter 不是 A4 | 缺 `@page{size:A4}` | 补上 |
| 某页大片空白 | `section{break-inside:avoid}` 把整节推走 | 改成 `auto` |
| 曲线图/宽表被裁 | 打印时仍保留了 `overflow-x:auto` | 打印块里设 `overflow:visible` |
| 中文路径找不到文件 | file:// URL 未编码 | URL 编码路径 |
| PDF 最后一页只有一两行 | 整体偏长，未压缩 | 缩小 `font-size` / `line-height` / section padding，通常能收掉整页 |
