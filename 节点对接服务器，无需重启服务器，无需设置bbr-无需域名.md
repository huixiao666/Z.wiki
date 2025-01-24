                节点服务器连接到---->另一台的机场面板服务器 
(我用的是vultr服务器-->共享cpu-->亚洲-->Ubuntu22.04 LTS x64-->AMD 高性能1G虚cpu/1G内存/25G固态/2T流量-->取消自动备份)

第一步 必要更新操作(Debian/Ubuntu)

<div class="snippet-clipboard-content notranslate position-relative overflow-auto" data-snippet-clipboard-copy-content="apt update -y && apt install -y curl socat  wget"><pre class="notranslate"><code>apt update -y && apt install -y curl socat  wget</code></pre></div>


第二步 关闭防火墙(vultr需要手动关闭)

<div class="snippet-clipboard-content notranslate position-relative overflow-auto" data-snippet-clipboard-copy-content="sudo ufw disable"><pre class="notranslate"><code>sudo ufw disable</code></pre></div>


第三步 搭建xrayr架构


<div class="snippet-clipboard-content notranslate position-relative overflow-auto" data-snippet-clipboard-copy-content="bash <(curl -Ls https://raw.githubusercontent.com/XrayR-project/XrayR-release/master/install.sh)"><pre class="notranslate"><code>bash <(curl -Ls https://raw.githubusercontent.com/XrayR-project/XrayR-release/master/install.sh)</code></pre></div>


第四步 手动开放Vultr VPS服务器22端口


<div class="snippet-clipboard-content notranslate position-relative overflow-auto" data-snippet-clipboard-copy-content="apt-get install firewalld -y && firewall-cmd --zone=public --add-port=22/tcp --permanent && firewall-cmd --reload"><pre class="notranslate"><code>apt-get install firewalld -y && firewall-cmd --zone=public --add-port=22/tcp --permanent && firewall-cmd --reload</code></pre></div>


第五步 手动开放端口首先要开放（设置连接端口和服务器端口可以一样的）比如我设置了2085


<div class="snippet-clipboard-content notranslate position-relative overflow-auto" data-snippet-clipboard-copy-content="firewall-cmd --zone=public --add-port=端口/tcp --permanent && firewall-cmd --reload"><pre class="notranslate"><code>firewall-cmd --zone=public --add-port=端口/tcp --permanent && firewall-cmd --reload</code></pre></div>


第六步 打开 /etc/XrayR/config.yml文件


51行比如--->FallBackConfigs:  # Support multiple fallbacks

51行以下全部删掉即可


第七步 机场面板设置

节点地址--->任何服务器应该都可以--->机场服务器都可以设置


连接端口和服务器端口--->2085   (看第五步)


第八步 设置这几行即可（经常修改代码的小盆友都知道怎么修改了）

  - PanelType: "SSpanel" # Panel type: SSpanel, NewV2board, PMpanel, Proxypanel, V2RaySocks, GoV2Panel, BunPanel

    ApiConfig:

      ApiHost: "http://127.0.0.1:667"

      ApiKey: "123"

      NodeID: 41

      NodeType: V2ray # Node type: V2ray, Vmess, Vless, Shadowsocks, Trojan, Shadowsocks-Plugin


第九步 重启XrayR


<div class="snippet-clipboard-content notranslate position-relative overflow-auto" data-snippet-clipboard-copy-content="xrayr restart"><pre class="notranslate"><code>xrayr restart</code></pre></div>
