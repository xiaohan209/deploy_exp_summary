# FFmpeg

> - [官方页面](https://ffmpeg.org/)
> - [Github镜像页面](https://github.com/FFmpeg/FFmpeg)
> - [预编译的二进制文件](https://github.com/BtbN/FFmpeg-Builds/releases)

## 介绍

FFmpeg 是一套开源的、跨平台的音视频处理解决方案，用于录制、转换和流式传输音视频。项目名称中的“FF”代表“Fast Forward”（快进），“mpeg”则指 Moving Picture Experts Group（动态图像专家组）。

该项目由 Fabrice Bellard 发起开发，2004年至2015年由 Michael Niedermayer 维护，目前是一套采用 LGPL/GPL 协议的开源计算机程序，支持 Linux、Windows、macOS 等多平台运行。FFmpeg 被广泛应用于视频网站、播放器、编码器等多种场景，是目前最强大的音视频处理开源软件之一。

### 核心特性与功能

#### 基础功能

- **视频/音频格式转换**：轻松实现多种视频格式之间的相互转换（如 wma、rm、avi、mod 等）
- **视频/音频编解码**：内置丰富的音视频编解码技术
- **视频采集**：可采集视频采集卡、USB摄像头的图像，支持屏幕录制
- **视频截图**：截取指定时间的缩略图、静态图和动态图
- **流媒体传输**：支持以 RTP 方式将视频流传送给支持 RTSP 的流媒体服务器，支持直播应用
- **GPU 加速**：支持硬件加速处理

#### 支持的格式和编解码器

FFmpeg 支持几乎所有主流的音视频格式：

|    类别    |                支持的格式/编码                 |
| :--------: | :--------------------------------------------: |
|  视频编码  | H.264/AVC、H.265/HEVC、VP8、VP9、AV1、MPEG4 等 |
|  音频编码  |             AAC、MP3、Opus、AC3 等             |
|  容器格式  |        MP4、MKV、WebM、FLV、AVI、MOV 等        |
| 流媒体协议 |            RTMP、HLS、DASH、RTSP 等            |

#### 核心开发库

| 库名称            | 功能描述                                                     |
| :---------------- | :----------------------------------------------------------- |
| **libavcodec**    | 编解码库，实现多媒体领域绝大部分常用的编解码格式             |
| **libavformat**   | 封装格式处理库，实现多种封装和解封装（如 flv、mp4、ts、rtmp、rtsp 等） |
| **libavfilter**   | 滤镜库，提供音频、视频、字幕等滤镜处理框架                   |
| **libavdevice**   | 设备处理库，读取或输出到多媒体设备                           |
| **libavutil**     | 工具库，提供通用辅助功能                                     |
| **libswscale**    | 视频图像转换模块，支持图像缩放和格式转换（如 yuv 转 rgb）    |
| **libswresample** | 音频转换模块，支持音频重采样、声道变换等                     |

## 安装说明

系统版本：Ubuntu 24.04

FFmpeg版本：8.1

安装步骤：

1. 下载源码
   ```bash
   # 下载ffmpeg源码(根据版本选择链接，也可以直接从github镜像页拉取)
   wget https://ffmpeg.org/releases/ffmpeg-8.1.tar.xz
   # 解压缩
   tar -xvJf ffmpeg-8.1.tar.xz
   # 进入FFmpeg目录
   cd ffmpeg-8.1
   ```

   

2. 安装编译需要的工具
   ```bash
   sudo apt update
   sudo apt install -y \
       autoconf \
       automake \
       build-essential \
       cmake \
       git \
       libass-dev \
       libfreetype6-dev \
       libgnutls28-dev \
       libmp3lame-dev \
       libopus-dev \
       libtool \
       libvorbis-dev \
       libvpx-dev \
       libx264-dev \
       libx265-dev \
       nasm \
       pkg-config \
       texinfo \
       yasm \
       zlib1g-dev
   ```

   

3. 对FFmpeg进行编译配置：其中`--prefix`可以指定之后安装的目录

   ```bash
   ./configure \
       --prefix=/usr/local \
       --enable-gpl \
       --enable-version3 \
       --enable-nonfree \
       --enable-shared \
       --disable-static \
       --disable-debug \
       --enable-libass \
       --enable-libfreetype \
       --enable-libmp3lame \
       --enable-libopus \
       --enable-libvorbis \
       --enable-libvpx \
       --enable-libx264 \
       --enable-libx265 \
       --enable-openssl
   ```

   如果要启用硬件加速，在configure的时候可以加入其它参数：

   | 显卡类型            | Configure参数                       | 说明                                            |
   | ------------------- | ----------------------------------- | ----------------------------------------------- |
   | **NVIDIA 显卡**     | `--enable-nvenc`                    | 启用 NVIDIA 的 NVENC 硬件编码器                 |
   | **Intel 核显/独显** | `--enable-libmfx` 或 `--enable-qsv` | 启用 Intel 的 Quick Sync Video 技术             |
   | **AMD 显卡**        | `--enable-amf`                      | 启用 AMD 的 Advanced Media Framework            |
   | **Linux 通用 API**  | `--enable-vaapi`                    | 启用 Video Acceleration API，可在多种硬件上使用 |

4. 用make进行编译
   ```bash
   # 开始编译
   make -j$(nproc)
   # 安装编译好的文件到指定位置
   sudo make install
   ```

5. 验证安装的库
   ```bash
   # 如果安装到非系统默认库路径/usr/local/lib，则需要刷新动态链接库缓存
   sudo ldconfig
   # 验证库是否被正确识别
   lfconfig -p | grep libav
   ```

   如果安装到了其他目录，例如`/opt/ffmpeg/lib`，则需要
   ```bash
   # 方式1：添加路径到 /etc/ld.so.conf.d/
   echo "/opt/ffmpeg/lib" | sudo tee /etc/ld.so.conf.d/ffmpeg.conf
   sudo ldconfig
   # 方式2：运行时通过环境变量指定
   export LD_LIBRARY_PATH=/opt/ffmpeg/lib:$LD_LIBRARY_PATH
   ```

6. 验证一下是否安装成功

   ```bash
   ffmpeg --version
   ffmpeg -encoders | grep libx264
   ffmpeg -encoders | grep libx265
   ```

   

7. 