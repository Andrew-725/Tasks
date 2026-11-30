# 关于JavaScript
## 简介
### JavaScript本质
一种轻量级编程语言，可插入到HTML页面，可由所有浏览器执行（Java是另一种编程语言，更加复杂，二者并不相同）
### 与HTML、css的关联
- HTML定义了网页的内容，是主要框架（比如说在网页中编写一个按钮）
- css描述网页的布局，调整样式（比如规定按钮的大小、位置、颜色等等）
- JavaScript控制网页的行为，实现逻辑推演（比如实现按下按钮后的页面运行）
<button type="button"onclick="alert('欢迎！')">点我！</button>       /*规定该按钮按下后显示欢迎*/
## 用法
- HTML中的JavaScript脚本代码必须位于<script>和</script>之间,浏览器会自行解释并执行这两者间的JavaScript
- 脚本可以放在头部<head>或者可视化<body>部分内，在HTML中可以出现多个脚本
- onclick事件可以调用JavaScript函数，格式为onclick="函数名（）"
- window.alert(); 出现提醒板显示括号内容
- <p id="demo">文本内容</p>
<script>
  document.getElementById("demo")innerHTML=123;          把id选择器部分指示的文本内容换成inner HTML的123
</script>
- innerHTML后面可以接数字、科学计数e、单引号括起来的字符串、运算公式（如5+9）
- var x，y，z；表示引入三个变量xyz
- 运算符和C语言没什么大区别（+、-、*、/、=、==、！=、<、>）
## 运行
- 编辑器：VS Code。新建文件选择语言为JS，文件后缀名为.js，右键新创建的文件，选择在集成终端打开，输入执行命令node
- 浏览器：chrome。chrome浏览器按下F12选择“检查”，开启开发者工具。console窗口可以运行，sources面板选择sinppets可以新建小脚本
## 实例
<!DOCTYPE html>
<html>
<head> 
<meta charset="utf-8"> 
<title>菜鸟教程(runoob.com)</title> 
</head>
<body>

<p id="demo"></p>
<script>
var x, y, z;
x = 5;
y = 6;
z = (x + y) * 10;
document.getElementById("demo").innerHTML = z;
</script>

</body>
</html>
