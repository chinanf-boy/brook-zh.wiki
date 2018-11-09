### 什么是中继服务器?

```
client <---> relay server <---> server
```

### 首先

1.  您必须拥有 Linux(VPS 或机器).[什么时 Linux VPS?](https://www.google.com/search?q=-baidu%20linux+vps)
2.  确保您可以进入 Linux.[什么是 SSH?](https://en.wikipedia.org/wiki/Secure_Shell)
3.  SSH 进入你的 Linux.
4.  下载`brook`:`$ wget [Brook 的 Linux 版本服务器]`(可以在[here](https://github.com/txthinking/brook#download)找到文件链接)
5.  让 brook 可执行:`$ chmod +x brook`

### 运行 brook 中继服务器

- 开始 brook:`$ ./brook relay -l :9999 -r server_address:port`
  - 这将侦听 TCP/UDP 端口 9999,您可以选择其他端口
  - 如果您的 Linux 启用了软防火墙,请确保它允许同时使用 TCP/UDP 9999 端口.
  - 如果您的 Linux 有硬防火墙,请确保它允许 TCP/UDP 9999 端口.
- 停止 brook: 按`Control + C`

### 后台运行 brook 中继服务器

- 在后台，启动并运行`$ nohup ./brook relay -l :9999 -r server_address:port &`
  - 如果您的 Linux 启用了软防火墙,请确保它允许同时使用 TCP/UDP 9999 端口.
  - 如果您的 Linux 有硬防火墙,请确保它允许 TCP/UDP 9999 端口.
- 停在后台中`$ killall brook`
