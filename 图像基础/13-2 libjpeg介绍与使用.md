1. [[#二、libjpeg简介|二、libjpeg简介]]
	1. [[#二、libjpeg简介#2.1 libjpeg是什么|2.1 libjpeg是什么]]
	2. [[#二、libjpeg简介#2.2 libjpeg主要功能|2.2 libjpeg主要功能]]
	3. [[#二、libjpeg简介#2.3 libjpeg技术架构|2.3 libjpeg技术架构]]
2. [[#三、下载编译libjpeg|三、下载编译libjpeg]]
	1. [[#三、下载编译libjpeg#3.1 Linux编译libjpeg|3.1 Linux编译libjpeg]]
		1. [[#3.1 Linux编译libjpeg#下载libjpeg源码|下载libjpeg源码]]
		2. [[#3.1 Linux编译libjpeg#编译步骤|编译步骤]]
3. [[#四、使用libjpeg编解码图片|四、使用libjpeg编解码图片]]
	1. [[#四、使用libjpeg编解码图片#4.1 编码|4.1 编码]]
	2. [[#四、使用libjpeg编解码图片#4.2 解码|4.2 解码]]
4. [[#五、libjpeg优缺点|五、libjpeg优缺点]]
	1. [[#五、libjpeg优缺点#5.1 优点|5.1 优点]]
	2. [[#五、libjpeg优缺点#5.2 缺点|5.2 缺点]]
	3. [[#五、libjpeg优缺点#5.3 总结|5.3 总结]]

# 一、JPEG格式简介

JPEG是**有损压缩图像格式**，核心目标是平衡文件大小与视觉质量，压缩流程包含5个关键步骤：

1. **颜色空间转换**：从RGB转为YCbCr，分离亮度（Y，影响视觉感知）与色度（Cb、Cr，人眼敏感度低）信息。
2. **采样率降采样**：降低色度分量（Cb、Cr）的分辨率，减少数据量（不明显影响视觉效果）。
3. **离散余弦变换（DCT）**：将图像块从空间域转换到频率域，便于后续压缩。
4. **量化**：对高频分量（细节信息）进行更强压缩，进一步减少数据量（有损压缩的核心环节）。
5. **熵编码**：通过霍夫曼编码（默认）或算术编码（需手动启用）进一步压缩数据。

![[u=3875847893,2511754909&fm=253&fmt=auto&app=120&f=JPEG.webp]]

# 二、libjpeg简介

## 2.1 libjpeg是什么

libjpeg是一个开源C库，用于JPEG图像的编码（压缩）与解码（解压缩），广泛应用于嵌入式系统、图像编辑软件、浏览器等场景。

- 由Independent JPEG Group (IJG) 开发（非正式组织，专注免费JPEG压缩库研发）。
- 首个版本1991年10月7日发布，当前（2024年）最新版本为9f（2024年1月14日发布），为JPEG支持提供稳定基础。
## 2.2 libjpeg主要功能

libjpeg提供丰富接口，核心功能包括：

- **基础能力**：支持标准JPEG文件的编码（压缩）与解码（解压缩）。
- **格式兼容性**：适配灰度图、彩色图、子采样等多种图像格式。
- **质量可控**：允许用户自定义压缩质量，平衡文件大小与图像清晰度。
- **可扩展性**：支持插入自定义元数据（metadata），并允许操作图像流。

## 2.3 libjpeg技术架构

核心架构分为5大模块，各模块职责明确：

| 模块名称       | 核心功能                                       |
| ---------- | ------------------------------------------ |
| 数据输入/输出处理器 | 提供标准IO流接口，支持文件、内存缓冲区等多种数据来源。               |
| 压缩与解压模块    | 压缩模块：将像素数据转为JPEG数据流；解压模块：解析JPEG数据流恢复为像素数据。 |
| 色彩转换器      | 实现RGB到YCbCr的颜色空间转换，支持不同子采样率配置。             |
| DCT和量化模块   | 负责离散余弦变换（空间域→频率域）、频域数据量化，支持标准/自定义量化表。      |
| 熵编码模块      | 提供霍夫曼编码/解码功能，算术编码需手动启用。                    |

# 三、下载编译libjpeg

## 3.1 Linux编译libjpeg

编译环境为Ubuntu，通过编译libjpeg库，生成可在目标设备运行的静态库（.a）和动态库（.so）。

### 下载libjpeg源码

官网地址[https://www.ijg.org/](https://www.ijg.org/)，下载源码包（示例为`jpegsrc.v9b.tar.gz`），下载链接：[https://www.ijg.org/files/jpegsrc.v9b.tar.gz](https://www.ijg.org/files/jpegsrc.v9b.tar.gz)

### 编译步骤

1. **解压源码包**  

   ```bash
   tar -zxvf jpegsrc.v9b.tar.gz
   cd jpeg-9b  # 进入解压后的源码目录
   ```

2. **配置编译参数**  

```bash
./configure RANLIB=/opt/SDK/arm-linux-gnueabihf-ranlib \
--prefix=/opt/libjpeg-9f \
--exec-prefix=/opt/libjpeg-9f \
--enable-shared \
--enable-static \
--host=arm-linux-gnueabihf
```

**参数说明：**
- `RANLIB`：指定目标平台的ranlib工具（用于静态库索引）。
- `--prefix`：指定库的安装路径（如`/opt/libjpeg-9f`）。
- `--enable-shared`/`--enable-static`：分别生成动态库和静态库。
- `--host`：指定目标平台（如`arm-linux-gnueabihf`，表示ARM-Linux平台）。
  

3. **多线程编译**  
   使用`-j4`启用4线程编译（根据CPU核心数调整，加速编译）：
   ```bash
   make -j4
   ```

4. **安装库文件**  
   编译完成后，将库文件、头文件安装到`--prefix`指定的路径：
   ```bash
   sudo make install
   ```

5. **编译产物说明**  
   安装路径（如`/opt/libjpeg-9f`）下的关键文件：
   - `include/`：头文件（如`jpeglib.h`，供项目编译时引用）。
   - `lib/`：库文件（`libjpeg.a`静态库、`libjpeg.so`动态库）。
# 四、使用libjpeg编解码图片
## 4.1 编码

下面的代码将内存中的RGB像素数据压缩为指定路径的JPEG文件，支持自定义压缩质量（0-100，值越高质量越好）。

```c
#include <jpeglib.h>
#include <stdio.h>
#include <stdlib.h>

void write_jpeg(const char *filename, unsigned char *image, int width, int height, int quality) {
    // 1. 定义压缩结构体与错误管理结构体
    struct jpeg_compress_struct cinfo;
    struct jpeg_error_mgr jerr;

    // 2. 打开输出文件（二进制写模式）
    FILE *outfile = fopen(filename, "wb");
    if (!outfile) {
        fprintf(stderr, "Error: Cannot open file %s\n", filename);
        return;
    }

    // 3. 绑定错误处理，初始化压缩对象
    cinfo.err = jpeg_std_error(&jerr);
    jpeg_create_compress(&cinfo);

    // 4. 绑定压缩对象与输出文件流
    jpeg_stdio_dest(&cinfo, outfile);

    // 5. 设置图像基础参数
    cinfo.image_width = width;        // 图像宽度（像素）
    cinfo.image_height = height;      // 图像高度（像素）
    cinfo.input_components = 3;       // 输入分量数（RGB为3，灰度图为1）
    cinfo.in_color_space = JCS_RGB;   // 输入颜色空间（RGB）

    // 6. 应用默认配置，再设置自定义压缩质量
    jpeg_set_defaults(&cinfo);
    jpeg_set_quality(&cinfo, quality, TRUE);  // TRUE表示启用质量优化

    // 7. 开始压缩，循环写入每行像素数据
    jpeg_start_compress(&cinfo, TRUE);  // TRUE表示写入全部扫描行
    JSAMPROW row_pointer;               // 指向当前行像素数据的指针
    while (cinfo.next_scanline < cinfo.image_height) {
        // 计算当前行的起始地址（每行3个字节，对应RGB）
        row_pointer = &image[cinfo.next_scanline * width * 3];
        // 写入1行数据到JPEG流
        jpeg_write_scanlines(&cinfo, &row_pointer, 1);
    }

    // 8. 结束压缩，清理资源
    jpeg_finish_compress(&cinfo);
    fclose(outfile);          // 关闭文件
    jpeg_destroy_compress(&cinfo);  // 销毁压缩对象
}
```


## 4.2 解码

下面的代码读取指定路径的JPEG文件，解码后返回RGB像素数据，并通过指针输出图像宽高。

```c
#include <jpeglib.h>
#include <stdio.h>
#include <stdlib.h>

unsigned char* read_jpeg(const char *filename, int *width, int *height) {
    // 1. 定义解压结构体与错误管理结构体
    struct jpeg_decompress_struct cinfo;
    struct jpeg_error_mgr jerr;

    // 2. 打开输入文件（二进制读模式）
    FILE *infile = fopen(filename, "rb");
    if (!infile) {
        fprintf(stderr, "Error: Cannot open file %s\n", filename);
        return NULL;
    }

    // 3. 绑定错误处理，初始化解压对象
    cinfo.err = jpeg_std_error(&jerr);
    jpeg_create_decompress(&cinfo);

    // 4. 绑定解压对象与输入文件流
    jpeg_stdio_src(&cinfo, infile);

    // 5. 读取JPEG文件头信息（TRUE表示强制读取所有头信息）
    jpeg_read_header(&cinfo, TRUE);

    // 6. 开始解压，获取图像输出参数
    jpeg_start_decompress(&cinfo);
    *width = cinfo.output_width;          // 输出图像宽度
    *height = cinfo.output_height;        // 输出图像高度
    int row_stride = cinfo.output_width * cinfo.output_components;  // 每行字节数（宽×分量数）

    // 7. 分配内存存储解码后的像素数据（RGB格式，需后续手动free）
    unsigned char *image = (unsigned char*)malloc(cinfo.output_height * row_stride);
    if (!image) {
        fprintf(stderr, "Error: Malloc failed for image buffer\n");
        fclose(infile);
        jpeg_destroy_decompress(&cinfo);
        return NULL;
    }

    // 8. 循环读取每行解码后的数据
    JSAMPROW row_pointer[1];  // 存储当前行指针的数组（一次读1行）
    while (cinfo.output_scanline < cinfo.output_height) {
        // 计算当前行的起始地址
        row_pointer[0] = &image[cinfo.output_scanline * row_stride];
        // 读取1行数据到内存缓冲区
        jpeg_read_scanlines(&cinfo, row_pointer, 1);
    }

    // 9. 结束解压，清理资源
    jpeg_finish_decompress(&cinfo);
    fclose(infile);          // 关闭文件
    jpeg_destroy_decompress(&cinfo);  // 销毁解压对象

    // 10. 返回解码后的像素数据（调用者需负责free(image)）
    return image;
}
```


# 五、libjpeg优缺点
## 5.1 优点

- **轻量级**：体积小，资源占用低，适合嵌入式系统（如ARM设备）。
- **高性能**：编码与解码效率高，满足多数场景实时性需求。
- **跨平台**：开源且兼容性强，支持Windows、Linux、嵌入式Linux等。
- **易上手**：接口设计简洁，核心流程固定，有明确的代码模板可复用。

## 5.2 缺点

- **格式局限**：不支持JPEG2000、WebP、AVIF等现代图像格式（这些格式压缩效率更高）。
- **功能单一**：仅聚焦JPEG编解码，不支持裁剪、滤镜、旋转等复杂图像处理。
- **无C++接口**：原生仅提供C接口，C++项目需自行封装或适配。

## 5.3 总结

libjpeg是JPEG编解码领域的“行业标准库”，尽管现代图像格式不断迭代，但因其轻量、高效、稳定的特性，仍是嵌入式系统、传统图像工具的首选。掌握其核心代码流程（编码/解码）和交叉编译方法，可快速在项目中实现JPEG图像的压缩与解压功能。
