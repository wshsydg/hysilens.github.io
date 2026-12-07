---
name: magpie-deck
description: 制作红/黑/白三色、高对比剪影、"平滑"式转场的悬疑推理风格演示（Magpie Murders 风格）。当需要把一份 9 页左右的案例解剖做成 HTML 演示、并同时交付 PDF 与可编辑 PPTX 时使用。也适用于任何"网页为设计真源、脚本翻译成 PPTX"的双导出演示任务。
---

# Magpie Deck：红黑白悬疑风演示的三件套产出法

## 何时用

- 作业/汇报要求"喜鹊谋杀案风格"：红黑撞色、剪影、大写字距衬线标题、丝滑诡异转场。
- 需要同时交 **HTML（可部署）+ PDF + 可编辑 PPTX**，且三份版式必须一致。
- 页数少（9 页左右）、每页信息密度高、以"论点 + 证据"推进，而不是 bullet 堆砌。

不适用：需要图表交互、需要多人协作编辑、或只要一份 PPTX 且允许套模板的场景。

## 一、先定令牌，再排版面

```
红   #DE1B1F     墨黑 #0C0C0D     纸白 #F1ECE2
暖白 #FAF7F1     灰   #8E887E     正文 #33312C
画布 1600×900    边距 110px
页标题 62px 衬线（字距 .06em）   页眉 kicker 12px（字距 .42em）
正文 15–16px / 行高 2.0          细线 1px，透明度 .2–.5
```

三条硬规则：

1. **只用三色**。深浅靠透明度与纸白/墨黑切换，不引入第四种颜色。
2. **深色页与浅色页交替**。红页最多一页，放在情绪最高点（本套件是第 5 页"链路"）。
3. **大写字距是风格的一半**。中文标题字距 .05–.2em，英文小标签 .28–.42em；字距过大时把分隔符两侧空格去掉（"案发·七十二小时"而不是"案发 · 七十二小时"）。

## 二、九页骨架

| 页 | 底色 | 结构 |
| --- | --- | --- |
| 1 封面 | 图 | 剪影底图 + 白色大字距主标题 + 极简署名带 |
| 2 目录 | 黑 | 编号 + 章节名 + 英文副名，右缘溢出一个大圆做视觉锚 |
| 3 案发 | 纸白 | 四节点时间轴（T+00…T+72），右上一个小框放"引爆物" |
| 4 现场 | 黑 | 一张白色"证物"卡片，关键段落用黑块遮盖 + "此处已删除" |
| 5 链路 | **红** | 五栏工序，各带黑色"损失·xx"标签，底部黑带放大字引语 |
| 6 归因 | 纸白 | 三栏并列，底部一句结论句压住全页 |
| 7 反转 | 黑 | 左三组大数字，右两条线性比例条 + 效应说明 |
| 8 结案 | 纸白 | 三条原则（Ⅰ/Ⅱ/Ⅲ），底部脚句 |
| 9 尾页 | 图 | 走廊/门等"出口"意象 + 一个反问句 + 署名 |

顺序必须服从"封面→目录→案例→结尾"的大纲约束；案例内部按"案发—现场—链路—归因—反转—结案"推进，即**侦探小说的叙事顺序**，而不是论文的"背景—分析—结论"。

## 三、HTML 骨架（可直接复用）

单文件、内联 CSS/JS，只外链图片与字体。四段核心代码：

**1) 固定画布 + 等比缩放**

```html
<div id="stage"> <section class="slide">…</section> … </div>
<script>
function fit(){
  const s = Math.min(innerWidth/1600, innerHeight/900);
  stage.style.transform = `scale(${s})`;
}
addEventListener('resize', fit); fit();
</script>
```
```css
#stage{width:1600px;height:900px;position:absolute;left:50%;top:50%;
  transform-origin:center;margin:-450px 0 0 -800px;overflow:hidden}
.slide{position:absolute;inset:0;opacity:0;pointer-events:none;
  transition:opacity 1.15s cubic-bezier(.22,.61,.36,1),
             transform 1.15s cubic-bezier(.22,.61,.36,1)}
.slide.on{opacity:1;pointer-events:auto;transform:none}
.slide.prev{transform:translateX(-3.2%) scale(1.012)}
.slide.next{transform:translateX(3.2%) scale(1.012)}
```

**2) 底图慢推（视差）**

```css
.bleed{position:absolute;inset:0;background-size:cover;background-position:center;
  transform:scale(1.06);transition:transform 2.6s ease-out}
.slide.on .bleed{transform:scale(1.005)}
```

**3) 元素错峰入场**

```css
.r{opacity:0;transform:translateY(14px);transition:opacity .9s var(--e),transform .9s var(--e);
  transition-delay:calc(var(--d,0)*1ms)}
.slide.on .r{opacity:1;transform:none}
.rule{transform:scaleX(0);transform-origin:left;transition:transform 1s var(--e)}
.slide.on .rule{transform:scaleX(1)}
```
每个元素写 `style="--d:220"`，按 80/140/220/320 递增。

**4) 静态模式与打印**

```css
body.static *,body.static *::before{transition:none!important;animation:none!important}
@media print{
  @page{size:1600px 900px;margin:0}
  #stage{position:static;transform:none!important;margin:0}
  .slide{position:relative;opacity:1!important;page-break-after:always;width:1600px;height:900px}
}
```
`?static=1` 时给 body 加 `.static` 并显示全部 `.slide`，供无头截图与打印。

**5) 输入**

```js
addEventListener('keydown',e=>{
  if(['ArrowRight','ArrowDown',' ','PageDown'].includes(e.key)) go(i+1);
  if(['ArrowLeft','ArrowUp','PageUp'].includes(e.key)) go(i-1);
  if(e.key==='Home') go(0); if(e.key==='End') go(n-1);
});
```
滚轮加 600ms 节流，触屏记录 `touchstart/touchend` 的 X 差值 >40px 时翻页。

## 四、两张图：生成与压缩

- 封面：`image_gen` 出 16:9，提示词只说画面，不含文字——"正红纯色背景，居中一扇黑色门框，门内一位齐肩短发、深色长外套的女性剪影，强逆光，极简，无文字"。
- 尾页：走廊类意象最容易翻车（出现多余线条、透视乱）。要求"纯黑墙面、红色地面、走廊尽头偏右一扇白色发光门、无任何文字与线条装饰"，出 2 版选 1 版。
- 落盘后统一压到 1920×1080 / JPEG q86–88（约 120–160KB）再给网页用；PNG 原图留档不上传。

## 五、三份产物的导出

**PDF（Edge 无头）**

```powershell
& "C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe" `
  --headless=new --disable-gpu --no-pdf-header-footer `
  --print-to-pdf="$out\deck.pdf" "file:///D:/path/index.html?static=1"
```
校验：`pypdf` 读页数与 `mediabox`——1600×900 @96dpi 应得 1200×675.12pt。

**PPTX（python-pptx 原生重建）**

坐标映射，先写死两个常量，后面全部复用：

```python
PXW, PXH = 1600, 900
W, H = 13.3333, 7.5                      # 英寸
inch  = lambda px: Inches(px * W / PXW)  # 1px ≈ 0.00833in
pt    = lambda px: Pt(px * 0.6)          # 1px ≈ 0.6pt（字号）
```

必备四个 helper：`set_font`（写 `name` + `a:ea` + `a:cs` + **`lang="zh-CN"`**）、`tb`（多段落文本框）、`tbr`（同段落混排字号，用于"1200"+小号"万"）、`rect/hline/bg/push`。

`push` 即"平滑"的替身：

```python
xml = ('<p:transition xmlns:p="…/presentationml/2006/main" spd="slow">'
       '<p:push dir="l"/></p:transition>')
slide.element.append(etree.fromstring(xml))
```

**校验 PPTX 的唯一可靠办法**：用 PowerPoint COM 导图，再逐页看。

```powershell
$app = New-Object -ComObject PowerPoint.Application
$p = $app.Presentations.Open($pptx, $true, $false, $false)
$p.Export($outDir, "PNG", 1600, 900); $p.Close(); $app.Quit()
```

## 六、校对清单（每次改版都过一遍）

- [ ] 中文标点是否独占行首（网页 `text-wrap:pretty`；PPTX 必须 `lang="zh-CN"`）
- [ ] 数字与单位是否被拆到两行（同段落不同字号 run）
- [ ] 深色页上的小字对比度（红底英文透明度 ≥ .7）
- [ ] 卡片是否压住页标题（先量 z 轴，再量 y 轴）
- [ ] 装饰元素是否与文字重叠（大圆、细线、页码最常见）
- [ ] 三份产物是否同版：HTML 截图 / PDF 帧 / PPT 帧三张图并排比
- [ ] 页数是否满足上限（本套件 9 页 < 10 页）

## 七、部署与交付

1. 仓库 **Public**；`index.html` 与 `assets/` 同级放在根目录；加一个空的 `.nojekyll`。
2. Settings → Pages → `Deploy from a branch` → `main` / `/ (root)`。
3. 链接形如 `https://<user>.github.io/<repo>/`，粘到班级作业网站的对应批次。
4. 同一批附件里再放 PDF 与 PPTX。

## 八、踩过的坑（省半天）

1. **Edge 截帧"成功但文件没变"**：URL 里的 `D:` 必须 `urllib.parse.quote(url, safe="/:")`；临时 profile 不能在浏览器写完前删除；用轮询等文件出现（≤15s）+ 重试 3 次。
2. **本机没有 LibreOffice 时**，PDF 只能走 Edge 打印，PPTX 只能走 python-pptx 或 COM，别去搜 `soffice`。
3. **字体缺失**：Windows 无思源字体时，标题降级宋体、正文降级微软雅黑，字距要相应下调 10–20%，否则字间会散。
4. **径向遮罩**：用 numpy 烘焙时注意 `np.repeat(a, h, axis=0)[...,None]`，维度写错会把整图 alpha 拉满变全黑。