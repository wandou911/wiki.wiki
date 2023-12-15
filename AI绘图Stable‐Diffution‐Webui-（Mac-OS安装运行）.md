1. 软硬件需求：

你要有一台mac电脑，系统是m1或者m2，内存8g以上（越大越好，越大越快）。

硬盘可用空间最低10G以上，最好30G以上。

需要能够流畅访问内外网。

2. 安装homebrew

打开terminal终端（command + 空格键，输入terminal，回车打开），安装homebrew。（如果已经安装，可跳到下一步）

在terminal内复制执行下面这段代码（官方版）：

`/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"`

如果网络问题一直没反应或者报错，可以用国内镜像版：

`/bin/bash -c "$(curl -fsSL https://gitee.com/ineo6/homebrew-install/raw/master/install.sh)"`

检测是否安装成功homebrew

`brew -v`

如果会显示homebrew的版本信息，则安装成功。

3. 安装python

打开一个新的terminal终端窗口并运行：

`brew install cmake protobuf rust python@3.10 git wget`

4. 安装stable-diffusion-webui
如果未安装git的，先安装git。

Terminal内运行：

brew install git
接着用git 把stable diffusion webui的github开源程序全部克隆到自己的mac电脑本地，terminal内执行：

git clone https://github.com/AUTOMATIC1111/stable-diffusion-webui
5. 下载ai绘图基础模型

这里以stable diffusion 2.0训练模型为例

在[https://huggingface.co/stabilityai/stable-diffusion-2](https://huggingface.co/stabilityai/stable-diffusion-2)页面的“file” tag里面找到并下载768-v-ema.ckpt。

下载好后，把下载好的ckpt文件放在“你的用户名”> Stable-diffusion-webui>Models>Stable-diffusion文件夹里。

6. 运行stable-diffusion-webui

用terminal进入stable-diffusion-webui的文件夹。运行

`cd stable-diffusion-webui`

打开stable-diffusion-webui，运行

`./webui.sh`

直到terminal 显示

“Running on local URL: [http://127.0.0.1:7860](https://link.zhihu.com/?target=http%3A//127.0.0.1%3A7860)
To create a public link, set `share=True` in `launch()`. ”

7. 打开stable-diffusion-webui网页版

注意不要关闭terminal小窗，打开浏览器(safari或者chrome)后输入

[http://127.0.0.1:7860](https://link.zhihu.com/?target=http%3A//127.0.0.1%3A7860)，即可访问本地网页版的stable diffusion webui

常见问题：

1 报错：AsyncConnectionPool.__init__() got an unexpected keyword argument 'socket_options' 

修改：进入stable-diffusion-webui目录 
找到 requirements_versions.txt文件并打开 最底部添加 "httpx==0.24.1" 

重新运行：`./webui.sh`



参考链接 [手把手教你安装运行AI绘图Stable-Diffution-Webui（Mac OS篇）](https://zhuanlan.zhihu.com/p/609577723)