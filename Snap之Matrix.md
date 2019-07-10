# Martix

```javascript
function Matrix(a, b, c, d, e, f) {
    if (b == null && objectToString.call(a) == "[object SVGMatrix]") {
        this.a = a.a;
        this.b = a.b;
        this.c = a.c;
        this.d = a.d;
        this.e = a.e;
        this.f = a.f;
        return;
    }
    if (a != null) {
        this.a = +a;
        this.b = +b;
        this.c = +c;
        this.d = +d;
        this.e = +e;
        this.f = +f;
    } else {
        this.a = 1;
        this.b = 0;
        this.c = 0;
        this.d = 1;
        this.e = 0;
        this.f = 0;
    }
}
```

## Matrix.add(…)

> Adds the given matrix to existing one

```javascript
matrixproto.add = function (a, b, c, d, e, f) {
    if (a && a instanceof Matrix) {
        return this.add(a.a, a.b, a.c, a.d, a.e, a.f);
    }
    var aNew = a * this.a + b * this.c,
        bNew = a * this.b + b * this.d;
    this.e += e * this.a + f * this.c;
    this.f += e * this.b + f * this.d;
    this.c = c * this.a + d * this.c;
    this.d = c * this.b + d * this.d;

    this.a = aNew;
    this.b = bNew;
    return this;
};
```

相当于createjs中`Matrix2D.prepend`方法。

示例：

```javascript
let svg = Snap("#svg");
let c = svg.paper.circle(50, 50, 40);
let m1 = new Snap.Matrix(1,0,0,1,20,20);
c.transform(m1.toTransformString());

if (document.addEventListener) {
    document.querySelector("#button").addEventListener("click", function() {
        m1.add(1,0,0,1,-20,-20);
        c.transform(m1.toTransformString());
    });
}
```

## Matrix.translate(x, y)
- x (number) horizontal offset distance
- y (number) vertical offset distance

> Translate the matrix

```javascript
matrixproto.translate = function (x, y) {
    this.e += x * this.a + y * this.c;
    this.f += x * this.b + y * this.d;
    return this;
};
```

等同于createjs中`Matrix2D.translate`方法

```javascript
let svg = Snap("#svg");
let c = svg.paper.rect(20, 20, 60, 60, 10).attr({
    fill: "#f00"
});

document.getElementById("button").onclick = function() {
    let m = new Snap.Matrix();
    m.translate(10, 10);
    c.transform(m);
};
```