## FRRouting

> - [官方网站](https://frrouting.org/)
> - [官方文档](https://frrouting.org/doc/)
> - [开发文档](https://docs.frrouting.org/projects/dev-guide/en/latest/)
> - [使用手册](https://docs.frrouting.org/en/latest/)
> - [官方Docker镜像地址](https://quay.io/repository/frrouting/frr?tab=tags)
> - [官方Github发布地址](https://github.com/FRRouting/frr/releases)





### 简介





### 安装方式

> [Deb类型安装方式](https://deb.frrouting.org/)
>
> [RPM安装方式](https://rpm.frrouting.org/)
>
> [Snap安装方式](https://snapcraft.io/frr)
>
> [Docker镜像](https://quay.io/repository/frrouting/frr?tab=tags)

操作系统: Ubuntu 24.04

FRR版本: 10.4.1

1. 添加官方GPG密钥：

   ```bash
   curl -s https://deb.frrouting.org/frr/keys.gpg | sudo tee /etc/apt/keyrings/frrouting.gpg > /dev/null
   ```

2. 添加存储库：

   ```bash
   # 可将frr-stable替换为frr-rc或frr-10.2等不同的版本号
   echo deb "[arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/frrouting.gpg]" https://deb.frrouting.org/frr \
        $(lsb_release -s -c) frr-stable | sudo tee -a /etc/apt/sources.list.d/frr.list
   ```

3. 下载FRR及相关组件：

   ```bash
   sudo apt update && sudo apt install frr frr-pythontools
   ```

4. 检验一下是否安装成功：

   ```bash
   # 从系统服务面看frr服务是否正确运行
   sudo systemctl status frr
   # 使用cli交互界面查看是否安装成功
   sudo vtysh
   ```

5. 后续根据需要调整FRR配置，例如要开启OSPF协议则需要在`/etc/frr/daemons`中ospfd一行修改为`ospfd=yes`

   ```bash
   # 直接字符串替换方式修改配置
   sudo sed -i 's/ospfd=no/ospfd=yes/' /etc/frr/daemons
   sudo systemctl restart frr
   ```

   





### 使用方式

#### 修改frr配置

frr运行时配置默认存储位置：`/etc/frr/frr.conf`

vtysh命令行配置默认存储位置：`/etc/frr/vtysh.conf`

FRR的组件运行配置文件：`/etc/frr/daemons`

故障诊断工具配置文件：`/etc/frr/support_bundle_commands.conf `







#### vtysh交互命令

```
# 进入系统配置环节
configure terminal
# 进入ospf界面
router ospf
	ospf router-id 1.1.1.1
	network 192.168.1.0/24 area 0
# 在FRR的vtysh中，配置是立即生效的，但需要保存到启动配置文件才能在重启后保留
# 在用户界面将更改后的配置写入文件
write memory
```

