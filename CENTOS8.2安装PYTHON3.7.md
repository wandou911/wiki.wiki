## CENTOS8.2安装PYTHON3.7

1、执行以下命令，更新yum源。

`yum update`

2、提示安装包大概有多大，并让你确认是否继续下载。我们直接输入“y”既可以。


3、经过漫长等待，终于把第一步完成。继续安装依赖包。执行以下命令。

`yum install zlib-devel bzip2-devel openssl-devel ncurses-devel sqlite-devel readline-devel tk-devel libffi-devel gcc make`

4、需要你确认是否继续下载。

5、下载安装包，我这里下载的是3.7.6版本，如果执行以下命令报错（404），可能这个下载链接失效了，需要重新找一个有效链接。执行以下命令：

`wget https://www.python.org/ftp/python/3.7.6/Python-3.7.6.tar.xz`

6、解压：

`tar -xf  Python-3.7.6.tar.xz`

7、编译安装：

创建编译安装目录：

`mkdir /usr/local/python3.7.6`

进到安装目录：

`cd Python-3.7.6`

配置编译的路径：

`./configure --prefix=/usr/local/python3.7.6 --with-ssl`

大概意思是：执行该命令后，会编译安装到 /usr/local/bin/ 下，且不用添加软连接或环境变量。所以我们可以执行上述命令。

`./configure --enable-optimizations`


终于可以开始编译：

`make && make install`

8、最后验证是否成功。

python3 -V
pip3 -V


如果没成功 配置路径

### 将python库的路径写到/etc/ld.so.conf配置中

`vim /etc/ld.so.conf.d/python3.conf`

#添加python库路径;因为我们开始把python的编译后的路径设置在/usr/local/python3.7.6;所以python库的路径

`/usr/local/python3.7.6/lib` #安装后路径

`ldconfig`    #修改完成后&#xff0c;输入ldconfig 启动配置

### 建立软链接

```
rm -rf /usr/bin/python3     #删除原文件
rm -rf /usr/bin/pip3        #删除原文件
ln -s /usr/local/python3.7.6/bin/python3.7 /usr/bin/python3
ln -s /usr/local/python3.7.6/bin/pip3.7 /usr/bin/pip3
```
### 查询版本号安装PIP

python3 -V

#### 参考链接

1 [CENTOS8.2安装PYTHON3.7](https://www.freesion.com/article/85451115360/)


