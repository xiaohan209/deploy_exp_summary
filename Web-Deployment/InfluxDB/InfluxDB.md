# InfluxDB

## 介绍

## 安装

### apt安装

> 官方下载指南: <https://portal.influxdata.com/downloads/>

**系统版本：Ubuntu 20.04 focal**

1. 获取官方gpg密钥：
   
   ```bash
   # 下载密钥
   wget -q https://repos.influxdata.com/influxdata-archive_compat-exp2029.key -O influxdata.key
   # 添加密钥
   cat influxdata.key | gpg --dearmor | sudo tee /etc/apt/trusted.gpg.d/influxdata.gpg > /dev/null
   ```
   
2. 添加官方存储库：
   
   ```bash
   # 添加到sources.list.d中
   echo 'deb [signed-by=/etc/apt/trusted.gpg.d/influxdata.gpg] https://repos.influxdata.com/ubuntu stable main' | sudo tee /etc/apt/sources.list.d/influxdata.list
   # DEB822
   Types: deb
   URIs: https://mirrors.tuna.tsinghua.edu.cn/influxdata/ubuntu/
   Suites: stable
   Components: main
   Signed-By: /etc/apt/trusted.gpg.d/influxdata.gpg
   ```
   
3. 下载最新版本influxdb：
   
   ```bash
   sudo apt-get update && sudo apt-get install influxdb2
   ```

## 使用

