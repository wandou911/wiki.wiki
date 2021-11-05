
yum list installed|grep mariadb
#卸载已经安装的mariadb
yum remove mariadb

vi /etc/yum.repos.d/MariaDB.repo

# MariaDB 10.5 CentOS repository list - created 2021-05-24 02:24 UTC
# http://downloads.mariadb.org/mariadb/repositories/
[mariadb]
name = MariaDB
baseurl = http://yum.mariadb.org/10.5/centos7-amd64
gpgkey = https://yum.mariadb.org/RPM-GPG-KEY-MariaDB
gpgcheck = 1

yum -y install MariaDB-client MariaDB-server MariaDB-devel  #-devel可选


首次安装后的相关操作如下

systemctl start mariadb.service #启动服务
systemctl enable mariadb.service #添加到开机启动
systemctl status mariadb  ## 查看状态
mysql -u root  #首次登录MariaDB
mysqladmin -u root password 'your password'  #修改MariaDB初始root密码
mysql -u root -p #修改后用新密码登录

create user nextclouduser@localhost identified by 'Camelot!123';

授予此用户对nextcloud数据库的所有权限：

grant all privileges on nextcloud.* to nextclouduser@localhost identified by 'your-password';
grant all privileges on nextcloud.* to nextclouduser@localhost identified by 'Camelot!123';

刷新权限并退出：

flush privileges;

exit;

<h3>2. PHP 7.4安装</h3> 
<p>添加第三方REMI源&#xff1a;</p> 
<pre><code>#添加第三方源
yum install http://rpms.remirepo.net/enterprise/remi-release-7.rpm

#查看yum源中有没有php7.x

yum search php7

#安装php74及相关模块

yum install -y php74-php-fpm php74-php-cli php74-php-bcmath php74-php-gd php74-php-json php74-php-mbstring php74-php-mcrypt php74-php-mysqlnd php74-php-opcache php74-php-pdo php74-php-pecl-crypto php74-php-pecl-mcrypt php74-php-pecl-geoip php74-php-recode php74-php-snmp php74-php-soap php74-php-xml php74-php-imagick php74-php-pecl-zip 



查看PHP版本号
<pre><code>php74 -v</code></pre> 
<p>  要直接用php -v&#xff0c;需要先做一个软链接</p> 
<pre><code>ln -s /opt/remi/php74/root/usr/bin/php /usr/bin/php</code></pre> 


<p>PHP7.4配置文件的路径 /etc/opt/remi/php74/php.ini</p> 
<pre><code>memory_limit &#61; 512M</code></pre> 
<p>#如果WebServer是nginx而不是apache&#xff0c;修改 /etc/opt/remi/php74/php-fpm.d/www.conf</p> 
<pre><code># user &#61; apache
# group &#61; apache
# 默认是apache&#xff0c;如果是nginx则想应更改
user &#61; nginx
group &#61; nginx</code></pre> 

systemctl restart nginx

设置php-fpm自启动并启动进程</p> 
<pre><code>systemctl start php74-php-fpm
systemctl enable php74-php-fpm</code></pre> 
<p>fpm装好后 &#xff0c;netstat可以看到9000端口被fpm使用。</p>

systemctl restart nginx


centos7下使用wget命令出现 无法在本地验证发行者的权限

yum install -y ca-certificates


listen = /run/php-fpm/www.sock


listen = 127.0.0.1:9000

systemctl status php74-php-fpm


error_log = /var/opt/remi/php74/log/php-fpm/error.log


/etc/nginx/conf.d/default.conf


#### 参考链接

1 [CentOS7部署nextcloud最新版本](https://blog.csdn.net/McwoLF/article/details/117222806)
2 [Centos 7 安装PHP7.4 + Nginx + MySQL 配置nginx解析PHP](http://www.maoyingdong.com/centos_install_php7.4_nginx_mysql/)
3 [centos7下使用wget命令出现 无法在本地验证发行者的权限](https://blog.csdn.net/qq_42989565/article/details/81747059)



