1. [[#1.1 获取源码|1.1 获取源码]]
2. [[#二、编译流程|二、编译流程]]
3. [[#2.1 编译建议|2.1 编译建议]]
4. [[#2.2 安装编译器|2.2 安装编译器]]
5. [[#2.2 安装编译器#2.3 安装cmake|2.3 安装cmake]]
6. [[#2.2 安装编译器#2.4 安装依赖项|2.4 安装依赖项]]
	1. [[#openssl|openssl]]
	2. [[#ffmpeg|ffmpeg]]
	3. [[#sdl、avcodec、avutil|sdl、avcodec、avutil]]
7. [[#2.2 安装编译器#2.5 构建和编译项目|2.5 构建和编译项目]]
8. [[#三、运行服务器|三、运行服务器]]
9. [[#四、推拉流测试|四、推拉流测试]]
10. [[#四、推拉流测试#4.1 使用rtsp推流|4.1 使用rtsp推流]]

# 一、下载源码

ZLMediaKit是一个开源的流媒体服务器，支持RTMP、RTSP等格式，并且支持格式互转

## 1.1 获取源码

使用gitee获取代码，速度较快
```shell
git clone --depth 1 https://gitee.com/xia-chu/ZLMediaKit.git
```

进入ZLMediaKit文件夹
```shell
cd ZLMediaKit
```

更新子模块
```shell
git submodule update --init
```

# 二、编译流程

# 2.1 编译建议

```plaintext
ZLMediaKit采⽤了C++11的语法和库，要求编译器⽀持完整的C++11标准，亦即：
linux上要求gcc 版本 >= 4.8(4.7应该也能⽀持)
macOS上clang >= ???（我也不知道，估计⼤部分不会遇到这个问题）
windows 上visual stuido >= 2015(vs2013某些版本也能编译通过，如果怕麻烦建议直接vs2017)
```

# 2.2 安装编译器

```shell
sudo apt-get install build-essential
```

## 2.3 安装cmake

ZLMediaKit采⽤cmake来构建项⽬，通过cmake才能⽣成Makefile(或Xcode/VS⼯程)，所以必须先安装cmake才能完成后续步骤。

```shell
sudo apt-get install cmake
```

## 2.4 安装依赖项

ZLMediaKit可选依赖⼀些第三⽅库，这些库都不是必选的；在构建ZLMediaKit时，cmake能查找系统路径中的这些库，并根据安装情况选择是否开启相关特性，你可以选择安装这些依赖并启⽤相关特性：

#### openssl
- flash player在播放rtmp时，采⽤的是复杂握⼿模式，如果不安装该库，flash player将播放不了zlmediakit 提供的rtmp url.同时ZLMediaKit的https/rtsps相关功能需要使⽤openssl才能开启。

#### ffmpeg
- zlmediakit可以通过fork ffmpeg进程的⽅式实现多种协议的拉流，编译时不需要安装FFmpeg。

#### sdl、avcodec、avutil
- 这3个库供ZLMediaKit的test_player测试程序使⽤，你通常不需要安装这3个库。


```shell
sudo apt-get install libssl-dev
sudo apt-get install libsdl-dev
sudo apt-get install libavcodec-dev
sudo apt-get install libavutil-dev
sudo apt-get install ffmpeg
```

## 2.5 构建和编译项目

- 进入ZLMediaKit文件夹
```shell
cd ZLMediaKit
```

-  创建build文件夹
```shell
mkdir build
```

- 在build目录下执行cmake命令
```shell
cd build
cmake ..
make -j8
```


# 三、运行服务器

编译后，进入对应的可执行文件目录
```shell
cd ZLMediaKit/release/linux/Debug
```

可以通过-h了解启动参数

```shell
./MediaServer -h
```

或者直接启动就好
```shell
./MediaServer
```

# 四、推拉流测试

## 4.1 使用rtsp推流


- 使用ffmpeg推流（默认）udp
```shell
ffmpeg -i .\4k_60.mp4 -vcodec h264_amf -acodec aac -f rtsp rtsp://10.22.79.251/live/livestream 
```

- ffplay 使用udp（默认）拉流
```shell
ffplay -i rtsp://10.22.79.251/live/livestream -x 800  -fflags nobuffer -window_title "rtsp" -stats
```

![[Pasted image 20250522222637.png|]]



- ffmpeg使用rtsp的tcp模式推流
```shell
ffmpeg -i .\4k_60.mp4 -vcodec h264_amf -acodec aac -rtsp_transport tcp  -f rtsp rtsp://10.22.79.251/live/livestream
```

- ffplay使用tcp模式拉流
```shell
ffplay -i rtsp://10.22.79.251/live/livestream -x 800  -rtsp_transport tcp -f rtsp -fflags nobuffer -window_title "rtsp" -stats
```


- ffmpeg推流h265封装的rtsp
```shell
ffmpeg -i music.mp4 -vcodec libx265 -acodec aac -f rtsp rtsp://10.22.79.251/live/livestream
```

拉流使用ffplay 
```shell
ffplay -i rtsp://10.22.79.251/live/livestream -x 800  -f rtsp -fflags nobuffer -window_title "rtsp" -stats
```

![[Pasted image 20250522223124.png]]


- rtsp使用tcp推流
```shell
ffmpeg -i music.mp4 -vcodec libx264 -acodec aac -rtsp_transport tcp -f rtsp rtsp://10.22.79.251/live/livestream
```

- ffplay使用rtmp拉流，协议转换由服务器完成
```shell
ffplay -i rtmp://10.22.79.251/live/livestream -x 800  -f flv -fflags nobuffer -window_title "rtsp" -stats
```

![[Pasted image 20250522223634.png|600]]


- ffmpeg使用rtp推流
```shell
ffmpeg  -re -i music.mp4 -vcodec h264 -acodec aac -f rtp_mpegts rtp://10.22.79.251:10000
```

- 使用WireShark抓包，可以发现发送了很多UDP包，这些实际上就是发送的RTP包数据

![[Pasted image 20250522230037.png]]


右键UDP包设置decoder as 为RTP，就可以解析为RTP包了

![[Pasted image 20250522231914.png]]



![[Pasted image 20250522231805.png]]