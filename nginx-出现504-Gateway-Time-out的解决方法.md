# nginx配置

nginx.conf中，设置以下几个参数，增加超时时间

fastcgi_connect_timeout 
fastcgi连接超时时间，默认60秒

fastcgi_send_timeout 
nginx 进程向 fastcgi 进程发送请求过程的超时时间，默认值60秒

fastcgi_read_timeout 
fastcgi 进程向 nginx 进程发送输出过程的超时时间，默认值60秒 

### 解决方案
```
fastcgi_connect_timeout 600;     # 连接超时
fastcgi_send_timeout 600;       #写超时
fastcgi_read_timeout 600;        #读取超时
```

# php配置

### php.ini
max_execution_time 
php脚本最大执行时间 
  
### php-fpm
request_terminate_timeout 
设置单个请求的超时时间

### 程序  
php程序中可加入set_time_limit(seconds)设置最长执行时间

