更新系统软件

apt update -y && apt install -y curl socat wget



关闭防火墙(vultr需要手动关闭)

sudo ufw disable



BBR加速

bash <(curl -sL kejilion.sh)



我选择以下

5-->5

5-->21



安装hy2

bash <(curl -fsSL https://get.hy2.sh/)



设置开机自启， 并立即启动服务。

systemctl enable --now hysteria-server.service



重启服务， 通常在修改配置文件后执行。

systemctl restart hysteria-server.service



查询服务状态。

systemctl status hysteria-server.service



查询服务端日志。

journalctl --no-pager -e -u hysteria-server.service



端口跳跃

# IPv4

iptables -t nat -A PREROUTING -i eth0 -p udp --dport 20000:50000 -j REDIRECT --to-ports 443

iptables -t nat -A PREROUTING -i eth0 -p udp --dport 20000:50000 -j REDIRECT --to-ports 8443

# IPv6

ip6tables -t nat -A PREROUTING -i eth0 -p udp --dport 20000:50000 -j REDIRECT --to-ports 443

ip6tables -t nat -A PREROUTING -i eth0 -p udp --dport 20000:50000 -j REDIRECT --to-ports 8443





Hysteria2服务器我的配置

里面有：

默认的流和连接接收窗口大小分别为 8MB 和 20MB

Brutal拥塞控制算法 

混淆密码 

传输 (Transport)QUIC 连接使用的底层协议

DNS解析

伪装masquerade 

proxy 作为一个反向代理，从另一个网站提供内容。



`listen: :8443`



`acme:`

 `domains:`

  `- 域名`

 `email: your@qq.com`



`quic:`

 `initStreamReceiveWindow: 8388608 `

 `maxStreamReceiveWindow: 8388608 `

 `initConnReceiveWindow: 20971520 `

 `maxConnReceiveWindow: 20971520 `

 `maxIdleTimeout: 30s `

 `maxIncomingStreams: 1024 `

 `disablePathMTUDiscovery: false`



`bandwidth:`

 `up: 1 gbps`

 `down: 1 gbps`



`auth:`

 `type: password`

 `password: 密码`



`masquerade:`

 `type: proxy`

 `proxy:`

  `url: https://www.bing.com/`

  `rewriteHost: true`



`resolver:`

 `type: udp `

 `udp:`

  `addr: 8.8.4.4:53 `

  `timeout: 4s`



`obfs:`

 `type: salamander`

 `salamander:`

  `password: 密码`



`transport:`

 `udp:`

  `hopInterval: 30s`