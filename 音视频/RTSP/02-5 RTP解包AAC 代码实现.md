1. [[#一、概述|一、概述]]
2. [[#二、实现流程|二、实现流程]]
	1. [[#读取文件|读取文件]]
	2. [[#`rtp_aac_test_t`结构体|`rtp_aac_test_t`结构体]]
	3. [[#`rtp_payload_t`结构体|`rtp_payload_t`结构体]]
	4. [[#`rtp_decode_packet`函数|`rtp_decode_packet`函数]]
3. [[#**一、函数概述**|**一、函数概述**]]
4. [[#**二、核心数据结构**|**二、核心数据结构**]]
5. [[#**三、ADTS 头构造**|**三、ADTS 头构造**]]
	1. [[#**三、ADTS 头构造**#**ADTS 头格式**|**ADTS 头格式**]]
6. [[#**四、数据处理流程**|**四、数据处理流程**]]
7. [[#**五、关键技术点**|**五、关键技术点**]]
	1. [[#**五、关键技术点**#**1. AAC 与 ADTS 的关系**|**1. AAC 与 ADTS 的关系**]]
	2. [[#**五、关键技术点**#**2. 采样率索引映射**|**2. 采样率索引映射**]]
	3. [[#**五、关键技术点**#**3. 从 SDP 获取参数**|**3. 从 SDP 获取参数**]]
	4. [[#**五、关键技术点**#`rtp_payload_decode_input`函数|`rtp_payload_decode_input`函数]]
8. [[#**一、函数概述**|**一、函数概述**]]
9. [[#**二、核心数据结构**|**二、核心数据结构**]]
10. [[#**三、处理流程解析**|**三、处理流程解析**]]
	1. [[#**三、处理流程解析**#**1. RTP头部解析**|**1. RTP头部解析**]]
	2. [[#**三、处理流程解析**#**2. AU头部长度解析**|**2. AU头部长度解析**]]
	3. [[#**三、处理流程解析**#**3. 校验与定位AU数据**|**3. 校验与定位AU数据**]]
	4. [[#**三、处理流程解析**#**4. 遍历所有AU**|**4. 遍历所有AU**]]

# 一、概述

实现了读取RTP报文，并且解析RTP报文，得到AAC数据，保存为AAC本地文件。这里做的是模拟RTP报文传输，实际上并没有通过socket读取UDP报文，因此没有做UDP的乱序重排和丢包处理，这个只是一个demo程序，具体网络传输还需要优化


![[Pasted image 20250529172623.png]]


![[Pasted image 20250529172612.png]]


# 二、实现流程


#### 读取文件

- 读取本地aac文件

```c
FILE *bits = aac_open_bitstream_file("mv.aac");//打开aac文件，并将文件指针赋给bits,在此修改文件名实现打开别的aac文件。
if(!bits)
{
	printf("open file failed\n");
	return -1;
}
//2.解包后保存的aac文件，主要测试对比in.aac文件是否一致
FILE *out_file = fopen("out.aac", "wb");
if(!out_file)
{
	printf("open out_file failed\n");
	return -1;
}
```

#### `rtp_aac_test_t`结构体

- 这个结构体存储编码器信息和解码信息，我们这里只关注AAC的解码信息
- 这里面还有对应的文件指针，存储解包后AAC数据
- 这里面还存储了对应的AAC音频参数，比如采样率索引，通道格式，`profile`等等，这些在ADTS的编码有用到

```c
struct rtp_aac_test_t       // 这里的aac用 mpeg4-generic
{
    int payload;                // payload type
    const char* encoding;       // 音频、视频的格式，这里需要测试aac
    int fd;
    struct sockaddr_in addr;
    size_t addr_size;

    char *in_file_name;             // aac 文件名
    FILE* in_file;                  // aac 裸流文件
    // aac相关的参数
    int profile;
    int sampling_frequency_index;               // 采样率
    int channel_configuration;

    void* encoder_aac;             // 封装

    char *out_file_name;            // 输出的文件
    FILE *out_file;
    void* decoder_aac;             // 解封装
};
```


#### `rtp_payload_t`结构体

- 这个结构体主要是保存编码AAC到本地的回调函数
- 主要来看`packet`回调函数，这里绑定的是`rtp_decode_packet`函数

```c
struct rtp_payload_t        // 用来封装回调函数的结构体
{
    void* (*alloc)(void* param, int bytes);
    void (*free)(void* param, void *packet);

    /// @return 0-ok, other-error       拿到一帧完整的数据
    int (*packet)(void* param, const void *packet, int bytes, uint32_t timestamp, int flags);
};
```

#### `rtp_decode_packet`函数

- 这个函数主要是将RTP包读取到的AAC裸数据，加上ADTS保存到本地
```c

static int rtp_decode_packet(void* param, const void *packet, int bytes, uint32_t timestamp, int flags)
{
    struct rtp_aac_test_t* ctx = (struct rtp_aac_test_t*)param;

    static uint8_t buffer[2 * 1024 * 1024];
    assert(bytes + 4 < sizeof(buffer));
    assert(0 == flags);

    size_t size = 0;
    if (0 == strcasecmp("mpeg4-generic", ctx->encoding))
    {
        int len = bytes + 7;
        uint8_t profile = ctx->profile;
        uint8_t sampling_frequency_index = ctx->sampling_frequency_index;       // 本质上这些是从sdp读取的
        uint8_t channel_configuration = ctx->channel_configuration;
        buffer[0] = 0xFF; /* 12-syncword */
        buffer[1] = 0xF0 /* 12-syncword */ | (0 << 3)/*1-ID*/ | (0x00 << 2) /*2-layer*/ | 0x01 /*1-protection_absent*/;
        buffer[2] = ((profile) << 6) | ((sampling_frequency_index & 0x0F) << 2) | ((channel_configuration >> 2) & 0x01);
        buffer[3] = ((channel_configuration & 0x03) << 6) | ((len >> 11) & 0x03); /*0-original_copy*/ /*0-home*/ /*0-copyright_identification_bit*/ /*0-copyright_identification_start*/
        buffer[4] = (uint8_t)(len >> 3);
        buffer[5] = ((len & 0x07) << 5) | 0x1F;
        buffer[6] = 0xFC | ((len / 1024) & 0x03);
        size = 7;
    }
    memcpy(buffer + size, packet, bytes);
    size += bytes;
    //    printf("aac get -> bytes:%d, timestamp:%u\n", size, timestamp);
    // TODO:
    // check media file
    fwrite(buffer, 1, size, ctx->out_file);
}
```

- 通常ADTS都是7个字节的，9个字节的比较少见，所以没有做适配
```c
int len = bytes + 7;
```

- 这些采样率索引、profile等参数，实际上是通过SDP协商，然后读取到的，我们这里直接模拟就好了
```c
uint8_t profile = ctx->profile;
	uint8_t sampling_frequency_index = ctx->sampling_frequency_index;       // 本质上这些是从sdp读取的
	uint8_t channel_configuration = ctx->channel_configuration;
```

- 剩下的部分，基本上都是固定不变的了，按照对应格式一步步加上就好了

```c
buffer[0] = 0xFF; /* 12-syncword */
buffer[1] = 0xF0 /* 12-syncword */ | (0 << 3)/*1-ID*/ | (0x00 << 2) /*2-layer*/ | 0x01 /*1-protection_absent*/;
buffer[2] = ((profile) << 6) | ((sampling_frequency_index & 0x0F) << 2) | ((channel_configuration >> 2) & 0x01);
buffer[3] = ((channel_configuration & 0x03) << 6) | ((len >> 11) & 0x03); /*0-original_copy*/ /*0-home*/ /*0-copyright_identification_bit*/ /*0-copyright_identification_start*/
buffer[4] = (uint8_t)(len >> 3);
buffer[5] = ((len & 0x07) << 5) | 0x1F;
buffer[6] = 0xFC | ((len / 1024) & 0x03);
```

**对于ADTS的格式，参考下图：**

![[Pasted image 20250330191827.png|600]]


采样率、声道数、profile的表如下：

- 采样率

![[Pasted image 20250330192422.png|400]]

- 声道格式

![[Pasted image 20250330192225.png|600]]


- profile表：mpeg2标准和mpeg4标准，这里使用mpeg4标准
- 从SDP读取的profile就是mpeg4标准的，不用转换

![[Pasted image 20250330192109.png|600]]

![[Pasted image 20250330192140.png|600]]

**完整的分析：**

### **一、函数概述**

```c
static int rtp_decode_packet(void* param, const void *packet, int bytes, uint32_t timestamp, int flags)
```


- **功能**：将 RTP 包中的 AAC 数据转换为 ADTS 格式并写入文件。
- **参数**：
    - `param`：指向上下文结构体 `struct rtp_aac_test_t` 的指针。
    - `packet`：RTP 包数据（仅负载部分，不含 RTP 头）。
    - `bytes`：RTP 包负载长度。
    - `timestamp`：RTP 时间戳（用于同步）。
    - `flags`：额外标志（如丢包标记，此处要求为 0）。

### **二、核心数据结构**


```c
struct rtp_aac_test_t* ctx = (struct rtp_aac_test_t*)param;
```


`rtp_aac_test_t` 包含 AAC 解码所需的元数据（从 SDP 中获取）：

- `encoding`：编码名称（如 "mpeg4-generic"）。
- `profile`：AAC 配置文件（如 LC、HE-AAC 等）。
- `sampling_frequency_index`：采样率索引（映射实际采样率，如 44100Hz）。
- `channel_configuration`：声道数配置（如 2 表示立体声）。
- `out_file`：输出文件指针（保存 ADTS 格式的 AAC 数据）。

### **三、ADTS 头构造**

当编码为 "mpeg4-generic" 时，代码手动构造 ADTS 头（7 字节）：
#### **ADTS 头格式**


```c
buffer[0] = 0xFF; /* 12-syncword */
buffer[1] = 0xF0 /* 12-syncword */ | (0 << 3)/*1-ID*/ | (0x00 << 2) /*2-layer*/ | 0x01 /*1-protection_absent*/;
buffer[2] = ((profile) << 6) | ((sampling_frequency_index & 0x0F) << 2) | ((channel_configuration >> 2) & 0x01);
buffer[3] = ((channel_configuration & 0x03) << 6) | ((len >> 11) & 0x03);
buffer[4] = (uint8_t)(len >> 3);
buffer[5] = ((len & 0x07) << 5) | 0x1F;
buffer[6] = 0xFC | ((len / 1024) & 0x03);
```

- **同步字（Syncword）**：固定为 `0xFFF`，用于帧同步。
- **音频配置**：
    - `profile`：AAC 配置文件（如 `0x02` 表示 LC）。
    - `sampling_frequency_index`：采样率索引（如 `0x04` 表示 44.1kHz）。
    - `channel_configuration`：声道数（如 `0x02` 表示立体声）。
- **帧长度**：`len = bytes + 7`（RTP 负载长度 + ADTS 头长度）。

### **四、数据处理流程**

1. **构造 ADTS 头**（7 字节）：
    
```c
size = 7;
```
    
2. **拼接 ADTS 头与 RTP 负载**：
    
```c
memcpy(buffer + size, packet, bytes);
size += bytes;
    ```
    
3. **写入文件**：
    
```c
fwrite(buffer, 1, size, ctx->out_file);
```
### **五、关键技术点**

#### **1. AAC 与 ADTS 的关系**

- **AAC**：音频编码格式，定义了音频的压缩算法。
- **ADTS**：音频数据传输流格式，为 AAC 提供帧头信息（如采样率、声道数）。
- **联系**：ADTS 头 + AAC 裸流 = 完整的 ADTS 格式音频。

#### **2. 采样率索引映射**

`sampling_frequency_index` 与实际采样率的映射关系（部分）：

| 索引   | 采样率（Hz） |
| ---- | ------- |
| 0x00 | 96000   |
| 0x01 | 88200   |
| 0x02 | 64000   |
| 0x03 | 48000   |
| 0x04 | 44100   |
| 0x05 | 32000   |
| ...  | ...     |
#### **3. 从 SDP 获取参数**

SDP（会话描述协议）中包含的典型 AAC 参数：

```plaintext
m=audio 5004 RTP/AVP 96
a=rtpmap:96 mpeg4-generic/44100/2
a=fmtp:96 profile-level-id=1;mode=AAC-hbr;sizelength=13;indexlength=3;indexdeltalength=3;config=1210
```

- `config=1210` 可解析为：
    - `profile = 1`（AAC LC）。
    - `sampling_frequency_index = 4`（44.1kHz）。
    - `channel_configuration = 2`（立体声）。


#### `rtp_payload_decode_input`函数

- 因为我们是模拟接受RTP报文，因此在发送报文的同时，直接将发送的RTP报文拿来解析，没有通过网络，我们假定所有的RTP包都是正序的，并且不做丢包处理

```c
// 拿到一帧RTP序列化后的数据
static int rtp_encode_packet(void* param, const void *packet, int bytes, uint32_t timestamp, int flags)
{
    struct rtp_aac_test_t* ctx = (struct rtp_aac_test_t*)param;
    int ret = 0;
#ifdef WIN32
    ret = sendto(
                ctx->fd,
                (void*)packet,
                bytes,
                0,
                (struct sockaddr*)&ctx->addr,
                ctx->addr_size);
#else
    ret = sendto(ctx->fd,
                 (void*)packet,
                 bytes,
                 MSG_DONTWAIT,
                 (struct sockaddr*)&ctx->addr,
                 ctx->addr_size);
#endif
    //    uint8_t *ptr = (uint8_t *)packet;
    //    for(int i = 0; i < 20; i++)
    //    {
    //        printf("%02x ", ptr[i]);
    //    }
    printf("\nret:%d, rtp send packet -> bytes:%d, timestamp:%u\n", ret, bytes, timestamp);
    ret = rtp_payload_decode_input(ctx->decoder_aac, packet, bytes);       // 解封装
    //    printf("decode ret:%d\n", ret);
    return 0;
}
```

- 这个函数主要是将RTP报文中的AAC负载解析出来
- 我们发送RTP报文的AAC负载只有一个AU，所以简单一点，并且发送的RTP报文中没有使用到index和delta参数

**回顾RTP封包AAC的负载报文格式**

- RTP承载aac的格式由两部分组成:
- 2个字节的AU-headers-length
- n个AU-header，每个2字节
- n个AU，是aac去掉adts的载荷

![[Pasted image 20250525002340.png]]

为了简化操作，我们这里只涉及一个AU-header，因此结构就是简单的AU-header-length + AU-header 这点也可以在SDP协商中看到


**具体的函数如下**

```c
int rtp_payload_decode_input(void* decoder, const void* packet, int bytes)
{
    struct rtp_payload_delegate_t* ctx;
    ctx = (struct rtp_payload_delegate_t*)decoder;
    return ctx->decoder->input(ctx->packer, packet, bytes);
}

```

- 同样是用代理类，调用对应的AAC解码结构体封装的回调函数
- 代理类结构体如下

```c
struct rtp_payload_delegate_t           // 代理结构体
{
    struct rtp_payload_encode_t* encoder;
    struct rtp_payload_decode_t* decoder;
    void* packer;
};
```

- 其中，编码结构体`rtp_payload_decode_t`封装了对应的回调函数

```c
struct rtp_payload_decode_t
{
    void* (*create)(struct rtp_payload_t *handler, void* param);
    void (*destroy)(void* packer);

    /// RTP packet to PS/H.264 Elementary Stream
    /// @param[in] decoder RTP packet unpackers
    /// @param[in] packet RTP packet
    /// @param[in] bytes RTP packet length in bytes
    /// @param[in] time stream UTC time
    /// @return 1-packet handled, 0-packet discard, <0-failed
    int (*input)(void* decoder, const void* packet, int bytes);
};
```

- 下面是回调函数的具体绑定的函数
```c
struct rtp_payload_decode_t *rtp_mpeg4_generic_decode()
{
    static struct rtp_payload_decode_t unpacker = {
        rtp_payload_helper_create,
        rtp_payload_helper_destroy,
        rtp_decode_mpeg4_generic,
    };

    return &unpacker;
}
```

**重点是`input`函数，下面是绑定的input函数的具体函数`rtp_h264_unpack_input`**


```c
static int rtp_decode_mpeg4_generic(void* p, const void* packet, int bytes)
{
    int i, size;
    int au_size;
    int au_numbers;
    int au_header_length;
    const uint8_t *ptr, *pau, *pend;
    struct rtp_packet_t pkt;
    struct rtp_payload_helper_t *helper;

    helper = (struct rtp_payload_helper_t *)p;
    //1. 反序列化，把RTP 头解析出来
    if (!helper || 0 != rtp_packet_deserialize(&pkt, packet, bytes) || pkt.payloadlen < 4)
        return -EINVAL;

    rtp_payload_check(helper, &pkt);

    // save payload
    ptr = (const uint8_t *)pkt.payload; // 这里还是包括了AU_header_length au_header占用的字节的
    pend = ptr + pkt.payloadlen;

    // AU-headers-length AU-headers-length是固定占用2个字节
    au_header_length = (ptr[0] << 8) + ptr[1];          // 读取长度
    au_header_length = (au_header_length + 7) / 8; // bit -> byte   计算出来au_heade占用的字节情况

    if (ptr + au_header_length /*AU-size*/ > pend || au_header_length < 2)
    {
        assert(0);
        //helper->size = 0;
        helper->lost = 1;
        //helper->flags |= RTP_PAYLOAD_FLAG_PACKET_LOST;
        return -1; // invalid packet
    }

    // 3.3.6. High Bit-rate AAC
    // SDP fmtp: sizeLength=13; indexLength=3; indexDeltaLength=3; 一般au header占用2字节，其他格式不支持
    au_size = 2; // only AU-size
    au_numbers = au_header_length / au_size;    // 计算au个数
    assert(0 == au_header_length % au_size);
    ptr += 2; // skip AU headers length section 2-bytes ; 此时ptr指向au header的起始位置
    pau = ptr + au_header_length; // point to Access Unit 跳过AU header才是真正的数据; 此时pau指向的是au的起始位置

    for (i = 0; i < au_numbers; i++)
    {
        size = (ptr[0] << 8) | (ptr[1] & 0xF8);     // 获取au的size
        size = size >> 3; //  右移3bit 转成字节
        if (pau + size > pend)
        {
            assert(0);
            //helper->size = 0;
            helper->lost = 1;
            //helper->flags |= RTP_PAYLOAD_FLAG_PACKET_LOST;
            return -1; // invalid packet
        }

        // TODO: add ADTS/ASC ???
        pkt.payload = pau;
        pkt.payloadlen = size;
        rtp_payload_write(helper, &pkt);

        ptr += au_size;                         // 跳过au header size
        pau += size;                            // 跳过au size

        if (au_numbers > 1 || pkt.rtp.m)        // 收到完整数据再发送给应用层
        {
            rtp_payload_onframe(helper);
        }
    }

    return helper->lost ? 0 : 1; // packet handled
}
```

- 首先先把RTP头部解析出来，这里的解析和之前H264解包一样，不做讲解了，因为RTP头部两者都是一样的
```c
//1. 反序列化，把RTP 头解析出来
if (!helper || 0 != rtp_packet_deserialize(&pkt, packet, bytes) || pkt.payloadlen < 4)
	return -EINVAL;
```

-  然后我们要根据AU-header的信息，解析出有AU-header-length的大小，并且得到AU的个数，实际上我们只发送一个AU，这里通过AU-header-length / 2 得到AU的个数，因为AU size是固定2字节

```c
au_header_length = (ptr[0] << 8) + ptr[1];          // 读取长度
au_header_length = (au_header_length + 7) / 8; // bit -> byte   计算出来au_heade占用的字节情况

// SDP fmtp: sizeLength=13; indexLength=3; indexDeltaLength=3; 一般au header占用2字节，其他格式不支持
au_size = 2; // only AU-size
au_numbers = au_header_length / au_size;    // 计算au个数
```


- 然后我们循环遍历所有的AU，这里只有一个，因为我们发送的时候通过SDP协商只发一个

```c
for (i = 0; i < au_numbers; i++)
{
	size = (ptr[0] << 8) | (ptr[1] & 0xF8);     // 获取au的size
	size = size >> 3; //  右移3bit 转成字节
	if (pau + size > pend)
	{
		assert(0);
		//helper->size = 0;
		helper->lost = 1;
		//helper->flags |= RTP_PAYLOAD_FLAG_PACKET_LOST;
		return -1; // invalid packet
	}

	// TODO: add ADTS/ASC ???
	pkt.payload = pau;
	pkt.payloadlen = size;
	rtp_payload_write(helper, &pkt);

	ptr += au_size;                         // 跳过au header size
	pau += size;                            // 跳过au size

	if (au_numbers > 1 || pkt.rtp.m)        // 收到完整数据再发送给应用层
	{
		rtp_payload_onframe(helper);
	}
}
```

- 当然如果有多个AU，那么每个AU通常都是完整的AAC帧，解析完就可以直接上层调用回调函数去做保存
- 需要判断RTP的`mark`标志，这个标志主要是用于判断当前的数据包是否是一个完整AAC帧的结尾，因为可能AAC一帧太大，我们分片发送

```c
if (au_numbers > 1 || pkt.rtp.m)        // 收到完整数据再发送给应用层
{
	rtp_payload_onframe(helper);
}
```

- 如果是分片发送的，那mark就为0，此时需要先放到缓冲区，直到mark为1，在组成完整的帧，加上ADTS并且保存到本地AAC文件中

```c
rtp_payload_write(helper, &pkt);
```

- `rtp_payload_write`函数用于保存AAC帧数据到缓冲区

```c
/**
 * @brief rtp_payload_write
 * @param helper        缓存每个au解析出来的数据
 * @param pkt
 * @return
 */
int rtp_payload_write(struct rtp_payload_helper_t* helper, const struct rtp_packet_t* pkt)
{
    int size;
    size = helper->size + pkt->payloadlen;
    if (size > helper->maxsize || size < 0)
        return -EINVAL;

    if (size > helper->capacity)
    {
        void *ptr;

        size += size / 4 > 16000 ? size / 4 : 16000;
        ptr = realloc(helper->ptr, size);
        if (!ptr)
        {
            //helper->flags |= RTP_PAYLOAD_FLAG_PACKET_LOST;
            helper->lost = 1;
            //helper->size = 0;
            return -ENOMEM;
        }

        helper->ptr = (uint8_t*)ptr;
        helper->capacity = size;
    }

    assert(helper->capacity >= helper->size + pkt->payloadlen);
    memcpy(helper->ptr + helper->size, pkt->payload, pkt->payloadlen);
    helper->size += pkt->payloadlen;
    return 0;
}
```


**更详细的解析如下：**

这段代码实现了RTP协议中MPEG-4 Generic格式（如AAC音频）的解码处理，主要功能是从RTP包中解析出访问单元（AU），并将完整的音频帧传递给上层处理。以下是详细解析：


### **一、函数概述**
```c
static int rtp_decode_mpeg4_generic(void* p, const void* packet, int bytes)
```
- **功能**：解析RTP包中的MPEG-4 Generic负载，提取AU并触发帧处理。
- **参数**：
  - `p`：上下文指针（指向`rtp_payload_helper_t`结构体）。
  - `packet`：RTP包数据（含头部和负载）。
  - `bytes`：RTP包总长度。


### **二、核心数据结构**
1. **RTP包结构**（`rtp_packet_t`）：
   - `rtp`：RTP头部字段（版本、序列号、时间戳等）。
   - `payload`：负载数据指针。
   - `payloadlen`：负载长度。

2. **辅助结构体**（`rtp_payload_helper_t`）：
   - 管理缓冲区和状态（如`lost`标记丢包，`handler.packet`为上层回调）。


### **三、处理流程解析**

#### **1. RTP头部解析**
```c
if (!helper || 0 != rtp_packet_deserialize(&pkt, packet, bytes) || pkt.payloadlen < 4)
    return -EINVAL;
```
- 调用`rtp_packet_deserialize`解析RTP头部，提取序列号、时间戳等字段。
- 校验负载长度是否至少包含AU头部信息（4字节）。

#### **2. AU头部长度解析**
```c
au_header_length = (ptr[0] << 8) + ptr[1];      // 读取AU-headers-length字段（2字节）
au_header_length = (au_header_length + 7) / 8;  // 转换为字节数
```
- `AU-headers-length`表示所有AU头部的总位数，需转换为字节数。

#### **3. 校验与定位AU数据**
```c
ptr += 2;                // 跳过AU-headers-length字段
pau = ptr + au_header_length;  // 指向第一个AU的数据起始位置
```
- 确保AU头部长度合法，避免越界。

#### **4. 遍历所有AU**
```c
for (i = 0; i < au_numbers; i++)
{
    size = ((ptr[0] << 8) | (ptr[1] & 0xF8)) >> 3;  // 解析AU-size（13位）
    // 校验AU数据长度
    if (pau + size > pend) { ... }
    
    // 写入缓冲区
    pkt.payload = pau;
    pkt.payloadlen = size;
    rtp_payload_write(helper, &pkt);
    
    // 判断是否触发帧处理
    if (au_numbers > 1 || pkt.rtp.m)
    {
        rtp_payload_onframe(helper);
    }
    
    ptr += au_size;    // 移动到下一个AU头部
    pau += size;       // 移动到下一个AU数据
}
```
- **AU头部格式**（简化）：
  ```
  +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
  |  AU-size (13 bits)            |
  +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
  ```
- **帧处理触发条件**：
  - `au_numbers > 1`：当前RTP包包含多个AU，需逐个处理。
  - `pkt.rtp.m == 1`：RTP标记位为1，表示当前AU是帧的最后一部分。

