## Centos8安装seafile7.x

### 配置安装环境
```
yum -y install gcc

yum install gcc-c++

yum install python36-devel
```


### 获取安装脚本

CentOS 8 (64bit):

```
wget https://raw.githubusercontent.com/haiwen/seafile-server-installer-cn/master/seafile-server-7.1-centos-amd64-http
```
### 运行安装脚本并指定要安装的版本 (例如 7.1.5)

CentOS 8 (64bit):

```
bash seafile-server-7.1-centos-amd64-http 7.1.5
```

脚本会让您选择要安装的版本, 按照提示进行选择即可:

* 如果要安装专业版, 需要先将下载好的专业版的包 seafile-pro-server_6.0.13_x86-64.tar.gz 放到 /opt/ 目录下

* 如果是安装开源版，安装脚本在执行过程中会检查 /opt目录下是否有指定版本号的安装包，如果存在则会安装此包，否则会从 Seafile 网站下载。所以，为了避免因下载失败而导致安装中断，您可以提前下载好安装包放到/opt/目录下。

该脚本运行完后会在命令行中打印配置信息和管理员账号密码，请仔细阅读。(您也可以查看安装日志/opt/seafile/aio_seafile-server.log)，MySQL 的 root 用户密码存储在 /root/.my.cnf 中；MySQL 的 seafile 用户密码存储在 /opt/seafile.my.cnf 中。

### 通过 Web UI 对服务器进行配置

安装完成后，您需要通过 Web UI 服务器进行基本的配置，以便能正常的从网页端进行文件的上传和下载：

首先在浏览器中输入服务器的地址，并用管理员账号和初始密码登录

点击界面的右上角的头像按钮进入管理员界面

管理员入口

进入设置页面填写正确的服务器对外的 SERVICE_URL 和 FILE_SERVER_ROOT，比如

```
SERVICE_URL: http://www.myseafile.com

FILE_SERVER_ROOT: 'http://www.myseafile.com/seafhttp'
```

现在您可以退出管理员界面，并进行基本的测试。关于服务器的配置选项介绍和日常运维可以参考 https://cloud.seafile.com/published/seafile-manual-cn/config/README.md

### 如果安装脚本出错

如果安装脚本出错，您需要重置虚拟机到干净的镜像。

### 启动关闭服务

自动安装脚本会在系统中安装开机自动启动脚本。您也可以使用该脚本来关闭/启动 Seafile 服务，命令如下：


CentOS 7/8:

```
systemctl stop seafile
systemctl stop seahub

systemctl start seafile
systemctl start seahub
```


查看日志 `tail -f /opt/seafile/logs/seahub.log `

启动： 
```
su seafile /opt/seafile/seafile-server-7.1.5/seafile.sh start
su root /opt/seafile/seafile-server-7.1.5/seahub.sh start
```

停止：

```
su seafile /opt/seafile/seafile-server-7.1.5/seafile.sh stop
su root /opt/seafile/seafile-server-7.1.5/seahub.sh stop
```

重启：

```
su seafile /opt/seafile/seafile-server-7.1.5/seafile.sh restart
su root /opt/seafile/seafile-server-7.1.5/seahub.sh restart
```

### 常见问题 

#### 问题1 [ModuleNotFoundError: No module named '_sha1'](https://forum.seafile.com/t/seafile-server-7-1-0-is-ready-for-testing-migrate-to-python-3/10566/81)
```
File "/opt/seafile/seafile-server-7.1.0/seahub/seahub/repo_api_tokens/models.py", line 1, in <module>
    from _sha1 import sha1
ModuleNotFoundError: No module named '_sha1'
Error:Seahub failed to start.
```

解法方法：把 “from _sha1 import sha1” 改为 “import hashlib”

```
vi /opt/seafile/seafile-server-7.1.0/seahub/seahub/repo_api_tokens/models.py

#找到from _sha1 import sha1 替换为 import hashlib
```

#### 问题2[启动报错 开启调试启动模式 排查问题](https://my.oschina.net/tyleratsh/blog/1934689)

seahub 服务提供一种类似于 debug 的启动方式，可详细展现 seahub 服务启动的过程，方法是在 seafile server 部署路径下执行如下命令：

`./seahub.sh start-fastcgi`

#### 问题3[网页可以打开，但是不能上传下载文件 报 网络错误](https://bbs.seafile.com/t/topic/3066/3)

进入设置 配置 “SERVICE_URL” 和 “FILE_SERVER_ROOT” 为公网ip或者域名

如果用内网ip只能内网上传下载

#### 问题4 忘记密码或者重置密码

```
cd /opt/seafile/seafile-server-7.1.5
./reset-admin.sh 
```

#### 问题5 [./seahub.sh start-fastcgi 无法启动](https://www.claudiokuenzler.com/blog/1024/solve-seahub-start-problems-after-seafile-upgrade-6.x-7.x)

Unknown command: 'runfcgi'
Type 'manage.py help' for usage.

`/opt/seafile/seafile-server-7.1.5/seahub.sh start`多启动几次


#### 问题6 发送注册邮件 

[163发邮件 开启客户端协议，获取授权码](https://note.youdao.com/ynoteshare/index.html?id=f9fef46114fb922b45460f4f55d96853&type=note&_time=1636531748726)

[第三方 SMTP 服务发送邮件](https://support.websoft9.com/docs/seafile/zh/solution-smtp.html#faq)

编辑 Seafile 配置文件 vi /opt/seafile/conf/seahub_settings.py

```
EMAIL_USE_SSL = True
EMAIL_HOST = 'smtp.163.com'
EMAIL_HOST_USER = 'bangbangzhaofang@163.com'
EMAIL_HOST_PASSWORD = 'Auth_Code'  //此密码不是邮箱密码，是需要通过163邮箱后台设置去获取的授权码 CBJOCBYHAEVSETMM
EMAIL_PORT = '465'
DEFAULT_FROM_EMAIL = EMAIL_HOST_USER
SERVER_EMAIL = EMAIL_HOST_USER
```

重启：

```
su seafile /opt/seafile/seafile-server-7.1.5/seafile.sh restart
su root /opt/seafile/seafile-server-7.1.5/seahub.sh restart
```

[如何使用 Gmail SMTP 伺服器發送 SRM 電子郵件](https://kb.synology.com/zh-tw/SRM/tutorial/How_to_use_Gmail_SMTP_server_to_send_emails_for_SRM)

vi /opt/seafile/conf/seahub_settings.py

```
EMAIL_USE_TLS                       = True
EMAIL_HOST                          = 'smtp.gmail.com'
EMAIL_HOST_USER                     = 'wa@gmail.com'
EMAIL_HOST_PASSWORD                 = 'hyqssuzdtijvysnh'#应用专用密码
EMAIL_PORT                          = '587'
DEFAULT_FROM_EMAIL                  = EMAIL_HOST_USER
SERVER_EMAIL                        = EMAIL_HOST_USER
```

重启：

```
su seafile /opt/seafile/seafile-server-7.1.5/seafile.sh restart
su root /opt/seafile/seafile-server-7.1.5/seahub.sh restart
```

需要开启google两步验证 生成应用专用密码

#### 参考链接

1 [Seafile 安装脚本](https://github.com/haiwen/seafile-server-installer-cn)

2 [ModuleNotFoundError: No module named '_sha1'](https://forum.seafile.com/t/seafile-server-7-1-0-is-ready-for-testing-migrate-to-python-3/10566/81)

3 [seafile外网上传下载失败问题](https://bbs.seafile.com/t/topic/3066/3)

4 [Seafile 之 Seahub 启动失败案例](https://my.oschina.net/tyleratsh/blog/1934689)