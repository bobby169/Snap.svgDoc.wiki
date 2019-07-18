[TOC]

## `<text>`元素基本属性

### 示例：文本的位置和轮廓

```html
<svg id="svg" width="1000" height="1000" viewBox="0 0 1000 1000">
  <!-- 参考线 -->
  <path d="M 20 10, 20 120 M 10 30 100 30 M 10 70 100 70
M 10 110 100 110" style="stroke: gray;"/>
  <text x="20" y="30">Simplest Text</text>
  <text x="20" y="70" style="stroke: black;">Outlined/filled</text>
  <text x="20" y="110" style="stroke: black; stroke-width: 0.5;fill: none;">Outlined only</text>
</svg>
```

### 示例：文本样式

```html
<g style="font-size: 18pt">
    <text x="20" y="20" style="font-weight:bold;">bold</text>
    <text x="120" y="20" style="font-style:italic;">italic</text>
    <text x="20" y="60" style="text-decoration:underline;">under</text>
    <text x="120" y="60" style="text-decoration:overline;">over</text>
    <text x="200" y="60" style="text-decoration:line-through;">through</text>
    <text x="20" y="90" style="word-spacing: 10pt;">more word space</text>
    <text x="20" y="120" style="word-spacing: -3pt;">less word space</text>
    <text x="20" y="150" style="letter-spacing: 5pt;">wide letter space</text>
    <text x="20" y="180" style="letter-spacing: -2pt;">narrow letter space</text>
</g>
```

## 文本对齐

`<text>` 元素让你指定了起始点，但是你并不能事先知道它的终点。这使得让文本居中对齐或者右对齐变得很困难。我们可以使用 `text-anchor` 属性来指定文本坐标生效的位置，它的值可以是 `start`、`middle` 或者 `end`。如果文字是从左向右书写的，这三个值分别表示左对 齐、居中对齐和右对齐。

http://oreillymedia.github.io/svg-essentials-examples/ch09/text_alignment.html

```html
<svg width="250" height="60" viewBox="0 0 250 60"
  xmlns:xlink="http://www.w3.org/1999/xlink">
    <g style="font-size: 14pt;">
        <path d="M 100 10 100 100" style="stroke: gray; fill: none;"/> 
        <text x="100" y="30" style="text-anchor: start">Start</text>
        <text x="100" y="60" style="text-anchor: middle">Middle</text>
        <text x="100" y="90" style="text-anchor: end">End</text>
    </g>
</svg>
```

## `<tspan>`元素

```html
<text x="10" y="30" style="font-size:12pt;">
    Switch among
    <tspan style="font-style:italic">italic</tspan>, normal, and <tspan style="font-weight:bold">bold</tspan> text.
</text>
```

### 示例：使用 `dy` 改变文本的垂直位置

```html
<text x="10" y="30" style="font-size:12pt;"> F <tspan dy="4">a</tspan>
    <tspan dy="8">l</tspan>
    <tspan dy="12">l</tspan>
</text>
```

### 示例：使用 `<tspan>` 进行绝对定位

如果你想使用绝对位置来设定偏移量，而不是相对元素本身的偏移量来设置，要使用 `x` 和 `y` 属性。在处理多行文本时使用这两个属性很方便。SVG 不会处 理换行符，不会自动断行，所以你需要手动为每一行设置 `x` 属性值，并使用 `y` 或者 `dy` 来垂直定位。你应该始终在 `<text>` 元素中使用 `<tspan>`，以便将相关联的行进行分组，这样不仅可以将它们作为一个单位一起选中，也会使文档更加结构化。

```html
<text x="10" y="30" style="font-size:12pt;"> They dined on mince, and slices of quince, <tspan x="20" y="50">Which they ate with a
runcible spoon;</tspan>
<tspan x="10" y="70">And hand in hand, on the edge
of the sand,</tspan>
<tspan x="20" dy="20">They danced by the light of the moon.</tspan>
</text>
```

### 示例：在 `<tspan>` 中为 dx、dy、rotate 设置多个值

```html
  <text x="30" y="30" style="font-size:14px">It's
    <tspan dx="0 4 -3 5 -4 6" dy="0 -3 7 3 -2 -8" rotate="5 10 -5 -20 0 15">shaken</tspan>, not stirred.</text>
```