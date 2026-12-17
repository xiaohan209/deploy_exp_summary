# OpenCV

> [官方文档](https://docs.docker.com/compose/)
>
> [官方配置文件说明](https://docs.docker.com/compose/compose-file/)
>
> 参考博客：
>
> - <https://blog.csdn.net/pushiqiang/article/details/78682323>
> - <https://www.jianshu.com/p/c227dd28654c>
> - <https://www.jianshu.com/p/2217cfed29d7>
> - https://blog.csdn.net/qq_36148847/article/details/79427878

## 介绍



## 安装：

操作系统版本：Ubuntu 24.04

OpenCV版本：4.13.0

1. 安装依赖工具
   ```bash
   sudo apt install -y \
     build-essential cmake git pkg-config \
     libgtk-3-dev python3-dev python3-numpy\
     libavcodec-dev libavformat-dev libavutil-dev \
     libswscale-dev libswresample-dev \
     libgstreamer1.0-dev libgstreamer-plugins-base1.0-dev \
     libjpeg-dev libpng-dev libtiff-dev libwebp-dev \
     libopenexr-dev libdc1394-dev libgtk2.0-dev libgtk-3-dev\
     libv4l-dev
   ```

   

2. 下载源码
   ```bash
   # 下载源码
   wget -O opencv.tar.gz https://github.com/opencv/opencv/archive/4.13.0.tar.gz
   tar -zxvf opencv.tar.gz
   # 如果需要 extra modules（如contrib模块），可一并下载
   wget -O opencv_contrib.tar.gz https://github.com/opencv/opencv_contrib/archive/4.13.0.tar.gz
   tar -zxvf opencv_contrib.tar.gz
   # 进入编译输出文件夹
   cd opencv
   mkdir build && cd build
   ```

   

3. cmake设置编译选项
   ```bash
   cmake -D CMAKE_BUILD_TYPE=RELEASE \
         -D CMAKE_INSTALL_PREFIX=/usr/local \
         -D WITH_FFMPEG=ON \
         -D FFMPEG_ROOT=/usr/local \
         -D OPENCV_GENERATE_PKGCONFIG=ON \
         -D BUILD_EXAMPLES=OFF \
         -D BUILD_TESTS=OFF \
         -D BUILD_PERF_TESTS=OFF \
         -D WITH_GSTREAMER=ON \
         ..
   ```

   运行 cmake 命令后，注意查看输出中与 FFmpeg 相关的部分：显示Yes则说明FFmpeg被检测到
   ```bash
   --   Video I/O:
   --     FFMPEG:                      YES
   --       avcodec:                   YES (61.19.101)
   --       avformat:                  YES (61.7.100)
   --       avutil:                    YES (59.39.100)
   --       swscale:                   YES (8.3.100)
   --       avresample:                NO
   ```

   

4. 使用make进行编译并安装
   ```bash
   make -j$(nproc)
   sudo make install
   sudo ldconfig
   ```

   

5. 验证安装
   ```bash
   /usr/local/bin/opencv_version --verbose | grep -A15 "Video I/O"
   pkg-config --modversion opencv4
   pkg-config --cflags --libs opencv4
   ```

   

6. 库文件


## 使用：

