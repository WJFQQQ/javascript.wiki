** 1. JavaScript 中的几乎所有事务都是对象：字符串、数字、数组、日期、函数，等等。**
本例创建名为 "person" 的对象，并为其添加了四个属性：
```
<script>
person= new Object()
person.firstname='wang';
person.lastname='jf';
person.age=56;
person.eyecolor='blue'
document.write(person.firstname+person.lastname+'is'+person.age+'years old')
</script>
```

**访问对象属性的语法：**
objectName.propertyName
```
var message='hello world'
var x=message.length
#输出的x为 message的长度
```

**访问对象的方法**
objectName.methodName()
```
var message='hello world'
var x=message.toUpperCase()
#输出x为 HELLO WORLD
```

**2.  对象的创建方式是用关键字 new 后面跟上实例化的类的名字：**
```
`var oObject = new Object();`
`var oStringObject = new String();`
```

对象废除: 
```
`var oObject = new Object;`
`oObject = null;`
```

**3.对象类型**
一般来说，可以创建并使用的对象有三种：本地对象、内置对象和宿主对象。

A：本地对象
```
{
1.引用类型：引用类型通常叫做类（class），也就是说，遇到引用值，所处理的就是对象。
 var a =new Object()

2.Function 对象（类）:
用 Function 类直接创建函数的语法如下：
`var function_name= new function(arg1,arg2,arg3....,function_body)`
`var SayHi=new function('sname','smessage','alert('hello'+sname+smessage)')`
`其中 function_body为函数主体，arg 为函数参数`

Function 对象的方法:
Function 对象也有与所有对象共享的 valueOf() 方法和 toString() 方法。
这两个方法返回的都是**函数的源代码**，在调试时尤其有用。例如：
`function doAdd(iNum) `
`{`
  `alert(iNum + 10);`
`}`
`document.write(doAdd.toString());`

3.Array 对象:

`new array()`
`new array(size)` size 表示为array中的元素个数
`new array(element0, element1, ..., elementn)`参数 element ..., elementn 是参数列表。

Array 方法：

`**concat()	连接两个或更多的数组，并返回结果。**`
`**join()	        把数组的所有元素放入一个字符串。元素通过指定的分隔符进行分隔。**`
`**pop()	        删除并返回数组的最后一个元素**`
`**push()	        向数组的末尾添加一个或更多元素，并返回新的长度。**`
`**reverse()	颠倒数组中元素的顺序。**`
`**shift()	        删除并返回数组的第一个元素**`
`**slice()	        从某个已有的数组返回选定的元素**`
`**sort()	        对数组的元素进行排序**`
`**splice()	删除元素，并向数组添加新元素。**`
`**toSource()	返回该对象的源代码。**`
`**toString()	把数组转换为字符串，并返回结果。**`
`**toLocaleString()把数组转换为本地数组，并返回结果。**`
`**unshift()	向数组的开头添加一个或更多元素，并返回新的长度。**`
`**valueOf()	返回数组对象的原始值**`

4.String 对象：
`new String(s)`
`参数 s 是要存储在 String 对象中或转换成原始字符串的值`


5.RegExp 对象:
RegExp 对象表示正则表达式，它是对字符串执行模式匹配的强大工具

`new RegExp(pattern, attributes);`
`参数 pattern 是一个字符串，指定了正则表达式的模式或其他正则表达式。`
`参数 attributes 是一个可选的字符串，包含属性 "g"、"i" 和 "m"，分别用于指定全局匹配、区分大小写的匹配和多行匹配。`

更多内容：http://www.w3school.com.cn/jsref/jsref_obj_regexp.asp
}
```

B：内置对象
{
只定义了两个内置对象，即 Global 和 Math （它们也是本地对象，根据定义，每个内置对象都是本地对象）。
}


C：宿主对象
{
所有非本地对象都是宿主对象（host object），即由 ECMAScript 实现的宿主环境提供的对象。
所有 BOM 和 DOM 对象都是宿主对象。
}


**更对对象的信息：http://www.w3school.com.cn/js/pro_js_object_types.asp**


