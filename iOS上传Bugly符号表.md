iOS上传Bugly符号表

> 尊敬的用户，自2021年6月28日开始，将不再支持使用openApi的方式上传符号表，请使用最新的官方工具包上传，望悉知。

> api的上传方式已经不能用了，楼主有试过用最新的符号表工具上传吗，我用工具终端命令会报错
> 错误: 尝试打开文件buglyqq-upload-symbol.jar时出现意外错误

> 原因：jdk版本过高，不要安装最新jdk，卸载高版本jdk，留下jdk1.8.0就可以了。jdk版本查看及卸载自行百度

解决方案：

* 配置java jdk版本为1.8
* 上传Bugly符号表

### 配置java jdk版本为1.8

Mac下查看已安装的jdk版本及其安装目录

`/usr/libexec/java_home -V`

下载jdk1.8

这篇文章主要为在MAC苹果系统下安装JDK1.8并配置系统环境变量。
主要分为以下步骤：

* 到Oracle官网下载JDK1.8安装包。
* 打开获取到的安装包按步骤安装到系统上。
* 配置系统的环境变量。
* 验证JDK1.8是否安装成功。

#### 到Oracle官网下载JDK1.8安装包

[官网下载链接](https://www.oracle.com/java/technologies/javase/javase-jdk8-downloads.html),找到以下图：


选择接受证书协议，然后选择对应的Mac OS X一栏下载SDK,这里我说下，下载sdk必须要登录才可以下载，我没有Oracle账号，所以让安卓同事帮忙下载了，大家有需要的可以[点击这里](https://pan.baidu.com/s/1CVuWES-F1PoaV63oL3nCHQ),百度网盘提取码：c62d


#### 打开获取到的安装包按步骤安装到系统上

下载完成后，我们得到一个dmg的安装包，如下图所示，名称为jdk-8u211-macosx-x64.dmg,表示这是java8版本号为211的JDK安装包

双击dmg安装包，打开如下图所示窗口。

点击JDK 8 Update 211.pkg,后面就是傻瓜式的安装了，一直按照系统提示安装好了~

#### 配置系统的环境变量

上一步骤，实标上，我们只是把JDK1.8的文件复制到操作系统上。但是我们如果要在terminal终端上使JAVA命令，还有让其实应用知道JDK1.8环境的存在，那我们还需要配置系统的环境变量。
首先我们得知道JDK目录安装在哪里，按照下面的路径我们可以找到JDK的主目录，如下图所示。
/Library/Java/JavaVirtualMachines


jdk的真实主目录如下：

/Library/Java/JavaVirtualMachines/jdk1.8.0_211.jdk/Contents/Home

打开终端，进入当前用户的home目录：

`cd ~/`

打开.bash_profile并编辑：

`open .bash_profile`

在文件的末尾加入这一行语句：

`export JAVA_HOME=/Library/Java/JavaVirtualMachines/jdk1.8.0_211.jdk/Contents/Home`

并保存

#### 验证JDK1.8是否安装成功

终端输入：`java -version`,正确显示java版本号算安装成功~


### 上传Bugly符号表

* 下载上传工具

* 上传

#### 下载工具[https://bugly.qq.com/v2/downloads]

[下载地址：https://bugly.qq.com/v2/sdk?id=d796e9d7-0423-422f-9eb9-63b6e16ef4f9](https://bugly.qq.com/v2/sdk?id=d796e9d7-0423-422f-9eb9-63b6e16ef4f9)

#### 上传符号表

配置完成后，就可以通过命令生成符号表文件了

进入文件目录

`cd /Users/xiadalu/Downloads/buglyqq-upload-symbol`

上传指令

```
java -jar buglyqq-upload-symbol.jar -appid 64251430a0 -appkey bea7842c-c823-42ac-9b12-a30ae278c220 -bundleid A4059292149290 -version 5.3.3.25 -platform IOS -inputSymbol /Users/xiadalu/Desktop/dSYMs
```

指令参数介绍：

-appid 在bugly.qq.com上产品对应的appid

-appkey 在bugly.qq.com上产品对应的appkey

-bundleid app内的bundleid

-version App版本号 版本号+build编译号组成。如Version：5.3.3 Build：25，那版本号是：5.3.3.25

-platform 平台类型 ： IOS （注意大小写要正确）

-inputSymbol 原始符号表[dsym]所在文件夹目录地址。

看到200则表示上传成功，否则会看到错误日志信息

#### 参考链接

1 [符号表上传jar包报错](https://github.com/BuglyDevTeam/Bugly-iOS/issues/71)

2 [Mac系统安装JDK1.8及环境变量配置](https://www.jianshu.com/p/a85658902f26)

3 [腾讯bugly符号表配置](https://www.jianshu.com/p/400c933750dd)

4 [腾讯官方文档-Bugly iOS 符号表配置](https://bugly.qq.com/docs/user-guide/symbol-configuration-ios/?v=20210720142946)