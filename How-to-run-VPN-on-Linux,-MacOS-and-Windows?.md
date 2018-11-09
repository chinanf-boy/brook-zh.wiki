### 首先

1.  你已经有一个 Brook 服务器, `$ brook server......`

### Linux / MacOS 

```
$ sudo brook vpn -l 127.0.0.1:1080 -s server_address:port -p password
```

### Windows

1.  下载并安装[TAP-windows](https://swupdate.openvpn.org/community/releases/tap-windows-9.21.2.exe)[a].重启你的电脑.
2.  以管理员身份运行 CMD
3.  启动 brook
    ```
    > cd path\to\brook
    > brook vpn -l 127.0.0.1:1080 -s server_address:port -p password --defaultGateway your_default_gateway
    ```
    > 如果你想用它来玩游戏.您必须确保您的网络到服务器稳定.<br/>某些国家/地区的 Windows 操作系统会随机阻止连接。仅v安装美国版 Windows 操作系统，并禁用防火墙,隐私选项,位置等.

---

[a]: https://openvpn.net/index.php/open-source/downloads.html
