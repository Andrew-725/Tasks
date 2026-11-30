# 关于CSS
## 基本知识
- 本质：一种用来为结构化文档添加样式（包括字体类型、字体大小、间距、颜色等等）的计算机语言
- 文件拓展名为.css
- css规则由两个部分组成：选择器和一条或多条声明。（h1   {color：red；font-size：12px；}）每条声明后面都要加上；
- css的注释：以/*开始，以*/结束。注释部分不会被浏览器显示出来
## 编辑器
- 包括VS Code，Trae等
- 以VS Code为例：在该软件中下载Live Server和HTML CSS Support，前者实现实时预览后者增强CSS智能提醒；电脑端建立文件夹并在VS Code中打开这个文件夹；在左侧资源管理器文件夹处右键新建文件（可以建index.html用来编译主要内容，style.css用于调整渲染样式，在前者加一行link连接css文件，再回到index.html文件；也可以直接在index文件中更改）；在编译空白处右键选择“Open with LiveServer”
## 其他
- id选择器：在HTML可视界面表示为<p id="ad">Hello World!</p>   文本内容还是hello world，id取名为ad（这个可以选择不同的名称但是不能以数字开头)；在css部分为#ad  {color：red；}   css中的id选择器用#定义（其实还是对文本内容样式更改，只不过借助选择器会更加简便）
- class选择器：class可以让所有拥有该类别的都表示出该样式。
  eg：在HTML中表示为<h1 class="center">文本内容一</h1>   <p class="center">文本内容二</p>       在css中为.center{color:red;}（这里的.对应class）  所以其实以上显示出来就是h1和p两个部分都属于center类别，都以红色样式显示（如果在css的.前面加上一个p那就只有p中的center类别遵循样式）
## 实例
<!DOCTYPE html>                        /*表明HTML*/
<html>
<head>
<meta charset="utf-8"> 
<title>菜鸟教程(runoob.com)</title> 
<style>            /*css部分*/
p                   /*表示对特定对象的样式进行设定*/
{                    /*对样式更改的内容用方括号框起来*/
	color:red;
	text-align:center;
} 
</style>
</head>

<body>
<p>Hello World!</p>
<p>这个段落采用CSS样式化。</p>
</body>
</html>
