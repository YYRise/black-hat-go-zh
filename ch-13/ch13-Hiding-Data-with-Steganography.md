# 第13章：使用隐写术隐藏数据

## 摘要

steganography（隐写术）一词由希腊语 steganos（意为覆盖、隐藏或保护）和 graphien（意为书写）组合而成。在安全领域，隐写术是指把数据植入其他数据（例如图像）中，以此混淆（或隐藏）数据的技术和方法，这样日后可以再把数据提取出来。作为安全从业者，你会经常用到这种做法：先把载荷隐藏起来，等它被送达目标之后再恢复。

在本章中，你将把数据植入便携式网络图形（Portable Network Graphics，PNG）图像。你会先研究 PNG 格式，学习如何读取 PNG 数据；然后把自己的数据植入现有的图像；最后探索 XOR，一种对植入数据加密和解密的方法。

## 探索 PNG 格式

先来看 PNG 规范，它能帮助你理解 PNG 图像的格式，以及如何把数据植入文件。你可以在 `http://www.libpng.org/pub/png/spec/1.2/PNG-Structure.html` 查阅技术规范。它详细说明了 PNG 二进制图像文件的字节格式：文件由重复的字节块（chunk）组成。

在十六进制编辑器中打开一个 PNG 文件，逐个浏览相关的字节块组件，看看它们各自的作用。我们使用 Linux 自带的 `hexdump`，其实任何十六进制编辑器都可以。我们打开的示例图片在 `https://github.com/blackhat-go/bhg/blob/master/ch-13/imgInject/images/battlecat.png`；不过，所有有效的 PNG 图像都遵循同样的格式。

### 头

图像文件的前 8 个字节 `89 50 4e 47 0d 0a 1a 0a` 称为头（header），在图 13-1 中高亮显示。

![图 13-1](images/13-1.png)

*图 13-1：PNG 文件的头*

第二、第三、第四个十六进制值转换成 ASCII 后，恰好读作 `PNG`。末尾的几个字节由 DOS 和 Unix 的回车换行（Carriage-Return Line Feed，CRLF）组成。这个特定的头序列称为文件的魔数（magic bytes），在每个有效的 PNG 文件中都完全相同。内容的差异出现在其余的块中，稍后你就会看到。

我们边读规范，边开始用 Go 构建 PNG 格式的表示，这能帮助我们更快地达成嵌入载荷的最终目标。头长 8 个字节，可以装进 `uint64` 类型，所以先构建一个名为 `Header` 的结构体来保存这个值（清单 13-1）。（所有代码清单都位于 GitHub 仓库 `https://github.com/blackhat-go/bhg/` 的根目录之下。）

```go
//Header holds the first UINT64 (Magic Bytes)
type Header struct {
	Header uint64
}
```

*清单 13-1：Header 结构体定义（[/ch-13/imgInject/pnglib/commands.go](https://github.com/blackhat-go/bhg/blob/master/ch-13/imgInject/pnglib/commands.go)）*

### 块序列

如图 13-2 所示，PNG 文件的其余部分由重复的字节块组成，每个块遵循这样的模式：SIZE（4 字节）、TYPE（4 字节）、DATA（任意字节数）和 CRC（4 字节）。

![图 13-2](images/13-2.png)

*图 13-2：图像数据其余部分所用的块模式*

仔细查看十六进制转储，可以看到第一个块（SIZE 块）由字节 `0x00 0x00 0x00 0x0d` 组成。它定义了随后 DATA 块的长度。这个值转换成十进制是 13，也就是说 DATA 块由 13 个字节组成。TYPE 块的字节 `0x49 0x48 0x44 0x52` 转换成 ASCII 是 `IHDR`。PNG 规范定义了各种有效的类型，其中一些类型（例如 `IHDR`）用于定义图像的元数据，或标志图像数据流的结束；另一些类型，特别是 `IDAT`，则包含实际的图像字节。

接下来是 DATA 块，其长度由 SIZE 块定义。最后，CRC 块结束整个块。它是 TYPE 和 DATA 字节合在一起的 CRC-32 校验和。这个 CRC 块的字节是 `0x9a 0x76 0x82 0x70`。这种格式在整个图像文件中不断重复，直到遇到文件结束（End of File，EOF）状态，它由类型为 `IEND` 的块表示。

与清单 13-1 中定义 `Header` 结构体一样，我们再构建一个结构体来保存单个块的值，如清单 13-2 所示。

```go
//Chunk represents a data byte chunk segment
type Chunk struct {
	Size uint32
	Type uint32
	Data []byte
	CRC  uint32
}
```

*清单 13-2：Chunk 结构体定义（[/ch-13/imgInject/pnglib/commands.go](https://github.com/blackhat-go/bhg/blob/master/ch-13/imgInject/pnglib/commands.go)）*

## 读取图像字节数据

Go 处理二进制数据的读写相对轻松，这在一定程度上要归功于 `binary` 包（你可能还记得第 6 章介绍过它）。不过在解析 PNG 数据之前，需要先打开文件来读取。我们创建一个 `PreProcessImage()` 函数，它接收 `*os.File` 类型的文件句柄，返回 `*bytes.Reader` 类型（清单 13-3）。

```go
//PreProcessImage reads to buffer from file handle
func PreProcessImage(dat *os.File) (*bytes.Reader, error) {
	❶ stats, err := dat.Stat()
	if err != nil {
		return nil, err
	}
	❷ var size = stats.Size()
	b := make([]byte, size)
	❸ bufR := bufio.NewReader(dat)
	_, err = bufR.Read(b)
	bReader := bytes.NewReader(b)
	return bReader, err
}
```

*清单 13-3：`PreProcessImage()` 函数定义（[/ch-13/imgInject/utils/reader.go](https://github.com/blackhat-go/bhg/blob/master/ch-13/imgInject/utils/reader.go)）*

函数先打开文件对象，获取 `FileInfo` 结构体 ❶，用它取得文件大小信息 ❷。紧接着的几行代码先通过 `bufio.NewReader()` 实例化一个 `Reader`，再调用 `bytes.NewReader()` 得到 `*bytes.Reader` 实例 ❸。函数返回 `*bytes.Reader`，这样你就可以开始用 `binary` 包读取字节数据了。你会先读取头数据，再读取块序列。

### 读取头数据

为了验证文件确实是 PNG 文件，我们用定义 PNG 文件的前 8 个字节构建 `validate()` 方法（清单 13-4）。

```go
func (mc *MetaChunk) validate(b *bytes.Reader) {
	var header Header
	if err := binary.Read(b, binary.BigEndian, &header.Header)❶; err != nil {
		log.Fatal(err)
	}
	bArr := make([]byte, 8)
	binary.BigEndian.PutUint64(bArr, header.Header)❷
	if string(bArr[1:4])❸ != "PNG" {
		log.Fatal("Provided file is not a valid PNG format")
	} else {
		fmt.Println("Valid PNG so let us continue!")
	}
}
```

*清单 13-4：验证文件是否为 PNG 文件（[/ch-13/imgInject/pnglib/commands.go](https://github.com/blackhat-go/bhg/blob/master/ch-13/imgInject/pnglib/commands.go)）*

这个方法看起来不算复杂，但引入了几个新东西。第一个也是最明显的，是 `binary.Read()` 函数 ❶，它把 `bytes.Reader` 的前 8 个字节复制到 `Header` 结构体的值中。回想一下，我们把 `Header` 结构体的字段声明为 `uint64`（清单 13-1），正好等于 8 个字节。同样值得注意的是，`binary` 包通过 `binary.BigEndian` 和 `binary.LittleEndian` 分别提供了按 Most Significant Bit 和 Least Significant Bit 格式读取的方法 ❷。（译注：这里原书的说法不严谨，二者实际指大端和小端字节序。）在进行二进制写入时，这些函数同样很有用，例如可以选择 `BigEndian`，把字节按网络字节序放到线路上。

字节序函数还包含一些方法，便于把数据类型与字面的数据类型（例如 `uint64`）互相转换（marshaling）。这里先创建一个长度为 8 的字节数组，再进行二进制读取，把数据复制到 `uint64` 类型的变量中。然后把这些字节转换成字符串形式，利用切片和简单的字符串比较，确认字节 1 到 4（即 `bArr[1:4]`）是 `PNG`，这表明它是有效的图像文件格式 ❸。

要改进检查文件是否为 PNG 的过程，建议你看看 Go 的 `bytes` 包，其中的便捷函数可以用来快速比较文件头和前面提到的 PNG 魔数序列。这部分留给你自己探索。

### 读取块序列

验证了文件是 PNG 图像之后，就可以编写读取块序列的代码了。头在 PNG 文件中只出现一次，而块序列会不断重复 SIZE、TYPE、DATA 和 CRC，直到 EOF。因此，你需要能够处理这种重复，最方便的办法是使用 Go 的条件循环。基于这一点，我们来构建 `ProcessImage()` 方法，它会迭代处理所有数据块，直到文件末尾（清单 13-5）。

```go
func (mc *MetaChunk) ProcessImage(b *bytes.Reader, c *models.CmdLineOpts)❶ {
// Snip code for brevity (Only displaying relevant lines from code block)
	count := 1 //Start at 1 because 0 is reserved for magic byte
	❷ chunkType := ""
	❸ endChunkType := "IEND" //The last TYPE prior to EOF
	❹ for chunkType != endChunkType {
		fmt.Println("---- Chunk # " + strconv.Itoa(count) + " ----")
		offset := chk.getOffset(b)
		fmt.Printf("Chunk Offset: %#02x\n", offset)
		chk.readChunk(b)
		chunkType = chk.chunkTypeToString()
		count++
	}
}
```

*清单 13-5：`ProcessImage()` 方法（[/ch-13/imgInject/pnglib/commands.go](https://github.com/blackhat-go/bhg/blob/master/ch-13/imgInject/pnglib/commands.go)）*

首先，把 `bytes.Reader` 的内存地址指针（`*bytes.Reader`）作为参数传给 `ProcessImage()` ❶。刚刚创建的 `validate()` 方法（清单 13-4）接收的也是 `bytes.Reader` 的指针。按照惯例，对同一内存地址的多个引用天然允许对被引用数据的可变访问。这意味着，当你把 `bytes.Reader` 引用作为参数传给 `ProcessImage()` 时，由于读取了头，读取器已经前进了 8 个字节，因为你访问的是同一个 `bytes.Reader` 实例。

反过来，如果没有传递指针，`bytes.Reader` 要么是同一份 PNG 图像数据的副本，要么是一个独立的实例。这样的话，读取头时推进的位置就不会同步反映到其他地方的读取器上。你应该避免这种做法。一方面，没有必要地传递多份数据副本本身就是不好的习惯；更重要的是，每次传递的副本都定位在文件开头，这会迫使你在读取块序列之前，用代码自己定义和管理它在文件中的位置。

继续看这段代码，我们定义了 `count` 变量来记录图像文件包含多少个块。`chunkType` ❷ 和 `endChunkType` ❸ 用于比较逻辑：判断当前的 `chunkType` 是否等于表示 EOF 的 `endChunkType` 值 `IEND` ❹。

如果知道每个块从哪里开始就好了，也就是每个块在文件字节结构中的绝对位置，这个值称为偏移（offset）。有了偏移值，把载荷植入文件就容易多了。例如，你可以把一组偏移位置交给解码器（一个单独的函数，负责收集每个已知偏移处的字节），再由它还原成你想要的载荷。要获取每个块的偏移，需要调用 `mc.getOffset(b)` 方法（清单 13-6）。

```go
func (mc *MetaChunk) getOffset(b *bytes.Reader) {
	offset, _ := b.Seek(0, 1)❶
	mc.Offset = offset
}
```

*清单 13-6：`getOffset()` 方法（[/ch-13/imgInject/pnglib/commands.go](https://github.com/blackhat-go/bhg/blob/master/ch-13/imgInject/pnglib/commands.go)）*

`bytes.Reader` 有一个 `Seek()` 方法，用它获取当前位置非常简单。`Seek()` 方法会移动当前的读取或写入偏移，然后返回相对于文件开头的新偏移。它的第一个参数是要移动的字节数，第二个参数定义移动的起点。第二个参数的可选值是 0（文件开头）、1（当前位置）和 2（文件末尾）。例如，如果想从当前位置向左移动 8 个字节，可以使用 `b.Seek(-8, 1)`。

这里的 `b.Seek(0, 1)` ❶ 表示从当前位置移动 0 个字节，因此它只会返回当前偏移：本质上是在不移动偏移的情况下取得偏移值。

接下来的几个方法详细定义了如何读取实际的块字节。为了更易读，我们先创建 `readChunk()` 方法，再为每个子字段分别创建读取方法（清单 13-7）。

```go
func (mc *MetaChunk) readChunk(b *bytes.Reader) {
	mc.readChunkSize(b)
	mc.readChunkType(b)
	mc.readChunkBytes(b, mc.Chk.Size) ❶
	mc.readChunkCRC(b)
}
func (mc *MetaChunk) readChunkSize(b *bytes.Reader) {
	if err := binary.Read(b, binary.BigEndian, &mc.Chk.Size); err != nil { ❷
		log.Fatal(err)
	}
}
func (mc *MetaChunk) readChunkType(b *bytes.Reader) {
	if err := binary.Read(b, binary.BigEndian, &mc.Chk.Type); err != nil {
		log.Fatal(err)
	}
}
func (mc *MetaChunk) readChunkBytes(b *bytes.Reader, cLen uint32) {
	mc.Chk.Data = make([]byte, cLen) ❸
	if err := binary.Read(b, binary.BigEndian, &mc.Chk.Data); err != nil {
		log.Fatal(err)
	}
}
func (mc *MetaChunk) readChunkCRC(b *bytes.Reader) {
	if err := binary.Read(b, binary.BigEndian, &mc.Chk.CRC); err != nil {
		log.Fatal(err)
	}
}
```

*清单 13-7：块读取方法（[/ch-13/imgInject/pnglib/commands.go](https://github.com/blackhat-go/bhg/blob/master/ch-13/imgInject/pnglib/commands.go)）*

`readChunkSize()`、`readChunkType()` 和 `readChunkCRC()` 这三个方法很相似，都是把一个 `uint32` 值读入 `Chunk` 结构体的相应字段。不过，`readChunkBytes()` 有点特殊。因为图像数据的长度是可变的，我们需要把这个长度提供给 `readChunkBytes()` 函数，让它知道要读多少字节 ❶。回想一下，数据长度保存在块的 SIZE 子字段中。你取得 SIZE 的值 ❷，把它作为参数传给 `readChunkBytes()`，用来定义大小合适的切片 ❸。只有这样，才能把字节数据读入结构体的 `Data` 字段。读取数据的方法就是这些，接下来我们继续探索如何写入字节数据。

## 写入图像字节数据以植入载荷

尽管可以从许多复杂的隐写技术中选择来植入载荷，但在本节中，我们只关注一种方法：写入特定的字节偏移。PNG 文件格式在规范中定义了关键块（critical）和辅助块（ancillary）。关键块是图像解码器处理图像所必需的；辅助块是可选的，提供各种对编码或解码并不关键的元数据，例如时间戳和文本。

因此，辅助块类型是覆盖现有块或插入新块的理想位置。这里我们演示如何把新的字节切片插入辅助块中。

### 定位块偏移

首先，需要在辅助数据中找到一个合适的偏移。你可以通过辅助块的类型名辨认它们：辅助块的类型总是以小写字母开头。再次使用十六进制编辑器打开原始 PNG 文件，并前进到十六进制转储的末尾。

每个有效的 PNG 图像都有一个 `IEND` 块类型，表示文件的最后一个块（EOF 块）。移动到最后一个 SIZE 块之前的 4 个字节处，就定位到了 `IEND` 块的起始偏移，同时它也是整个 PNG 文件中其余任意块（关键块或辅助块）的结尾。回想一下，辅助块是可选的，所以你跟着操作时检查的文件，可能没有相同的辅助块，甚至一个辅助块都没有。在我们的示例中，`IEND` 块的偏移从字节偏移 `0x85258` 开始（图 13-3）。

![图 13-3](images/13-3.png)

*图 13-3：相对于 `IEND` 位置识别块偏移*

### 使用 `ProcessImage()` 方法写入字节

向字节流写入有序字节的标准做法是使用 Go 结构体。我们回过头来看看清单 13-5 中开始构建的 `ProcessImage()` 方法的另一部分，并详细走一遍。清单 13-8 中的代码调用了若干个函数，你会在本节中逐步构建它们。

```go
func (mc *MetaChunk) ProcessImage(b *bytes.Reader, c *models.CmdLineOpts) ❶ {
	--snip--
	❷ var m MetaChunk
	❸ m.Chk.Data = []byte(c.Payload)
	m.Chk.Type = m.strToInt(c.Type)❹
	m.Chk.Size = m.createChunkSize()❺
	m.Chk.CRC = m.createChunkCRC()❻
	bm := m.marshalData()❼
	bmb := bm.Bytes()
	fmt.Printf("Payload Original: % X\n", []byte(c.Payload))
	fmt.Printf("Payload: % X\n", m.Chk.Data)
	❽ utils.WriteData(b, c, bmb)
}
```

*清单 13-8：使用 `ProcessImage()` 方法写入字节（[/ch-13/imgInject/pnglib/commands.go](https://github.com/blackhat-go/bhg/blob/master/ch-13/imgInject/pnglib/commands.go)）*

该方法接收一个 `bytes.Reader` 和另一个结构体 `models.CmdLineOpts` 作为参数 ❶。`CmdLineOpts` 结构体如清单 13-9 所示，包含通过命令行传入的标志值。我们用这些标志来确定使用什么载荷，以及把它插入图像数据中的什么位置。因为你要写入的字节与从已有块中读取的字节遵循相同的结构化格式，所以只需创建一个新的 `MetaChunk` 结构体实例 ❷ 来接收新块的值。

下一步是把载荷读入字节切片 ❸。不过，你还需要一些额外的功能，把字面的标志值转换成可用的字节数组。我们来深入看看 `strToInt()` ❹、`createChunkSize()` ❺、`createChunkCRC()` ❻、`marshalData()` ❼ 和 `WriteData()` ❽ 这几个方法。

```go
package models

//CmdLineOpts represents the cli arguments
type CmdLineOpts struct {
	Input    string
	Output   string
	Meta     bool
	Suppress bool
	Offset   string
	Inject   bool
	Payload  string
	Type     string
	Encode   bool
	Decode   bool
	Key      string
}
```

*清单 13-9：`CmdLineOpts` 结构体（[/ch-13/imgInject/models/opts.go](https://github.com/blackhat-go/bhg/blob/master/ch-13/imgInject/models/opts.go)）*

#### `strToInt()` 方法

先从 `strToInt()` 方法开始（清单 13-10）。

```go
func (mc *MetaChunk) strToInt(s string)❶ uint32 {
	t := []byte(s)
	❷ return binary.BigEndian.Uint32(t)
}
```

*清单 13-10：`strToInt()` 方法（[/ch-13/imgInject/pnglib/commands.go](https://github.com/blackhat-go/bhg/blob/master/ch-13/imgInject/pnglib/commands.go)）*

`strToInt()` 方法是一个辅助方法，它接收一个字符串 ❶ 作为参数，返回 `uint32` ❷，这正是 `Chunk` 结构体的 TYPE 值所需要的数据类型。

#### `createChunkSize()` 方法

接下来，用 `createChunkSize()` 方法为 `Chunk` 结构体设置 SIZE 值（清单 13-11）。

```go
func (mc *MetaChunk) createChunkSize() uint32 {
	return uint32(len(mc.Chk.Data)❷)❶
}
```

*清单 13-11：`createChunkSize()` 方法（[/ch-13/imgInject/pnglib/commands.go](https://github.com/blackhat-go/bhg/blob/master/ch-13/imgInject/pnglib/commands.go)）*

这个方法获取 `chk.Data` 字节数组的长度 ❷，并把它转换为 `uint32` 值 ❶。

#### `createChunkCRC()` 方法

回想一下，每个块的 CRC 校验和由 TYPE 和 DATA 字节共同计算。你将用 `createChunkCRC()` 方法来计算这个校验和。该方法用到了 Go 的 `hash/crc32` 包（清单 13-12）。

```go
func (mc *MetaChunk) createChunkCRC() uint32 {
	bytesMSB := new(bytes.Buffer) ❶
	if err := binary.Write(bytesMSB, binary.BigEndian, mc.Chk.Type); err != nil { ❷
		log.Fatal(err)
	}
	if err := binary.Write(bytesMSB, binary.BigEndian, mc.Chk.Data); err != nil { ❸
		log.Fatal(err)
	}
	return crc32.ChecksumIEEE(bytesMSB.Bytes()) ❹
}
```

*清单 13-12：`createChunkCRC()` 方法（[/ch-13/imgInject/pnglib/commands.go](https://github.com/blackhat-go/bhg/blob/master/ch-13/imgInject/pnglib/commands.go)）*

在到达 `return` 语句之前，先声明一个 `bytes.Buffer` ❶，并把 TYPE ❷ 和 DATA ❸ 字节都写入其中。然后把缓冲区中的字节切片作为参数传给 `ChecksumIEEE`，返回 `uint32` 类型的 CRC-32 校验和。这里的 `return` 语句 ❹ 承担了全部繁重的工作：实际在必要的字节上计算校验和。

#### `marshalData()` 方法

块的所有必要部分都已赋给各自的结构体字段，现在可以把它们编码（marshal）进一个 `bytes.Buffer`。这个缓冲区提供要插入新图像文件的自定义块的原始字节。清单 13-13 展示了 `marshalData()` 方法。

```go
func (mc *MetaChunk) marshalData() *bytes.Buffer {
	bytesMSB := new(bytes.Buffer) ❶
	if err := binary.Write(bytesMSB, binary.BigEndian, mc.Chk.Size); err != nil { ❷
		log.Fatal(err)
	}
	if err := binary.Write(bytesMSB, binary.BigEndian, mc.Chk.Type); err != nil { ❸
		log.Fatal(err)
	}
	if err := binary.Write(bytesMSB, binary.BigEndian, mc.Chk.Data); err != nil { ❹
		log.Fatal(err)
	}
	if err := binary.Write(bytesMSB, binary.BigEndian, mc.Chk.CRC); err != nil { ❺
		log.Fatal(err)
	}
	return bytesMSB
}
```

*清单 13-13：`marshalData()` 方法（[/ch-13/imgInject/pnglib/commands.go](https://github.com/blackhat-go/bhg/blob/master/ch-13/imgInject/pnglib/commands.go)）*

`marshalData()` 方法声明了一个 `bytes.Buffer` ❶，并把块的信息写入其中，包括大小 ❷、类型 ❸、数据 ❹ 和校验和 ❺。该方法把整个块的数据合并到单个 `bytes.Buffer` 中返回。

#### `WriteData()` 函数

现在只剩下最后一步：把新块的字节写入原始 PNG 图像文件的偏移处。我们来看看 `WriteData()` 函数，它位于我们创建的 `utils` 包中（清单 13-14）。

```go
//WriteData writes new Chunk data to offset
func WriteData(r *bytes.Reader❶, c *models.CmdLineOpts❷, b []byte❸) {
	❹ offset, _ := strconv.ParseInt(c.Offset, 10, 64)
	❺ w, err := os.Create(c.Output)
	if err != nil {
		log.Fatal("Fatal: Problem writing to the output file!")
	}
	defer w.Close()
	❻ r.Seek(0, 0)
	❼ var buff = make([]byte, offset)
	r.Read(buff)
	❽ w.Write(buff)
	❾ w.Write(b)
	❿ _, err = io.Copy(w, r)
	if err == nil {
		fmt.Printf("Success: %s created\n", c.Output)
	}
}
```

*清单 13-14：`WriteData()` 函数（[/ch-13/imgInject/utils/writer.go](https://github.com/blackhat-go/bhg/blob/master/ch-13/imgInject/utils/writer.go)）*

`WriteData()` 函数接收三个参数：包含原始图像文件字节数据的 `bytes.Reader` ❶，包含命令行参数值的 `models.CmdLineOpts` 结构体 ❷，以及保存新块字节的字节切片 ❸。代码块以 string 到 int64 的转换开头 ❹，用来从 `models.CmdLineOpts` 结构体中获取偏移值；这能帮助你把新块写到指定位置，而不破坏其他块。随后创建文件句柄 ❺，以便把修改后的 PNG 图像写入磁盘。

调用 `r.Seek(0, 0)` ❻ 回到 `bytes.Reader` 的绝对开头。回想一下，前 8 个字节是为 PNG 头预留的，所以新的输出 PNG 图像同样要包含这些头字节，这一点很重要。做法是实例化一个长度由偏移值决定的字节切片 ❼，从原始图像中读取这么多字节，再把同样的字节写入新的图像文件 ❽。现在，原始图像和新图像拥有相同的头了。

接着把新块的字节写入新图像文件 ❾。最后，把 `bytes.Reader` 中剩余的字节（也就是原始图像中偏移之后的块）追加到新图像文件 ❿。回想一下，由于之前读入字节切片，`bytes.Reader` 已经前进到偏移位置，剩下的正是从偏移到 EOF 的字节。这样就得到了一个新的图像文件：它的前导块和尾部块与原始图像相同，但还包含作为新辅助块注入的载荷。

为了直观了解到目前为止构建的成果，可以参考完整的项目代码：`https://github.com/blackhat-go/bhg/tree/master/ch-13/imgInject/`。`imgInject` 程序通过命令行参数接收原始 PNG 图像文件、偏移位置、任意数据载荷、自行声明的任意块类型，以及修改后 PNG 图像文件的输出文件名，如清单 13-15 所示。

```bash
$ go run main.go -i images/battlecat.png -o newPNGfile --inject --offset \
    0x85258 --payload 1234243525522552522452355525
```

*清单 13-15：运行 imgInject 命令行程序*

如果一切顺利，偏移 `0x85258` 处现在应该包含一个新的 `rNDm` 块，如图 13-4 所示。

![图 13-4](images/13-4.png)

*图 13-4：作为辅助块（例如 `rNDm`）注入的载荷*

恭喜，你刚刚写出了第一个隐写程序！

## 使用 XOR 对图像字节数据编码和解码

隐写术有很多种，在二进制文件中混淆数据的技术也同样很多。我们接着上一节的示例程序继续构建。这次要加入混淆，来隐藏载荷的真实意图。

混淆可以让载荷避开网络监控设备和终端安全方案的检查。例如，如果你嵌入的是用于生成新的 Meterpreter shell 或 Cobalt Strike beacon 的原始 shellcode，当然要确保它不被检测到。为此，你将使用异或（Exclusive OR）位运算来加密和解密数据。

异或（XOR）是两个二进制值之间的条件比较：当且仅当两个值不相同时，结果为布尔真，否则为布尔假。换句话说，x 和 y 中恰有一个为真时命题成立，两者都为真时则不成立。表 13-1 展示了这一点，其中 x 和 y 都是二进制输入值。

表 13-1：XOR 真值表

| x | y | x ^ y 输出 |
| --- | --- | --- |
| 0 | 1 | True 或 1 |
| 1 | 0 | True 或 1 |
| 0 | 0 | False 或 0 |
| 1 | 1 | False 或 0 |

你可以利用这种逻辑，通过比较数据中的位和密钥中的位来混淆数据：两个值相同时，把载荷中的这一位改为 0；不同时，改为 1。我们来扩展上一节创建的代码，加入 `encodeDecode()` 函数，以及 `XorEncode()` 和 `XorDecode()` 函数，把它们放进 `utils` 包（清单 13-16）。

```go
func encodeDecode(input []byte❶, key string❷) []byte {
	❸ var bArr = make([]byte, len(input))
	for i := 0; i < len(input); i++ {
		❹ bArr[i] += input[i] ^ key[i%len(key)]
	}
	return bArr
}
```

*清单 13-16：`encodeDecode()` 函数（[/ch-13/imgInject/utils/encoders.go](https://github.com/blackhat-go/bhg/blob/master/ch-13/imgInject/utils/encoders.go)）*

`encodeDecode()` 函数接收两个参数：包含载荷的字节切片 ❶ 和密钥值 ❷。函数内部创建了新的字节切片 `bArr` ❸，并按输入的字节长度（即载荷的长度）初始化。接着，函数用条件循环遍历输入字节数组的每个索引位置。

在循环内部，每次迭代都把当前索引处的二进制值，与密钥中某个字节的二进制值做 XOR，这个字节的位置由当前索引对密钥长度取模得到 ❹。这样你就可以使用比载荷短的密钥：到达密钥末尾后，取模会让下一次迭代回到密钥的第一个字节。每次 XOR 运算的结果都写入新的 `bArr` 字节切片，函数最后返回这个切片。

清单 13-17 中的函数封装了 `encodeDecode()` 函数，以便于编码和解码。

```go
// XorEncode returns encoded byte array
❶ func XorEncode(decode []byte, key string) []byte {
	❷ return encodeDecode(decode, key)
}

// XorDecode returns decoded byte array
❶ func XorDecode(encode []byte, key string) []byte {
	❷ return encodeDecode(encode, key)
}
```

*清单 13-17：`XorEncode()` 和 `XorDecode()` 函数（[/ch-13/imgInject/utils/encoders.go](https://github.com/blackhat-go/bhg/blob/master/ch-13/imgInject/utils/encoders.go)）*

你定义了两个函数 `XorEncode()` 和 `XorDecode()`，它们接收相同的参数 ❶，返回相同的值 ❷。这是因为解码 XOR 编码的数据，用的就是编码数据时的同一个过程。不过，把这两个函数分开定义，可以让程序代码更清晰。

要在现有程序中使用这些 XOR 函数，需要修改清单 13-8 中创建的 `ProcessImage()` 逻辑。这些更新将利用 `XorEncode()` 函数来加密载荷。清单 13-18 中的修改假设你用命令行参数把值传给条件编码和解码逻辑。

```go
// Encode Block
if (c.Offset != "") && c.Encode {
	var m MetaChunk
	❶ m.Chk.Data = utils.XorEncode([]byte(c.Payload), c.Key)
	m.Chk.Type = chk.strToInt(c.Type)
	m.Chk.Size = chk.createChunkSize()
	m.Chk.CRC = chk.createChunkCRC()
	bm := chk.marshalData()
	bmb := bm.Bytes()
	fmt.Printf("Payload Original: % X\n", []byte(c.Payload))
	fmt.Printf("Payload Encode: % X\n", chk.Data)
	utils.WriteData(b, c, bmb)
}
```

*清单 13-18：更新 `ProcessImage()` 以加入 XOR 编码（[/ch-13/imgInject/pnglib/commands.go](https://github.com/blackhat-go/bhg/blob/master/ch-13/imgInject/pnglib/commands.go)）*

对 `XorEncode()` 的调用 ❶ 传入了包含载荷的字节切片和密钥，把两者做 XOR，返回一个字节切片，赋给 `chk.Data`。其余功能保持不变，仍然是封送（marshal）新块，以便最终写入图像文件。

程序在命令行下的运行结果应该与清单 13-19 类似。

```bash
$ go run main.go -i images/battlecat.png --inject --offset 0x85258 --encode \
--key gophers --payload 1234243525522552522452355525 --output encodePNGfile
Valid PNG so let us continue!
❶ Payload Original: 31 32 33 34 32 34 33 35 32 35 35 32 32 35 35 32 35 32 32
34 35 32 33 35 35 35 32 35
❷ Payload Encode: 56 5D 43 5C 57 46 40 52 5D 45 5D 57 40 46 52 5D 45 5A 57 46
46 55 5C 45 5D 50 40 46
Success: encodePNGfile created
```

*清单 13-19：运行 imgInject 程序对数据块进行 XOR 编码*

载荷被写成字节表示，并作为 `Payload Original` 输出到标准输出 ❶。随后载荷与值为 `gophers` 的密钥做 XOR，并作为 `Payload Encode` 输出 ❷。

要解密载荷字节，使用解码函数，如清单 13-20 所示。

```go
//Decode Block
if (c.Offset != "") && c.Decode {
	var m MetaChunk
	❶ offset, _ := strconv.ParseInt(c.Offset, 10, 64)
	❷ b.Seek(offset, 0)
	❸ m.readChunk(b)
	origData := m.Chk.Data
	❹ m.Chk.Data = utils.XorDecode(m.Chk.Data, c.Key)
	m.Chk.CRC = m.createChunkCRC()
	❺ bm := m.marshalData()
	bmb := bm.Bytes()
	fmt.Printf("Payload Original: % X\n", origData)
	fmt.Printf("Payload Decode: % X\n", m.Chk.Data)
	❻ utils.WriteData(b, c, bmb)
}
```

*清单 13-20：解码图像文件和载荷（[/ch-13/imgInject/pnglib/commands.go](https://github.com/blackhat-go/bhg/blob/master/ch-13/imgInject/pnglib/commands.go)）*

这段代码需要包含载荷的块的偏移位置 ❶。你用这个偏移来 `Seek()` 文件位置 ❷，再调用 `readChunk()` ❸ 以获取 SIZE、TYPE、DATA 和 CRC 的值。接着调用 `XorDecode()` ❹，传入 `chk.Data` 载荷值和编码数据时用的同一个密钥，再把解码后的载荷值赋回 `chk.Data`。（记住，这是对称加密，所以加密和解密数据使用同一个密钥。）代码接着调用 `marshalData()` ❺，把 `Chunk` 结构体转换成字节切片。最后，用 `WriteData()` 函数 ❻ 把包含解码后载荷的新块写入文件。

这次带上解码参数在命令行运行程序，应该得到清单 13-21 所示的结果。

```bash
$ go run main.go -i encodePNGfile -o decodePNGfile --offset 0x85258 --decode \
--key gophers
Valid PNG so let us continue!
❶ Payload Original: 56 5D 43 5C 57 46 40 52 5D 45 5D 57 40 46 52 5D 45 5A 57
46 46 55 5C 45 5D 50 40 46
❷ Payload Decode: 31 32 33 34 32 34 33 35 32 35 35 32 32 35 35 32 35 32 32 34
35 32 33 35 35 35 32 35
Success: decodePNGfile created
```

*清单 13-21：运行 imgInject 程序对数据块进行 XOR 解码*

`Payload Original` 的值 ❶ 是从原始 PNG 文件中读出的已编码载荷数据，而 `Payload Decode` 的值 ❷ 是解密后的载荷。对比前面的命令行示例和这里的输出，你会发现解码后的载荷与最初提供的原始明文值一致。

不过，代码有个问题。回想一下，程序会把新的已解码块注入你指定的偏移位置。如果文件里已经包含已编码的块，再尝试写出一个带有已解码块的新文件，那么新的输出文件里就会同时出现两个块，如图 13-5 所示。

![图 13-5](images/13-5.png)

*图 13-5：输出文件同时包含已解码块和已编码块*

要理解为什么会这样，回想一下，已编码的 PNG 文件在偏移 `0x85258` 处有已编码块，如图 13-6 所示。

![图 13-6](images/13-6.png)

*图 13-6：包含已编码块的输出文件*

问题出在把解码数据写入偏移 `0x85258` 的时候。解码数据被写到与编码数据相同的位置时，我们的实现并不会删除编码数据，只是把文件其余的字节向右移动，其中也包括已编码的块，如前面的图 13-5 所示。这会使载荷提取变得复杂，或产生意想不到的后果，例如把明文载荷暴露给网络设备或安全软件。

幸运的是，这个问题很容易解决。看看前面的 `WriteData()` 函数，这次我们修改它来解决这个问题（清单 13-22）。

```go
//WriteData writes new data to offset
func WriteData(r *bytes.Reader, c *models.CmdLineOpts, b []byte) {
	offset, err := strconv.ParseInt(c.Offset, 10, 64)
	if err != nil {
		log.Fatal(err)
	}
	w, err := os.OpenFile(c.Output, os.O_RDWR|os.O_CREATE, 0777)
	if err != nil {
		log.Fatal("Fatal: Problem writing to the output file!")
	}
	r.Seek(0, 0)
	var buff = make([]byte, offset)
	r.Read(buff)
	w.Write(buff)
	w.Write(b)
	❶ if c.Decode {
		❷ r.Seek(int64(len(b)), 1)
	}
	❸ _, err = io.Copy(w, r)
	if err == nil {
		fmt.Printf("Success: %s created\n", c.Output)
	}
}
```

*清单 13-22：更新 `WriteData()` 以防止出现重复的辅助块类型（[/ch-13/imgInject/utils/writer.go](https://github.com/blackhat-go/bhg/blob/master/ch-13/imgInject/utils/writer.go)）*

修复通过 `c.Decode` 条件逻辑引入 ❶。XOR 运算是逐字节对应的，因此已编码块和已解码块的长度相同。此外，在写入已解码块的时刻，`bytes.Reader` 中还保留着原始已编码图像文件的剩余内容。所以，可以在 `bytes.Reader` 上向右移动与已解码块等长的字节数 ❷，让它越过已编码块，再把剩余字节写入新的图像文件 ❸。

瞧！如图 13-7 所示，十六进制编辑器确认问题已经解决，不再有重复的辅助块类型。

![图 13-7](images/13-7.png)

*图 13-7：不含重复辅助数据的输出文件*

编码数据已经不在了。此外，对这些文件运行 `ls -la`，应该会得到相同的文件长度，尽管文件的字节已经改变。

## 总结

在本章中，你学习了如何把 PNG 图像文件格式描述为一系列重复的字节块，每个块都有各自的用途和适用场景。接着，你学习了读取和浏览二进制文件的方法。然后，你创建了字节数据并把它写入图像文件。最后，你使用 XOR 编码来混淆载荷。

本章聚焦于图像文件，这只是隐写技术所能做到的事情中的冰山一角。不过，你应该能把本章学到的知识用于探索其他二进制文件类型。

## 附加练习

与本书其他章节一样，跟着本章一起编写代码、动手实验，收获才最大。因此，我们用几个挑战来结束本章，以扩展已经讲过的思路：

1. 阅读 XOR 一节时，你可能已经注意到，`XorDecode()` 函数生成了已解码的块，却从未更新 CRC 校验和。看看你能否纠正这个问题。

2. `WriteData()` 函数可以方便地注入任意块。如果想覆盖现有的辅助块，必须对代码做哪些修改？如果需要帮助，我们关于字节移位和 `Seek()` 函数的讲解可能对解决这个问题有用。

3. 这是一个更有挑战性的问题：尝试把载荷（PNG 的 DATA 字节块）分散注入多个辅助块中。你可以一次一个字节，也可以按多个字节分组，所以尽情发挥创意。作为额外加分项，再创建一个解码器，按精确的载荷字节偏移位置读取，使载荷更容易提取。

4. 本章讲解了如何把 XOR 用作保密技术，一种混淆植入载荷的方法。尝试实现另一种技术，例如 AES 加密。Go 的核心包提供了多种可能（如果需要复习，请参阅第 11 章）。观察这种方案对新图像有什么影响：它是否会导致整体大小增加？如果会，增加多少？

5. 利用本章的代码思路，扩展对其他图像文件格式的支持。其他图像规范可能不像 PNG 那样有条理。想要证据？读一读 PDF 规范，它可能相当令人望而生畏。你会如何解决向这种新的图像格式读写数据的难题？
