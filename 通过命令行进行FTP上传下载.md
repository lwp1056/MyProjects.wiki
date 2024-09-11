1、 在命令行连接FTP服务器：ftp ftp服务器url
在这里插入图片描述


2、从FTP服务器下载文件：mget 下载的文件名（ftp）
Transfer complete表示下载完成。
在这里插入图片描述

注：eqpInfos.pdf文件必须在ftp服务器当前目录（dir命令可以查）
在这里插入图片描述

eqpInfos.pdf会下载到本地的当前目录（lcd命令可查）
在这里插入图片描述

lcd 查看当前本地目录；
dir 查看ftp服务器的目录；

3、把本地文件上传到FTP服务器：put 本地上传文件的全路径
在这里插入图片描述

4、课时延伸：命令行ftp 操作命令大全
help ----查看命令说明
pwd ----列出当前FTP远端主机目录
status ---- 显示当前FTP的状态
dir ----列出当前远端主机目录中的文件
lcd ----改变当前本地主机的工作目录,如果缺省,就转到当前用户的HOME目录
delete ----删除远端主机中的文件
mdelete [remote-files] -----删除一批文件
rmdir directory-name -----删除远端主机中的目录
mput local-files -----将本地主机中一批文件传送至远端主机
mget [remote-files] -----从远端主机接收一批文件至本地主机
put local-files —将本地一个文件传送至远端主机中
get [remote-files] -----从远端主机接收一文件至本地主机
user user-name [password] [account] -----重新以别的用户名登录远端主机
