1. [[#1. SPS和PPS从何处而来？|1. SPS和PPS从何处而来？]]
	1. [[#1. SPS和PPS从何处而来？#客户端抓包分析示例：|客户端抓包分析示例：]]
	2. [[#1. SPS和PPS从何处而来？#宽高计算原理：|宽高计算原理：]]
2. [[#2. SPS和PPS中的每个参数起什么作用？|2. SPS和PPS中的每个参数起什么作用？]]
	1. [[#2. SPS和PPS中的每个参数起什么作用？#2.1 SPS语法元素详解（NAL Unit类型=7）|2.1 SPS语法元素详解（NAL Unit类型=7）]]
	2. [[#2. SPS和PPS中的每个参数起什么作用？#2.2 PPS语法元素详解（NAL Unit类型=8）|2.2 PPS语法元素详解（NAL Unit类型=8）]]
3. [[#3. 如何解析SDP中包含的H.264的SPS和PPS串？|3. 如何解析SDP中包含的H.264的SPS和PPS串？]]
	1. [[#3. 如何解析SDP中包含的H.264的SPS和PPS串？#3.1 SDP中的SPS/PPS格式|3.1 SDP中的SPS/PPS格式]]
	2. [[#3. 如何解析SDP中包含的H.264的SPS和PPS串？#3.2 解析步骤|3.2 解析步骤]]
	3. [[#3. 如何解析SDP中包含的H.264的SPS和PPS串？#3.3 工具推荐|3.3 工具推荐]]

参考链接：[https://zhuanlan.zhihu.com/p/27896239](https://zhuanlan.zhihu.com/p/27896239)
### 1. SPS和PPS从何处而来？

在H.264视频编码中，**SPS（序列参数集）** 和**PPS（图像参数集）** 是关键的元数据，用于存储视频流的全局编码配置信息。它们通常位于码流的起始位置（NAL Unit类型分别为7和8），作用如下：
- **来源**：  
  - 由编码器生成，通常在关键帧（如I帧）前传输。  
  - 可通过抓包工具（如Wireshark）从RTP码流中提取，或从SDP的`sprop-parameter-sets`字段获取（Base64编码）。

#### 客户端抓包分析示例：
通过Wireshark抓取H.264码流，可找到SPS和PPS的NAL Unit：
- **SPS特征**：NAL Unit类型为7（`0x1f & NAL头 = 7`），起始码为`0x00000001`或`0x000001`。  
- **PPS特征**：NAL Unit类型为8，结构类似SPS但参数不同。

![[v2-fe3ae6ed8eeaa99dce96ed7f407d980b_1440w 1.jpg]]


**SPS内容如下：**

![[v2-a59bb6f2fc078bc132c5a45069b9d08e_1440w.jpg]]

**PPS内容如下：**

![[v2-d82d1500bbc6ce82446597e0fe7b26be_1440w.jpg]]


#### 宽高计算原理：

从SPS中提取图像宽高参数：  
```c
// SPS中的语法元素
pic_width_in_mbs_minus1 = x  // 宏块数-1
pic_height_in_mbs_minus1 = y // 宏块数-1
实际宽度 = (x + 1) × 16  // 每个宏块16像素
实际高度 = (y + 1) × 16
```
**示例**：若`pic_width_in_mbs_minus1=19`，`pic_height_in_mbs_minus1=14`，则宽=320，高=240。

### 2. SPS和PPS中的每个参数起什么作用？
#### 2.1 SPS语法元素详解（NAL Unit类型=7）
| 语法元素                     | 含义                                                                 |
|------------------------------|----------------------------------------------------------------------|
| `profile_idc`                | 标识H.264编码档次（如66=Baseline，77=Main，100=High）。              |
| `level_idc`                  | 标识编码级别（如30=Level 3.0，限制分辨率、码率等）。                 |
| `seq_parameter_set_id`       | SPS的唯一ID，供PPS引用。                                             |
| `pic_width_in_mbs_minus1`    | 图像宽度（以宏块为单位）-1，实际宽度=（值+1）×16。                   |
| `pic_height_in_mbs_minus1`   | 图像高度（以宏块为单位）-1，实际高度=（值+1）×16（需结合帧场编码）。 |
| `max_num_ref_frames`         | 最大参考帧数，影响帧间预测效率。                                     |
| `vui_parameters_present_flag`| 是否包含视频可用性信息（VUI，如宽高比、帧率等）。                     |

**具体的SPS格式如下：**

![[v2-5b11cd2e81c4b134730c9856468a4f69_1440w.jpg]]


#### 2.2 PPS语法元素详解（NAL Unit类型=8）
| 语法元素                                     | 含义                      |
| ---------------------------------------- | ----------------------- |
| `pic_parameter_set_id`                   | PPS的唯一ID，供Slice引用。      |
| `seq_parameter_set_id`                   | 引用的SPS的ID，关联至全局参数。      |
| `entropy_coding_mode_flag`               | 熵编码模式（0=CAVLC，1=CABAC）。 |
| `pic_init_qp_minus26`                    | 初始量化参数（QP）偏移值，影响画质和码率。  |
| `deblocking_filter_control_present_flag` | 是否启用去块滤波器控制，影响画面平滑度。    |
| `constrained_intra_pred_flag`            | 限制I帧预测范围（1=仅用I/SI宏块预测）。 |

**具体的PPS格式如下：**

![[v2-0c288e37cefb04f54dc202159729f95c_1440w.jpg]]
### 3. 如何解析SDP中包含的H.264的SPS和PPS串？
#### 3.1 SDP中的SPS/PPS格式
SDP通过`a=fmtp`字段携带SPS和PPS的Base64编码串：  
```sdp
a=fmtp:96 sprop-parameter-sets=Z0IACpZTBYmI,aMljiA==
```
- 多个参数集用逗号分隔，第一个为SPS，第二个为PPS。  
- 需先解码Base64，再解析二进制数据。

#### 3.2 解析步骤
1. **Base64解码**：  
   将字符串（如`Z0IACpZTBYmI`）转换为二进制数据，得到完整的SPS/PPS NAL Unit（去除起始码）。  
2. **提取NAL Unit类型**：  
   检查第一个字节的低5位，确认类型为7（SPS）或8（PPS）。  
3. **解析语法元素**：  
   根据H.264标准（如ISO/IEC 14496-10）解析各字段，获取宽高、Profile、Level等参数。

#### 3.3 工具推荐

由于SDP中的SPS和PPS都是BASE64编码形式的，不容易理解，有一个工具软件可以对SDP中的SPS和PPS进行解析，下载地址：[http://download.csdn.net/download/davebobo/9898045](https://link.zhihu.com/?target=http%3A//download.csdn.net/download/davebobo/9898045)。

- **spsparser**：命令行工具，用于解析Base64编码的SPS/PPS。  
  **用法**：  
  ```bash
  spsparser sps_base64.txt pps_base64.txt output.txt
  ```
  - 输入文件：每行一个Base64字符串（SPS和PPS分开）。  
  - 输出文件：解析后的参数列表，包含宽高、Profile等信息。


![[v2-11f3d308e25a6249c5ea6b4963a4c689_1440w 1.jpg]]
