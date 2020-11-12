### [NGROK内网穿透](https://ngrok.com)

ngrok使用方法：
1、下载: ngrok客户端
2、用命令方式启动：ngrok 80 
( 由于http模式有内存溢出bug,故如果要做下载链接请使用tcp模式或改用ngrokc客户端即可解决客户端内存溢出bug， 更多高级功能请使用配置文件 ngrok.cfg 配置， 并更改启动方式为：
ngrok -config=ngrok.cfg start-all )

ngrok服务器搭建方法:
1、下载: ngrokd服务端
2、命令方式启动：
ngrokd -domain=你的域名
备注：
a.客户端连接自己服务器的方法：
ngrok -server_addr=你域名:4443 80
b.服务端默认端口情况为：
-httpAddr=:80 -httpsAddr=:443 -tunnelAddr=:4443 
故这三个端口不能被占用，如果占用请使用相应命令指定其它端口。
例：ngrokd -domain=xx.xx -httpAddr=:81


### FRP内网穿透

frp0.9.3免费服务器信息:
连接地址为： frp.lu8.win:7000 
特权认证密码为：frp888
TCP/UDP端口范围为：10000-65535
隧道状态查询：frp.lu8.win:7500
查询帐号和密码均为：admin

frp0.16.1免费服务器信息:
连接地址为： frps.lu8.win:7100 
特权认证密码为：frp888
TCP/UDP端口范围为：10000-65535
隧道状态查询：frps.lu8.win:7600
查询帐号和密码均为：admin

备注：frp0.16.1版本的HTTP/HTTPS协议，
仅提供*.frps.lu8.win形式域名的80/443端口的使用。

FRP客户端与服务端通用脚本

注：只需要下载通用脚本即可自动下载程序。

通用脚本使用方法为：
Windows系统：双击 frp.bat
Linux系统：curl -kLs -o frp.bat https://t.cn/A62bbR3c;sh frp.bat 
mac 系统： curl -kLs -o frp.bat https://t.cn/A62bbR3c;sh frp.bat 


### N2N内网穿透
n2n可以使非同一局域网的两台或多台客户端组建成一个新的局域网。
组网条件是：超级节点、组名、密钥、IP段及子网掩码五者全部一致的情况下可组建为同一局域网。
双方启动客户端后可以实现打洞直连，如果打洞失败数据会经过超级节点中转，但仍然能成为局域网。

本站仅搭建超级节点V1版和V2版 
N2N_V1超级节点：n2n.lu8.win:10082
N2N_V2超级节点：n2n.lu8.win:10086


### [NPS内网穿透](https://github.com/ehang-io/nps)

### 参考链接

[内网穿透](https://www.lu8.win)