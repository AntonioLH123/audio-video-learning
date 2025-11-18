1. [[#对AAC进⾏rtp封包|对AAC进⾏rtp封包]]
2. [[#⾳频AAC封包格式|⾳频AAC封包格式]]
	1. [[#⾳频AAC封包格式#1. AU-headers-length|1. AU-headers-length]]
	2. [[#⾳频AAC封包格式#2. AU-header|2. AU-header]]
	3. [[#⾳频AAC封包格式#3. AU 实际的⾳频数据|3. AU 实际的⾳频数据]]
3. [[#补充|补充]]
	1. [[#⾳频AAC封包格式#**一、核心组成字段**|**一、核心组成字段**]]
	2. [[#⾳频AAC封包格式#**二、字段类型详解**|**二、字段类型详解**]]
		1. [[#**二、字段类型详解**#**1. 长度字段（必选）**|**1. 长度字段（必选）**]]
		2. [[#**二、字段类型详解**#**2. 序号字段（二选一）**|**2. 序号字段（二选一）**]]
		3. [[#**二、字段类型详解**#**3. 时间戳偏移字段（可选）**|**3. 时间戳偏移字段（可选）**]]
		4. [[#**二、字段类型详解**#**4. 特殊标志位**|**4. 特殊标志位**]]
	3. [[#⾳频AAC封包格式#**三、与SDP协商的关联**|**三、与SDP协商的关联**]]
	4. [[#⾳频AAC封包格式#**四、示例：AU-Header的二进制编码**|**四、示例：AU-Header的二进制编码**]]
	5. [[#⾳频AAC封包格式#**五、应用场景与优化**|**五、应用场景与优化**]]
		1. [[#**五、应用场景与优化**#**1. 固定帧长音频（如AAC）**|**1. 固定帧长音频（如AAC）**]]
		2. [[#**五、应用场景与优化**#**2. 复杂时间同步需求**|**2. 复杂时间同步需求**]]
	6. [[#⾳频AAC封包格式#**六、总结**|**六、总结**]]
	7. [[#⾳频AAC封包格式#**一、AU（Access Unit，访问单元）**|**一、AU（Access Unit，访问单元）**]]
		1. [[#**一、AU（Access Unit，访问单元）**#**1. 定义**|**1. 定义**]]
		2. [[#**一、AU（Access Unit，访问单元）**#**2. 与原始数据的关系**|**2. 与原始数据的关系**]]
	8. [[#⾳频AAC封包格式#**二、AU Header（访问单元头部）**|**二、AU Header（访问单元头部）**]]
		1. [[#**二、AU Header（访问单元头部）**#**1. 作用**|**1. 作用**]]
		2. [[#**二、AU Header（访问单元头部）**#**2. 结构与字段**|**2. 结构与字段**]]
		3. [[#**二、AU Header（访问单元头部）**#**3. 示例格式**|**3. 示例格式**]]
	9. [[#⾳频AAC封包格式#**三、AU Header在RTP中的位置**|**三、AU Header在RTP中的位置**]]
	10. [[#⾳频AAC封包格式#**四、关键参数与SDP协商**|**四、关键参数与SDP协商**]]
	11. [[#⾳频AAC封包格式#**五、对比：ADTS头 vs AU Header**|**五、对比：ADTS头 vs AU Header**]]
	12. [[#⾳频AAC封包格式#**一、基本定义**|**一、基本定义**]]
	13. [[#⾳频AAC封包格式#**二、AU Header的结构与AU Size的位置**|**二、AU Header的结构与AU Size的位置**]]
	14. [[#⾳频AAC封包格式#**三、两者的关系**|**三、两者的关系**]]
	15. [[#⾳频AAC封包格式#**四、关键参数与SDP协商**|**四、关键参数与SDP协商**]]
	16. [[#⾳频AAC封包格式#**五、示例解析**|**五、示例解析**]]
	17. [[#⾳频AAC封包格式#**六、总结**|**六、总结**]]

本文参考：[https://www.rfc-editor.org/rfc/rfc3640.html](https://www.rfc-editor.org/rfc/rfc3640.html)

## 对AAC进⾏rtp封包

**过程如下：**
1. 需要将aac的前7个（或9个）字节的ADTS去掉，即是跳过adts header；
2. 添加RTP Header；
3. 添加2字节的AU_HEADER_LENGTH；
4. 添加2字节的AU_HEADER；
5. 从第17字节开始就是payload（去掉ADTS的aac数据）数据了

## ⾳频AAC封包格式

- RTP承载aac的格式由两部分组成:
- 2个字节的AU-headers-length
- n个AU-header，每个2字节
- n个AU，是aac去掉adts的载荷

![[Pasted image 20250525002340.png]]


![[Pasted image 20250525002350.png]]

注意：⼀个RTP包中可以有⼀个AU-headers-length 和 n个AU-header和 n个AU（AU每包实际⾳频数据流）

### 1. AU-headers-length

前两个字节表示au-header的⻓度，单位是bit。 ⼀个AU-header⻓度是两个字节（16bit）因为可以有多个au-header所以AU-headers-length的值是 16的倍数，⼀般⾳频都是单个⾳频数据流的发送，所以AU-headers-length的值是16

```c
//AU_HEADER_LENGTH
bytes[12] = 0x00; //⾼位
bytes[13] = 0x10; //低位 只有⼀个AU_HEADER
```
因为单位是bit, 除以8就是auHeader的字节⻓度；⼜因为单个auheader字节⻓度2字节，所以再除以2就是auheader的个数。

### 2. AU-header

au-header的⾼13个bits就是⼀个au 的字节⻓度，这样就能得到多个au的⻓度

```c
//AU_HEADER
bytes[14] = (byte)((len & 0x1fe0) >> 5); //⾼位
bytes[15] = (byte)((len & 0x1f) << 3); //低位
```

### 3. AU 实际的⾳频数据

**RTSP/SDP中的AAC配置**
```text
v=0
o=- 16128587303007558182 16128587303007558182 IN IP4 WINDOWS-75IDU9Q
s=Unnamed
i=N/A
c=IN IP4 0.0.0.0
t=0 0
a=tool:vlc 3.0.5
a=recvonly
a=type:broadcast
a=charset:UTF-8
a=control:rtsp://192.168.2.195:8554/
m=audio 0 RTP/AVP 96
b=AS:128
b=RR:0
a=rtpmap:96 mpeg4-generic/22050
a=fmtp:96 streamtype=5; profile-level-id=15; mode=AAC-hbr; config=138856e500; sizeLength=13; indexLength=3; indexDeltaLength=3; Profile=1;
a=control:rtsp://192.168.2.195:8554/trackID=4
m=video 0 RTP/AVP 96
b=AS:800
b=RR:0
a=rtpmap:96 H264/90000
a=fmtp:96 packetization-mode=1;profile-level-id=42c01e;sprop-parameter-sets=Z0LAHtoCQKeX/8CgAJ/EAAADAZAAAF2qPFi6gA==,aM43IA==;
a=control:rtsp://192.168.2.195:8554/trackID=5
```

- 这些参数是由RFC规范 https://tools.ietf.org/html/rfc3640 定义的streamtype对于AAC, 固定为5
- profile-level-id固定为1. (我也不知道这个值怎么⽣成)

本⽂着重说明config, SizeLength, IndexLength, IndexDeltaLength的作⽤


**前两个字节的为ios-14996-3中定义的AudioSpecificConfig, 前13个bits的格式为**


| 字段                     | 比特数 | 说明                           |
| ---------------------- | --- | ---------------------------- |
| audioObjectType        | 5   | aac的profile，通常情况是1，或者2       |
| samplingFrequencyIndex | 4   | aac的采样频率的索引，见下表              |
| channelConfiguration   | 4   | aac的通道数，1~6表示为相应的通道数量，7表示8通道 |

**samplingFrequencyIndex的取值**


以下是转换后的Markdown表格：

| 值 | 表示的采样频率 |
| --- | --- |
| 0 | 96000 |
| 1 | 88200 |
| 2 | 64000 |
| 3 | 48000 |
| 4 | 44100 |
| 5 | 32000 |
| 6 | 24000 |
| 7 | 22050 |
| 8 | 16000 |
| 9 | 12000 |
| 10 | 11025 |
| 11 | 8000 |
| 12 | 7350 |
| 15 | 表示自定义的采样频率，一般不会出现 |


- 1388 转换成2进制为 0001 0011 1000 1000
- audioObjectType为 00010 , 即 2
- samplingFrequencyIndex为 0111 , 即 7 , 对应的采样频率为 22050
- channelConfiguration为 0001 , 表示channel数量为1
- sizeLength=13; indexLength=3; indexDeltaLength=3涉及到⾳频的AU Header.


**AU Header解决了⼀个RTP包容纳多个⾳频包的问题，AU-Header包含以下信息**
1. 当前的RTP包含了多少个⾳频包?
2. 每个⾳频包的⼤⼩是多少?
3. 时间戳是多少?

AU-Header数据段的格式为

![[Pasted image 20250525003755.png]]



| 字段                | 比特数                   | 说明                                                                                                                  |
| ----------------- | --------------------- | ------------------------------------------------------------------------------------------------------------------- |
| AU-headers-length | 0或16                  | - 当`fmtp`中无`SizeLength`等参数（即无AU-Header）时，此字段不存在。<br>- 存在AU-Header时，用2字节（16位）存储所有AU-Header的总比特数（不含自身和padding，网络字节序）。 |
| AU-size           | 由`sizeLength`决定       | 表示本段音频数据的字节长度。                                                                                                      |
| AU-Index          | 由`indexLength`决定      | 本段音频的序号（通常从0开始）。                                                                                                    |
| AU-Index-delta    | 由`indexDeltaLength`决定 | 本段序号与上一段序号的差值（用于压缩索引表示）。                                                                                            |


- 其它的值都是可选的, 如果sdp中没有出现相关的参数(或者为0), 则表示它们不出现.
- 以最简单的情况举例, 假设aac数据⻓度为200字节, 只有⼀个au-header.
- 200 的⼆进制为 0000011001000 . (补⾜为13 bits)
- AU-headers-length 值为16, 因为只有⼀个au-header, au-header中只有AU-size和AU-Index, 共占⽤16bits


整个au-header数据段的内容为

```text
0000 0000 0000 1000 0000011001000 000
```

通常情况下, ⼀个rtp中只有⼀个aac包, 不需要加再AU-Header, 那么sdp中的aac参数可以简化为
```text
a=fmtp:96 streamtype=5; profile-level-id=1; mode=AAC-hbr; config=1
38856e500;
```


# 补充

在RTP传输AAC音频的场景中，**AU-Header（Access Unit Header）** 是用于描述音频数据单元（AU）属性的元数据结构。其组成字段与类型取决于RFC 3640（AAC over RTP）规范和SDP协商参数。以下是详细解析：


### **一、核心组成字段**
AU-Header的基本字段结构如下（每个字段的位数可通过SDP协商）：

| **字段**             | **位数**             | **描述**                                                               |
| ------------------ | ------------------ | -------------------------------------------------------------------- |
| **AU-Size**        | `sizeLength`       | AU的字节长度（如13位，支持最大8191字节），决定接收端从RTP载荷中提取完整AU数据的边界。                    |
| **AU-Index**       | `indexLength`      | AU的绝对序号（如3位，范围0-7），用于标识AU在流中的位置（通常从0开始递增）。                           |
| **AU-Index-Delta** | `indexDeltaLength` | 与前一个AU的序号差值（如3位），用于压缩表示（当序号连续递增时，可省略完整序号）。                           |
| **CTS-flag**       | 1位                 | 是否存在CTS-delta字段：<br>- `0`：无CTS-delta（CTS=RTP时间戳）<br>- `1`：有CTS-delta |
| **CTS-delta**      | 变长                 | 合成时间戳（CTS）相对于RTP时间戳的偏移（2的补码，支持正负值），用于复杂时间同步。                         |
| **DTS-flag**       | 1位                 | 是否存在DTS-delta字段：<br>- `0`：无DTS-delta（DTS=CTS）<br>- `1`：有DTS-delta    |
| **DTS-delta**      | 变长                 | 解码时间戳（DTS）相对于CTS的偏移（2的补码），控制解码顺序（如处理B帧依赖）。                           |
| **RAP-flag**       | 1位                 | 是否为随机接入点（Random Access Point）：<br>- `1`：AU是关键帧（如AAC的同步帧）。            |
| **Stream-state**   | 变长                 | 流状态指示（如编码参数变化、错误恢复信息），辅助解码器处理特殊情况。                                   |


### **二、字段类型详解**
#### **1. 长度字段（必选）**
- **AU-Size**：  
  - 决定每个AU的边界，接收端按此长度从RTP载荷中提取数据。  
  - **示例**：`sizeLength=13`时，AU-Size占13位，最大表示8191字节。

#### **2. 序号字段（二选一）**
- **AU-Index**：绝对序号，用于标识AU在流中的位置。  
- **AU-Index-Delta**：相对序号，当前AU序号与前一个AU的差值（节省带宽）。  
  - **示例**：若前一个AU序号为5，当前为6，则Delta=1（3位可表示-4~+3）。

#### **3. 时间戳偏移字段（可选）**
- **CTS-delta**：  
  - 当需要精确控制合成时间（如多轨音频同步）时使用。  
  - **计算**：`CTS = RTP时间戳 + CTS-delta`。  
- **DTS-delta**：  
  - 当解码顺序与显示顺序不一致时使用（如视频B帧），音频中较少使用。  
  - **计算**：`DTS = CTS + DTS-delta`。

#### **4. 特殊标志位**
- **RAP-flag**：  
  - 标记关键帧，解码器可从此处开始解码（如AAC的同步帧）。  
- **Stream-state**：  
  - 如`0x01`表示编码参数变化（需重新解析SPS/PPS），`0x02`表示丢包恢复。

### **三、与SDP协商的关联**
SDP（Session Description Protocol）中的`fmtp`参数决定AU-Header的具体格式：
```sdp
a=fmtp:96 streamtype=5; profile-level-id=15; mode=AAC-hbr; 
         config=138856e500; sizeLength=13; indexLength=3; 
         indexDeltaLength=3; CTSDeltaLength=0; DTSDeltaLength=0; 
         RandomAccessIndication=0; StreamStateIndication=0;
```
- **关键参数**：  
  - `sizeLength=13`：AU-Size占13位。  
  - `indexLength=3`：AU-Index占3位。  
  - `CTSDeltaLength=0`：不使用CTS-delta（简化时间戳处理）。


### **四、示例：AU-Header的二进制编码**

假设SDP协商参数为：`sizeLength=13, indexLength=3, CTSDeltaLength=0`，则AU-Header可能编码为：
```plaintext
+----------------+----------------+
| AU-Size (13b)  | AU-Index (3b)  |
+----------------+----------------+
| 0000100110000  | 010            |  // 示例：AU-Size=496字节，AU-Index=2
+----------------+----------------+
```
接收端按此结构解析，提取AU数据长度和序号，无需处理时间偏移（CTS=RTP时间戳）。


### **五、应用场景与优化**
#### **1. 固定帧长音频（如AAC）**
- **优化**：  
  - 省略CTS/DTS字段（`CTSDeltaLength=0`），直接复用RTP时间戳。  
  - 使用AU-Index-Delta替代AU-Index（如连续递增时，Delta=1）。  
- **效果**：每个AU-Header仅需2字节（13位AU-Size + 3位Delta），大幅降低开销。

#### **2. 复杂时间同步需求**
- **应用**：  
  - 多轨音频合成（如直播中叠加背景音）时，通过CTS-delta调整各轨相对时间。  
  - 低延迟场景中，通过DTS-delta控制解码顺序（如WebRTC的Jitter Buffer）。


### **六、总结**
AU-Header通过灵活的字段组合，实现了AAC音频在RTP中的高效传输：
1. **必选字段**（AU-Size）确保数据边界明确。  
2. **可选字段**（CTS/DTS）支持复杂时间控制，按需启用。  
3. **SDP协商**机制使发送端与接收端达成字段格式共识。  

理解这些组成类型，有助于在开发中平衡传输效率（减少头部开销）与功能完整性（支持同步需求），是实现高质量音频流媒体的关键。



在RTP传输AAC音频的场景中，**AU（Access Unit）** 和 **AU Header** 是两个核心概念，用于组织和描述音频数据单元。以下是详细解释：


### **一、AU（Access Unit，访问单元）**
#### **1. 定义**
- AU是**编码音频的基本数据单元**，在AAC中通常对应一个**完整的音频帧**（包含1024个采样点，约20ms时长）。
- 每个AU包含**独立可解码的音频数据**，相当于视频编码中的一个NAL单元（如H.264的I帧/P帧）。

#### **2. 与原始数据的关系**
- **ADTS格式**：每个AU前有7/9字节的ADTS头，包含采样率、声道数等元数据。
- **裸AAC格式**：AU仅包含音频编码数据（无ADTS头），元数据需通过外部传递（如SDP中的`config`参数）。


### **二、AU Header（访问单元头部）**
#### **1. 作用**
- 在RTP载荷中，**AU Header** 用于**描述每个AU的属性**（如长度、时间偏移），特别是在**聚合包模式**（RFC 3640模式1）中。
- 当多个AU被封装在一个RTP包中时，AU Header提供必要的解复用信息，帮助接收端正确分离和处理每个AU。

#### **2. 结构与字段**
AU Header通常包含以下字段：
- **AU Size**：AU的字节长度（通常13位，可通过SDP的`sizeLength`参数协商）。
- **AU Time Offset**：相对于RTP时间戳的偏移量（可选，通常3位）。

#### **3. 示例格式**
在RTP载荷中，AU Headers的组织方式：
```
+----------------+----------------+----------------+-----+
| AU Header 1    | AU Header 2    | ...            | AU  |
| (16 bits)      | (16 bits)      |                | Data|
+----------------+----------------+----------------+-----+
| AU Size (13b)  | AU Size (13b)  |                |     |
| + TimeOffset   | + TimeOffset   |                |     |
+----------------+----------------+----------------+-----+
```


### **三、AU Header在RTP中的位置**
当使用**聚合包模式**（RFC 3640模式1）时，RTP载荷的完整结构为：
```
RTP Header (12 bytes)
+----------------+
| AU Header Len  |  // 2字节，指示后续AU Headers的总长度（以16位为单位）
+----------------+
| AU Header 1    |  // 第一个AU的描述信息
+----------------+
| AU Header 2    |  // 第二个AU的描述信息
+----------------+
| ...            |
+----------------+
| AU Data 1      |  // 第一个AU的裸AAC数据（无ADTS头）
+----------------+
| AU Data 2      |  // 第二个AU的裸AAC数据
+----------------+
| ...            |
```


### **四、关键参数与SDP协商**
在SDP中，通过`fmtp`参数指定AU Header的格式：
```
a=fmtp:96 profile-level-id=1;mode=AAC-hbr;config=1408;sizeLength=13;indexLength=3;indexDeltaLength=3
```
- **sizeLength=13**：AU Size字段的位数（默认13位，支持最大8191字节的AU）。
- **indexLength=3**：AU索引字段的位数（通常不用）。
- **indexDeltaLength=3**：AU时间偏移字段的位数（通常不用）。


### **五、对比：ADTS头 vs AU Header**
| **特性**         | **ADTS头**                      | **AU Header**                  |
|------------------|---------------------------------|--------------------------------|
| **位置**         | 每个AAC帧前（属于原始音频数据） | RTP载荷中（属于传输层元数据）  |
| **包含信息**     | 采样率、声道数、帧长度等       | 仅AU长度和时间偏移             |
| **必要性**       | 裸AAC数据无需ADTS头             | 聚合包模式必须使用AU Header    |
| **传输方式**     | 随音频数据一起传输              | 在RTP包中单独组织              |


---

在RTP传输AAC音频的上下文中，**AU Size**（访问单元大小）与**AU Header**（访问单元头部）是紧密相关的两个概念，共同用于组织和描述音频数据单元。以下是它们的关系详解：

### **一、基本定义**
1. **AU（Access Unit）**  
   - AAC编码中的基本音频单元，通常对应一个完整的音频帧（含1024个采样点，约20ms时长）。
   - 在RTP载荷中，AU可以单独封装，也可以多个聚合在一起。

2. **AU Header**  
   - 在RTP聚合包模式（RFC 3640模式1）中，用于描述每个AU的元数据结构。
   - 包含**AU Size**、**Time Offset**等字段，帮助接收端正确拆分和处理聚合的AU。

3. **AU Size**  
   - AU Header中的一个字段，表示对应AU的**字节长度**（即音频数据大小）。
   - 通常占13位（可通过SDP协商调整），支持最大8191字节的AU。


### **二、AU Header的结构与AU Size的位置**
在RTP载荷中，AU Headers的组织方式如下：
```
RTP Header (12 bytes)
+----------------+----------------+----------------+
| Forbidden 0  |  NALU Type    |  Layer Count   |  // 1字节（LATM头）
+----------------+----------------+----------------+
| AU Header Length (16 bits) |  // 2字节，指示后续AU Headers的总长度（以字节为单位）
+----------------+
| AU Headers     |  // 可变长度，每个AU Header描述一个AU
+----------------+
| AU Data 1      |  // 裸AAC数据（无ADTS头）
+----------------+
| AU Data 2      |  // 裸AAC数据
+----------------+
| ...            |
```

每个AU Header的典型格式（16位）：
```
+----------------+----------------+
| AU Size (13 bits) |  Reserved (3 bits) |  // 共16位（2字节）
+----------------+----------------+
```
- **AU Size**：前13位，指示对应AU的字节长度。
- `Reserved`：后 3 位，标准中必须置 **0**

### **三、两者的关系**
1. **AU Header是容器，AU Size是内容**  
   - AU Header是为描述AU而存在的元数据结构，而AU Size是其中的核心字段，直接决定了解码时如何从RTP载荷中提取完整的AU数据。

2. **多对一的映射**  
   - 每个AU对应一个AU Header，每个AU Header中必有一个AU Size字段。
   - 当多个AU被聚合在一个RTP包中时，会有多个AU Headers，每个包含各自的AU Size。

3. **依赖关系**  
   - 接收端解析RTP包时，先读取AU Headers，根据AU Size确定每个AU数据的边界，再提取并解码对应的音频数据。

### **四、关键参数与SDP协商**
在SDP中，通过`fmtp`参数指定AU Header的格式：
```
a=fmtp:96 profile-level-id=1;mode=AAC-hbr;config=1408;sizeLength=13;indexLength=3;indexDeltaLength=3
```
- **sizeLength=13**：明确AU Size字段占13位。
- 该值需与发送端和接收端协商一致，否则会导致解码错误。


### **五、示例解析**
假设RTP载荷中包含两个AU，其结构如下：
```
RTP Header (12 bytes)
+----------------+
| AU Header Len  |  // 值为0x0002（表示后续有2个16位的AU Headers）
+----------------+
| AU Size = 300  |  // 第一个AU的大小为300字节
+----------------+
| AU Size = 280  |  // 第二个AU的大小为280字节
+----------------+
| AU Data 1      |  // 300字节的AAC数据
+----------------+
| AU Data 2      |  // 280字节的AAC数据
+----------------+
```
接收端解析步骤：
1. 读取AU Header Len（0x0002），得知后续有2个16位的AU Headers。
2. 解析第一个AU Header：提取AU Size=300，标记第一个AU的长度为300字节。
3. 解析第二个AU Header：提取AU Size=280，标记第二个AU的长度为280字节。
4. 按长度提取两个AU数据，分别解码。


### **六、总结**
| **对比项**       | **AU Header**                          | **AU Size**                          |
|------------------|----------------------------------------|--------------------------------------|
| **定义**         | AU的元数据容器，包含多个描述字段       | AU Header中的一个字段，指示AU长度    |
| **作用**         | 帮助接收端拆分和处理聚合的AU数据       | 明确每个AU的边界，确保数据正确提取   |
| **字段位数**     | 通常16位（可协商）                     | 通常13位（通过SDP的sizeLength指定）  |
| **关联性**       | 每个AU对应一个AU Header                | 每个AU Header必须包含AU Size         |

理解这种关系对于实现AAC在RTP中的正确封装和解码至关重要，特别是在低延迟流媒体场景中，精确的AU边界定义直接影响音频的连续性和质量。