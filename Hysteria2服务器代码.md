```listen: :8443

acme:
  domains:
    - a.com
  email: your@qq.com

quic:
  initStreamReceiveWindow: 8388608 
  maxStreamReceiveWindow: 8388608 
  initConnReceiveWindow: 20971520 
  maxConnReceiveWindow: 20971520 
  maxIdleTimeout: 30s 
  maxIncomingStreams: 1024 
  disablePathMTUDiscovery: false

bandwidth:
  up: 1 gbps
  down: 1 gbps

auth:
  type: password
  password: ixzBrY88rgx5AfQX3kKXyQFuAT4tUPvEHYgs6teeDmQX8AYEK2

masquerade:
  type: proxy
  proxy:
    url: https://www.bing.com/
    rewriteHost: true

resolver:
  type: udp 
  udp:
    addr: 8.8.4.4:53 
    timeout: 4s

obfs:
  type: salamander
  salamander:
    password: 46YkL9367LwPLhHtGgA8Qo4jQPaeJpiogP3V7vr3Ra1W4oMT2i

transport:
  udp:
    hopInterval: 30s```