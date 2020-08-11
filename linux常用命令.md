1. 查找某个文件的位置：find / -name tnsnames.ora
2. netstat 查看端口占用语法格式：netstat -tunlp | grep 端口号 <br/>
  2.1 -t (tcp) 仅显示tcp相关选项<br/>
  2.2 -u (udp)仅显示udp相关选项<br/>
  2.3 -n 拒绝显示别名，能显示数字的全部转化为数字<br/>
  2.4 -l 仅列出在Listen(监听)的服务状态<br/>
  2.5 -p 显示建立相关链接的程序名
3. 查看磁盘的使用情况：df -h <br/>
  3.1 查看哪个目录占用空间大：du -s /* | sort -nr <br/>
  3.2 那个目录占用多 再通过:du -s /root/* | sort -nr 一层层排查 <br/>
  3.3 清空文件内容：echo "" > filename <br/>
  3.4 删除文件夹：rm -rf /var/access  删除文件：rm -r /var/access/xx.log <br/>