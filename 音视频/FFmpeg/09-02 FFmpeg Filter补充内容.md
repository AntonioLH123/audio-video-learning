1. [[#1 FFmpeg filter简介|1 FFmpeg filter简介]]
2. [[#2 filter的使⽤⽅法|2 filter的使⽤⽅法]]
	1. [[#2 filter的使⽤⽅法#2.1 filter的语法|2.1 filter的语法]]
	2. [[#2 filter的使⽤⽅法#2.2 filterchain的语法|2.2 filterchain的语法]]
	3. [[#2 filter的使⽤⽅法#2.3 filtergraph的语法|2.3 filtergraph的语法]]
3. [[#3 基本结构|3 基本结构]]
4. [[#4 创建简单的滤波过程|4 创建简单的滤波过程]]
5. [[#5 创建复杂的滤波过程|5 创建复杂的滤波过程]]
6. [[#6 滤波API|6 滤波API]]
7. [[#实现流程|实现流程]]
	1. [[#准备文件|准备文件]]
	2. [[#读取图片文件|读取图片文件]]
	3. [[#初始化滤镜图|初始化滤镜图]]
	4. [[#生成滤镜帧|生成滤镜帧]]
	5. [[#保存图片|保存图片]]
	6. [[#结束工作|结束工作]]
	7. [[#实现流程#整体代码|整体代码]]

# 1 FFmpeg filter简介

FFmpeg filter提供了很多⾳视频特效处理的功能，⽐如视频缩放、截取、翻转、叠加等。

其中定义了很多的filter，例如以下常⽤的⼀些filter。

- scale：视频/图像的缩放
- overlay：视频/图像的叠加
- crop：视频/图像的裁剪
- trim：截取视频的⽚段
- rotate：以任意⻆度旋转视频

⽀持的filter的列表可以通过以下命令获得。
```shell
ffmpeg -filters
```

也可以查看⽂档`[2]`，具体某个版本的⽀持情况以命令⾏获取到的结果为准。

- 以下是filter的⼀个简单的应⽤示例，对视频的宽和⾼减半

```shell
ffmpeg -i input -vf scale=iw/2:ih/2 output
```


# 2 filter的使⽤⽅法

- 学习filter的使⽤，先需要了解⼀下filter的语法。
- FFmpeg中filter包含三个层次，filter->filterchain->filtergraph。

**具体参考下图：**

![[Pasted image 20250410142313.png|500]]


**说明：**

- 第⼀层是 filter 的语法。
- 第⼆层是 filterchain的语法。
- 第三层是 filtergraph的语法。


- filtergraph可以⽤⽂本形式表示，可以作为ffmpeg中的-filter/-vf/-af和-filter_complex选项以及ffplay中的-vf/-af和libavfilter/avfilter.h中定义的avfilter_graph_parse2()函数的参数。
- 为了说明可能的情况，我们考虑下⾯的例⼦“把视频的上部分镜像到下半部分”。

**处理流程如下：**
1. 使⽤split filter将输⼊流分割为两个流`[main]`和`[temp]`。
2. 其中⼀个流`[temp]`通过crop filter把下半部分裁剪掉。
3. 步骤2中的输出再经过vflip filter对视频进⾏和垂直翻转，输出`[flip]`。
4. 把步骤3中输出`[flip]`叠加到`[main]`的下半部分。

以下整个处理过程的⼀个图示，也就是对filtergraph的⼀个描述`[2]`

```
              [main]
input --> split ---------------------> overlay --> output
               |                             ^
               |[tmp]                  [flip]|
               +-----> crop --> vflip -------+
```


可以⽤以下的命令来实现这个流程
```shell
ffmpeg -i INPUT -vf "split [main][tmp]; [tmp] crop=iw:ih/2:0:0, vflip [flip]; [main][flip] overlay=0:H/2" OUTPUT
```

处理结果如下图所示。

![[Pasted image 20250410142709.png|600]]



下⾯具体了解每⼀层的语法，从⽽理解上⾯这个命令的含义。

## 2.1 filter的语法

⽤⼀个字符串描述filter的组成，形式如下

```shell
[in_link_1]…[in_link_N]filter_name=parameters[out_link_1]…[out_link_M]
```

**参数说明：**

1. `[in_link_N]`、`[out_link_N]`：⽤来标识输⼊和输出的标签。in_link_N是标签名，标签名可以任意命名，需使⽤⽅括号括起来。在filter_name的前⾯的标签⽤于标识输⼊，在filter_name后⾯的⽤于标识输出。⼀个filter可以有多个输⼊和多个输出，没有输⼊的filter称为source filter，没有输出的filter称为sink filter。对输⼊或输出打标签是可选的，打上标签是为了连接其他filter时使⽤。
2. filter_name：filter的名称。
3. “=parameters”：包含初始化filter的参数，是可选的。“=parameters”有以下⼏种形式

- 使⽤':'字符分隔的⼀个“键=值”对列表。如下所示。

```shell
ffmpeg -i input -vf scale=w=iw/2:h=ih/2 output
ffmpeg -i input -vf scale=h=ih/2:w=iw/2 output
```


- 使⽤':'字符分割的“值”的列表。在这种情况下，键按照声明的顺序被假定为选项名。例如，scale filter的前两个选项分别是w和h，当参数列表为“iw/2:ih/2”时，iw/2的值赋给w，ih/2的值赋给h。如下所示。

```shell
ffmpeg -i input -vf scale=iw/2:ih/2 output
```

- 使⽤':' 字符分隔混合“值”和“键=值”对的列表。“值”必须位于“键=值”对之前，并遵循与前⼀点相同的约束顺序。之后的“键=值”对的顺序不受约束。如下所示。

```shell
ffmpeg -i input -vf scale=iw/2:h=ih/2 output
```

- filter类定义了filter的特性以及输⼊和输出的数量，某个filter的使⽤⽅式可以通过以下命令获知。
- 也可以查看⽂档`[2`，但具体某个版本的参数形式以命令⾏获取到的结果为准。
```shell
ffmpeg -h filter=filter_name
```

以下是rotate filter的使⽤⽅式

- 可以看出它⽀持slice threading。
- Inputs下⾯定义的是输⼊。可以看出rotate filter有⼀个输⼊，格式为Video。
- Outputs下⾯定义的是输出。可以看出rotate filter有有⼀个输出，格式为video。
- AVOptions下⾯定义了⽀持的参数，后⾯有默认值描述。为了简化输⼊参数，对⻓的参数名提供⼀个简化的名称。⽐如rotate filter中，“angle”的简化名称是“a”。

```shell
Filter rotate
Rotate the input image.
slice threading supported
Inputs:
   #0: default (video)
Outputs:
   #0: default (video)
rotate AVOptions:
angle             <string>     ..FV..... set angle (in radians) (default "0")
a                 <string>     ..FV..... set angle (in radians) (default "0")
out_w             <string>     ..FV..... set output width expression (default "iw")
ow                <string>     ..FV..... set output width expression (default "iw")
out_h             <string>     ..FV..... set output height expression (default "ih")
oh                <string>     ..FV..... set output height expression (default "ih")
fillcolor         <string>     ..FV..... set background fill color (default "black")
c                 <string>     ..FV..... set background fill color (default "black")
bilinear          <boolean>    ..FV..... use bilinear interpolation (default true)
```



- 以下是使⽤到fiter的标签名的⼀个示例：抽取视频Y、U、V分量到不同的⽂件
- extractplanes filter指定了三个输出，分别是 `[y][u][v]`，抽取后，将不同的输出保存到不同的⽂件中。

```shell
ffmpeg -i input.mp4 -filter_complex "extractplanes=y+u+v[y][u][v]" -map "[y]" input_y.mp4 -map "[u]" input_u.mp4 -map "[v]" input_v.mp4
```

## 2.2 filterchain的语法

⽤⼀个字符串描述filterchain的组成，形式如下
```
"filter1, filter2, ... filterN-1, filterN"
```

**说明：**
1. 由⼀个或多个filter的连接⽽成，filter之间以逗号“,”分隔。
2. 每个filter都连接到序列中的前⼀个filter，即前⼀个filter的输出是后⼀个filter的输⼊。

**⽐如示例**
```shell
ffmpeg -i INPUT -vf "split [main][tmp]; [tmp] crop=iw:ih/2:0:0, vflip [flip]; [main][flip] overlay=0:H/2" OUTPUT
```

**示例说明：**
- crop、vflip在同⼀个filterchain中

## 2.3 filtergraph的语法

⽤⼀个字符串描述filtergraph的组成，形式如下
```
"filterchain1;filterchain2;...filterchainN-1;fiterchainN
```

**说明：**
1. 由⼀个或多个filter的组合⽽成，filterchain之间⽤分号";"分隔。
2. filtergraph是连接filter的有向图。它可以包含循环，⼀对filter之间可以有多个连接。
3. 当在filtergraph中找到两个相同名称的标签时，将创建相应输⼊和输出之间的连接。
4. 如果输出没有被打标签，则默认将其连接到filterchain中下⼀个filter的第⼀个未打标签的输⼊。例如
以下filterchain中。

```
nullsrc, split[L1], [L2]overlay, nullsink
```

说明：split filter有两个输出，overlay filter有两个输⼊。split的第⼀个输出标记为“L1”，overlay的第⼀个输⼊pad标记为“L2”。split的第⼆个输出将连接到overlay的第⼆个输⼊。

5. 在⼀个filter描述中，如果没有指定第⼀个filter的输⼊标签，则假定为“In”。如果没有指定最后⼀个filter的输出标签，则假定为“out”。
6. 在⼀个完整的filterchain中，所有没有打标签的filter输⼊和输出必须是连接的。如果所有filterchain的所有filter输⼊和输出pad都是连接的，则认为filtergraph是有效的`[2]`。

**⽐如示例**

```shell
ffmpeg -i INPUT -vf "split [main][tmp]; [tmp] crop=iw:ih/2:0:0, vflip[flip]; [main][flip] overlay=0:H/2" OUTPUT
```

其中有三个filterchain, 分别是：
1. `"split [main][tmp]"`。它只有⼀个filter，即 split，它有⼀个默认的输⼊，即INPUT解码后的frame。
有两个输出, 以 `[main]`, `[tmp]` 标识。
2. `"[tmp] crop=iw:ih/2:0:0, vflip [flip]"`。它由两个filter组成，crop和vflip，crop的输⼊ 为`[tmp]`，
vflip的输出标识为`[flip]`。
3.`"[main][flip] overlay=0:H/2"`。它由⼀个filter组成，即overlay。有两个输⼊，`[main]`和`[flip]`。有⼀
个默认的输出。

# 3 基本结构

我们把⼀整个滤波的流程称为滤波过程。下⾯是⼀个滤波过程的结构

![[Pasted image 20250410145128.png|600]]

图中简要指示出了滤波所⽤到的各个结构体，各个结构体有如下作⽤：

| AVFilterGraph   | ⽤于统合这整个滤波过程的结构体。                                                                                                                                                 |
| --------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| AVFilter        | 滤波器，滤波器的实现是通过AVFilter以及位于其下的结构体/函数来维护的。                                                                                                                          |
| AVFilterContext | ⼀个滤波器实例，即使是同⼀个滤波器，但是在进⾏实际的滤波时，也会由于输⼊<br>的参数不同⽽有不同的滤波效果，AVFilterContext就是在实际进⾏滤波时⽤于维护<br>滤波相关信息的实体。                                                               |
| AVFilterLink    | 滤波器链，作⽤主要是⽤于连接相邻的两个AVFilterContext。为了实现⼀个滤波过<br>程，可能会需要多个滤波器协同完成，即⼀个滤波器的输出可能会是另⼀个滤波器<br>的输⼊，AVFilterLink的作⽤是串联两个相邻的滤波器实例，形成两个滤波器之间的<br>通道。                       |
| AVFilterPad     | 滤波器的输⼊输出端⼝，⼀个滤波器可以有多个输⼊以及多个输出端⼝，相邻滤波<br>器之间是通过AVFilterLink来串联的，⽽位于AVFilterLink两端的分别就是前⼀个滤<br>波器的输出端⼝以及后⼀个滤波器的输⼊端⼝。                                               |
| buffersrc       | ⼀个特殊的滤波器，这个滤波器的作⽤就是充当整个滤波过程的⼊⼝，通过调⽤该<br>滤波器提供的函数（如av_buffersrc_add_frame）可以把需要滤波的帧传输进⼊滤<br>波过程。在创建该滤波器实例的时候需要提供⼀些关于所输⼊的帧的格式的必要参<br>数（如：time_base、图像的宽⾼、图像像素格式等）。 |
| buffersink      | ⼀个特殊的滤波器，这个滤波器的作⽤就是充当整个滤波过程的⼊⼝，通过调⽤该<br>滤波器提供的函数（如av_buffersrc_add_frame）可以把需要滤波的帧传输进⼊滤<br>波过程。在创建该滤波器实例的时候需要提供⼀些关于所输⼊的帧的格式的必要参<br>数（如：time_base、图像的宽⾼、图像像素格式等）。 |

# 4 创建简单的滤波过程

创建整个滤波过程包含以下步骤：

⾸先需要得到整个滤波过程所需的滤波器（AVFilter），其中buffersrc以及buffersink是作为输⼊以及输出所必须的两个滤波器。

```c
const AVFilter *buffersrc = avfilter_get_by_name("buffer");
const AVFilter *buffersink = avfilter_get_by_name("buffersink");
const AVFilter *myfilter = avfilter_get_by_name("myfilter");
```

创建统合整个滤波过程的滤波图结构体（AVFilterGraph）

```c
filter_graph = avfilter_graph_alloc();
```

创建⽤于维护滤波相关信息的滤波器实例（AVFilterContext）

```c
AVFilterContext *in_video_filter = NULL;
AVFilterContext *out_video_filter = NULL;
AVFilterContext *my_video_filter = NULL;
avfilter_graph_create_filter(&in_video_filter, buffersrc, "in", args,NULL, filter_graph);
avfilter_graph_create_filter(&out_video_filter, buffersink, "out", NULL, NULL, filter_graph);
avfilter_graph_create_filter(&my_video_filter, myfilter, "myfilter",NULL, NULL, filter_graph);
```

⽤AVFilterLink把相邻的两个滤波实例连接起来
```c
avfilter_link(in_video_filter, 0, my_video_filter, 0);
avfilter_link(my_video_filter, 0, out_video_filter, 0);
```

提交整个滤波图
```c
avfilter_graph_config(filter_graph, NULL);
```

# 5 创建复杂的滤波过程

- 当滤波过程复杂到⼀定程度时，即需要多个滤波器进⾏复杂的连接来实现整个滤波过程，这时候对于调⽤者来说，继续采⽤上述⽅法来构建滤波图就显得不够效率。对于复杂的滤波过程，ffmpeg提供了⼀个更为⽅便的滤波过程创建⽅式。
- 这种复杂的滤波器过程创建⽅式要求⽤户以字符串的⽅式描述各个滤波器之间的关系。如下是⼀个描述复杂滤波过程的字符串的例⼦：
```c
[0]trim=start_frame=10:end_frame=20[v0];\
[0]trim=start_frame=30:end_frame=40[v1];\
[v0][v1]concat=n=2[v2];\
[1]hflip[v3];\
[v2][v3]overlay=eof_action=repeat[v4];\
[v4]drawbox=50:50:120:120:red:t=5[v5]
```

以上是⼀个连续的字符串，为了⽅便分析我们把该字符串进⾏了划分，每⼀⾏都是⼀个滤波器实例，对于⼀⾏：

1. 开头是⼀对中括号，中括号内的是输⼊的标识名0。
2. 中括号后⾯接着的是滤波器名称trim。
3. 名称后的第⼀个等号后⾯是滤波器参数start_frame=10:end_frame=20，这⾥有两组参数，两组参数⽤冒号分开。
4. 第⼀组参数名称为start_frame，参数值为10，中间⽤等号分开。
5. 第⼆组参数名称为end_frame，参数值为20，中间⽤等号分开。
6. 最后也有⼀对中括号，中括号内的是输出的标识名v0。
7. 如果⼀个滤波实例的输⼊标识名与另⼀个滤波实例的输出标识名相同，则表示这两个滤波实例构成滤波链。
8. 如果⼀个滤波实例的输⼊标识名或者输出标识名⼀直没有与其它滤波实例的输出标识名或者输⼊标识名相同，则表明这些为外部的输⼊输出，通常我们会为其接上buffersrc以及buffersink。按照这种规则，上⾯的滤波过程可以被描绘成以下滤镜图

![[Pasted image 20250410145932.png|600]]


ffmpeg提供⼀个函数⽤于解析这种字符串：avfilter_graph_parse2。这个函数会把输⼊的字符串⽣成如上⾯的滤波图，不过我们需要⾃⾏⽣成buffersrc以及buffersink的实例，并通过该函数提供的输⼊以及输出接⼝把buffersrc、buffersink与该滤波图连接起来。整个流程包含以下步骤：


- 创建统合整个滤波过程的滤波图结构体（AVFilterGraph）
```c
filter_graph = avfilter_graph_alloc();
```

- 解析字符串，并构建该字符串所描述的滤波图
```c
avfilter_graph_parse2(filter_graph, graph_desc, &inputs, &outputs);
```

- 其中inputs与outputs分别为输⼊与输出的接⼝集合，我们需要为这些接⼝接上输⼊以及输出。
```c
for (cur = inputs, i = 0; cur; cur = cur->next, i++) {
    const AVFilter *buffersrc = avfilter_get_by_name("buffer");
    avfilter_graph_create_filter(&filter, buffersrc, name, args, NULL, filter_graph);
    avfilter_link(filter, 0, cur->filter_ctx, cur->pad_idx);
}
avfilter_inout_free(&inputs);

for (cur = outputs, i = 0; cur; cur = cur->next, i++) {
    const AVFilter *buffersink = avfilter_get_by_name("buffersink");
    avfilter_graph_create_filter(&filter, buffersink, name, NULL, NULL, filter_graph);
    avfilter_link(cur->filter_ctx, cur->pad_idx, filter, 0);
}
avfilter_inout_free(&outputs);
```

- 提交整个滤波图
```c
avfilter_graph_config(filter_graph, NULL);
```

# 6 滤波API

- 上⾯主要讨论了如何创建滤波过程，不过要进⾏滤波还需要把帧传输进⼊该过程，并在滤波完成后从该过程中提取出滤波完成的帧。
- buffersrc提供了向滤波过程输⼊帧的API：`av_buffersrc_add_frame`。向指定的buffersrc实例输⼊想要进⾏滤波的帧就可以把帧传⼊滤波过程。
```c
av_buffersrc_add_frame(c->in_filter, pFrame);
```

- buffersink提供了从滤波过程提取帧的API：av_buffersink_get_frame。可以从指定的buffersink实例提取滤波完成的帧。
- 当av_buffersink_get_frame返回值⼤于0则表示提取成功。
```c
av_buffersink_get_frame(c->out_filter, pFrame);
```

# 实现流程

#### 准备文件

- 在`build`目录下准备两张图片(`main.jpg`和`logo.jpg`)用于叠加

![[Pasted image 20250410170409.png|600]]

#### 读取图片文件

- 读取图片文件的方式和读取媒体文件类似，只不过只有一帧图像
- `get_frame_from_jpegfile`函数从本地文件中读取图片，并且将图片数据拷贝到`frame`中
```c
AVFrame* get_frame_from_jpegfile(const char *filename)
{
    int ret = 0;
    AVFormatContext *format_ctx = NULL;
    if ((ret = avformat_open_input(&format_ctx, filename, NULL, NULL)) != 0) {
        char error_msg_buf[256] = {0};
        av_strerror(ret, error_msg_buf, sizeof(error_msg_buf));
        printf("Error: avformat_open_input failed: %s\n", error_msg_buf);
        return NULL;
    }

    avformat_find_stream_info(format_ctx, NULL);

    AVCodec *codec = NULL;
    int video_stream_idx = -1;
    video_stream_idx = av_find_best_stream(format_ctx, AVMEDIA_TYPE_VIDEO, -1, -1, &codec, 0);
    if (video_stream_idx < 0)
        goto cleanup_and_return;

    AVCodecContext *av_codec_ctx = avcodec_alloc_context3(codec);

    ret = avcodec_open2(av_codec_ctx, codec, NULL);
    if (ret < 0)
        goto cleanup_and_return;

    AVPacket pkt;
    av_init_packet(&pkt);
    pkt.data = NULL;
    pkt.size = 0;
    ret = av_read_frame(format_ctx, &pkt);
    if (ret < 0)
        goto cleanup_and_return;
    ret = avcodec_send_packet(av_codec_ctx, &pkt);
    if (ret < 0)
        goto cleanup_and_return;

    AVFrame* frame = av_frame_alloc();
    ret = avcodec_receive_frame(av_codec_ctx, frame);
    if (ret < 0)
        av_frame_free(&frame);

cleanup_and_return:
    if (format_ctx)
        avformat_close_input(&format_ctx);
    if (av_codec_ctx)
        avcodec_free_context(&av_codec_ctx);

    return frame;
}

```

- 依次获得两张图片的`frame`
```c
AVFrame *main_frame = get_frame_from_jpegfile("main.jpg");
AVFrame *logo_frame = get_frame_from_jpegfile("logo.jpg");
```

- 为叠加后的图片`frame`分配内存
```c
AVFrame* result_frame = av_frame_alloc();
```

#### 初始化滤镜图

- `init_filters`用于初始化滤镜

```c
if(ret = init_filters(main_frame, logo_frame, 100, 200) < 0) {
        printf("init_filters failed\n");
        goto FAILED;
    }
```

- 这里使用的是字符串的方式初始滤镜图，字符串配置完成后需要使用`avfilter_graph_parse2`函数解析配置
- 滤镜的名字为`Parsed_滤镜名字_序号`，比如第一个`buffer`滤镜为`Parsed_buffer_0`，第三个`overlay`滤镜为`Parsed_overlay_2`
- 可以使用`avfilter_graph_get_filter`函数传入滤镜名字获得滤镜上下文
- 最后还需要使用`avfilter_graph_config`配置生成滤镜图
- `AVFilterInOut`表示滤镜的输入输出，分别为`buffer`和`buffersink`配置一个

```c
int init_filters(const AVFrame* main_frame, const AVFrame* logo_frame, int x, int y)
{
    int ret = 0;
    AVFilterInOut *inputs = NULL;
    AVFilterInOut *outputs = NULL;
    char filter_args[1024] = { 0 };

    filter_graph = avfilter_graph_alloc();
    if (!filter_graph) {
        printf("Error: allocate filter graph failed\n");
        return -1;
    }

    snprintf(filter_args, sizeof(filter_args),
             "buffer=video_size=%dx%d:pix_fmt=%d:time_base=1/25:pixel_aspect=%d/%d[main];" // Parsed_buffer_0
             "buffer=video_size=%dx%d:pix_fmt=%d:time_base=1/25:pixel_aspect=%d/%d[logo];" // Parsed_bufer_1
             "[main][logo]overlay=%d:%d[result];" // Parsed_overlay_2
             "[result]buffersink", // Parsed_buffer_sink_3
             main_frame->width, main_frame->height, main_frame->format, main_frame->sample_aspect_ratio.num, main_frame->sample_aspect_ratio.den,
             logo_frame->width, logo_frame->height, logo_frame->format, logo_frame->sample_aspect_ratio.num, logo_frame->sample_aspect_ratio.den,
             x, y);

    ret = avfilter_graph_parse2(filter_graph, filter_args, &inputs, &outputs); //解析滤镜配置字符串
    if (ret < 0) {
        printf("Cannot parse graph\n");
        return ret;
    }

    ret = avfilter_graph_config(filter_graph, NULL); //生成滤镜图
    if (ret < 0) {
        printf("Cannot configure graph\n");
        return ret;
    }

    // Get AVFilterContext from AVFilterGraph parsing from string
    mainsrc_ctx = avfilter_graph_get_filter(filter_graph, "Parsed_buffer");
    logosrc_ctx = avfilter_graph_get_filter(filter_graph, "Parsed_buffer");
    resultsink_ctx = avfilter_graph_get_filter(filter_graph, "Parsed_buffersink_3");

    return 0;
}
```

#### 生成滤镜帧

- 将输入的两个`frame`加入到两个`buffer`滤镜中，即`mainsrc_ctx`与`logosrc_ctx`滤镜上下文
- 最后通过`buffersink`滤镜得到最终的帧，即`resultsink_ctx`滤镜上下文
- `main_picture_mix_logo`函数实现了这两个过程
```c
int main_picture_mix_logo(AVFrame *main_frame, AVFrame *logo_frame, AVFrame *result_frame)
{
    int ret = 0;
    // Fill data to buffer filter context(main, logo)
    ret = av_buffersrc_add_frame(mainsrc_ctx, main_frame);      // 输入0
    if(ret < 0)
        return ret;
    ret = av_buffersrc_add_frame(logosrc_ctx, logo_frame);      // 输入1
    if(ret < 0)
        return ret;
    ret = av_buffersink_get_frame(resultsink_ctx, result_frame);
    return ret;
}
```

#### 保存图片

- 保存图片需要使用对应的编码器，比如这里使用的是`jpeg`，因此`ID`为`AV_CODEC_ID_MJPEG`
- 设置编码格式为`AV_PIX_FMT_YUVJ420P`，表示的`jpeg`的格式
- 也可以设置一些键值参数，比如量化比例之类的，`qscale`这个参数为固定量化比例，设置这些可以控制编码的质量
- 将`frame`编码为`packet`，然后将`packet`中的数据存入输出文件即可
```c
int save_frame_to_jpeg(const char *filename, const AVFrame* frame)
{
    char error_msg_buf[256] = { 0 };

    AVCodec *jpeg_codec = avcodec_find_encoder(AV_CODEC_ID_MJPEG);
    if (!jpeg_codec)
        return -1;
    AVCodecContext *jpeg_codec_ctx = avcodec_alloc_context3(jpeg_codec);
    if (!jpeg_codec_ctx)
        return -2;

    jpeg_codec_ctx->pix_fmt = AV_PIX_FMT_YUVJ420P; // NOTE: Don't use AV_PIX_FMT_YUV420P
    jpeg_codec_ctx->width = frame->width;
    jpeg_codec_ctx->height = frame->height;
    jpeg_codec_ctx->time_base =  (AVRational){ 1, 25 };
    jpeg_codec_ctx->framerate =  (AVRational){ 25, 1 };
    AVDictionary *encoder_opts = NULL;
    //    av_dict_set(&encoder_opts, "qscale:v", "2", 0);
    av_dict_set(&encoder_opts, "flags", "+qscale", 0);
    av_dict_set(&encoder_opts, "qmax", "2", 0);
    av_dict_set(&encoder_opts, "qmin", "2", 0);
    int ret = avcodec_open2(jpeg_codec_ctx, jpeg_codec, &encoder_opts);
    if (ret < 0) {
        printf("avcodec open failed:%s\n", av_make_error_string(error_msg_buf, sizeof(error_msg_buf), ret));
        avcodec_free_context(&jpeg_codec_ctx);
        return -3;
    }
    av_dict_free(&encoder_opts);
    AVPacket pkt;
    av_init_packet(&pkt);
    pkt.data = NULL;
    pkt.size = 0;

    ret = avcodec_send_frame(jpeg_codec_ctx, frame);
    if (ret < 0) {
        printf("Error: %s\n", av_make_error_string(error_msg_buf, sizeof(error_msg_buf), ret));
        avcodec_free_context(&jpeg_codec_ctx);
        return -4;
    }
    ret = 0;
    while (ret >= 0) {
        ret = avcodec_receive_packet(jpeg_codec_ctx, &pkt);
        if (ret == AVERROR(EAGAIN))
            continue;
        if (ret == AVERROR_EOF) {
            ret = 0;
            break;
        }
        FILE *outfile = fopen(filename, "wb");
        if (!outfile) {
            printf("fopen %s failed\n", filename);
            ret = -1;
            break;
        }
        if(fwrite((char*) pkt.data, 1, pkt.size, outfile) == pkt.size) {
            ret = 0;
        } else {
            printf("fwrite %s failed\n", filename);
            ret = -1;
        }
        fclose(outfile);

        ret = 0;
        break;
    }

    avcodec_free_context(&jpeg_codec_ctx);
    return ret;
}
```

#### 结束工作

- 最后结束的时候要释放内存，并且关闭文件
```c
if(main_frame)
	av_frame_free(&main_frame);
if(logo_frame)
	av_frame_free(&logo_frame);
if(result_frame)
	av_frame_free(&result_frame);
if(filter_graph)
	avfilter_graph_free(&filter_graph);
```

## 整体代码

`main.c`
```c
/*
 * 实现水印的叠加效果
*/
#include <stdio.h>
#include "util.h"
#include "libavformat/avformat.h"
#include "libavfilter/avfilter.h"
#include "libavfilter/buffersrc.h"
#include "libavfilter/buffersink.h"
#include "libavcodec/avcodec.h"

AVFilterContext *mainsrc_ctx = NULL;
AVFilterContext *logosrc_ctx = NULL;
AVFilterContext *resultsink_ctx = NULL;
AVFilterGraph *filter_graph = NULL;


int init_filters(const AVFrame* main_frame, const AVFrame* logo_frame, int x, int y)
{
    int ret = 0;
    AVFilterInOut *inputs = NULL;
    AVFilterInOut *outputs = NULL;
    char filter_args[1024] = { 0 };

    filter_graph = avfilter_graph_alloc();
    if (!filter_graph) {
        printf("Error: allocate filter graph failed\n");
        return -1;
    }

    snprintf(filter_args, sizeof(filter_args),
             "buffer=video_size=%dx%d:pix_fmt=%d:time_base=1/25:pixel_aspect=%d/%d[main];" // Parsed_buffer_0
             "buffer=video_size=%dx%d:pix_fmt=%d:time_base=1/25:pixel_aspect=%d/%d[logo];" // Parsed_bufer_1
             "[main][logo]overlay=%d:%d[result];" // Parsed_overlay_2
             "[result]buffersink", // Parsed_buffer_sink_3
             main_frame->width, main_frame->height, main_frame->format, main_frame->sample_aspect_ratio.num, main_frame->sample_aspect_ratio.den,
             logo_frame->width, logo_frame->height, logo_frame->format, logo_frame->sample_aspect_ratio.num, logo_frame->sample_aspect_ratio.den,
             x, y);

    ret = avfilter_graph_parse2(filter_graph, filter_args, &inputs, &outputs); //解析滤镜配置字符串
    if (ret < 0) {
        printf("Cannot parse graph\n");
        return ret;
    }

    ret = avfilter_graph_config(filter_graph, NULL); //生成滤镜图
    if (ret < 0) {
        printf("Cannot configure graph\n");
        return ret;
    }

    // Get AVFilterContext from AVFilterGraph parsing from string
    mainsrc_ctx = avfilter_graph_get_filter(filter_graph, "Parsed_buffer_0");
    logosrc_ctx = avfilter_graph_get_filter(filter_graph, "Parsed_buffer_1");
    resultsink_ctx = avfilter_graph_get_filter(filter_graph, "Parsed_buffersink_3");

    return 0;
}

int main_picture_mix_logo(AVFrame *main_frame, AVFrame *logo_frame, AVFrame *result_frame)
{
    int ret = 0;
    // Fill data to buffer filter context(main, logo)
    ret = av_buffersrc_add_frame(mainsrc_ctx, main_frame);      // 输入0
    if(ret < 0)
        return ret;
    ret = av_buffersrc_add_frame(logosrc_ctx, logo_frame);      // 输入1
    if(ret < 0)
        return ret;
    ret = av_buffersink_get_frame(resultsink_ctx, result_frame);
    return ret;
}

int main(int argc, char* argv[])
{
    AVFrame *main_frame = get_frame_from_jpegfile("main.jpg");
    AVFrame *logo_frame = get_frame_from_jpegfile("logo.jpg");
    AVFrame* result_frame = av_frame_alloc();
    int ret = 0;

    if(ret = init_filters(main_frame, logo_frame, 100, 200) < 0) {
        printf("init_filters failed\n");
        goto FAILED;
    }

    // Get AVFrame from sink buffer filter(result)
    if(main_picture_mix_logo(main_frame, logo_frame, result_frame) < 0) {
        printf("main_picture_mix_logo failed\n");
        goto FAILED;
    }

    // Save AVFrame to picture and check
    save_frame_to_jpeg("test-output3.jpg", result_frame);
FAILED:
    if(main_frame)
        av_frame_free(&main_frame);
    if(logo_frame)
        av_frame_free(&logo_frame);
    if(result_frame)
        av_frame_free(&result_frame);
    if(filter_graph)
        avfilter_graph_free(&filter_graph);
    printf("finish\n");
    return 0;
}

```

`util.c`
```c
#include "util.h"
#include <stdio.h>

// 只是读取一帧
AVFrame *get_frame_from_yuvile(const char *filename, int width, int height, int format)
{
    AVFrame *frame = av_frame_malloc(width, height, format);

    FILE *infile = NULL;
    infile = fopen(filename, "rb");
    if (!infile) {
        av_frame_free(&frame);
        return NULL;
    }

    int yuv_size = width * height * 1.5;
    uint8_t* data = (uint8_t*)av_malloc(yuv_size);
    if (!data) {
        av_frame_free(&frame);
        return NULL;
    }
    if(fread(data, 1, yuv_size, infile) != yuv_size) {
        printf("warn fread yuv data failed\n");
    }

    fclose(infile);
    av_image_fill_arrays(frame->data, frame->linesize, data, (enum AVPixelFormat)format, width, height, 1);

    return frame;
}

int save_frame_to_i420p(const char *filename, const AVFrame* frame)
{
    if (frame->format != AV_PIX_FMT_YUV420P) {
        printf("the format is't AV_PIX_FMT_YUV420P\n");
        return -1;
    }

    FILE *outfile = fopen(filename, "wb");
    if (!outfile) {
        printf("fopen %s failed\n", filename);
        return -1;
    }


    size_t y_size = frame->width * frame->height;
    size_t u_size = y_size / 4;
    fwrite((const char*)frame->data[0], 1, y_size, outfile);
    fwrite((const char*)frame->data[1], 1, u_size, outfile);
    fwrite((const char*)frame->data[2], 1, u_size, outfile); // u size is equal to v
    fclose(outfile);
    return 0;
}

int save_frame_to_jpeg(const char *filename, const AVFrame* frame)
{
    char error_msg_buf[256] = { 0 };

    AVCodec *jpeg_codec = avcodec_find_encoder(AV_CODEC_ID_MJPEG);
    if (!jpeg_codec)
        return -1;
    AVCodecContext *jpeg_codec_ctx = avcodec_alloc_context3(jpeg_codec);
    if (!jpeg_codec_ctx)
        return -2;

    jpeg_codec_ctx->pix_fmt = AV_PIX_FMT_YUVJ420P; // NOTE: Don't use AV_PIX_FMT_YUV420P
    jpeg_codec_ctx->width = frame->width;
    jpeg_codec_ctx->height = frame->height;
    jpeg_codec_ctx->time_base =  (AVRational){ 1, 25 };
    jpeg_codec_ctx->framerate =  (AVRational){ 25, 1 };
    AVDictionary *encoder_opts = NULL;
    //    av_dict_set(&encoder_opts, "qscale:v", "2", 0);
    av_dict_set(&encoder_opts, "flags", "+qscale", 0);
    av_dict_set(&encoder_opts, "qmax", "2", 0);
    av_dict_set(&encoder_opts, "qmin", "2", 0);
    int ret = avcodec_open2(jpeg_codec_ctx, jpeg_codec, &encoder_opts);
    if (ret < 0) {
        printf("avcodec open failed:%s\n", av_make_error_string(error_msg_buf, sizeof(error_msg_buf), ret));
        avcodec_free_context(&jpeg_codec_ctx);
        return -3;
    }
    av_dict_free(&encoder_opts);
    AVPacket pkt;
    av_init_packet(&pkt);
    pkt.data = NULL;
    pkt.size = 0;

    ret = avcodec_send_frame(jpeg_codec_ctx, frame);
    if (ret < 0) {
        printf("Error: %s\n", av_make_error_string(error_msg_buf, sizeof(error_msg_buf), ret));
        avcodec_free_context(&jpeg_codec_ctx);
        return -4;
    }
    ret = 0;
    while (ret >= 0) {
        ret = avcodec_receive_packet(jpeg_codec_ctx, &pkt);
        if (ret == AVERROR(EAGAIN))
            continue;
        if (ret == AVERROR_EOF) {
            ret = 0;
            break;
        }
        FILE *outfile = fopen(filename, "wb");
        if (!outfile) {
            printf("fopen %s failed\n", filename);
            ret = -1;
            break;
        }
        if(fwrite((char*) pkt.data, 1, pkt.size, outfile) == pkt.size) {
            ret = 0;
        } else {
            printf("fwrite %s failed\n", filename);
            ret = -1;
        }
        fclose(outfile);

        ret = 0;
        break;
    }

    avcodec_free_context(&jpeg_codec_ctx);
    return ret;
}

AVFrame* get_frame_from_jpegfile(const char *filename)
{
    int ret = 0;
    AVFormatContext *format_ctx = NULL;
    if ((ret = avformat_open_input(&format_ctx, filename, NULL, NULL)) != 0) {
        char error_msg_buf[256] = {0};
        av_strerror(ret, error_msg_buf, sizeof(error_msg_buf));
        printf("Error: avformat_open_input failed: %s\n", error_msg_buf);
        return NULL;
    }

    avformat_find_stream_info(format_ctx, NULL);

    AVCodec *codec = NULL;
    int video_stream_idx = -1;
    video_stream_idx = av_find_best_stream(format_ctx, AVMEDIA_TYPE_VIDEO, -1, -1, &codec, 0);
    if (video_stream_idx < 0)
        goto cleanup_and_return;

    AVCodecContext *av_codec_ctx = avcodec_alloc_context3(codec);

    ret = avcodec_open2(av_codec_ctx, codec, NULL);
    if (ret < 0)
        goto cleanup_and_return;

    AVPacket pkt;
    av_init_packet(&pkt);
    pkt.data = NULL;
    pkt.size = 0;
    ret = av_read_frame(format_ctx, &pkt);
    if (ret < 0)
        goto cleanup_and_return;
    ret = avcodec_send_packet(av_codec_ctx, &pkt);
    if (ret < 0)
        goto cleanup_and_return;

    AVFrame* frame = av_frame_alloc();
    ret = avcodec_receive_frame(av_codec_ctx, frame);
    if (ret < 0)
        av_frame_free(&frame);

cleanup_and_return:
    if (format_ctx)
        avformat_close_input(&format_ctx);
    if (av_codec_ctx)
        avcodec_free_context(&av_codec_ctx);

    return frame;
}

AVFrame* av_frame_malloc(int width, int height, int format)
{
    AVFrame *frame = av_frame_alloc();
    frame->width = width;
    frame->height = height;
    frame->format = format;
    av_frame_get_buffer(frame, 1);
    return frame;
}
```


