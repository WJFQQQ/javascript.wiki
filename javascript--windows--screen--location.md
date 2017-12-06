**1.windows**

所有浏览器都支持 window 对象。它表示浏览器窗口。
所有 JavaScript 全局对象、函数以及变量均自动成为 window 对象的成员。
全局变量是 window 对象的属性。
全局函数是 window 对象的方法。
甚至 HTML DOM 的 document 也是 window 对象的属性之一：

`windows.document.getElementById('header')`

有三种方法能够确定浏览器窗口的尺寸（浏览器的视口，不包括工具栏和滚动条）:

```
var x=window.innerHeight - 浏览器窗口的内部高度
var y=window.innerWidth - 浏览器窗口的内部宽度
```
**例如：**
```
<html>
<body>
<p id='demo'><p>
<script>
var h=window.innerHeigth
var w=window.innerwidth
x=document.getElemenntById('demo').innnerHTML='"浏览器的内部窗口宽度：" + w + "，高度：" + h + "。"'
</script>
</body>
</html>
```

**2.screen**

```
screen.availWidth - 可用的屏幕宽度
screen.availHeight - 可用的屏幕高度
```
例如：
```
<script>document.wirte('可用宽度'+screen.availWidth)</script>
```