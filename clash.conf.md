# Shadowsocks 协议
- name: "Shadowsocks"                    //代理节点的名字，用于代理组的配置时使用
  type: ss                               //代理节点的协议，固定为ss
  server: ss-server.com                  //代理节点的 IP 地址
  port: 10000                            //SS 服务器侦听的端口
  cipher: aes-256-cfb                    //加密方式
  password: "Shadowsocks-Password"       //SS 服务器设置的连接密码
  # udp: true                            //是否启用udp，保持默认不启用即可

# Vmess 协议
- name: "V2ray"                          //代理节点的名字，用于代理组的配置时使用
  type: vmess                            //代理节点的协议，固定为vmess
  server: v2raysvr.com                   //V2ray 服务器地址
  port: 443                              //V2ray 服务器侦听的端口
  uuid: V2ray-UUID                       //V2ray 服务器配置的UUID
  alterId: 64                            //V2ray 服务器配置的alterID
  cipher: auto
  # 以上内容为必填内容
  # 以下内容为选填内容，如果服务器工作于 WS 方式时，需要进行配置
  udp: true                              //是否开启udp 传输
  tls: true                              //WS 方式时是否开启TLS认证
  skip-cert-verify: true                 //是否忽略证书验证，自签名证书需要设置为true
  network: ws                            //使用 WS 方式连接服务器
  ws-path: /path                         //WS 方式时 V2ray 服务器设置的路径
  ws-headers:
  Host: v2ray.com                        //WS 方式时 Web 服务器侦听的主机名

# Trojan 协议
  - name: "Trojan"                       //代理节点的名字，用于代理组的配置时使用
  type: trojan                           //代理节点的协议，固定为vmess
  server: trojan.com                     //Trojan 服务器地址
  port: 443                              //Trojan 服务器地址侦听的端口
  password: trojan-password              //Trojan 服务器连接密码
  skip-cert-verify: true                 //自签名证书需设置忽略证书认证