1. [[#一、开发环境搭建|一、开发环境搭建]]
	1. [[#一、开发环境搭建#1.1 安装vscode|1.1 安装vscode]]
		1. [[#1.1 安装vscode#1.1.1 前端代码测试|1.1.1 前端代码测试]]
	2. [[#一、开发环境搭建#1.3 安装node.js|1.3 安装node.js]]
	3. [[#一、开发环境搭建#1.4 下载coturn|1.4 下载coturn]]
		1. [[#1.4 下载coturn#1.4.1 测试coturn服务器|1.4.1 测试coturn服务器]]

# 一、开发环境搭建

## 1.1 安装vscode

下载VSCode：[https://code.visualstudio.com/](https://code.visualstudio.com/)，下载后主要用于开发Web前端页面，编写前端代码

安装完成后下载`Live Server`插件，用于本地开发，实时加载前端页面


![[Pasted image 20250730171417.png]]

### 1.1.1 前端代码测试

下面是一个简单的前端代码，使用了`html`和`JavaScript`

```js
<!DOCTYPE html>
<html>
  <body>
    <h2>Body 中的 JavaScript</h2>

    <p id="demo">一个段落。</p>
    <button type="button" onclick="myFunction()">试一试</button>

    <script>
      function myFunction() {
        document.getElementById("demo").innerHTML = "段落已被更改。";
      }
    </script>
  </body>
</html>
```

在这个页面右键选择`Open witn Live Server`，即可在浏览器查看本地页面

![[Pasted image 20250730171510.png]]

效果如下：

![[Pasted image 20250730171458.png]]

## 1.3 安装node.js


在Ubuntu下，使用`wget`命令下载`node.js`的安装包

```shell
wget https://nodejs.org/dist/v0.10.16/node-v0.10.16-linux-x64.tar.gz
```

下载后解压

```shell
tar -xvf node-v0.10.16-linux-x64.tar.gz 
```

为了方便我们启动`node`和`npm`命令，我们可以将安装好的可执行文件的路径，软链接到系统路径`/usr/local/bin`目录下，这样在任意位置都可以启动这个，类似环境变量的感觉

```shell
sudo ln -s /home/liuhang/webrtc/node-v0.10.16-linux-x64/bin/npm /usr/local/bin
sudo ln -s /home/liuhang/webrtc/node-v0.10.16-linux-x64/bin/node /usr/local/bin
```

配置完成后，测试一下是否可以执行对应的可执行文件

```shell
node -v
npm -v
```

![[Pasted image 20250730181106.png]]

## 1.4 下载coturn

coturn 是一款开源的 **STUN/TURN 服务器实现**，全称为 “Core TURN Server”，由 [RFC 5766](https://datatracker.ietf.org/doc/rfc5766/)（TURN 协议）和 [RFC 5389](https://datatracker.ietf.org/doc/rfc5389/)（STUN 协议）的主要作者之一开发，是目前 WebRTC 实时通信场景中最常用的 STUN/TURN 服务器解决方案。

克隆`github`的仓库，下载`coturn`源码

```shell
git clone https://github.com/coturn/coturn
```

下载完成后，进入到`coturn`文件夹下

```shell
cd coturn
```

监检测前环境、生成`Makefile`，然后就可以执行编译、安装指令了

```shell
./confuture
sudo make -j8 && sudo make install
```

### 1.4.1 测试coturn服务器

按照下述指令，启动我们的服务器，添加`&`表示后台启动

```shell
sudo nohup turnserver ‐L 0.0.0.0 ‐a ‐u liuhang:123456 ‐v ‐f ‐r nort.gov &
```

然后使用`lsof -i`命令查看出`3478`端口被占用的情况，如果出现`LISTEN`字段，说明服务器启动起来的

```shell
sudo lsof -i:3478
```

![[Pasted image 20250730183101.png]]

如果搭建在公网的话，还可以使用下述官方网址进行测试，由于我这里是搭建在虚拟机，所以就不测试了

测试网址：[https://webrtc.github.io/samples/src/content/peerconnection/trickle-ice/]([Trickle ICE](https://webrtc.github.io/samples/src/content/peerconnection/trickle-ice/))

