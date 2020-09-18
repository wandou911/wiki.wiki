## 方法一：脚本安装

[安装脚本](https://github.com/haiwen/seafile-server-installer-cn)

### 安装python3

[安装python3环境](https://www.cnblogs.com/anxminise/p/9650206.html)

CentOS 7 (64bit):

1.安装编译相关工具

```
yum -y groupinstall "Development tools"
yum -y install zlib-devel bzip2-devel openssl-devel ncurses-devel sqlite-devel readline-devel tk-devel gdbm-devel db4-devel libpcap-devel xz-devel
yum install libffi-devel -y
```

2.下载安装包解压

```
cd #回到用户目录
wget https://www.python.org/ftp/python/3.7.0/Python-3.7.0.tar.xz
tar -xvJf  Python-3.7.0.tar.xz
```

3.编译安装

```
mkdir /usr/local/python3 #创建编译安装目录
cd Python-3.7.0
./configure --prefix=/usr/local/python3
make && make install
```

4.创建软连接

```
ln -s /usr/local/python3/bin/python3 /usr/local/bin/python3
ln -s /usr/local/python3/bin/pip3 /usr/local/bin/pip3
```

5.验证是否成功

```
python3 -V
pip3 -V
```

### 获取安装脚本

`wget https://raw.githubusercontent.com/haiwen/seafile-server-installer-cn/master/seafile-server-centos-7-amd64-http`

### 运行安装脚本并指定要安装的版本 (例如 6.0.13)

CentOS 7 (64bit):

`bash seafile-server-centos-7-amd64-http 6.0.13`



## 方法二：Docker安装

因为 Seafile v7.x.x 容器是通过 docker-compose 命令运行的，所以您应该先在服务器上安装该命令。


### 安装docker

```
yum -y install epel-release
yum install -y yum-utils device-mapper-persistent-data lvm2
yum-config-manager --add-repo http://mirrors.aliyun.com/docker-ce/linux/centos/docker-ce.repo
yum list docker-ce --showduplicates | sort -r
yum install docker-ce-19.03.9
```

### 安装 docker-compose

```
yum install -y epel-release
yum install -y docker-compose 
```

### 启动docker

```
systemctl daemon-reload
service docker restart
service docker status (should see active (running))
docker run hello-world
```

### 下载并修改 docker-compose.yml

下载 [docker-compose.yml](https://docs.seafile.com/d/cb1d3f97106847abbf31/files/?p=/docker/docker-compose.yml) 示例文件到您的服务器上，然后根据您的实际环境修改该文件。尤其是以下几项配置：

MySQL root 用户的密码 (MYSQL_ROOT_PASSWORD and DB_ROOT_PASSWD)
持久化存储 MySQL 数据的 volumes 目录 (volumes)
持久化存储 Seafile 数据的 volumes 目录 (volumes)

### 启动 Seafile 服务

执行以下命令启动 Seafile 服务

`docker-compose up -d`

需要等待几分钟，等容器首次启动时的初始化操作完成后，您就可以在浏览器上访问http://seafile.example.com 来打开 Seafile 主页。

注意：您应该在 docker-compose.yml 文件所在的目下执行以上命令。

问题查看

如果在使用的过程中出现问题，我们可以查看docker logs、docker exec信息来查看错误原因。
```
docker logs -f seafile
#或者
docker exec -it seafile bash
```

### 停止所有服务（停止所有docker）

`docker-compose stop`

### 重启所有服务(重启所有docker)

`docker-compose restart`

清空命令：

```
docker kill $(docker ps -aq)
docker rm $(docker ps -aq)
docker rmi $(docker images -q)
docker volume rm $(docker volume ls -q)
```

### seafile 配置

`Seahub` 是 `Seafile` 服务器的网站界面. `SeafServer` 用来处理浏览器端文件的上传与下载. 默认情况下, 它在 8082 端口上监听 HTTP 请求
而平时我们访问IP地址或域名的时候都不喜欢带端口号进入访问，故使用`nginx`来做反向代理

/opt/seafile-data/nginx/conf/seafile.nginx.conf监听本地80端口，然后反向代理至8000-seahub，8082-seafhttp，8080-seafdav


### 问题描述

#### 浏览器无法上传 网络错误 [docker部署seafile](https://blog.csdn.net/u014113686/article/details/85267107)

更改 /opt/seafile-data/seafile/conf 下的ccnet.conf和seahub_settings.py配置文件

ccnet.conf SERVICE_URL

```
[General]
#SERVICE_URL = http://seafile.example.com:8000
SERVICE_URL = http://yourdomain.com:8000#yourdomain.com改为自己的域名
```
seahub_settings.py FILE_SERVER_ROOT

```
COMPRESS_CACHE_BACKEND = 'locmem'
TIME_ZONE = 'Etc/UTC'
FILE_SERVER_ROOT = "http://yourdomain.com/seafhttp"#yourdomain.com改为自己的域名
```

重启seafile服务

`docker-compose restart`

### docker-compose 常用命令

| 命令 |	解释 |
| ---- | ---- | 
| docker-compose up|	前台运行容器 |
| docker-compose up -d|	后台运行容器 |
| docker-compose start|	启动容器 |
| docker-compose stop|	停止当前容器 |
| docker-compose down|	停止并移除容器 |

#### 参考链接

1 [seafile 6.2.5升级到6.3.2 seahub.sh启动不了](https://bbs.seafile.com/t/topic/12328)

2 [Seafile Server 7.1.3避坑：解决依赖关系](https://my.oschina.net/inpool/blog/3217189)

3 [用Docker部署Seafile.md](https://docs.seafile.com/published/seafile-manual-cn/docker/用Docker部署Seafile.md)

4 [centos7安装docker和docker-compose](https://www.cnblogs.com/eternityz/p/13264980.html)

5 [centos7安装docker，安装seafile部署私有云盘](https://blog.csdn.net/qq_41074373/article/details/108239783)

6 [使用Docker安装Seafile云盘专业版，并配置域名及SSL证书](https://www.moerats.com/archives/685/)

