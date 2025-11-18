1. [[#一、下载预编译的库|一、下载预编译的库]]
2. [[#二、配置环境变量|二、配置环境变量]]
3. [[#三、测试ffmpeg|三、测试ffmpeg]]

# 一、下载预编译的库

在`github`上可以找到编译好的ffmpeg，多个版本的都有，这里我下载ffmpeg编译好的动态库

仓库链接：[(https://github.com/BtbN/FFmpeg-Builds/releases](https://github.com/BtbN/FFmpeg-Builds/releases)


![[Pasted image 20250626133055.png]]


**下载后解压得到**

![[Pasted image 20250626133256.png]]


# 二、配置环境变量

打开`.bashrc`配置文件，添加上下载好的`ffmpeg`对应的`bin`路径和`lib`路径

```shell
sudo gedit ~/.bashrc 
```


![[Pasted image 20250626133440.png]]

**添加上`bin`路径的配置**

```shell
export PATH="/home/ffmpeg6.0/ffmpeg-master-latest-linux64-gpl-shared/bin:$PATH"
```

**添加上`lib`路径的配置**
```shell
export LD_LIBRARY_PATH="/home/ffmpeg6.0/ffmpeg-master-latest-linux64-gpl-shared/lib:$LD_LIBRARY_PATH"
```

![[Pasted image 20250626141511.png]]

**使配置生效**
```shell
source ~/.bashrc
```


**配置后，通过`echo`输出对应的路径名称，检查是否配置成功**

```shell
echo $LD_LIBRARY_PATH
echo $PATH
```


![[Pasted image 20250626141539.png]]

# 三、测试ffmpeg

在控制台任意位置查看ffmpeg版本，如果有正确响应，就是配置成功了

```shell
ffmpeg -version
```

![[Pasted image 20250626141624.png]]