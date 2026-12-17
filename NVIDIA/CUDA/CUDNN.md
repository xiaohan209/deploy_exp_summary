# CUDNN

> [官网下载链接](https://developer.nvidia.com/cudnn-downloads?)
>
> [官网所有版本下载](https://developer.nvidia.com/cudnn-archive)

### 安装部署

> - https://blog.csdn.net/weixin_37926734/article/details/123033286
> - https://blog.csdn.net/qq_42406643/article/details/109545766
> - <https://blog.csdn.net/weixin_57669670/article/details/143416300>
> - https://blog.csdn.net/KRISNAT/article/details/134870009
> - https://blog.csdn.net/h3c4lenovo/article/details/119003405
> - https://zhuanlan.zhihu.com/p/691711768
> - https://zhuanlan.zhihu.com/p/15908700359
> - https://blog.csdn.net/kingfoulin/article/details/98872965

#### Linux Ubuntu

1. 下载安装

    ```
    wget https://developer.download.nvidia.com/compute/cudnn/9.7.1/local_installers/cudnn-local-repo-ubuntu2404-9.7.1_1.0-1_amd64.deb
    sudo dpkg -i cudnn-local-repo-ubuntu2404-9.7.1_1.0-1_amd64.deb
    sudo cp /var/cudnn-local-repo-ubuntu2404-9.7.1/cudnn-*-keyring.gpg /usr/share/keyrings/
    sudo apt-get update
    sudo apt-get -y install cudnn
    ```
    
2. 压缩包版本：
    ```bash
    tar -zxvf cudnn-11.0-linux-x64-v8.0.5.39.tgz
    cp cuda/lib64/* /usr/local/cuda-11.0/lib64/
    cp cuda/include/* /usr/local/cuda-11.0/include
    ```

    





#### Windows

直接官网链接下载exe，按照提示步骤进行安装

