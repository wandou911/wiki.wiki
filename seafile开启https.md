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

重启nginx

```
service nginx start
```

现在访问 www.yourdoamin.com 应该自动跳转到https

### 修改系统设置 

登陆系统 进入系统设置页面

修改相关配置以使用 https


因为你想使用 https 而非 http,设置中SERVICE_URL字段的值:

```
SERVICE_URL = https://www.yourdomain.com

FILE_SERVER_ROOT = 'https://www.yourdomain.com/seafhttp'
```

### 自动更新 SSL 证书

配置完这些过后，我们的工作还没有完成。 Let’s Encrypt 提供的证书只有90天的有效期，我们必须在证书到期之前，重新获取这些证书，certbot 给我们提供了一个很方便的命令，那就是 certbot renew。 通过这个命令，他会自动检查系统内的证书，并且自动更新这些证书。 我们可以运行这个命令测试一下

`certbot renew --dry-run`

我在运行的时候出现了这个错误

> Attempting to renew cert from /etc/letsencrypt/renewal/api.diamondfsd.com.conf produced an unexpected error: At least one of the required ports is already taken.. Skipping.

这是因为我的mydomain.com生成证书的时候使用的是 --standalone 模式，验证域名的时候，需要启用`443`端口，这个错误的意思就是要启用的端口已经被占用了。 这时候我必须把nginx先关掉，才可以成功。果然，我先运行 `service nginx stop` 运行这个命令，就没有报错了，所有的证书都刷新成功。

证书是90天才过期，我们只需要在过期之前执行更新操作就可以了。 这件事情就可以直接交给定时任务来完成。linux 系统上有 cron 可以来搞定这件事情。 我新建了一个文件 certbot-auto-renew-cron， 这个是一个 cron 计划，这段内容的意思就是 每隔 两个月的 凌晨 2:15 执行 更新操作。

`15 2 * */2 * certbot renew --pre-hook "service nginx stop" --post-hook "service nginx start"`

--pre-hook 这个参数表示执行更新操作之前要做的事情，因为我有 --standalone 模式的证书，所以需要 停止 nginx 服务，解除端口占用。 --post-hook 这个参数表示执行更新操作完成后要做的事情，这里就恢复 nginx 服务的启用

最后我们用 crontab 来启动这个定时任务

`crontab certbot-auto-renew-cron`

至此，整个网站升级到HTTPS就完成了。 总结一下我们需要做什么

* 获取Let’s Encrypt 免费证书
* 配置Nginx开启HTTPS
* 定时刷新证书


#### 参考链接

1 [Let's Encrypt 使用教程，免费的SSL证书，让你的网站拥抱 HTTPS](https://diamondfsd.com/lets-encrytp-hand-https/)

2 [Nginx 下启用 Https](https://www.kancloud.cn/kancloud/seafile-manual/51460)
