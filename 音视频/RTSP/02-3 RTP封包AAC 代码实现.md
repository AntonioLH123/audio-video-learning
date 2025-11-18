1. [[#一、概述|一、概述]]
2. [[#二、实现流程|二、实现流程]]
	1. [[#读取本地文件|读取本地文件]]
	2. [[#`rtp_aac_test_t` 结构体封装|`rtp_aac_test_t` 结构体封装]]
	3. [[#`rtp_payload_t`结构体|`rtp_payload_t`结构体]]
	4. [[#设置`rtp_aac_test_t`结构体参数|设置`rtp_aac_test_t`结构体参数]]
3. [[#** UDP 数据包与 MTU 的关系**|** UDP 数据包与 MTU 的关系**]]
	1. [[#** UDP 数据包与 MTU 的关系**#序列化RTP报文|序列化RTP报文]]
	2. [[#** UDP 数据包与 MTU 的关系**#生成SDP协议|生成SDP协议]]
	3. [[#** UDP 数据包与 MTU 的关系**#循环读取AAC文件发送RTP报文|循环读取AAC文件发送RTP报文]]


# 一、概述

实现了通过UDP发送RTP音频数据包，并且可以通过ffplay或VLC读取sdp文件来播放，实现的效果如下。

- 发送端输出日志

![[Pasted image 20250528165154.png]]

- 播放端，通过sdp文件ffplay播放
- 播放的代码如下：

```shell
ffplay aac.sdp -protocol_whitelist "file,http,https,rtp,udp,tcp,tls"
```


![[Pasted image 20250528165249.png]]



# 二、实现流程

#### 读取本地文件

- 这里通过本地的AAC文件来模拟实际的音频采集编码数据

```c
FILE *bits = aac_open_bitstream_file("mv.aac");//打开aac文件，并将文件指针赋给bits,在此修改文件名实现打开别的aac文件。
if(!bits)
{
	printf("open file failed\n");
	return -1;
}
```

- `aac_open_bitstream_file`函数如下

```c
FILE *aac_open_bitstream_file (char *filename)
{
    FILE *bits = NULL;
    if (NULL == (bits=fopen(filename, "rb")))
    {
        printf("open file error\n");
    }
    return bits;
}
```


#### `rtp_aac_test_t` 结构体封装

- 这个结构体主要是用来保存AAC对应的参数，比如采样率、通道布局、`profile`等参数
- `payload`代表的是载荷类型，在RTP头部有用到，这里用`97`，代表AAC
- 因为通过socket发送出去，因此还保存了socket对应的参数，比如`sockaddr_in`结构体等
- `encoder_aac`指针为创建的AAC编码器类型的指针，这里`void *`类型，后续可以转换
- 还包括了一些解包的参数，这些这里不做讲解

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

- 这个结构体主要是存储RTP封包的回调函数
- 这里和之前的H264封包逻辑一样，绑定的回调函数也一致
```c
struct rtp_payload_t        // 用来封装回调函数的结构体
{
    void* (*alloc)(void* param, int bytes);
    void (*free)(void* param, void *packet);

    /// @return 0-ok, other-error       拿到一帧完整的数据
    int (*packet)(void* param, const void *packet, int bytes, uint32_t timestamp, int flags);
};
```

#### 设置`rtp_aac_test_t`结构体参数

- 设置对应的payload、编码器、以及编码回调函数

```c
const char* encoding = "mpeg4-generic";
ctx.payload = 97;
ctx.encoding = encoding;
ctx.encoder_aac = rtp_payload_encode_create(ctx.payload, ctx.encoding, 1, 0x32411, &handler_rtp_encode_aac, &ctx);
```

- 这里的回调函数也是和H264封包一直，也是注册对应的编码器
```c
void* rtp_payload_encode_create(int payload, const char* name, uint16_t seq, uint32_t ssrc, struct rtp_payload_t *handler, void* cbparam)
{
    int size;
    struct rtp_payload_delegate_t* ctx;

    ctx = calloc(1, sizeof(*ctx));
    if (ctx)
    {
        size = rtp_packet_getsize();
        if (rtp_payload_find(payload, name, ctx) < 0        // 查找有没有注册该编码器(封装器)
            || NULL == (ctx->packer = ctx->encoder->create(size, (uint8_t)payload, seq, ssrc, handler, cbparam)))
        {
            free(ctx);
            return NULL;
        }
    }
    return ctx;
}
```

- 注意这里查找的编码器就是`mpeg4-generic`，根据我们之前设置的编码器名字可以得到

```c
static int rtp_payload_find(int payload, const char* encoding, struct rtp_payload_delegate_t* codec)
{
    assert(payload >= 0 && payload <= 127);
    if (payload >= 96 && encoding)
    {
        if (0 == strcasecmp(encoding, "H264"))
        {
            // H.264 video (MPEG-4 Part 10) (RFC 6184)
            codec->encoder = rtp_h264_encode();
            codec->decoder = rtp_h264_decode();
        }
        else if (0 == strcasecmp(encoding, "mpeg4-generic"))
        {
            /// RFC3640 RTP Payload Format for Transport of MPEG-4 Elementary Streams
            /// 4.1. MIME Type Registration (p27)
            codec->encoder = rtp_mpeg4_generic_encode();
            codec->decoder = rtp_mpeg4_generic_decode();
        }
        else
        {
            return -1;
        }
    }
    else
    {
        return -1;
    }


    return 0;
}
```

- 这里注册编码器的时候，使用的是`rtp_payload_encode_t`结构体
- `rtp_payload_encode_t`结构体内部存储了对应RTP的封装回调函数，如下

```c
struct rtp_payload_encode_t
{
    /// create RTP packer 创建一个封装器
    /// @param[in] size maximum RTP packet payload size(don't include RTP header)
    /// @param[in] payload RTP header PT filed (see more about rtp-profile.h)
    /// @param[in] seq RTP header sequence number filed
    /// @param[in] ssrc RTP header SSRC filed
    /// @param[in] handler user-defined callback
    /// @param[in] cbparam user-defined parameter
    /// @return RTP packer
    void* (*create)(int size, uint8_t payload, uint16_t seq, uint32_t ssrc, struct rtp_payload_t *handler, void* cbparam);
    /// destroy RTP Packer
    void(*destroy)(void* packer);
    // 获取packet的信息
    void(*get_info)(void* packer, uint16_t* seq, uint32_t* timestamp);

    /// PS/H.264 Elementary Stream to RTP Packet, nalu传进来，怎么收到序列化后的rtp，实际是通过回调函数
    /// @param[in] packer
    /// @param[in] data stream data
    /// @param[in] bytes stream length in bytes
    /// @param[in] time stream UTC time
    /// @return 0-ok, ENOMEM-alloc failed, <0-failed
    int(*input)(void* packer, const void* data, int bytes, uint32_t time);
};
```

- 对应的初始化回调函数如下
- 初始化`mpeg4-gerneric`编码RTP包的函数

```c
struct rtp_payload_encode_t *rtp_mpeg4_generic_encode()
{
    static struct rtp_payload_encode_t encode = {
        rtp_mpeg4_generic_pack_create,
        rtp_mpeg4_generic_pack_destroy,
        rtp_mpeg4_generic_pack_get_info,
        rtp_mpeg4_generic_pack_input,
    };

    return &encode;
}
```

**对应的函数如下所示**

- `rtp_mpeg4_generic_pack_create`函数，是用来填充RTP头部的，和之前封包H264一致

```c
static void* rtp_mpeg4_generic_pack_create(int size, uint8_t pt, uint16_t seq, uint32_t ssrc, struct rtp_payload_t *handler, void* cbparam)
{
    struct rtp_encode_mpeg4_generic_t *packer;
    packer = (struct rtp_encode_mpeg4_generic_t *)calloc(1, sizeof(*packer));
    if (!packer) return NULL;

    memcpy(&packer->handler, handler, sizeof(packer->handler));
    packer->cbparam = cbparam;
    packer->size = size;

    packer->pkt.rtp.v = RTP_VERSION;    // 版本号一定是2
    packer->pkt.rtp.pt = pt;        // payload type
    packer->pkt.rtp.seq = seq;      // 起始的sequence
    packer->pkt.rtp.ssrc = ssrc;
    return packer;
}
```

- 下面的`rtp_mpeg4_generic_pack_destroy`函数和`rtp_mpeg4_generic_pack_get_info`逻辑也是一样的，把对应的H264包改为mpeg4-generic包即可

```c
static void rtp_mpeg4_generic_pack_destroy(void* pack)
{
    struct rtp_encode_mpeg4_generic_t *packer;
    packer = (struct rtp_encode_mpeg4_generic_t *)pack;
#if defined(_DEBUG) || defined(DEBUG)
    memset(packer, 0xCC, sizeof(*packer));
#endif
    free(packer);
}

static void rtp_mpeg4_generic_pack_get_info(void* pack, uint16_t* seq, uint32_t* timestamp)
{
    struct rtp_encode_mpeg4_generic_t *packer;
    packer = (struct rtp_encode_mpeg4_generic_t *)pack;
    *seq = (uint16_t)packer->pkt.rtp.seq;
    *timestamp = packer->pkt.rtp.timestamp;
}
```

- 重点看看`rtp_mpeg4_generic_pack_input`函数
- 这个函数主要用来封包RTP的，将AAC基于RTP进行封包，序列化

```c
/**
 * @brief rtp_mpeg4_generic_pack_input
 * @param pack
 * @param data      包括adts header
 * @param bytes     包括adts header的长度
 * @param timestamp
 * @return <0:失败
 */
static int rtp_mpeg4_generic_pack_input(void* pack, const void* data, int bytes, uint32_t timestamp)
{
    int r;
    int n, size;
    uint8_t *rtp;
    uint8_t header[4];
    const uint8_t *ptr;
    struct rtp_encode_mpeg4_generic_t *packer;
    packer = (struct rtp_encode_mpeg4_generic_t *)pack;
    packer->pkt.rtp.timestamp = timestamp; //(uint32_t)(time * KHz);

    r = 0;
    ptr = (const uint8_t *)data;
    if (0xFF == ptr[0] && 0xF0 == (ptr[1] & 0xF0) && bytes > 7)
    {
        // skip ADTS header 跳过adts头部
        assert(bytes == (((ptr[3] & 0x03) << 11) | (ptr[4] << 3) | ((ptr[5] >> 5) & 0x07)));
        ptr += 7;       // 这里直接判断为7个字节
        bytes -= 7;
    }
    // 担心AAC帧可能要拆分多个RTP包
    for (size = bytes; 0 == r && bytes > 0; ++packer->pkt.rtp.seq)
    {
        // 3.3.6. High Bit-rate AAC
        // SDP fmtp: sizeLength=13; indexLength=3; indexDeltaLength = 3;
        // au-header的高13个bits就是一个au 的字节长度：
        header[0] = 0x00;   // 高位
        header[1] = 0x10; // 低位 16-bits AU headers-lenght
        //  AU headers 用2个字节，高13bit是 AU size
        header[2] = 0; header[3] = 0;
        header[2] = (uint8_t)(size >> 5);           // 高位
        header[3] = (uint8_t)(size & 0x1f) << 3;    // 低位   这里一个包只发送一个AU

        packer->pkt.payload = ptr;
        // N_AU_HEADER 占据了4个字节，AU-headers-length占2个字节，AU-header占2个字节
        packer->pkt.payloadlen = (bytes + N_AU_HEADER + RTP_FIXED_HEADER) <= packer->size ?     // 判断是否要划分多个AU
                    bytes : (packer->size - N_AU_HEADER - RTP_FIXED_HEADER);
        ptr += packer->pkt.payloadlen;
        bytes -= packer->pkt.payloadlen;        // 剩余的字节数

        n = RTP_FIXED_HEADER + N_AU_HEADER + packer->pkt.payloadlen;
        rtp = (uint8_t*)packer->handler.alloc(packer->cbparam, n);      // 分配缓存，以备用来保存序列化数据
        if (!rtp) return -ENOMEM;

        // Marker (M) bit: The M bit is set to 1 to indicate that the RTP packet
        // payload contains either the final fragment of a fragmented Access
        // Unit or one or more complete Access Units
        packer->pkt.rtp.m = (0 == bytes) ? 1 : 0;       // 最后一个AU mark设置为1,否则为0
        n = rtp_packet_serialize_header(&packer->pkt, rtp, n);
        if (n != RTP_FIXED_HEADER)
        {
            assert(0);
            return -1;
        }

        memcpy(rtp + n, header, N_AU_HEADER);   // N_AU_HEADER为什么是4， AU_HEADER_LENGTH AU_HEADER
        memcpy(rtp + n + N_AU_HEADER, packer->pkt.payload, packer->pkt.payloadlen); // 封装payload
        r = packer->handler.packet(packer->cbparam, rtp, n + N_AU_HEADER + packer->pkt.payloadlen, packer->pkt.rtp.timestamp, 0);
        packer->handler.free(packer->cbparam, rtp);
    }

    return r;
}
```

**回顾AAC 在 RTP 中的负载格式，我们这里使用RFC 3640 格式，如下**

```text
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
| RTP Header | AU-headers-length | AU-header 1 | AU-header 2 | ... |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|  AU 1 Data  |  AU 2 Data  | ... |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```
- 我们这里就使用简单一点，只用一个AU-header和一个AU-data
- 这里的AU-header-length是必须填写的

**具体的内容如下：**
- **AU-headers-length**（2 字节）：指示 AU-header 的总长度（以 bit 为单位）。
- **AU-header**：描述每个访问单元（Access Unit，即 AAC 帧）的长度和位置。
    - **sizeLength**：AAC 帧的长度（通常 13 位）。
    - **indexLength**：帧索引（通常 3 位，可选）。
    - `indexDeltaLength`（3 位，可选）
- **AU Data**：实际的 AAC 音频数据。


**回到代码里面**

- 这里我们不需要使用到adts，因此直接跳过前7个字节或9个字节，不过通常是7个字节
- AAC的格式可以参考下面的图片

![[Pasted image 20250330190928.png]]


- 所以这里就是跳过AAC头部的意思了
```c
ptr = (const uint8_t *)data;
if (0xFF == ptr[0] && 0xF0 == (ptr[1] & 0xF0) && bytes > 7)
{
	// skip ADTS header 跳过adts头部
	assert(bytes == (((ptr[3] & 0x03) << 11) | (ptr[4] << 3) | ((ptr[5] >> 5) & 0x07)));
	ptr += 7;       // 这里直接判断为7个字节
	bytes -= 7;
}
```

- 虽然AAC一帧大小通常不会超过MTU的大小，但是为了保险起见，还是判断一下对应帧的大小
- 具体是在下面的语句判断
```c
packer->pkt.payloadlen = (bytes + N_AU_HEADER + RTP_FIXED_HEADER) <= packer->size ?     // 判断是否要划分多个AU
			bytes : (packer->size - N_AU_HEADER - RTP_FIXED_HEADER);
```

```c
for (size = bytes; 0 == r && bytes > 0; ++packer->pkt.rtp.seq)
{
	// 3.3.6. High Bit-rate AAC
	// SDP fmtp: sizeLength=13; indexLength=3; indexDeltaLength = 3;
	// au-header的高13个bits就是一个au 的字节长度：
	header[0] = 0x00;   // 高位
	header[1] = 0x10; // 低位 16-bits AU headers-lenght
	//  AU headers 用2个字节，高13bit是 AU size
	header[2] = 0; header[3] = 0;
	header[2] = (uint8_t)(size >> 5);           // 高位
	header[3] = (uint8_t)(size & 0x1f) << 3;    // 低位   这里一个包只发送一个AU

	packer->pkt.payload = ptr;
	// N_AU_HEADER 占据了4个字节，AU-headers-length占2个字节，AU-header占2个字节
	packer->pkt.payloadlen = (bytes + N_AU_HEADER + RTP_FIXED_HEADER) <= packer->size ?     // 判断是否要划分多个AU
				bytes : (packer->size - N_AU_HEADER - RTP_FIXED_HEADER);
	ptr += packer->pkt.payloadlen;
	bytes -= packer->pkt.payloadlen;        // 剩余的字节数

	n = RTP_FIXED_HEADER + N_AU_HEADER + packer->pkt.payloadlen;
	rtp = (uint8_t*)packer->handler.alloc(packer->cbparam, n);      // 分配缓存，以备用来保存序列化数据
	if (!rtp) return -ENOMEM;

	// Marker (M) bit: The M bit is set to 1 to indicate that the RTP packet
	// payload contains either the final fragment of a fragmented Access
	// Unit or one or more complete Access Units
	packer->pkt.rtp.m = (0 == bytes) ? 1 : 0;       // 最后一个AU mark设置为1,否则为0
	n = rtp_packet_serialize_header(&packer->pkt, rtp, n);
	if (n != RTP_FIXED_HEADER)
	{
		assert(0);
		return -1;
	}

	memcpy(rtp + n, header, N_AU_HEADER);   // N_AU_HEADER为什么是4， AU_HEADER_LENGTH AU_HEADER
	memcpy(rtp + n + N_AU_HEADER, packer->pkt.payload, packer->pkt.payloadlen); // 封装payload
	r = packer->handler.packet(packer->cbparam, rtp, n + N_AU_HEADER + packer->pkt.payloadlen, packer->pkt.rtp.timestamp, 0);
	packer->handler.free(packer->cbparam, rtp);
}
```

**关于MTU的大小，参考下面**
### ** UDP 数据包与 MTU 的关系**

- **UDP 数据包**由两部分组成：
    - **UDP 头部**（8 字节）
    - **UDP 数据载荷**（用户实际数据）。
- 当 UDP 数据包被封装到 IP 包中时，整个 IP 包的大小不能超过 MTU。  
    因此，**UDP 数据载荷的最大长度**为：

```text
UDP数据载荷最大长度 = MTU - IP头部长度 - UDP头部长度
```

以以太网为例（MTU=1500）：

```text
UDP数据载荷最大长度 = 1500 - 20（IP头） - 8（UDP头） = 1472字节
```


- 因此，我们这里要计算一下剩余的AAC数据大小，通常如果不超过MTU，剩余的大小就是0了，也就可以直接跳出`for`循环了

```c
packer->pkt.payload = ptr;
// N_AU_HEADER 占据了4个字节，AU-headers-length占2个字节，AU-header占2个字节
packer->pkt.payloadlen = (bytes + N_AU_HEADER + RTP_FIXED_HEADER) <= packer->size ?     // 判断是否要划分多个AU
			bytes : (packer->size - N_AU_HEADER - RTP_FIXED_HEADER);
ptr += packer->pkt.payloadlen;
bytes -= packer->pkt.payloadlen;        // 剩余的字节数

n = RTP_FIXED_HEADER + N_AU_HEADER + packer->pkt.payloadlen;
```


- 这段代码主要是在填写AU-header-length和AU-header
- 因为我们一个RTP包只填充一个AU，因此比较简单，其中的`size`代表当前AU的字节长度
```c
// 3.3.6. High Bit-rate AAC
// SDP fmtp: sizeLength=13; indexLength=3; indexDeltaLength = 3;
// au-header的高13个bits就是一个au 的字节长度：
header[0] = 0x00;   // 高位
header[1] = 0x10; // 低位 16-bits AU headers-lenght
//  AU headers 用2个字节，高13bit是 AU size
header[2] = 0; header[3] = 0;
header[2] = (uint8_t)(size >> 5);           // 高位
header[3] = (uint8_t)(size & 0x1f) << 3;    // 低位   这里一个包只发送一个AU
```

**具体看下面的解析**
 
 - **构建 AU-headers-length 字段（前 2 字节）**
```c
header[0] = 0x00;   // 高位
header[1] = 0x10; // 低位 16-bits AU headers-lenght
```

- **AU-headers-length**是一个**16 位字段**，表示后续所有 AU-header 的总长度（以 bit 为单位）。
- 代码中设置为`0x0010`（即十进制 16），表示后续的 AU-header 总长度为**16 bit（2 字节）**。
    - 因为每个 RTP 包只包含**1 个 AU**，所以只需 1 个 AU-header，长度为 2 字节。

- 构建单个 AU-header 字段（后 2 字节）
```c
//  AU headers 用2个字节，高13bit是 AU size
header[2] = 0; header[3] = 0;
header[2] = (uint8_t)(size >> 5);           // 高位
header[3] = (uint8_t)(size & 0x1f) << 3;    // 低位   这里一个包只发送一个AU
```


- 我们在SDP中协商了，使用13位表示AU的长度，如下
```c
// SDP fmtp: sizeLength=13; indexLength=3; indexDeltaLength = 3;
```

- **目标**：将`size`（当前 AU 的字节长度）转换为**13 位字段**，存储在 2 字节（16 位）中。
- **位运算分解**：
    - `size >> 5`：将`size`右移 5 位，取其**高 8 位中的前 5 位**（因为 13 位 = 5 位 + 8 位）。
    - `size & 0x1f`：取`size`的**低 5 位**（0x1f 是二进制`11111`），然后左移 3 位，填充到`header[3]`的**高 5 位**，低 3 位补 0。
- **示例**：若`size=1460`（十进制）：
    - 二进制：`10110111100`（11 位，不足 13 位前补零为`0010110111100`）。
    - 高 5 位：`00101`（十进制 5），对应`header[2] = 5`（二进制`00000101`）。
    - 低 8 位：`10111100`，但因`sizeLength=13`，实际低 8 位中仅用前 8 位中的低 8 位的前 5 位？不，更准确地说，13 位被拆分为：
        - 高 5 位：`00101`（存于`header[2]`的高 5 位，低 3 位补 0）。
        - 低 8 位：`10111100`（存于`header[3]`的高 5 位，低 3 位补 0，即`10111100000`的高 5 位是`10111`，但这里代码中是低 5 位左移 3 位，所以实际是`10111`左移 3 位为`10111000`，即`header[3] = 0xB8`）。


**来看AU-header的结构**

- 单个 AU-header（2 字节）
- 包含 sizeLength=13（AU 长度）和 indexLength=3（索引）等字段。
- 代码中仅处理 sizeLength=13，索引字段默认设为 0（因只发送一个 AU）。

**因此，我们只需要处理高13位，转换为对应的AU长度的二进制，然后保留后3位为0，不使用，因为只有一个AU，所以不需要填充index和delta，直接为0即可**


#### 序列化RTP报文

- 将得到的报文序列化为二进制，得到序列化后的总长度

```c
// 把可读RTP packet封装成要发送出去的数据 序列化
int rtp_packet_serialize_header(const struct rtp_packet_t *pkt, void* data, int bytes)
{
    int hdrlen;
    uint32_t i;
    uint8_t* ptr;

    if (RTP_VERSION != pkt->rtp.v || 0 != (pkt->extlen % 4))
    {
        assert(0); // RTP version field must equal 2 (p66)
        return -1;
    }

    // RFC3550 5.1 RTP Fixed Header Fields(p12)
    hdrlen = RTP_FIXED_HEADER + pkt->rtp.cc * 4 + (pkt->rtp.x ? 4 : 0);
    if (bytes < hdrlen + pkt->extlen)
        return -1;

    ptr = (uint8_t *)data;
    nbo_write_rtp_header(ptr, &pkt->rtp);
    ptr += RTP_FIXED_HEADER;

    // pkt contributing source
    for (i = 0; i < pkt->rtp.cc; i++, ptr += 4)
    {
        nbo_w32(ptr, pkt->csrc[i]);     // csrc列表封装到头部
    }

    // pkt header extension
    if (1 == pkt->rtp.x)
    {
        // 5.3.1 RTP Header Extension
        assert(0 == (pkt->extlen % 4));
        nbo_w16(ptr, pkt->reserved);
        nbo_w16(ptr + 2, pkt->extlen / 4);
        memcpy(ptr + 4, pkt->extension, pkt->extlen);   // extension封装到头部
        ptr += pkt->extlen + 4;
    }

    return hdrlen + pkt->extlen;
}
```

- 最后通过回调的发送函数，将RTP报文通过UDP的socket发送出去
```c
r = packer->handler.packet(packer->cbparam, rtp, n + N_AU_HEADER + packer->pkt.payloadlen, packer->pkt.rtp.timestamp, 0);
```

- 注意在使用socket前，如果是Windows需要初始化一下socket库
```c
ctx.addr.sin_family = AF_INET;
ctx.addr.sin_port = htons(DEST_PORT);
ctx.addr.sin_addr.s_addr = inet_addr(DEST_IP);
ctx.fd =socket(AF_INET,SOCK_DGRAM,0);
```

```c
BOOL InitWinsock()
{
    int Error;
    WORD VersionRequested;
    WSADATA WsaData;
    VersionRequested=MAKEWORD(2,2);
    Error=WSAStartup(VersionRequested,&WsaData); //启动WinSock2
    if(Error!=0)
    {
        return FALSE;
    }
    else
    {
        if(LOBYTE(WsaData.wVersion)!=2||HIBYTE(WsaData.wHighVersion)!=2)
        {
            WSACleanup();
            return FALSE;
        }

    }
    return TRUE;
}
```


#### 生成SDP协议

- 接收端要想读取RTP报文，并且正确解析报文，则需要通过SDP协议来协商
- AAC的SDP协议需要有音频的采样率和通道格式，以及`profile`类型，这里不直接使用采样率，而是使用对应ADTS采样率的那个表
- 具体生成的SDP协议如下：

```c
char demo[] =
	"m=audio %d RTP/AVP %d\n"
	"a=rtpmap:%d %s/%d/%d\n"
	"a=fmtp:%d streamtype=5;profile-level-id=1;sizeLength=13;IndexLength=3;indexDeltaLength=3;mode=AAC-hbr;config=%d;\n"
	"c=IN IP4 %s";
```

![[Pasted image 20250330192422.png|400]]

- 代码来看，是这样的
```c
if(freq == 96000) _freq = 0;
else if(freq == 88200) _freq = 1;
else if(freq == 64000) _freq = 2;
else if(freq == 48000) _freq = 3;
else if(freq == 44100) _freq = 4;
else if(freq == 32000) _freq = 5;
else if(freq == 24000) _freq = 6;
else if(freq == 22050) _freq = 7;
else if(freq == 16000) _freq = 8;
else if(freq == 12000) _freq = 9;
else if(freq == 11025) _freq = 10;
else if(freq == 8000) _freq = 11;
else if(freq == 7350) _freq = 12;
```

- 这里还需要从ADTS中读取出profile和采样率对应的索引
- profile的标准，与对应的mpeg标准有关

一个是mpeg2标准：

![[Pasted image 20250330192109.png|600]]

一个是mpeg4标准

![[Pasted image 20250330192140.png|600]]

因为ADTS读取的profile是mpeg2标准的，因此我们要+1，转换为我们需要的mpeg4标准

```c
// 从aac adts header读取出来的profile是被减1的
config = profile + 1;     config <<= 5; // 5	aac的profile, 通常情况是1, 或者2
config |= _freq; config <<= 4;  //aac的采样频率的索引
config |= chn; config <<= 3;    //
//转成16进制
config = ((config>>12)&0xF)*1000 + ((config>>8)&0xF)*100 + ((config>>4)&0xF)*10 + ((config>>0)&0xF);
snprintf(buff, sizeof(buff), demo, port, type, type, typeName, freq, chn, type, config, ip);
```

- 完整的生成SDP协议的函数如下
```c
void aac_rtp_create_sdp(uint8_t *file, uint8_t *ip, uint16_t port,
                        uint16_t profile,
                        uint16_t chn,
                        uint16_t freq, uint16_t type)
{
    char buff[1024] = {0};
    char typeName[64] = {0};
    // char demo[] =
    //     "m=audio 9832 RTP/AVP 97\n"
    //     "a=rtpmap:97 mpeg4-generic/44100/2\n"
    //     "a=fmtp:97 sizeLength=13;mode=AAC-hbr;config=1210;\n"
    //     "c=IN IP4 127.0.0.1";
    char demo[] =
        "m=audio %d RTP/AVP %d\n"
        "a=rtpmap:%d %s/%d/%d\n"
        "a=fmtp:%d streamtype=5;profile-level-id=1;sizeLength=13;IndexLength=3;indexDeltaLength=3;mode=AAC-hbr;config=%d;\n"
        "c=IN IP4 %s";
    uint16_t config = 1410, _freq = 8;
    int fd;

    strcpy(typeName, "mpeg4-generic");      // 这里先支持AAC该类型的

    if(freq == 96000) _freq = 0;
    else if(freq == 88200) _freq = 1;
    else if(freq == 64000) _freq = 2;
    else if(freq == 48000) _freq = 3;
    else if(freq == 44100) _freq = 4;
    else if(freq == 32000) _freq = 5;
    else if(freq == 24000) _freq = 6;
    else if(freq == 22050) _freq = 7;
    else if(freq == 16000) _freq = 8;
    else if(freq == 12000) _freq = 9;
    else if(freq == 11025) _freq = 10;
    else if(freq == 8000) _freq = 11;
    else if(freq == 7350) _freq = 12;
    // 从aac adts header读取出来的profile是被减1的
    config = profile + 1;     config <<= 5; // 5	aac的profile, 通常情况是1, 或者2
    config |= _freq; config <<= 4;  //aac的采样频率的索引
    config |= chn; config <<= 3;    //
    //转成16进制
    config = ((config>>12)&0xF)*1000 + ((config>>8)&0xF)*100 + ((config>>4)&0xF)*10 + ((config>>0)&0xF);
    snprintf(buff, sizeof(buff), demo, port, type, type, typeName, freq, chn, type, config, ip);
    remove(file);
    if((fd = fopen(file, "wt")) > 0)
    {
        fwrite(buff, strlen(buff), 1, fd);
        fclose(fd);
    }
}
```


#### 循环读取AAC文件发送RTP报文

- 以下的参数，主要是计算发送音频的时间大小，主要是用于发送RTP报文时的流量控制，防止一直发送，导致接收端buffer溢出
- 主要是计算一帧可以播放的时长，并且使用系统时间来做检查，看发送的数据是否被播完了
```c
int64_t start_time = get_current_time();
int64_t cur_time = get_current_time();
double sum_time = 0;                        // 累加总共可以播放的时长
double frame_duration = 1024*1000/44100;    //一帧数据播放的时长
int64_t frame_samples = (aac_frame->header.adts_buffer_fullness + 1)/2;

frame_duration = frame_samples*1000.0/(aac_freq[aac_frame->header.sampling_frequency_index]); // 读取aac信息修正帧持续时间
```


- 这里我们读取的AAC文件，是带有ADTS的
- `rtp_payload_encode_input`这个函数相当于每次读取一帧AAC数据，然后发送RTP报文，将文件指针指向下一个AAC的ADTS开头
- 发送RTP报文之后，需要累加发送的采样点个数，单位是1/sample_rate

```c
 while(!feof(bits))
    {
        // 传入的aac帧是带adts header的
        int ret = rtp_payload_encode_input(ctx.encoder_aac, aac_frame->frame_buf, aac_frame->frame_len, timestamp);
        timestamp += (aac_frame->header.adts_buffer_fullness + 1)/2;        // 叠加采样点，单位为1/采样率
//        if(total_size > 200*1024)
//            break;
        total_size += aac_frame->frame_len;
        printf("ret:%d,frame_len:%d,total_size:%uk, frame_duration:%lf\n", ret, aac_frame->frame_len, total_size/1024, frame_duration);
        sum_time += frame_duration;     // 叠加可以播放的时长
        cur_time = get_current_time(); // darren修正发送aac的时间间隔
        while((cur_time - start_time) < (int64_t)(sum_time - 50))
        {
            //            printf("cur_time - start_time:%ld\n", cur_time - start_time);
            //            printf("sum_time:%lf\n",  sum_time);
#ifdef WIN32
            Sleep(10);
#endif
#ifdef linux
            usleep(10000);
#endif
            cur_time = get_current_time();
            if(feof(bits))
                break;
        }
        if(aac_get_one_frame(aac_frame, bits) < 0)
        {
            printf("aac_get_one_frame failed\n");
            break;
        }
    }
```

- 下面的代码就是计算已经发送了的采样点对应的时长，看看是否需要继续发送，或是休眠
```c
// 传入的aac帧是带adts header的
int ret = rtp_payload_encode_input(ctx.encoder_aac, aac_frame->frame_buf, aac_frame->frame_len, timestamp);
timestamp += (aac_frame->header.adts_buffer_fullness + 1)/2;        // 叠加采样点，单位为1/采样率
//        if(total_size > 200*1024)
//            break;
total_size += aac_frame->frame_len;
printf("ret:%d,frame_len:%d,total_size:%uk, frame_duration:%lf\n", ret, aac_frame->frame_len, total_size/1024, frame_duration);
sum_time += frame_duration;     // 叠加可以播放的时长
cur_time = get_current_time(); // darren修正发送aac的时间间隔
```

- 如果需要继续发送，那么while循环条件就不会进入，而是继续读取AAC数据，然后走外层循环，持续发送RTP报文

```c
if(aac_get_one_frame(aac_frame, bits) < 0)
{
	printf("aac_get_one_frame failed\n");
	break;
}
```

- 其中`aac_get_one_frame`函数，就是从AAC文件中读取一帧音频包
```c
//这里没有去检测sync word，如果中间有数据丢失该函数将不起作用
int aac_get_one_frame (aac_frame_t *aac_frame, FILE *bits)
{
    // 1. 先读取7个字节，放到adts_buf
    if (7 != fread (aac_frame->adts_buf, 1, 7, bits))//从码流中读3个字节
    {
        printf("read adts_buf failed\n");
        return -1;
    }
    // 2.解析adts header
    if(aac_parse_header(aac_frame->adts_buf, &aac_frame->header, 0) < 0)
    {
        return -1;
    }
    // 3.根据解析结果查看有没有校验
    if(0 == aac_frame->header.protection_absent)
    {
        aac_frame->adts_len = 9;    // 变成adts header长度就是9个字节
        // 0表示有CRC校验
        if (2 != fread (&aac_frame->adts_buf[7], 1, 2, bits))//从码流中读2个字节
        {
            return -1;
        }
    } else {
        aac_frame->adts_len = 7;
    }
    aac_frame->frame_len =  aac_frame->header.aac_frame_length; // 整帧长度
    memcpy(aac_frame->frame_buf, aac_frame->adts_buf, aac_frame->adts_len); // 拷贝adts header

    if ((aac_frame->frame_len - aac_frame->adts_len)        // 从文件读取data部分
        != fread (&aac_frame->frame_buf[aac_frame->adts_len], 1,
                  aac_frame->frame_len - aac_frame->adts_len, bits))
    {
        printf("read aac frame data failed\n");
        return -1;
    }

    return 0;
}
```


- 如果发送的数据已经足够播放了，这里检查的时间是足够发送多了50ms，多的是为了给接收端做缓存，那么我们就持续休眠，并且更新系统时钟，然后进行再次检查

```c
while((cur_time - start_time) < (int64_t)(sum_time - 50))
{
	//            printf("cur_time - start_time:%ld\n", cur_time - start_time);
	//            printf("sum_time:%lf\n",  sum_time);
#ifdef WIN32
	Sleep(10);
#endif
#ifdef linux
	usleep(10000);
#endif
	cur_time = get_current_time();
	if(feof(bits))
		break;
}
```

