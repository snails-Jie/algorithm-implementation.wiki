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
4. 查看内存使用情况：free -m<br/>
  4.1 单位 -m:兆<br/>

### java Cpu飙升
1. top 命令查看CPU、内存等使用情况
2. 定位问题线程：ps -mp pid -o THREAD,tid,time(pid:指定问题进程)<br/>
  2.1 查看top命令查看什么线程占用了CPU：top -p 1234(PID) -H <br/>
  2.2 通过jstack查看高占用CPU的是什么线程
3. 查看问题线程堆栈 <br/>
  3.1 将线程id转换为16进制：printf "%x\n" 6766（6766为线程）<br/>
  3.2 jstack查看线程堆栈信息: jstack pid |grep tid <br/>
#### GC问题排查
1. 垃圾回收堆的行为统计：jstat -gc pid （查询命令参数解释）
2. jstack 和 jmap 分析进程堆栈和内存状况<br/>
   2.1 生成堆dump文件：jmap -dump:format=b,file=dump.bin 6764 <br/>
    （1）dump:live,format:live表示在生命周期内的内存对象<br/>
    （2）dump文件一般很大，查看内存最多的类型：jmap -histo 12309 > heap.log <br/>   
   2.2 生成堆栈信息：jstack -l 6764 >> jstack.out <br/>
   2.3 对文件添加权限：chmod 777 xxx <br/>
#### jvisualVM分析
1. 分析dump文件<br/>
 1.1 点击文件 -> 装入，文件类型选择堆 <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;--> 可以看到dump文件当时的堆信息<br/>
 1.2 对堆内对象进行分析：OQL
 1.3 堆查看内存不足：Java_home/lib/visualvm/etc/visualvm.conf文件中visualvm_default_options="-J-client -J-Xms24 -J-Xmx256m"<br/>
 &nbsp;&nbsp; -->把256调大，然后重启jvisualVM即可 <br/>
 
#### Linux中java -version改不了的问题
1. 首先查看/etc/profile中的路径等等有没有问题
   
2. 用which java 和which javac查看jdk所在<br/>
  ![](https://img-blog.csdn.net/20180225182927813?watermark/2/text/aHR0cDovL2Jsb2cuY3Nkbi5uZXQvWXphcnJL/font/5a6L5L2T/fontsize/400/fill/I0JBQkFCMA==/dissolve/70)
3. 进入文件夹:/usr/java/jdk1.6.0_45/bin
  ![](https://img-blog.csdn.net/20180225183114835?watermark/2/text/aHR0cDovL2Jsb2cuY3Nkbi5uZXQvWXphcnJL/font/5a6L5L2T/fontsize/400/fill/I0JBQkFCMA==/dissolve/70)
4. 如果软连接链接的地方不是所需jdk的目录，那就rm -rf java 和rm -rf javac然后重新链接<br/>
    4.1 ln -s $JAVA_HOME/bin/javac /usr/bin/javac <br/>
    4.2 ln -s $JAVA_HOME/bin/java /usr/bin/java <br/>
5. java -version权限不足时<br/>
    5.1 sudo chmod a+x /usr/bin/java <br/>
    5.2 sudo chmod a+x /usr/bin/javac <br/>

  