# CentOS 7上安装LEMP（Nginx、MariaDB、PHP7.4）

## 1 yum命令安装nginx

1.创建yum文件：

`vi /etc/yum.repos.d/nginx.repo`

2.向yum文件中添加如下内容：

```
[nginx] 
name=nginx repo 
baseurl=http://nginx.org/packages/centos/7/$basearch/ 
gpgcheck=0 
enabled=1
```
`:wq` 保存

3.yum命令安装nginx

`sudo yum install nginx`
 
4.根据需求修改配置文件：

`vi /etc/nginx/nginx.conf`
 

5.启动nginx服务和开机自动启动nginx：

```
systemctl start nginx.service # 启动Nginx服务 
systemctl enable nginx.service #开机自启
```

systemctl restart nginx
默认情况下，RHEL 8/CentOS 8禁止公共访问端口80，要允许其他计算机访问该网页，我们需要在firewalld中打开端口80，运行以下命令以打开端口80：

`firewall-cmd --permanent --zone=public --add-service=http`

如果想稍后在Nginx上启用HTTPS，那么还需要打开端口443：

`firewall-cmd --permanent --zone=public --add-service=https``

--permanent选项将使此防火墙规则在系统重新启动后保持不变，接下来，重新加载防火墙守护程序以使更改生效：

`systemctl reload firewalld`

现在可以公开访问Nginx网页了 浏览器输入:`your-ip-address` 就可以看到nginx页面

最后，我们需要将用户nginx作为web目录的所有者，默认情况下，它由root用户拥有：

`chown nginx:nginx /usr/share/nginx/html -R`

## 2 安装mariadb

1 查看旧版mariadb

`yum list installed|grep mariadb`

卸载已经安装的mariadb

`yum remove mariadb`

2 添加mariadb源 

`vi /etc/yum.repos.d/MariaDB.repo`

```
# MariaDB 10.5 CentOS repository list - created 2021-05-24 02:24 UTC
# http://downloads.mariadb.org/mariadb/repositories/
[mariadb]
name = MariaDB
baseurl = http://yum.mariadb.org/10.5/centos7-amd64
gpgkey = https://yum.mariadb.org/RPM-GPG-KEY-MariaDB
gpgcheck = 1
```

3 yum安装mariadb

`yum -y install MariaDB-client MariaDB-server MariaDB-devel  #-devel可选`


首次安装后的相关操作如下

```
systemctl start mariadb.service #启动服务
systemctl enable mariadb.service #添加到开机启动
systemctl status mariadb  ## 查看状态
mysql -u root  #首次登录MariaDB
mysqladmin -u root password 'your password'  #修改MariaDB初始root密码
mysql -u root -p #修改后用新密码登录

create user nextclouduser@localhost identified by 'your-password';

#授予此用户对nextcloud数据库的所有权限：

grant all privileges on nextcloud.* to nextclouduser@localhost identified by 'your-password';


#刷新权限并退出：

flush privileges;

exit;
```


## 3. PHP 7.4安装 备注：nextcloud20要求php7.3以上

1 添加第三方REMI源

```
#添加第三方源
yum install http://rpms.remirepo.net/enterprise/remi-release-7.rpm

#查看yum源中有没有php7.x

yum search php7
```


2 安装php74及相关模块

```
yum install -y php74-php-fpm php74-php-cli php74-php-bcmath php74-php-gd php74-php-json php74-php-mbstring php74-php-mcrypt php74-php-mysqlnd php74-php-opcache php74-php-pdo php74-php-pecl-crypto php74-php-pecl-mcrypt php74-php-pecl-geoip php74-php-recode php74-php-snmp php74-php-soap php74-php-xml php74-php-imagick php74-php-pecl-zip 
```


3 查看PHP版本号
`php74 -v`
要直接用php -v;需要先做一个软链接

`ln -s /opt/remi/php74/root/usr/bin/php /usr/bin/php`


4 PHP7.4配置文件的路径 `/etc/opt/remi/php74/php.ini`
`memory_limit = 512M `

#如果WebServer是nginx而不是apache;修改 `/etc/opt/remi/php74/php-fpm.d/www.conf` 

```
user = apache
group = apache
# 默认是apache& 如果是nginx则想应更改
user = nginx
group = nginx

```

重启nginx

`systemctl restart nginx`

5 设置php-fpm自启动并启动进程</p> 

```
systemctl start php74-php-fpm
systemctl enable php74-php-fpm
```

fpm装好后  netstat可以看到9000端口被fpm使用

查看php74 状态

`systemctl status php74-php-fpm`



6 配置Nginx来处理PHP页面

现在，我们安装了所有必需的组件。我们仍然需要做的唯一配置更改是告诉 Nginx 使用我们的 PHP 处理器进行动态内容。

我们在服务器块级别（服务器块类似于Apache的虚拟主机）执行此操作。通过键入以下内容打开默认的 Nginx 服务器块配置文件：

`sudo vi /etc/nginx/conf.d/default.conf`

目前，删除注释后，Nginx默认服务器块如下所示：

```
server {
listen       80;
server_name  localhost;

location / {
    root   /usr/share/nginx/html;
    index  index.html index.htm;
}
error_page   500 502 503 504  /50x.html;
location = /50x.html {
    root   /usr/share/nginx/html;
}
}
```

我们需要对我们网站的这个文件进行一些修改。

* 首先，我们需要添加一个 index.php 选项作为我们的索引指令的第一个值，以允许在索引目录时提供 PHP 索引文件
* 我们还需要修改 server_name 指令以指向我们服务器的域名或公共 IP 地址
* 实际的配置文件包括一些定义错误处理例程的注释行。我们将取消对那些包含该功能的注释
* 对于实际的PHP处理，我们需要取消注释的一部分。我们还需要添加一个 try_files 指令，以确保 Nginx 不会将错误的请求传递给我们的 PHP 处理器

您需要做的更改在下面的文本中为红色。`#php解析的部分` 如果您愿意，您可以复制并粘贴所有内容，然后用server_name相应的域名或 IP 地址替换值：

```
server {
listen       80;
server_name  server_domain_name_or_IP;

# note that these lines are originally from the "location /" block
root   /usr/share/nginx/html;
index index.php index.html index.htm;

location / {
    try_files $uri $uri/ =404;
}
error_page 404 /404.html;
error_page 500 502 503 504 /50x.html;
location = /50x.html {
    root /usr/share/nginx/html;
}

#php解析
location ~ \.php$ {
    try_files $uri =404;
    fastcgi_pass unix:/var/run/php-fpm/php-fpm.sock;
    fastcgi_index index.php;
    fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
    include fastcgi_params;
}

}

```

进行上述更改后，可以保存并关闭文件。

重新启动Nginx进行必要的更改：

`sudo systemctl restart nginx`

7 在Web服务器上测试PHP处理

为了测试我们的系统正确配置PHP，我们可以创建一个非常基本的PHP脚本。

我们将调用这个脚本info.php。为了使 Nginx 能够找到文件并正确地提供该文件，它必须保存到一个特定的目录，称为“Web根目录”。

在 CentOS 7 中，此目录位于/usr/share/nginx/html/。我们可以通过键入以下内容在该位置创建文件：

`sudo vi /usr/share/nginx/html/info.php`

这将打开一个空白文件。我们想在文件中放入以下文本，这是有效的PHP代码：

`<?php phpinfo(); ?>`

完成后，保存并关闭文件。

现在我们可以测试我们的Web服务器是否可以正确显示PHP脚本生成的内容。要想这样做，我们只需要在我们的网络浏览器中访问这个页面。您将需要您的服务器的公共IP地址。

您要访问的地址将是：

`http://your_server_IP_address/info.php`

将会出现php页面 显示php信息

同时为了你的服务器安全，应该立即删除info.php文件，运行以下命令：

`rm /usr/share/nginx/html/info.php`

至此，整个安装配置LEMP完成



centos7下使用wget命令出现 无法在本地验证发行者的权限

yum install -y ca-certificates


listen = /run/php-fpm/www.sock


listen = 127.0.0.1:9000



error_log = /var/opt/remi/php74/log/php-fpm/error.log


/etc/nginx/conf.d/default.conf


#### 参考链接

1 [CentOS 7 上安装 LNMP（LEMP）服务 Linux，Nginx，MySQL，PHP](https://www.linuxidc.com/Linux/2017-05/143867.htm)

1 [CentOS7部署nextcloud最新版本](https://blog.csdn.net/McwoLF/article/details/117222806)

2 [Centos 7 安装PHP7.4 + Nginx + MySQL 配置nginx解析PHP](http://www.maoyingdong.com/centos_install_php7.4_nginx_mysql/)

3 [centos7下使用wget命令出现 无法在本地验证发行者的权限](https://blog.csdn.net/qq_42989565/article/details/81747059)

4 [centos7通过yum安装nginx](https://www.nginx.cn/5972.html)

5 [如何打造自己的云，逃离监视资本主义：Nextcloud 入门](https://www.iyouport.org/如何打造自己的云，逃离监视资本主义：nextcloud-入门/)

6 [Install NextCloud on Ubuntu 18.04 with Nginx (LEMP Stack)](https://www.linuxbabe.com/ubuntu/install-nextcloud-ubuntu-18-04-nginx-lemp)

7 [nextcloud官方服务](https://nextcloud.com/install/#instructions-server)


