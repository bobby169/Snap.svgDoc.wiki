[TOC]

## 动画基础

### 示例：收缩矩形

http://oreillymedia.github.io/svg-essentials-examples/ch12/simple_animation.html

```html
<rect x="10" y="10" width="200" height="20" stroke="black" fill="none">
  <animate id="animation"
    attributeName="width"
    attributeType="XML"
    from="200" to="20"
    begin="0s" dur="5s"
    fill="freeze" />
</rect>
```

`<animate>` 元素指定了下列信息。
- `attributeName`，动画中应该持续改变的值;在这里就是 width。
- `attributeType`。`width` 属 性 是 一 个 `XML` 属 性。 另 一 个 常 用 的 `attributeType` 值 是 `CSS`，表示我们想要改变的属性是一个 `CSS` 属性。如果忽略这一属性，它的默认值是 `auto`;它首先会搜索 `CSS` 属性，然后才是 `XML` 属性。
- 属性的起始(`from`)和结束(`to`)值。在这个例子中，起始值是 200，结束值是 20。`from` 值是可选的;如果不指定，则会使用父元素的值。此外，还有一个 `by` 属性，可以代替 `to`，它是一个从 `from`值开始的偏移量;动画结束时属性的值为结束值。
- 动画的开始时间和持续时间。在这个例子中，时间以秒为单位，通过在数字后面使用 `s` 指定。
- 动画结束时做什么。在这个例子中，持续 5 秒之后，属性会“冻结”(`freeze`)为 `to` 值。也就是 SMIL fill 属性，它会告诉动画引擎如何填补剩下的时间。不要把它跟 `SVG` 的 `fill` 属性混淆了，该属性用于告诉 SVG 如何描绘对象。如果我们移除这一行，会使用 默认值(remove)，5 秒的动画完成之后 width 属性会返回它的原始值 200。

### 示例：单个对象上的多重动画

http://oreillymedia.github.io/svg-essentials-examples/ch12/multiple_animation.html

```html
<svg width="275" height="275">
  <rect x="10" y="10" width="20" height="20"
    style="stroke: black; fill: green; style: fill-opacity: 0.25;">
  <animate attributeName="width" attributeType="XML"
    from="20" to="200" begin="0s" dur="8s" fill="freeze"/>
  <animate attributeName="height" attributeType="XML"
    from="20" to="150" begin="0s" dur="8s" fill="freeze"/>
  <animate attributeName="fill-opacity" attributeType="CSS"
    from="0.25" to="1" begin="0s" dur="3s" fill="freeze"/>
  <animate attributeName="fill-opacity" attributeType="CSS"
    from="1" to="0.25" begin="3s" dur="3s" fill="freeze"/>
</rect>
</svg
```

上面示例更复杂一些。它从一个 20 乘 20 的绿色方块开始，将在 8 秒的时间里增长为 250 乘 200。前 3 秒，绿色的透明度会增加，接下来 3 秒会减小。注意 fill-opacity 是使用 attributeType="CSS" 的，因为它设置在 style 属性中。

### 示例：多个对象的简单动画

http://oreillymedia.github.io/svg-essentials-examples/ch12/multiple_animation2.html

```html
<svg width="200" height="200">
  <rect x="10" y="10" width="20" height="20"
    style="stroke: black; fill: #cfc;">
    <animate attributeName="width" attributeType="XML"
      begin="0s" dur="8s" from="20" to="120" fill="freeze"/>
    <animate attributeName="height" attributeType="XML"
      begin="0s" dur="8s" from="20" to="120" fill="freeze"/>
  </rect>

  <circle cx="70" cy="70" r="20"
    style="fill: #ccf; stroke: black;">
    <animate attributeName="r" attributeType="XML"
      begin="2s" dur="4s" from="20" to="50" fill="freeze"/>
  </circle>
</svg>
```

上面示例是：一个正方形和圆形动画。正方形尺寸会在 8 秒的时间里 从 20 乘 20 扩大到 120 乘 120。动画开始 2 秒之后，圆形的半径在 4 秒的时间里从 20 扩大 到 50

## 动画时间详解

SVG 动画用到的动画时钟在 SVG 加载完成时开始启动计时，当用户离开页面时停止计时。 我们可以以下列任意一种方式指定特定动画的开始和持续时间为一个数值。

- 时、分、秒形式(1:20:23)的完整时间值。
- 分、秒形式(02:15)的局部时间值。
- 以 h(时)、min(分)、s(秒)或者 ms(毫秒)缩写结尾的时间值，比如 dur="3.5s"
begin="1min"。不可以在值和单位之间插入任何空白。 

如果不指定单位，默认为秒。

## 同步动画

我们可以绑定动画的开始时间为另一个动画的开始或者结束，而不是在文档加载时定义每个动画的开始时间。

### 示例：同步动画

```html
<svg width="200" height="200">
    <circle cx="60" cy="60" r="30" style="fill: #f9f; stroke: gray;"> 
        <animate id="c1" attributeName="r" attributeType="XML"
begin="0s" dur="4s" from="30" to="10" fill="freeze"/> 
    </circle>
    <circle cx="120" cy="60" r="10" style="fill: #9f9; stroke: gray;">
        <animate attributeName="r" attributeType="XML"
begin="c1.end" dur="4s" from="10" to="30" fill="freeze"/> 
    </circle>
</svg>
```

### 示例：带有偏移量的同步动画
http://oreillymedia.github.io/svg-essentials-examples/ch12/sync_with_offset.html

```html
<svg width="200" height="200">
  <circle cx="60" cy="60" r="30" style="fill: #f9f; stroke: gray;">
    <animate id="c1" attributeName="r" attributeType="XML"
      begin="0s" dur="4s" from="30" to="10" fill="freeze"/>
  </circle>

  <circle cx="120" cy="60" r="10" style="fill: #9f9; stroke: gray;">
    <animate attributeName="r" attributeType="XML"
      begin="c1.begin+1.25s" dur="4s" from="10" to="30" fill="freeze"/>
  </circle>
</svg>
```

下面这个动画会在页面载入 6 秒之后开始。它会持续 12 秒或者直到名为 otherAnim 的动画结束，这取决于是动画先结束还是 12 秒先到:

```html
<animate attributeName="width" attributeType="XML" begin="6s" dur="12s" end="otherAnim.end" from="10" to="100" fill="freeze"/>
```

当然，我们也可以设置 end 的值为一个指定的时间；这可以用于在中途拦截动画，这样我 们就可以看看是否一切都在正确的位置。下面这个动画在 5 秒时开始，并且应该持续 10 秒，但是会在文档载入后 9 秒(动画开始 4 秒后)暂停。这 个动画会停止在 40% 处，因此宽度会冻结在 140(从 100 到 200 的 40% 的距离)。

```html
<animate attributeName="width" attributeType="XML" begin="5s" dur="10s" end="9s" from="100" to="200" fill="freeze"/>
```

## 重复动作

到目前为止，动画都只发生一次；`fill` 被设置为 `freeze` 使动画保持在最后阶段。如果想
要对象返回到动画起始状态，忽略这个属性即可(等价于设置 `fill` 为默认值 `remove`)。

 - `repeatCount` 设置一个整型值，告诉引擎我们想要将指定的动画重复多少次。
 - `repeatDur`，设置一个值，告诉引擎重复应该 持续多长时间。
 
### 示例：重复动画
http://oreillymedia.github.io/svg-essentials-examples/ch12/repeated_action.html

```html
<svg width="350" height="120">
  <circle cx="60" cy="60" r="30" style="fill: none; stroke: red;">
    <animate attributeName="cx" attributeType="XML"
      begin="0s" dur="5s" repeatCount="2"
      from="60" to="260" fill="freeze"/>
  </circle>

  <circle cx="260" cy="90" r="30" style="fill: #ccf; stroke: black;">
    <animate attributeName="cx" attributeType="XML"
      begin="0s" dur="5s" repeatDur="8s"
      from="260" to="60" fill="freeze"/>
  </circle>
</svg>
```

## `<animateMotion>`元素

如果想要对直线运动使用 `<animateMotion>`，简单地设置 `from` 和 `to` 属性，然后给每个属 性分配一对 (x, y) 坐标即可。这个坐标用于指定要移动形状的坐标系统中 (0,0) 点的位置， 类似于translate(x, y)的工作原理。

### 示例：线性路径动画

http://oreillymedia.github.io/svg-essentials-examples/ch12/linear_animateMotion.html

```html
<svg width="120" height="100" viewBox="0 0 120 100">
<g>
  <rect x="0" y="0" width="30" height="30" style="fill: #ccc;"/>
  <circle cx="30" cy="30" r="15" style="fill: #cfc; stroke: green;"/>
  <animateMotion from="0,0" to="60,30" dur="4s" fill="freeze"/>
</g>
```

### 示例：沿复杂的路径运动

http://oreillymedia.github.io/svg-essentials-examples/ch12/complex_animate_motion.html

```html
<svg width="250" height="250">
    <!-- show the path along which the triangle will move -->
    <path d="M50,125 C 100,25 150,225, 200, 125"
      style="fill: none; stroke: blue;"/>
    
    <!-- Triangle to be moved along the motion path.
       It is defined with an upright orientation with the base of
       the triangle centered horizontally just above the origin. -->
    <path d="M-10,-3 L10,-3 L0,-25z" style="fill: yellow; stroke: red;">
      <animateMotion
        path="M50,125 C 100,25 150,225, 200, 125"
        dur="6s" fill="freeze"/>
    </path>
</svg>
```

### 示例：自动旋转的复杂路径动画

http://oreillymedia.github.io/svg-essentials-examples/ch12/animate_motion_rotate.html

```html
<svg width="250" height="250">
<!-- show the path along which the triangle will move -->
<path d="M50,125 C 100,25 150,225, 200, 125"
  style="fill: none; stroke: blue;"/>

<!-- Triangle to be moved along the motion path.
   It is defined with an upright orientation with the base of
   the triangle centered horizontally just above the origin. -->
<path d="M-10,-3 L10,-3 L0,-25z" style="fill: yellow; stroke: red;" >
  <animateMotion
    path="M50,125 C 100,25 150,225, 200, 125"
    rotate="auto"
    dur="6s" fill="freeze"/>
</path>
</svg>
```

如果希望对象倾斜以使其 x 轴始终平行于路径的方向，只要给 `<animateMotion>` 元素添加 一个值为 `auto` 的 `rotate` 属性就行了

当我们不使用 `rotate` 属性时，其默认值为 0，此时对象就像一个沿着路径浮动
的热气球。如果设置 `rotate` 为 `auto`，对象就像坐过山车一样，沿着路行向上或向下倾斜。 我们也可以设置 `roate` 为一个数值，这会使对象在动画中旋转。因此，如果希望无论路径是什么方向，对象都旋转 45 度，就使用 rotate="45"

### 示例：使用<mpath>定义沿着复杂路径运动的动画

```html
<svg width="250" height="250">
  <path id="cubicCurve" d="M50,125 C 100,25 150,225, 200, 125" style="fill: none; stroke: blue;"/>
  <path d="M-10,-3 L10,-3 L0,-25z" style="fill: yellow; stroke: red;" >
    <animateMotion rotate="auto" dur="6s" fill="freeze">
      <mpath xlink:href="#cubicCurve"/>
    </animateMotion>
  </path>
</svg>
```
