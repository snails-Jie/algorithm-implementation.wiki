### 快捷键
1. 修改引用：alt + shift + R

### 诊断远程服务器上的应用
1. 安装Alibaba Cloud Toolkit插件 <br/>
2.  添加服务器 <br/>
    2.1 在IntelliJ IDEA顶部菜单栏中选择Tools > Alibaba Cloud > Alibaba Cloud View > Host <br/>
    2.2 在Host页签中单击Add Host <br/>
    ![](http://static-aliyun-doc.oss-cn-hangzhou.aliyuncs.com/assets/img/zh-CN/8971621061/p170845.png)
    2.3 在Add Host对话框填写Host相关信息，然后单击Test Connection来测试是否能成功连接服务器。若成功连接后单击Add<br/>
3.  在目标实例右侧Actions列选择More > Diagnostic <br/>
    ![](http://static-aliyun-doc.oss-cn-hangzhou.aliyuncs.com/assets/img/zh-CN/6641911061/p170681.png)
    3.1 第一次使用Diagnostic Tools诊断时，会自动安装并初始化Arthas。您需要等待约一分钟后即可开始使用<br/>
4.  arthas常见命令使用 <br/>
    4.1 [watch 方法执行数据观测](https://arthas.aliyun.com/doc/watch.html) <br/>
    ```
        watch demo.MathGame primeFactors returnObj
    ```
    4.2 [trace 方法内部调用路径，并输出方法路径上的每个节点上耗时](https://arthas.aliyun.com/doc/trace.html) <br/>
    ```
        trace demo.MathGame run
    ```
