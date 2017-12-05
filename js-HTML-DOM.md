**1.HTML DOM （文档对象模型）**

当网页被加载时，浏览器会创建页面的文档对象模型（Document Object Model）。

HTML DOM 模型被构造为对象的树。

![](http://www.w3school.com.cn/i/ct_htmltree.gif)


**2. DOM - 改变 HTML**

修改 HTML 内容的最简单的方法时使用 innerHTML 属性。
如需改变 HTML 元素的内容，请使用这个语法：
`document.getElementById(id).innerHTML=NEW HTML`

例如：
```
<html>
<head>This is a test</head>
<body>
<p id='aa'> test </p>
<script>document.getElementById('aa').innerHTML='这里替换test输出新文本‘</script>
</body>
</html>
```

或者：
```
<html>
<body>
<h1 id='b'>Old header</h1>
<script>
var element=document.getElementById('b')
element.innerHTM= New header
</script>
</body>
</html>
```

如需改变 HTML 元素的属性，请使用这个语法：
`document.getElementById(id).attribute=new value`

例如：
```
<html>
<body>
<img id='a' src='smile.gif'>
<script>document.getElementById('a').attribute=cry.jpg</script>
<p>原始图片是smile.gif 后来转换成cry.jpg</p>
</body>
</html>
```

**3.改变 html样式（css）:**

如需改变 HTML 元素的样式，请使用这个语法：`document.getElementById(id).style.property=new style`

例如:
```
<p id='a'>Hello World</p>
<script>document.getElementById('a').style.color='blue'</script>
```

**4.事件**

