本文介绍使用LEMP Stack即Nginx在RHEL 7、CentOS 7服务器上安装NextCloud的方法，需要有root权限。要完成本文，请先在RHEL 7上安装LEMP，参考[在RHEL 7/CentOS 7上安装LEMP（Nginx、MariaDB、PHP7.4）的方法]()。

## 方法一 源码安装

一、在RHEL 7服务器上下载及安装NextCloud

当前版本是 Latest stable version: 22.2.0 ，可到nextcloud网站下载。

你可以运行以下命令在服务器上下载它，如果出现新版本，只需将22.2.0替换为新版本号即可：

`wget https://download.nextcloud.com/server/releases/nextcloud-22.2.0.zip`

如果出现 centos7下使用wget命令出现 无法在本地验证发行者的权限

`yum install -y ca-certificates`

下载后，解压缩下载的文件：

```
yum install unzip

unzip nextcloud-22.2.0.zip -d /usr/share/nginx/html/
```

-d选项指定目标目录，NextCloud Web文件将被解压缩到/usr/share/nginx/nextcloud/，然后我们需要将此目录的所有者更改为nginx，以便Nginx Web服务器可以写入此目录：

`chown nginx:nginx /usr/share/nginx/html/nextcloud/ -R`

二、在MariaDB中创建数据库和用户

使用以下命令登录MariaDB数据库，需要输入MariaDB root密码才能登录：

`mysql -u root -p`

然后为Nextcloud创建一个数据库，本文将数据库命名为nextcloud，可以使用你喜欢的任何名字，比如ywnz也可：

`create database nextcloud;`

创建数据库用户，同样，可以为此用户使用你的首选名称，同时替换密码（your-password）：

`create user nextclouduser@localhost identified by 'your-password';`

授予此用户对nextcloud数据库的所有权限：

`grant all privileges on nextcloud.* to nextclouduser@localhost identified by 'your-password';`

刷新权限并退出：

`flush privileges;`

`exit;`

三、为Nextcloud创建一个Nginx配置文件
在/etc/nginx/conf.d/目录中创建nextcloud.conf文件，我在本文中使用Nano命令行文本编辑器：

`nano /etc/nginx/conf.d/nextcloud.conf`

将以下文本放入文件中，将nextcloud.your-domain.com、/usr/share/nginx/html/nextcloud/替换为实际数据，在你的DNS管理器中，为NextCloud服务器创建一个子域，如nextcloud.your-domain.com，并且不要忘记为子域设置A记录：

```
server {

listen 80;

server_name nextcloud.your-domain.com;

# Add headers to serve security related headers

add_header X-Content-Type-Options nosniff;

add_header X-XSS-Protection "1; mode=block";

add_header X-Robots-Tag none;

add_header X-Download-Options noopen;

add_header X-Permitted-Cross-Domain-Policies none;

#This header is already set in PHP, so it is commented out here.

#add_header X-Frame-Options "SAMEORIGIN";

# Path to the root of your installation

root /usr/share/nginx/html/nextcloud/;

location = /robots.txt {

allow all;

log_not_found off;

access_log off;

}

# The following 2 rules are only needed for the user_webfinger app.

# Uncomment it if you're planning to use this app.

#rewrite ^/.well-known/host-meta /public.php?service=host-meta last;

#rewrite ^/.well-known/host-meta.json /public.php?service=host-meta-json

# last;

location = /.well-known/carddav {

return 301 $scheme://$host/remote.php/dav;

}

location = /.well-known/caldav {

return 301 $scheme://$host/remote.php/dav;

}

location ~ /.well-known/acme-challenge {

allow all;

}

# set max upload size

client_max_body_size 512M;

fastcgi_buffers 64 4K;

# Disable gzip to avoid the removal of the ETag header

gzip off;

# Uncomment if your server is build with the ngx_pagespeed module

# This module is currently not supported.

#pagespeed off;

error_page 403 /core/templates/403.php;

error_page 404 /core/templates/404.php;

location / {

rewrite ^ /index.php$uri;

}

location ~ ^/(?:build|tests|config|lib|3rdparty|templates|data)/ {

deny all;

}

location ~ ^/(?:\.|autotest|occ|issue|indie|db_|console) {

deny all;

}

location ~ ^/(?:index|remote|public|cron|core/ajax/update|status|ocs/v[12]|updater/.+|ocs-provider/.+|core/templates/40[34])\.php(?:$|/) {

include fastcgi_params;

fastcgi_split_path_info ^(.+\.php)(/.*)$;

fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;

fastcgi_param PATH_INFO $fastcgi_path_info;

#Avoid sending the security headers twice

fastcgi_param modHeadersAvailable true;

fastcgi_param front_controller_active true;

#fastcgi_pass unix:/run/php-fpm/www.sock;
#fastcgi_pass  unix:/var/opt/remi/php74/run/php-fpm/www.sock;
# 和/etc/opt/remi/php74/php-fpm.d/www.conf 中listen相对应
fastcgi_pass 127.0.0.1:9000; 

fastcgi_intercept_errors on;

fastcgi_request_buffering off;

}

location ~ ^/(?:updater|ocs-provider)(?:$|/) {

try_files $uri/ =404;

index index.php;

}

# Adding the cache control header for js and css files

# Make sure it is BELOW the PHP block

location ~* \.(?:css|js)$ {

try_files $uri /index.php$uri$is_args$args;

add_header Cache-Control "public, max-age=7200";

# Add headers to serve security related headers (It is intended to

# have those duplicated to the ones above)

add_header X-Content-Type-Options nosniff;

add_header X-XSS-Protection "1; mode=block";

add_header X-Robots-Tag none;

add_header X-Download-Options noopen;

add_header X-Permitted-Cross-Domain-Policies none;

# Optional: Don't log access to assets

access_log off;

}

location ~* \.(?:svg|gif|png|html|ttf|woff|ico|jpg|jpeg)$ {

try_files $uri /index.php$uri$is_args$args;

# Optional: Don't log access to other assets

access_log off;

}

}

```

在nano文本编辑器中，按Ctrl+O保存文件，然后按Enter确认，按Ctrl+X退出，然后测试Nginx配置：

`nginx -t`

如果测试成功，请重新加载Nginx以使更改生效：

`systemctl reload nginx`



四、安装并启用PHP模块

运行以下命令以安装NextCloud所需或推荐的PHP模块：

前面已安装过

我们还需要告诉SELinux允许PHP-FPM使用execmem：

`setsebool -P httpd_execmem 1`

然后重新加载PHP-FPM：

`systemctl reload php74-php-fpm`

五、设置权限

首先使SELinux允许Nginx和PHP-FPM读取和写入/usr/share/nginx/html/nextcloud/目录：

`semanage fcontext -a -t httpd_sys_rw_content_t '/usr/share/nginx/html/nextcloud/'`

`restorecon -v '/usr/share/nginx/html/nextcloud/' -R`

`setsebool -P httpd_unified 1`

默认情况下，SELinux禁止Nginx向其他服务器发出网络请求，但后来Nginx需要从Let的加密CA服务器请求TLS证书状态，因此我们需要让SELinux允许Nginx使用以下命令：

`setsebool -P httpd_can_network_connect 1`

默认情况下，/var/lib/php/目录中有3个文件，其组所有者设置为apache，但我们使用的是Nginx，所以我们需要将组所有者从apache更改为nginx：

nextcloud安装成功 如果登录不上 需要修改这3个目录

```
chown root:nginx /var/opt/remi/php74/lib/php/opcache/

chown root:nginx /var/opt/remi/php74/lib/php/session/

chown root:nginx /var/opt/remi/php74/lib/php/wsdlcache/
```


六、现在，可以通过输入Nextcloud安装的域名来访问浏览器中的Nextcloud Web安装向导：

`nextcloud.your-domain.com`


如果无法加载网页，则可能需要在防火墙中打开端口80：

`firewall-cmd --permanent --zone=public --add-service=http`

和443端口，如下：

`firewall-cmd --permanent --zone=public --add-service=https`

--permanent选项将使此防火墙规则在系统重新启动后保持不变，接下来，重新加载防火墙守护程序以使更改生效：

`systemctl reload firewalld`

现在应该成功加载NextCloud安装向导

## 方法二 web php方式安装

进入nginx目录 下载web安装器

`cd /usr/share/nginx/html/`

`wget https://download.nextcloud.com/server/installer/setup-nextcloud.php`

如果出现 centos7下使用wget命令出现 无法在本地验证发行者的权限

`wget https://download.nextcloud.com/server/installer/setup-nextcloud.php --no-check-certificate`

浏览输入：`nextcloud.your-domain.com or your-ip/setup-nextcloud.php`

开始检查安装环境 进行安装 安装完成后 自动进入登录页面


## 启用HTTPS

#### 安装 Let’s Encrypt

`yum install -y epel-release`

`yum install letsencrypt`

这一步时,出现问题 ImportError: No module named 'requests.packages.urllib3' 查了万能的谷歌,发现是python的模块版本的问题,运行以下命令后,成功解决

```
pip install requests urllib3 pyOpenSSL --force --upgrade
pip install --upgrade --force-reinstall 'requests==2.6.0'
```

#### 使用 Let’s Encrypt 获取证书

Let's Encrypt在验证的过程中会占用443端口，所以需要暂时关闭nginx以释放端口。

```
# 停止 nginx，释放端口
systemctl stop nginx

# 获取证书
letsencrypt certonly --standalone

# 同意条款之后，输入域名，两个以上的域名用空格隔开
ss.xiaoweigod.com www.ss.xiaoweigod.com 
```

如果报错：

Problem binding to port 80: Could not bind to IPv4 or IPv6.
则原因是 nginx 占用了80端口，输入 service nginx stop。然后再次执行证书安装命令，即可顺利安装。

安装完毕后，输入 `service nginx start`，重启 nginx 服务。

#### 证书到期后更新证书

证书有效期为90天 到期前可以更新证书

1 创建shell脚本 certbot.sh

创建目录
```
cd /
mdkir certbot
cd certbot
```
创建文件 `vi certbot.sh`

```
#!/bin/bash
# 停止 nginx，释放端口
nginx -s quit

# 更新证书
certbot renew

# 启动 nginx
nginx
```

2 创建定时任务

`crontab -e`

3 添加定时任务

`30 6 */60 * * sh  /root/certbot/certbot.sh`

每60天更新一次证书

4 查看定时任务

`crontab -l`

#### 使用证书

修改 nginx的配置文件 nextcloud.conf

`vi /etc/nginx/conf.d/nextcloud.conf`

添加ssl证书 替换`demo.mydomain.com`为你的域名

```
server {
listen 80;
server_name demo.mydomain.com;
rewrite ^ https://$server_name$request_uri? permanent;
}

server {
  listen 443 ssl;
  server_name demo.mydomain.com;

  charset utf-8;
  #root /www/demo.mydomain.com;
  root /usr/share/nginx/html/nextcloud/;
  index index.html index.htm;

  access_log  /var/log/nginx/demo.mydomain.com_access.log;
  error_log  /var/log/nginx/demo.mydomain.com_error.log;

  # letsencrypt生成的文件
  ssl_certificate /etc/letsencrypt/live/demo.mydomain.com/fullchain.pem;
  ssl_certificate_key /etc/letsencrypt/live/demo.mydomain.com/privkey.pem;

  ssl_session_timeout 1d;
  ssl_session_cache shared:SSL:50m;
  ssl_session_tickets on;


  ssl_protocols TLSv1 TLSv1.1 TLSv1.2;
  # 一般推荐使用的ssl_ciphers值: https://wiki.mozilla.org/Security/Server_Side_TLS
  ssl_ciphers 'ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-AES256-GCM-SHA384:DHE-RSA-AES128-GCM-SHA256:DHE-DSS-AES128-GCM-SHA256:kEDH+AESGCM:ECDHE-RSA-AES128-SHA256:ECDHE-ECDSA-AES128-SHA256:ECDHE-RSA-AES128-SHA:ECDHE-ECDSA-AES128-SHA:ECDHE-RSA-AES256-SHA384:ECDHE-ECDSA-AES256-SHA384:ECDHE-RSA-AES256-SHA:ECDHE-ECDSA-AES256-SHA:DHE-RSA-AES128-SHA256:DHE-RSA-AES128-SHA:DHE-DSS-AES128-SHA256:DHE-RSA-AES256-SHA256:DHE-DSS-AES256-SHA:DHE-RSA-AES256-SHA:AES128-GCM-SHA256:AES256-GCM-SHA384:AES128:AES256:AES:DES-CBC3-SHA:HIGH:!aNULL:!eNULL:!EXPORT:!DES:!RC4:!MD5:!PSK';
  ssl_prefer_server_ciphers on;

  # Add headers to serve security related headers
  add_header X-Content-Type-Options nosniff;
  add_header X-XSS-Protection "1; mode=block";
  add_header X-Robots-Tag none;
  add_header X-Download-Options noopen;
  add_header X-Permitted-Cross-Domain-Policies none;
  #This header is already set in PHP, so it is commented out here.
  #add_header X-Frame-Options "SAMEORIGIN";
  # Path to the root of your installation
  #root /usr/share/nginx/html/nextcloud/;
  location = /robots.txt {
  allow all;
  log_not_found off;
  access_log off;
  }
  # The following 2 rules are only needed for the user_webfinger app.
  # Uncomment it if you're planning to use this app.
  #rewrite ^/.well-known/host-meta /public.php?service=host-meta last;
  #rewrite ^/.well-known/host-meta.json /public.php?service=host-meta-json
  # last;
  location = /.well-known/carddav {
  return 301 $scheme://$host/remote.php/dav;
  }
  location = /.well-known/caldav {
  return 301 $scheme://$host/remote.php/dav;
  }
  location ~ /.well-known/acme-challenge {
  allow all;
  }
  # set max upload size
  client_max_body_size 512M;
  fastcgi_buffers 64 4K;
  # Disable gzip to avoid the removal of the ETag header
  gzip off;
  # Uncomment if your server is build with the ngx_pagespeed module
  # This module is currently not supported.
  #pagespeed off;
  error_page 403 /core/templates/403.php;
  error_page 404 /core/templates/404.php;
  location / {
  rewrite ^ /index.php$uri;
  }
  location ~ ^/(?:build|tests|config|lib|3rdparty|templates|data)/ {
  deny all;
  }
  location ~ ^/(?:\.|autotest|occ|issue|indie|db_|console) {
  deny all;
  }
  location ~ ^/(?:index|remote|public|cron|core/ajax/update|status|ocs/v[12]|updater/.+|ocs-provider/.+|core/templates/40[34])\.php(?:$|/) {
  include fastcgi_params;
  fastcgi_split_path_info ^(.+\.php)(/.*)$;
  fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
  fastcgi_param PATH_INFO $fastcgi_path_info;
  #Avoid sending the security headers twice
  fastcgi_param modHeadersAvailable true;
  fastcgi_param front_controller_active true;
  fastcgi_pass 127.0.0.1:9000;
  fastcgi_intercept_errors on;
  fastcgi_request_buffering off;
  }
  location ~ ^/(?:updater|ocs-provider)(?:$|/) {
  try_files $uri/ =404;
  index index.php;
  }
  # Adding the cache control header for js and css files
  # Make sure it is BELOW the PHP block
  location ~* \.(?:css|js)$ {
  try_files $uri /index.php$uri$is_args$args;
  add_header Cache-Control "public, max-age=7200";
  # Add headers to serve security related headers (It is intended to
  # have those duplicated to the ones above)
  add_header X-Content-Type-Options nosniff;
  add_header X-XSS-Protection "1; mode=block";
  add_header X-Robots-Tag none;
  add_header X-Download-Options noopen;
  add_header X-Permitted-Cross-Domain-Policies none;
  # Optional: Don't log access to assets
  access_log off;
  }
  location ~* \.(?:svg|gif|png|html|ttf|woff|ico|jpg|jpeg)$ {
  try_files $uri /index.php$uri$is_args$args;
  # Optional: Don't log access to other assets
  access_log off;
  }
}

```

ps: 全局替换：:%s/vivian/sky/g（等同于 :g/vivian/s//sky/g） 替换每一行中所有 vivian 为 sky

此时可以在浏览器中输入 https://域名 ，进行访问，如本站是 https://cloudus02.xiaokeli.info

### 后记

安装前 可以先用web php安装器 检查一下安装环境 然后使用源码安装

php74 日志查看 `tail -f  /var/opt/remi/php74/log/php-fpm/error.log`

Nginx 日志查看 `tail -f /var/log/nginx/error.log` 

#### 参考链接

1 [CentOS7部署nextcloud最新版本](https://blog.csdn.net/McwoLF/article/details/117222806)


2 [centos7下使用wget命令出现 无法在本地验证发行者的权限](https://blog.csdn.net/qq_42989565/article/details/81747059)


3 [如何打造自己的云，逃离监视资本主义：Nextcloud 入门](https://www.iyouport.org/如何打造自己的云，逃离监视资本主义：nextcloud-入门/)

4 [Install NextCloud on Ubuntu 18.04 with Nginx (LEMP Stack)](https://www.linuxbabe.com/ubuntu/install-nextcloud-ubuntu-18-04-nginx-lemp)

5 [nextcloud官方服务](https://nextcloud.com/install/#instructions-server)