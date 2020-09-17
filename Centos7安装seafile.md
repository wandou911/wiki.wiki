## 脚本安装[安装脚本](https://github.com/haiwen/seafile-server-installer-cn)

### 安装python3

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

[安装python3环境](https://www.cnblogs.com/anxminise/p/9650206.html)


## Docker安装

#### 参考链接

1 [seafile 6.2.5升级到6.3.2 seahub.sh启动不了](https://bbs.seafile.com/t/topic/12328)

2 [Seafile Server 7.1.3避坑：解决依赖关系](https://my.oschina.net/inpool/blog/3217189)

