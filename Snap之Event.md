```javascript
var elproto = Element.prototype,
events = [
    "click", "dblclick", "mousedown", "mousemove", "mouseout",
    "mouseover", "mouseup", "touchstart", "touchmove", "touchend",
    "touchcancel"
],
touchMap = {
    mousedown: "touchstart",
    mousemove: "touchmove",
    mouseup: "touchend"
},

addEvent = function (obj, type, fn, element) {
    console.info(element.node === obj) // true
    // 这里的obj一般为element.node，也就是element.node.addEventListener
    // obj也有可能是document
    
    var realName = supportsTouch && touchMap[type] ? touchMap[type] : type,
        f = function (e) {
            var scrollY = getScroll("y", element),
                scrollX = getScroll("x", element);
            if (supportsTouch && touchMap[has](type)) {
                for (var i = 0, ii = e.targetTouches && e.targetTouches.length; i < ii; i++) {
                    if (e.targetTouches[i].target == obj || obj.contains(e.targetTouches[i].target)) {
                        var olde = e;
                        e = e.targetTouches[i];
                        e.originalEvent = olde;
                        e.preventDefault = preventTouch;
                        e.stopPropagation = stopTouch;
                        break;
                    }
                }
            }
            var x = e.clientX + scrollX,
                y = e.clientY + scrollY;
            return fn.call(element, e, x, y);
        };

    // 真正绑定事件的是element.node，而非element。可以在chrome开发者工具
    // 查看元素所绑定的事件
    if (type !== realName) {
        obj.addEventListener(type, f, false);
    }

    obj.addEventListener(realName, f, false);

    // let unbind = addEvent(...)
    // unbind() 如果执行的话，直接调下面函数内容
    return function () {
        // 清除绑定的事件
        if (type !== realName) {
            obj.removeEventListener(type, f, false);
        }

        obj.removeEventListener(realName, f, false);
        return true;
    };
}

for (var i = events.length; i--;) {
    (function (eventName) {
        Snap[eventName] = elproto[eventName] = function (fn, scope) {
            // 如果fn是函数就进行事件绑定，如：Element.click(() => alert('click'))
            if (Snap.is(fn, "function")) {
                // Element.events = []
                this.events = this.events || [];
                
                // unbind:addEvent为this.node绑定事件
                this.events.push({
                    name: eventName,
                    f: fn,
                    unbind: addEvent(this.node || document, eventName, fn, scope || this)
                });
            } else {
                // 如果 fn未定义，或不是函数，就直接取出Element.events[]数组，执行其中的f方法
                
                // 如：Element.click()
                for (var i = 0, ii = this.events.length; i < ii; i++) if (this.events[i].name == eventName) {
                    try {
                        this.events[i].f.call(this);
                    } catch (e) {}
                }
            }
            return this;
        };
        
        // 添加un bind事件
        Snap["un" + eventName] =
        elproto["un" + eventName] = function (fn) {
            // 从events数组中删除该事件
            var events = this.events || [],
                l = events.length;
            while (l--) if (events[l].name == eventName &&
                           (events[l].f == fn || !fn)) {
                events[l].unbind(); // 同时对真的Element.node进行事件删除
                events.splice(l, 1);
                !events.length && delete this.events;
                return this;
            }
            return this;
        };
    })(events[i]);
}
```

示例：

```javascript
let svg = Snap("#svg");
let c = svg.paper.circle(50, 50, 40).attr({
    fill: "#f00"
}).click(function() {
    this.animate({
        fill: "#00f"
    }, 1000);
});
console.dir(c)

// c.click()
// c.node.click() 会报错
c.node.dispatchEvent(new Event('click')) // 成功

c.unclick() // 清除click事件
```

输出:

```javascript
Element:{
    anims: {},
    events: [{name: "click", f: ƒ, unbind: ƒ}],
    id: "circleSjxy35tcy1",
    node: circle,
    paper: Element, 
    type: "circle"    
}
```

为Element.node绑定的click事件，会放到Element.events[]数组中进行事件记录。
其作用是，如果执行c.click()，则会取出Element.events[]数组中取出name为click的对象，然后执行其中的f()方法，进行事件调用。

注意：执行c.click()是直接进行了函数调用，而非c.node.addEventListener后，执行c.node.click()会报错，这是因为：

```javascript
let div = document.getElementById('div')

div.addEventListener('click',function(){
  alert('click')
})

div.click() // 执行成功
div.dispatchEvent(new Event('click')); // 执行成功
```

我们对html元素绑定事件，可以直接执行div.click()，然而svg元素不行

```javascript
// <svg id="svg" width="2000" height="1000"><desc>Created with Snap</desc><defs></defs><circle id="circle" cx="50" cy="50" r="40" fill="#ff0000" style=""></circle></svg>

let circle = document.getElementById('circle')

circle.addEventListener('click',function(){
  alert('click')
})

circle.click() // 会报错

circle.dispatchEvent(new Event('click')) // 替代
```