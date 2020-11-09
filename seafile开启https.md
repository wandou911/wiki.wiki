## seafile开启https

### 获取免费证书

#### 安装Certbot客户端

```
yum install certbot
```

#### 获取证书

> certbot 还有另外一种模式 --standalone ， 这种模式不需要指定网站根目录，他会自动启用服务器的443端口，来验证域名的归属。我们有其他服务（例如nginx）占用了443端口，就必须先停止这些服务，在证书生成完毕后，再启用。

```
service nginx stop
certbot certonly --standalone -d www.yourdomain.com -d yourdomain.com
```

证书生成完毕后，我们可以在 /etc/letsencrypt/live/ 目录下看到对应域名的文件夹，里面存放了指向证书的一些快捷方式。

这时候我们的第一生成证书已经完成了，接下来就是配置我们的web服务器，启用HTTPS。

### 修改 Nginx 配置文件 nginx 配置文件路径 /etc/nginx/conf.d/

假设你已经按照[[在Nginx环境下部署Seafile]]对 nginx 进行了相关设置. 请修改 nginx 配置文件以使用 HTTPS.

```
server {
  listen       80;
  server_name  www.yourdoamin.com; 
  rewrite ^ https://$http_host$request_uri? permanent;    #强制将http重定向到https
}

server {
  listen 443;
  ssl on;
  ssl_certificate /etc/letsencrypt/live/cloud.xiaokeli.info/fullchain.pem;    #fullchain.pem 文件路径
  ssl_certificate_key /etc/letsencrypt/live/cloud.xiaokeli.info/privkey.pem;    #privkey.pem 文件路径
  server_name www.yourdoamin.com;    
  # ......
  fastcgi_param   HTTPS               on;
  fastcgi_param   HTTP_SCHEME         https;
}
```

### 修改系统设置 

登陆系统 进入系统设置页面

修改相关配置以使用 https


因为你想使用 https 而非 http,设置中SERVICE_URL字段的值:

```
SERVICE_URL = https://www.yourdomain.com

FILE_SERVER_ROOT = 'https://www.yourdomain.com/seafhttp'
```

#### 参考链接

1 [Let's Encrypt 使用教程，免费的SSL证书，让你的网站拥抱 HTTPS](https://diamondfsd.com/lets-encrytp-hand-https/)

2 [Nginx 下启用 Https](https://www.kancloud.cn/kancloud/seafile-manual/51460)
