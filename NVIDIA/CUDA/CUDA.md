# CUDA

> [官网链接](https://developer.nvidia.com/)





部署安装

### 驱动安装

> [驱动下载网站](https://www.nvidia.cn/drivers/lookup/)

#### Ubuntu：



1. 检测是否有驱动：

    ```bash
    ubuntu-drivers devices
    ```

2. 安装驱动：

    ```bash
    # 按照提示信息选择合适的驱动版本
    sudo apt install nvidia-driver-XXX
    ```









### CUDA 安装

> [CUDA下载链接](https://developer.nvidia.com/cuda-toolkit-archive)
>
> 参考blog：
>
> - <https://blog.csdn.net/weixin_57669670/article/details/143416300>
> - https://blog.csdn.net/KRISNAT/article/details/134870009
> - https://blog.csdn.net/h3c4lenovo/article/details/119003405
> - https://blog.csdn.net/weixin_37926734/article/details/123033286
> - https://zhuanlan.zhihu.com/p/691711768
> - https://zhuanlan.zhihu.com/p/15908700359
> - https://blog.csdn.net/kingfoulin/article/details/98872965
> - https://blog.csdn.net/qq_42406643/article/details/109545766

1. 查看当前驱动版本
   - Windows系统查看驱动：点击

   - Linux系统查看驱动：右上角为CUDA支持的最高版本
     ```bash
     nvidia-smi # 如果没有则需要先安装驱动
     +-----------------------------------------------------------------------------------------+
     | NVIDIA-SMI 555.42.02              Driver Version: 555.42.02      CUDA Version: 12.5     |
     |-----------------------------------------+------------------------+----------------------+
     | GPU  Name                 Persistence-M | Bus-Id          Disp.A | Volatile Uncorr. ECC |
     | Fan  Temp   Perf          Pwr:Usage/Cap |           Memory-Usage | GPU-Util  Compute M. |
     |                                         |                        |               MIG M. |
     |=========================================+========================+======================|
     |   0  NVIDIA GeForce RTX 4070 Ti     Off |   00000000:01:00.0 Off |                  N/A |
     |  0%   35C    P8             12W /  285W |     221MiB /  12282MiB |      0%      Default |
     |                                         |                        |                  N/A |
     +-----------------------------------------+------------------------+----------------------+
     
     +-----------------------------------------------------------------------------------------+
     | Processes:                                                                              |
     |  GPU   GI   CI        PID   Type   Process name                              GPU Memory |
     |        ID   ID                                                               Usage      |
     |=========================================================================================|
     |    0   N/A  N/A      1220      G   /usr/lib/xorg/Xorg                             80MiB |
     |    0   N/A  N/A      1468      G   /usr/bin/gnome-shell                          122MiB |
     +-----------------------------------------------------------------------------------------+
     ```
     

2. 根据驱动版本安装支持的CUDA版本，保证驱动支持的CUDA版本高于下载的CUDA版本：

   根据[CUDA下载链接](https://developer.nvidia.com/cuda-toolkit-archive)中的提示选择需要的版本，点击指定版本CUDA后选择操作系统选项，下载CUDA

3. 安装CUDA：

   - Windows直接下载安装程序，运行.exe即可，注意安装目录最好为默认，配置好后可以查看环境变量，应该有CUDA_PATH，CUDA_PATH_V12_4，值为C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\v12.4，有可能会有NVCUDASAMPLES_ROOT变量，不一定存在
   - Linux Ubuntu下载并安装：

     1. CUDA Base Installer安装
        ```bash
             # 本地安装包方式
             wget https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2204/x86_64/cuda-ubuntu2204.pin
             sudo mv cuda-ubuntu2204.pin /etc/apt/preferences.d/cuda-repository-pin-600
             wget https://developer.download.nvidia.com/compute/cuda/12.4.1/local_installers/cuda-repo-ubuntu2204-12-4-local_12.4.1-550.54.15-1_amd64.deb
             sudo dpkg -i cuda-repo-ubuntu2204-12-4-local_12.4.1-550.54.15-1_amd64.deb
             sudo cp /var/cuda-repo-ubuntu2204-12-4-local/cuda-*-keyring.gpg /usr/share/keyrings/
             sudo apt-get update
             sudo apt-get -y install cuda-toolkit-12-4
             # 通过网络update方式进行包管理
             wget https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2204/x86_64/cuda-keyring_1.1-1_all.deb
             sudo dpkg -i cuda-keyring_1.1-1_all.deb
             sudo apt-get update
             sudo apt-get -y install cuda-toolkit-12-4
        ```

     2. CUDA Driver Installer安装：
        ```
        sudo apt-get install -y nvidia-driver-550-open
        sudo apt-get install -y cuda-drivers-550
        ```

4. 检测是否安装成功：
   ```bash
   nvcc -V
   # 检测是否可以使用nvcc命令并显示以下信息
   # nvcc: NVIDIA (R) Cuda compiler driver
   # Copyright (c) 2005-2023 NVIDIA Corporation
   # Built on Tue_Jul_11_02:20:44_PDT_2023
   # Cuda compilation tools, release 12.2, V12.2.128
   # Build cuda_12.2.r12.2/compiler.33053471_0
   ```

   







