## 自建Web终端服务

> 这里展示了如何通过其他手段，建立terminal访问远程主机SSH等服务需要



### tty-share

> [包管理页面](https://packages.debian.org/bookworm/amd64/devel/tty-share)

安装方式

```bash
sudo apt-get install tty-share
```

使用方式

```bash
# 运行后，会生成一个秘密URL，您可以通过任何浏览器访问此URL来操作机器的终端
tty-share
```



### WSSH

> [项目地址](https://github.com/huashengdun/webssh)
>
> [DEMO页面](https://webssh.huashengdun.org/)

本地部署：

```bash
# python方式安装
pip install webssh
# 默认参数启动，启动后直接浏览器访问127.0.0.1:8888
wssh
# 指定参数
wssh --port=8080 --sslport=4433 --certfile='cert.crt' --keyfile='cert.key' --xheaders=False --policy=reject

```

容器部署：需要先部署docker以及docker-compose软件

1. Clone项目
   ```bash
   git clone git@github.com:huashengdun/webssh.git
   ```

2. docker-compose（打包+运行）方式：

   ```bash
   docker-compose up -d
   ```

3. 如果需要独立打包为一个镜像：
   ```bash
   # -t 后的标签可以填写为自己需要的镜像名
   docker build -t harbor.zeus-netlab.com/library/webssh:v1.6.3 -f Dockerfile .
   ```

4. 然后运行
   ```bash
   docker-compose up -d
   ```

如果需要反向代理，需要添加websocket支持，例如：

```nginx
location / {
    proxy_pass http://127.0.0.1:8888;
    proxy_http_version 1.1;
    proxy_read_timeout 300;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
    proxy_set_header Host $http_host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Real-PORT $remote_port;
}
```





### ttyd

> [项目地址](https://github.com/tsl0922/ttyd)

安装：

```bash
wget https://github.com/tsl0922/ttyd/releases/download/1.7.7/ttyd.x86_64
chmod +x ttyd.x86_64
sudo mv ttyd.x86_64 /usr/local/bin/ttyd
```

启动方式：

```bash
# 基本启动，监听8080端口
ttyd -p 8080 bash

# 更安全的启动方式，仅监听本地或内网
ttyd -p 8080 -i 机器A的内网IP bash
# 例如: ttyd -p 8080 -i 192.168.1.100 bash
```



### ShellInABox

安装：

```bash
sudo apt update && sudo apt install shellinabox
```

使用方式：

```bash
# 默认参数启动的话访问端口为4200
sudo systemctl start shellinabox
```



### PyXtermJS 

> [项目地址](https://github.com/cs01/pyxtermjs)

安装：

```bash
python3 -m pip install pyxtermjs
```

使用：创建python脚本运行

```python
from pyxtermjs import app
app.run(host='0.0.0.0', port=8080) 
```

