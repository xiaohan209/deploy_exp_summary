# Helm

## 介绍

Helm 帮助您管理 Kubernetes 应用—— Helm Chart，即使是最复杂的 Kubernetes 应用程序，都可以帮助您定义，安装和升级。

Helm Chart 易于创建、发版、分享和发布，所以停止复制粘贴，开始使用 Helm 吧。

Helm 是 [CNCF](https://cncf.io/) 的毕业项目，由 [Helm 社区](https://github.com/helm/community)维护。



复杂性管理

即使是最复杂的应用，Helm Chart 依然可以描述， 提供使用单点授权的可重复安装应用程序。

易于升级

随时随地升级和自定义的钩子消除您升级的痛苦。

分发简单

Helm Chart 很容易在公共或私有化服务器上发版，分发和部署站点。

回滚

使用 `helm rollback` 可以轻松回滚到之前的发布版本。



访问 [Helm 应用中心](https://hub.helm.sh/) 浏览公共库大量的 Charts。

## 安装

> [官网安装方式](https://helm.sh/zh/docs/intro/install/)

操作系统：Ubuntu 24.04 LTS

### 二进制包形式

1. 查看版本：到[官网release界面](https://github.com/helm/helm/releases)查找最新的版本或者指定要安装的版本

2. 下载：找到指定的二进制文件下载链接，例如：https://get.helm.sh/helm-v3.16.2-linux-amd64.tar.gz，在服务器使用wget下载
   ```bash
   # 随便指定一个文件名helm.tar.gz（也可以不指定）
   wget https://get.helm.sh/helm-v3.16.2-linux-amd64.tar.gz -O helm.tar.gz
   ```

3. 解压：
   ```bash
   # 文件路径和下载时指定的保持一致
   tar -zxvf helm.tar.gz
   # 可以看到当前路径出现了linux-amd64文件夹
   # 该文件夹内部包含以下文件，需要的是helm可执行文件
   helm  LICENSE  README.md
   ```

   

4. 添加至执行环境中：
   ```bash
   sudo mv linux-amd64/helm /usr/local/bin/helm
   ```

   

### 脚本安装

直接执行脚本安装：

```bash
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash .
```

如果遇到网络问题可以先下载到本地，然后再执行：

```bash
# 先下载（也可以在本地下载该文件，然后上传到服务器）
curl -fsSL -o get_helm.sh https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3
# 添加执行权限
chmod 700 get_helm.sh
# 执行脚本
./get_helm.sh
```



### 包管理器-APT

```bash
sudo curl https://baltocdn.com/helm/signing.asc | gpg --dearmor | sudo tee /etc/apt/keyrings/helm.gpg > /dev/null
sudo apt-get install apt-transport-https --yes
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/helm.gpg] https://baltocdn.com/helm/stable/debian/ all main" | sudo tee /etc/apt/sources.list.d/helm.list
sudo apt-get update
sudo apt-get install helm
```





## 使用

### 换源

> - https://blog.csdn.net/Bruce1114/article/details/126034972

```bash
helm repo add bitnami https://charts.bitnami.com/bitnami
# 查看当前配置的仓库地址
helm repo list
# 删除默认仓库，默认在国外pull很慢
helm repo remove stable
# 添加几个常用的仓库,可自定义名字
helm repo add stable https://kubernetes.oss-cn-hangzhou.aliyuncs.com/charts
helm repo add kaiyuanshe http://mirror.kaiyuanshe.cn/kubernetes/charts
helm repo add azure http://mirror.azure.cn/kubernetes/charts
helm repo add dandydev https://dandydeveloper.github.io/charts
helm repo add bitnami https://charts.bitnami.com/bitnami
# 搜索chart
helm search repo redis
# 拉取chart包到本地
helm pull bitnami/redis-cluster --version 8.1.2
# 安装redis-ha集群，取名redis-ha，需要指定持存储类
helm install redis-cluster bitnami/redis-cluster --set global.storageClass=nfs,global.redis.password=xiagao --version 8.1.2
# 卸载
helm uninstall redis-cluster
```

### 安装chart

> - [Helm官方应用中心](https://hub.helm.sh/)

```bash
helm search repo bitnami

helm repo update
helm install bitnami/mysql --generate-name
```

### 查看当前部署的chart

```bash
helm list
helm status mysql-1612624192
```







### 卸载

```bash
helm uninstall mysql-1612624192
```

