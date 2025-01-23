                # 节点服务器连接到---->另一台的机场面板服务器

第一步 必要更新操作(Debian/Ubuntu)

`apt update -y && apt install -y curl socat  wget`


第二步 关闭防火墙(vultr需要手动关闭)

`sudo ufw disable`

第三步 搭建xrayr架构
`bash <(curl -Ls https://raw.githubusercontent.com/XrayR-project/XrayR-release/master/install.sh)`

第四步 手动开放Vultr VPS服务器22端口

`apt-get install firewalld -y && firewall-cmd --zone=public --add-port=22/tcp --permanent && firewall-cmd --reload`

第五步 手动开放端口首先要开放（设置连接端口和服务器端口可以一样的）比如我设置了2085

firewall-cmd --zone=public --add-port=端口/tcp --permanent && firewall-cmd --reload

第六步 打开 /etc/XrayR/config.yml文件

51行比如--->FallBackConfigs:  # Support multiple fallbacks
51行以下全部删掉即可

第七步 机场面板设置
节点地址--->任何服务器都可以--->机场服务器都可以设置

连接端口和服务器端口--->2085   (看第五步)


第八步 设置这几行即可（经常修改代码的小盆友都知道怎么修改了）

  - PanelType: "SSpanel" # Panel type: SSpanel, NewV2board, PMpanel, Proxypanel, V2RaySocks, GoV2Panel, BunPanel
    ApiConfig:
      ApiHost: "http://127.0.0.1:667"
      ApiKey: "123"
      NodeID: 41
      NodeType: V2ray # Node type: V2ray, Vmess, Vless, Shadowsocks, Trojan, Shadowsocks-Plugin

第九步 重启XrayR

`xrayr restart`