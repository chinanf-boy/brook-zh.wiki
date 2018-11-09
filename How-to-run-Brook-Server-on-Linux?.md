### 首先

1.  您必须拥有 Linux(VPS 或机器).[What is Linux VPS?](https://www.google.com/search?q=-baidu%20linux+vps)
2.  确保您可以进入 Linux.[What is SSH?](https://en.wikipedia.org/wiki/Secure_Shell)
3.  SSH 进入你的 Linux.
4.  下载`brook`:`$ wget [Brook Server for Linux]`(可以在[here](https://github.com/txthinking/brook#download)找到文件链接)
5.  让 brook 可执行:`$ chmod +x brook`

### 启动 brook

- 开始 brook:`$ ./brook server -l :9999 -p password`
  - 这将侦听 TCP/UDP 端口 9999,您可以选择其他端口
  - 如果您的 Linux 启用了软防火墙,请确保它允许同时使用 TCP/UDP 9999 端口.
  - 如果您的 Linux 有硬防火墙,请确保它允许 TCP/UDP 9999 端口.
  - **不要忘记允许 UDP 端口,否则 Brook Android 客户端 根本不会工作.**
- 停止 brook:按`Control + C`

### 在后台运行

- 在后台启动并运行`$ nohup ./brook server -l :9999 -p password &`
  - 如果您的 Linux 启用了软防火墙,请确保它允许同时使用 TCP/UDP 9999 端口.
  - 如果您的 Linux 有硬防火墙,请确保它允许 TCP/UDP 9999 端口.
  - **不要忘记允许 UDP 端口,否则 Brook Android 客户端 根本不会工作.**
- 停后台`$ killall brook`
