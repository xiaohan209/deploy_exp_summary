## OPENCV

> [OpenCV官网下载链接]()
>
> [Nvidia Codec Dev下载链接](https://developer.nvidia.com/nvidia-video-codec-sdk/downloadd)以及[历史版本](https://developer.nvidia.com/video-codec-sdk-archive)



### Windows系统

> [MinGW+CMake](https://blog.csdn.net/NeoZng/article/details/122778711)
>
> [w64devkit+CMake](https://blog.csdn.net/m0_70885101/article/details/141251001)
>
> [MinGW+CMake](https://blog.csdn.net/2401_87688308/article/details/145411099)
>
> [MinGW+CMake](https://blog.huihut.com/2018/07/31/CompiledOpenCVWithMinGW64/)
>
> [CUDA+cuDNN](https://blog.csdn.net/qq_41822101/article/details/137079271)
>
> [ffmpeg+opencv+GPU支持](https://zhuanlan.zhihu.com/p/358077728)
>
> [找不到Nvidia Video Codec SDK](https://blog.csdn.net/qq_41822101/article/details/137079271)

#### Opencv下载





#### OpenCV编译



##### CMAKE_BUILD_TYPE

设置为Release，填入Release会编译发行版本的opencv包，从而去除debug信息和符号表，这可以提高性能；填入Debug则会编译debug版本的opencv（这是给需要深度开发opencv修改源码的人用的），而一般我们不需要深入opencv的源代码进行debug

##### pkg-config

这会生成一个pkg-config的路径使得pkgconfig能够自动传递库路径给g++进行编译

##### BUILD_OPENCV_WORLD

这一选项会使得生成的链接库为一个包而不是多个

##### EXTRA_MODULE

填入附加模组的地址

##### BUILD_SHARED_LIBS

构建共享库（动态库）

##### WITH_OPENGL

选择

##### ENABLE_CXX11

勾选

##### WITH_IPP

Intel芯片的优化程序

##### ENABLE_PRECOMPILED_HEADERS

不勾选

##### WITH_NVCUVID

表示是否使用GPU支持视频编解码







#### OpenCV安装







### Linux Ubuntu