#### 预编译安装：https://juejin.im/post/6844903893508292615 <br/>
1. ![](https://nginx.org/en/download.html)下载nginx的tar包<br/>
2. 配置：./configure --prefix=/home/baseuser/nginx --with-http_ssl_module --with-pcre=../pcre-8.43 --with-zlib=../zlib-1.2.11 <br/>
    2.1 下载pcre:  wget https://ftp.pcre.org/pub/pcre/pcre-8.43.tar.gz <br/>
    2.2 下载zlib gzip压缩模块: wget http://nginx.org/download/nginx-1.17.1.tar.gz <br/>
       -->分别进行解压 <br/>
3.  make <br/>
4.  进入/home/baseuser/nginx/sbin目录，执行nginx -v <br/>
#### 设置简单的代理服务器
1. 语法：proxy_pass URL;
    ```
    location /name/ {
           proxy_pass http://127.0.0.1/remote/;
       }
    ```
2. 修改配置文件后重新加载: nginx -s reload <br/>

#### 遇到的问题
1. session失效<br/>
   1.1 尝试的解决方案（待解决） <br/>
    (1) 语法 proxy_cookie_path path replacement; <br/>
    (2) 语法 proxy_set_header field value; <br/>
    