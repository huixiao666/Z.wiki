请配合视频教程食用：https://youtu.be/ghAJ7XmdeFI

检测服务器状态

Vultr VPS服务器开通后，有机率会分配到被墙的IP，但胜在Vultr是按时计费的，所以可以随时销毁机器进行新IP分配（新建的机器要5分钟后才能执行销毁）。

机器开通后大概3-5分钟（一定要3-5分钟后再检测，刚新建的机器初始化中），复制机器的IP到以下网址进行ping检测，如可以检测通过就代表这个IP可用，否则，销毁机器，按前面新建机器的步骤重新来一次，再检测IP，直到IP可用。 PING工具：[ping工具（检测服务器IP是否可用）](https://ping.chinaz.com/)

# SSH连接工具

任选其中一个即可

FinalShell(推荐):[FinalShell下载](http://www.hostbuf.com/t/988.html)

MobaXterm:[MobaXterm官网](https://mobaxterm.mobatek.net/)

安装X-ui面板并配置节点

1、必要更新操作(Debian/Ubuntu)

<div class="snippet-clipboard-content notranslate position-relative overflow-auto" data-snippet-clipboard-copy-content="apt update -y && apt install -y curl wget"><pre class="notranslate"><code>apt update -y && apt install -y curl wget</code></pre></div>

**注意：**如果是centos系统，则分别运行yum update -y和yum install -y curl socat wget

关闭防火墙(vultr需要手动关闭)

<div class="snippet-clipboard-content notranslate position-relative overflow-auto" data-snippet-clipboard-copy-content="sudo ufw disable"><pre class="notranslate"><code>sudo ufw disable</code></pre></div>

2、安装x-ui

感谢github FranzKafkaYu大佬开发如此好用的一键脚本

<div class="snippet-clipboard-content notranslate position-relative overflow-auto" data-snippet-clipboard-copy-content="bash <(curl -Ls https://raw.githubusercontent.com/FranzKafkaYu/x-ui/master/install.sh)"><pre class="notranslate"><code>bash <(curl -Ls https://raw.githubusercontent.com/FranzKafkaYu/x-ui/master/install.sh)</code></pre></div>

手动开放端口

Vultr目前机器只默认开放SSH端口22，其它一些端口全部需要手动开放，依次复制以下命令运行就行!注意，以下操作仅适用于Ubuntu 20.04版本系统，请在Vultr部署时选择这个版本系统
首先，需要安装防火墙，复制以下命令到ssh中运行就行

<div class="snippet-clipboard-content notranslate position-relative overflow-auto" data-snippet-clipboard-copy-content="apt-get install firewalld -y && firewall-cmd --zone=public --add-port=22/tcp --permanent && firewall-cmd --reload"><pre class="notranslate"><code>apt-get install firewalld -y && firewall-cmd --zone=public --add-port=22/tcp --permanent && firewall-cmd --reload</code></pre></div>

根据你获取的节点信息，记下节点信息中的端口（port）号，将记下的端口号替换到下方命令中的『端口』两字中，即是完整命令，运行即可、当然，x-ui面板的端口首先要开放

<div class="snippet-clipboard-content notranslate position-relative overflow-auto" data-snippet-clipboard-copy-content="firewall-cmd --zone=public --add-port=端口/tcp --permanent && firewall-cmd --reload"><pre class="notranslate"><code>firewall-cmd --zone=public --add-port=端口/tcp --permanent && firewall-cmd --reload</code></pre></div>

注意，后续如果重新配置节点信息，端口有变动，切记重新运行以上放行端口的命令，不然会导致节点无法使用，切记

参考Vultr官方文档对于放行端口的说明：https://www.vultr.com/docs/firewall-quickstart-for-vultr-cloud-servers/

管理面板

安装完成后，输入 x-ui 就能看到管理面板，如下图片所示，可以重新查看面板信息 图像
![](https://files.catbox.moe/xklmji.png)

BBR加速

内置bbr加速，输入x-ui显示菜单，输入数字15即可自动一键安装bbr加速，提升科学上网速度。
图像
![](https://files.catbox.moe/9ym7cj.png)

或者使用以下脚本安装bbr： 四合一 BBR Plus / 原版BBR / 魔改BBR一键脚本（Centos 7, Debian 8/9, Ubuntu 16/18 测试通过）

<div class="snippet-clipboard-content notranslate position-relative overflow-auto" data-snippet-clipboard-copy-content="wget -N --no-check-certificate "https://raw.githubusercontent.com/chiakge/Linux-NetSpeed/master/tcp.sh" && chmod +x tcp.sh && ./tcp.sh"><pre class="notranslate"><code>wget -N --no-check-certificate "https://raw.githubusercontent.com/chiakge/Linux-NetSpeed/master/tcp.sh" && chmod +x tcp.sh && ./tcp.sh</code></pre></div>

客户端下载

V2Ray-windows客户端：[v2rayN下载](https://github.com/2dust/v2rayN/releases)

IOS：App Store中，登录非国区账号，安装Shadowrocket小火箭（推荐，协议支持全面、便宜）

不管是iPad平板还是iPhone手机，比较推荐的科学上网软件必定是：Shadowrocket，但是需要注册一个非国区或美区账号才能进行购买，目前是2.99美刀约20块人民币，注册美区账号和充值购买也非常简单，请参考以下两篇文章。

如何注册美区Apple ID:https://zhuanlan.zhihu.com/p/635054054

美区账号如何充值：https://zhuanlan.zhihu.com/p/636121931

安卓：[V2RayNG](https://github.com/2dust/v2rayNG)

苹果MAC OS：[V2RayU下载](https://github.com/yanue/V2rayU/releases)

结尾
一郑重声明：请合理使用科学上网于学习知识、外贸或科研工作方面，遵守相关规定