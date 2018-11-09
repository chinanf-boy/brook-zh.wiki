
### 什么是中继服务器?

```
client <---> relay server <---> server
```

### 首先

1.  您必须拥有Linux(VPS或机器).[What is Linux VPS?](https://www.google.com/search?q=-baidu%20linux+vps)
2.  确保您可以进入Linux.[What is SSH?](https://en.wikipedia.org/wiki/Secure_Shell)
3.  SSH进入你的Linux.
4.  下载`brook`:`$ wget [Brook Server for Linux]`(可以找到文件链接[here](https://github.com/txthinking/brook#download))
5.  让溪流可执行:`$ chmod +x brook`

### 运行brook中继服务器

-   开始小溪:`$ ./brook relay -l :9999 -r server_address:port`
    -   这将侦听TCP / UDP端口9999,您可以选择其他端口
    -   如果您的Linux启用了软防火墙,请确保它允许同时使用TCP / UDP 9999端口.
    -   如果您的Linux有硬防火墙,请确保它允许TCP / UDP 9999端口.
-   停止小溪:按`Control + C`

### 运行溪中继服务器n背景

-   在后台启动并运行`$ nohup ./brook relay -l :9999 -r server_address:port &`
    -   如果您的Linux启用了软防火墙,请确保它允许同时使用TCP / UDP 9999端口.
    -   如果您的Linux有硬防火墙,请确保它允许TCP / UDP 9999端口.
-   停在背景中`$ killall brook`
