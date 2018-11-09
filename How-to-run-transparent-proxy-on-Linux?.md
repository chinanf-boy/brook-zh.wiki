
Brook透明代理基于[Linux tproxy](https://www.kernel.org/doc/Documentation/networking/tproxy.txt)

### 首先

1.  你已经有了一个Brook服务器,`$ brook server...`
2.  你有一个Linux盒子,通常为linux路由器

### Linux盒子:

#### 1.启用前瞻

```
sudo sysctl -w net.ipv4.ip_forward=1
sudo sysctl -w net.ipv6.conf.all.forwarding=1
```

#### 2.路由表

```
sudo ip rule add fwmark 1 lookup 100
sudo ip route add local 0.0.0.0/0 dev lo table 100
```

#### 3. iptables

```
sudo iptables -t mangle -F
sudo iptables -t mangle -X

sudo iptables -t mangle -A PREROUTING -d 0.0.0.0/8 -j RETURN
sudo iptables -t mangle -A PREROUTING -d 10.0.0.0/8 -j RETURN
sudo iptables -t mangle -A PREROUTING -d 127.0.0.0/8 -j RETURN
sudo iptables -t mangle -A PREROUTING -d 169.254.0.0/16 -j RETURN
sudo iptables -t mangle -A PREROUTING -d 172.16.0.0/12 -j RETURN
sudo iptables -t mangle -A PREROUTING -d 192.168.0.0/16 -j RETURN
sudo iptables -t mangle -A PREROUTING -d 224.0.0.0/4 -j RETURN
sudo iptables -t mangle -A PREROUTING -d 240.0.0.0/4 -j RETURN
sudo iptables -t mangle -A PREROUTING -d BROOK_SERVER_IP -j RETURN

sudo iptables -t mangle -A PREROUTING -p tcp -m socket -j MARK --set-mark 1
sudo iptables -t mangle -A PREROUTING -p tcp -j TPROXY --tproxy-mark 0x1/0x1 --on-port 1080
sudo iptables -t mangle -A PREROUTING -p udp -m socket -j MARK --set-mark 1
sudo iptables -t mangle -A PREROUTING -p udp -j TPROXY --tproxy-mark 0x1/0x1 --on-port 1080
```

#### 启动brook

```
sudo brook tproxy -l :1080 -s BROOK_SERVER_ADDRESS -p PASSWORD
```

> 替换成自个的 `BROOK_SERVER_IP,BROOK_SERVER_ADDRESS,PASSWORD`

### 在你的电脑

-   将网关设置为Linux盒子IP
-   将DNS服务器设置为8.8.8.8(或任何其他工作DNS服务器)
