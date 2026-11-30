# 基本内容
## 登录
- 通过官网下载，同步会下载GitBash
- 在gitbash面板用（$ git config --global user.name "NAME"）等语句提交署名，后续上传文件时会出现是否关联GitHub上传文件的提示板
## 基本流程
- git clone：克隆仓库到本地，建立gitbash面板和GitHub仓库之间的联系便于后续文件推送
- cd：后面加具体仓库或文件夹名称，切换目录，进入或者退出某个目录或文件夹
- echo：输出文字内容(echo加文字内容加大于号加文件名称就能把文字写到文件里面)
- git add：将改动的文件暂存
- git commit -m：在本地保存提交这个文件
- git push：把文件推送到GitHub仓库中（这一步会出现二者的请求关联界面，推送成功就会在gitbash面板提示并且可以在仓库中看到这个文件）
## 什么是Git
Linus自己用C语言写的一个分布式版本控制系统（分布式没有中央服务器，参与的每台主机都有一个完整的版本库，不需要联网操作，并且因此可以实现多设备共同改动文件后期合并，提高效率），本质是系统不是语言也不是app，下载时会同时下载一个GitBash，gitbash可以进行编码操作且可以远程传送到GitHub仓库，这个是命令行终端，只拥有一个黑色界面框，但是可以添加到桌面。

# hello.md推送流程
- 克隆仓库（用clone这个，后面加仓库地址）
- 进入仓库文件（用cd加文件或仓库名称Tasks，表示进入这个文件）
- 把内容放入文件中（echo "#Hello Andrew-725" >hello.md）
- 暂存文件（用add把文件暂存到本地）
- 提交文件到本地（git commit -m"新增hello.md文档"）
- 推送文件到Tasks仓库（git push）
- 关联认证（自动出现面板要求认证关联，输入GitHub账号密码后关联成功）
- 推送成功，文件出现在GitHub仓库中

# 后期更改增添的内容
## GitHub靠什么校验推送权限
- HTTPS+Token：在GitHub生成一串带权限范围的令牌，推送时当密码用
- SSH密钥：本地生成一对密钥，私钥自己保管，公钥填到GitHub账户里。推送时GitHub用公钥验证个人私钥
## 怎么区分暂存区和工作区
工作区：看得见的文件夹、文件，可以改写新建或者删除代码
暂存区：git add把工作区完成待提交的文件放在这里，git commit把暂存区的内容打包生成一个新commit并放进本地版本库
版本库：存放commit、分支。
git status可以帮忙查看哪些在暂存区，哪些在工作区
## 不属于git的命令
- cd（切换目录），echo（输出文字），ls（列出当前文件夹文件），cat（查看文件全部内容），touch（创建空文件），mkdir（新建文件夹），cp（复制文件），mv（移动或重命名），rm（删除文件），find（按名字搜索文件），grep（在文件里搜索匹配文本），man（查看命令帮助文档）
- 带有git前缀的才是git命令
## 除了Git Bash外，还有哪些终端或shell
- shell是解释器，接收敲的命令；终端模拟器是窗口程序，用来跑shell
- cmd.exe，PowerShell,Windows终端,WSL,Terminal等等

