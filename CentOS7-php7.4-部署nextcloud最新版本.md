# CentOS7 php7.4 部署nextcloud最新版本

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


## 2. PHP 7.4安装 nextcloud20要求php7.3以上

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




## 安装mariadb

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




centos7下使用wget命令出现 无法在本地验证发行者的权限

yum install -y ca-certificates


listen = /run/php-fpm/www.sock


listen = 127.0.0.1:9000



error_log = /var/opt/remi/php74/log/php-fpm/error.log


/etc/nginx/conf.d/default.conf


#### 参考链接

1 [CentOS7部署nextcloud最新版本](https://blog.csdn.net/McwoLF/article/details/117222806)
2 [Centos 7 安装PHP7.4 + Nginx + MySQL 配置nginx解析PHP](http://www.maoyingdong.com/centos_install_php7.4_nginx_mysql/)
3 [centos7下使用wget命令出现 无法在本地验证发行者的权限](https://blog.csdn.net/qq_42989565/article/details/81747059)
4 [centos7通过yum安装nginx](https://www.nginx.cn/5972.html)
5 [如何打造自己的云，逃离监视资本主义：Nextcloud 入门](https://www.iyouport.org/如何打造自己的云，逃离监视资本主义：nextcloud-入门/)
6 [Install NextCloud on Ubuntu 18.04 with Nginx (LEMP Stack)](https://www.linuxbabe.com/ubuntu/install-nextcloud-ubuntu-18-04-nginx-lemp)
7 [nextcloud官方服务](https://nextcloud.com/install/#instructions-server)


