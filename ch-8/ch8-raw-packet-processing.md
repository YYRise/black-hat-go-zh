# 第8章：原始数据包处理

## 摘要

本章将学习如何捕获和处理网络数据包。数据包处理有很多用途，包括捕获明文身份验证凭证、改变数据包的应用程序功能，以及欺骗和毒害流量。你还可以把它用于 SYN 扫描，以及穿透 SYN-flood 保护进行端口扫描等。

我们将介绍谷歌出品的优秀包 `gopacket`，它既能解码数据包，也能重新组装通信流。这个包可以使用 Berkeley Packet Filter（BPF，也称为 tcpdump 语法）来过滤流量，读写 `.pcap` 文件，检查各个层及其数据，还能操作数据包。

我们将通过几个示例来演示如何识别设备、过滤结果，以及如何创建一个能绕过 SYN-flood 保护的端口扫描器。

## 搭建开发环境

在运行本章的代码之前，需要先搭建开发环境。首先，输入以下命令安装 `gopacket`：

```bash
$ go get github.com/google/gopacket
```

`gopacket` 依赖外部库和驱动程序来绕过操作系统的协议栈。如果打算在 Linux 或 macOS 上编译本章的示例，需要安装 `libpcap-dev`。大多数包管理工具（如 `apt`、`yum` 或 `brew`）都可以安装它。下面以 `apt` 为例（另外两种工具的安装过程类似）：

```bash
$ sudo apt-get install libpcap-dev
```

如果打算在 Windows 上编译并运行本章的示例，根据是否交叉编译，你有两种选择。不交叉编译时，搭建开发环境相对简单，但这样就必须在 Windows 机器上创建 Go 开发环境，如果你不想弄乱另一个环境，这种方式可能没什么吸引力。目前，我们假设你已有一个可以用来编译 Windows 二进制文件的工作环境。在这个环境中，需要安装 WinPcap。你可以从 [https://www.winpcap.org/](https://www.winpcap.org/) 免费下载安装程序。

## 使用 pcap 子包识别设备

在捕获网络流量之前，必须先确定可以监听的可用设备。使用 `gopacket/pcap` 子包就能轻松做到这一点，它通过下面的辅助函数获取设备：`pcap.FindAllDevs() (ifs []Interface, err error)`。清单 8-1 演示了如何用它列出所有可用的接口。（所有位于根路径 `/` 下的代码清单，都能在所附的 GitHub 仓库 [https://github.com/blackhat-go/bhg/](https://github.com/blackhat-go/bhg/) 中找到。）

```go
package main

import (
	"fmt"
	"log"

	"github.com/google/gopacket/pcap"
)

func main() {
	❶ devices, err := pcap.FindAllDevs()
	if err != nil {
		log.Panicln(err)
	}

	❷ for _, device := range devices {
		fmt.Println(device.Name❸)
		❹ for _, address := range device.Addresses {
			❺ fmt.Printf("    IP:      %s\n", address.IP)
			fmt.Printf("    Netmask: %s\n", address.Netmask)
		}
	}
}
```

*清单 8-1：列出可用的网络设备（[/ch-8/identify/main.go](https://github.com/blackhat-go/bhg/blob/master/ch-8/identify/main.go)）*

调用 `pcap.FindAllDevs()` 来枚举设备 ❶，然后循环遍历找到的设备 ❷。对每个设备，访问它的各种属性，包括 `device.Name` ❸。还可以通过 `Addresses` 属性访问设备的 IP 地址，该属性是 `pcap.InterfaceAddress` 类型的切片。遍历这些地址 ❹，将 IP 地址和子网掩码显示在屏幕上 ❺。

执行这个程序会产生类似清单 8-2 的输出。

```bash
$ go run main.go
enp0s5
    IP:      10.0.1.20
    Netmask: ffffff00
    IP:      fe80::553a:14e7:92d2:114b
    Netmask: ffffffffffffffff0000000000000000
any
lo
    IP:      127.0.0.1
    Netmask: ff000000
    IP:      ::1
    Netmask: ffffffffffffffffffffffffffffffff
```

*清单 8-2：显示可用网络接口的输出*

输出列出了可用的网络接口 `enp0s5`、`any` 和 `lo`，以及它们的 IPv4 和 IPv6 地址和子网掩码。你的系统上的输出很可能与这些网络细节不同，但应该足够相似，能让你看懂这些信息。

## 实时抓包和过滤结果

现在你已经知道如何查询可用设备，接下来就可以使用 `gopacket` 的功能，从网络上实时抓取数据包。在此过程中，还将使用 BPF 语法过滤数据包。BPF 可以限制所抓取和显示的内容，让你只看到相关的流量，通常用来按协议和端口过滤流量。例如，可以创建一个过滤器，查看所有发往 80 端口的 TCP 流量，也可以按目标主机过滤流量。BPF 语法的完整讨论超出了本书的范围。关于 BPF 的更多用法，可以看看 [http://www.tcpdump.org/manpages/pcap-filter.7.html](http://www.tcpdump.org/manpages/pcap-filter.7.html)。

清单 8-3 给出了相应的代码，它对流量进行过滤，只抓取发往 80 端口或从 80 端口发出的 TCP 流量。

```go
package main

import (
	"fmt"
	"log"

	"github.com/google/gopacket"
	"github.com/google/gopacket/pcap"
)

❶ var (
	iface    = "enp0s5"
	snaplen  = int32(1600)
	promisc  = false
	timeout  = pcap.BlockForever
	filter   = "tcp and port 80"
	devFound = false
)

func main() {
	devices, err := pcap.FindAllDevs()❷
	if err != nil {
		log.Panicln(err)
	}

	❸ for _, device := range devices {
		if device.Name == iface {
			devFound = true
		}
	}
	if !devFound {
		log.Panicf("Device named '%s' does not exist\n", iface)
	}

	❹ handle, err := pcap.OpenLive(iface, snaplen, promisc, timeout)
	if err != nil {
		log.Panicln(err)
	}
	defer handle.Close()

	❺ if err := handle.SetBPFFilter(filter); err != nil {
		log.Panicln(err)
	}

	❻ source := gopacket.NewPacketSource(handle, handle.LinkType())
	for packet := range source.Packets()❼ {
		fmt.Println(packet)
	}
}
```

*清单 8-3：使用 BPF 过滤器抓取特定的网络流量（[/ch-8/filter/main.go](https://github.com/blackhat-go/bhg/blob/master/ch-8/filter/main.go)）*

代码首先定义了设置抓包所需的几个变量 ❶，包括要抓取数据的接口名称、快照长度（snapshot length，每帧捕获的数据量）、`promisc` 变量（决定是否使用混杂模式）和超时时间。此外还定义了 BPF 过滤器：`tcp and port 80`。这样就只会抓取符合这些条件的数据包。

在 `main()` 函数中，枚举可用设备 ❷，遍历它们，确定想要抓包的接口是否存在于设备列表中 ❸。如果接口名不存在，就 `panic`，说明该接口无效。

`main()` 函数中剩下的部分是抓包逻辑。从宏观上看，首先需要获取或创建一个 `*pcap.Handle`，它可以读取和注入数据包。有了这个句柄，就可以应用 BPF 过滤器，并创建一个新的数据包源，从中读取数据包。

调用 `pcap.OpenLive()` 来创建 `*pcap.Handle`（代码中命名为 `handle`）❹。该函数接收接口名称、快照长度、一个定义是否使用混杂模式的布尔值，以及超时时间。这些输入变量都定义在 `main()` 函数之前，前面已经详细介绍过。调用 `handle.SetBPFFilter(filter)` 为句柄设置 BPF 过滤器 ❺，然后在调用 `gopacket.NewPacketSource(handle, handle.LinkType())` 时把 `handle` 作为输入，创建新的数据包源 ❻。第二个参数 `handle.LinkType()` 定义了处理数据包时使用的解码器。最后，通过循环遍历 `source.Packets()` ❼ 从网络上读取数据包，该函数返回一个通道。

你可能还记得本书前面的示例：对通道进行循环遍历时，如果通道中没有数据可读，循环就会阻塞。当一个数据包到达时，程序读取它并将其内容输出到屏幕上。输出应该类似于清单 8-4。注意，该程序需要提升权限，因为我们要从网络上读取原始内容。

```bash
$ go build -o filter && sudo ./filter
PACKET: 74 bytes, wire length 74 cap length 74 @ 2020-04-26 08:44:43.074187 -0500 CDT
- Layer 1 (14 bytes) = Ethernet {Contents=[..14..] Payload=[..60..] SrcMAC=00:1c:42:cf:57:11 DstMAC=90:72:40:04:33:c1 EthernetType=IPv4 Length=0}
- Layer 2 (20 bytes) = IPv4 {Contents=[..20..] Payload=[..40..] Version=4 IHL=5 TOS=0 Length=60 Id=998 Flags=DF FragOffset=0 TTL=64 Protocol=TCP Checksum=55712 SrcIP=10.0.1.20 DstIP=54.164.27.126 Options=[] Padding=[]}
- Layer 3 (40 bytes) = TCP {Contents=[..40..] Payload=[] SrcPort=51064 DstPort=80(http) Seq=3543761149 Ack=0 DataOffset=10 FIN=false SYN=true RST=false PSH=false ACK=false URG=false ECE=false CWR=false NS=false Window=29200 Checksum=23908 Urgent=0 Options=[..5..] Padding=[]}

PACKET: 74 bytes, wire length 74 cap length 74 @ 2020-04-26 08:44:43.086706 -0500 CDT
- Layer 1 (14 bytes) = Ethernet {Contents=[..14..] Payload=[..60..] SrcMAC=00:1c:42:cf:57:11 DstMAC=90:72:40:04:33:c1 EthernetType=IPv4 Length=0}
- Layer 2 (20 bytes) = IPv4 {Contents=[..20..] Payload=[..40..] Version=4 IHL=5 TOS=0 Length=60 Id=23414 Flags=DF FragOffset=0 TTL=64 Protocol=TCP Checksum=16919 SrcIP=10.0.1.20 DstIP=204.79.197.203 Options=[] Padding=[]}
- Layer 3 (40 bytes) = TCP {Contents=[..40..] Payload=[] SrcPort=37314 DstPort=80(http) Seq=2821118056 Ack=0 DataOffset=10 FIN=false SYN=true RST=false PSH=false ACK=false URG=false ECE=false CWR=false NS=false Window=29200 Checksum=40285 Urgent=0 Options=[..5..] Padding=[]}
```

*清单 8-4：输出到标准输出的已捕获数据包*

虽然原始输出不太容易阅读，但它清楚地区分了每一层。现在你可以使用 `packet.ApplicationLayer()` 和 `packet.Data()` 等工具函数，获取单个层或整个数据包的原始字节。把输出与 `hex.Dump()` 结合起来，就能以更易读的方式显示内容。自己动手试试吧。

## 嗅探并显示明文用户凭证

现在，在刚写好的代码基础上继续扩展。我们将复现其他工具提供的一些功能，来嗅探并显示明文用户凭证。

如今大多数组织使用交换网络，交换网络是在两个端点之间直接发送数据，而不是以广播方式发送，这使得在企业环境中被动抓包更加困难。不过，下面这种明文嗅探攻击，可以和地址解析协议（Address Resolution Protocol，ARP）投毒之类的手段配合使用，ARP 投毒是一种能迫使端点与交换网络上的恶意设备通信的攻击；也可以用于隐蔽地嗅探从已被攻陷的用户工作站发出的出站流量。在这个例子中，我们假设你已经攻陷了一台用户工作站，并且为了保持代码简洁，只专注于捕获使用 FTP 的流量。

除了几处小改动，清单 8-5 的代码与清单 8-3 的代码几乎相同。

```go
package main

import (
	"bytes"
	"fmt"
	"log"

	"github.com/google/gopacket"
	"github.com/google/gopacket/pcap"
)

var (
	iface    = "enp0s5"
	snaplen  = int32(1600)
	promisc  = false
	timeout  = pcap.BlockForever
	❶ filter   = "tcp and dst port 21"
	devFound = false
)

func main() {
	devices, err := pcap.FindAllDevs()
	if err != nil {
		log.Panicln(err)
	}

	for _, device := range devices {
		if device.Name == iface {
			devFound = true
		}
	}
	if !devFound {
		log.Panicf("Device named '%s' does not exist\n", iface)
	}

	handle, err := pcap.OpenLive(iface, snaplen, promisc, timeout)
	if err != nil {
		log.Panicln(err)
	}
	defer handle.Close()

	if err := handle.SetBPFFilter(filter); err != nil {
		log.Panicln(err)
	}

	source := gopacket.NewPacketSource(handle, handle.LinkType())
	for packet := range source.Packets() {
		❷ appLayer := packet.ApplicationLayer()
		if appLayer == nil {
			continue
		}
		❸ payload := appLayer.Payload()
		❹ if bytes.Contains(payload, []byte("USER")) {
			fmt.Print(string(payload))
		} else if bytes.Contains(payload, []byte("PASS")) {
			fmt.Print(string(payload))
		}
	}
}
```

*清单 8-5：捕获 FTP 身份验证凭证（[/ch-8/ftp/main.go](https://github.com/blackhat-go/bhg/blob/master/ch-8/ftp/main.go)）*

改动只涉及大约 10 行代码。首先，修改 BPF 过滤器，只捕获发往 21 端口（FTP 流量常用的端口）的流量 ❶。在处理数据包之前，其余代码保持不变。

处理数据包时，先从数据包中提取应用层，并检查它是否存在 ❷，因为应用层包含 FTP 命令和数据。通过检查 `packet.ApplicationLayer()` 的返回值是否为 `nil` 来判断应用层是否存在。假设数据包中存在应用层，就调用 `appLayer.Payload()` 从该层提取载荷（FTP 命令和数据）❸。（提取和检查其他层及数据也有类似的方法，但这里只需要应用层载荷。）提取载荷后，检查它是否包含 `USER` 或 `PASS` 命令 ❹，这表明它是登录序列的一部分。如果包含，就把载荷显示在屏幕上。

下面是一次捕获 FTP 登录尝试的示例运行：

```bash
$ go build -o ftp && sudo ./ftp
USER someuser
PASS passw0rd
```

当然，这段代码还可以改进。在这个例子中，只要载荷中任何位置出现 `USER` 或 `PASS` 这两个词，就会显示该载荷。实际上，代码应该只搜索载荷的开头部分，以消除误报：这些关键字可能出现在客户端和服务器之间传输的文件内容中，也可能是某个更长单词（如 `PASSAGE` 或 `ABUSER`）的一部分。我们鼓励你把这些改进作为练习。

## 穿透 SYN-flood 保护的端口扫描

在第 2 章中，你已经完整走过了创建端口扫描器的过程，并通过多次迭代改进代码，直到得到一个高性能且结果准确的实现。然而，在某些情况下，该扫描器仍然可能产生错误的结果。具体来说，当组织采用了 SYN-flood 保护时，所有端口，无论是开放、关闭还是被过滤的，通常都会产生相同的数据包交换，表明端口是开放的。这些保护措施称为 SYN cookie，它们能防御 SYN-flood 攻击，同时混淆攻击面，从而产生误报。

当目标使用 SYN cookie 时，如何判断是真有服务在端口上监听，还是设备错误地显示端口开放？毕竟这两种情况下，TCP 三次握手都能完成。大多数工具和扫描器（包括 Nmap）都是通过观察这个序列（或根据所选扫描类型而产生的某种变体）来判断端口状态的。因此，你不能依赖这些工具得出准确的结果。

不过，如果考虑连接建立之后会发生什么，比如数据交换（也许以服务标语的形式），就可以推断出是否真有服务在响应。除非有服务在监听，否则 SYN-flood 保护一般不会在最初的三次握手之外再交换数据包，所以出现任何额外的数据包，都可能说明存在服务。

### 检查 TCP flag

要应对 SYN cookie，必须扩展端口扫描功能，使其不止于三次握手：在建立连接之后，检查是否还会从目标收到额外的数据包。可以通过嗅探数据包来做到这一点，看其中是否有数据包带着某个 TCP flag 值传输，这个值表明存在额外的、合法的服务通信。

TCP flag 表示数据包传输状态的信息。查阅 TCP 规范会发现，flag 存储在数据包头部第 14 个位置的单个字节中。该字节的每一位代表一个 flag 值。如果该位设为 1，则 flag 为“开”；如果该位设为 0，则 flag 为“关”。表 8-1 按照 TCP 规范给出了各个 flag 在该字节中的位置。

表 8-1：TCP flag 及其在字节中的位置

| **位** | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Flag** | CWR | ECE | URG | ACK | PSH | RST | SYN | FIN |

知道了你关心的 flag 的位置，就可以创建过滤器来检查它们。例如，可以查找包含下列 flag 的数据包，它们可能表明存在监听服务：

* ACK 和 FIN
* ACK
* ACK 和 PSH

因为可以借助 `gopacket` 库捕获并过滤特定的数据包，所以能构建这样一个工具：尝试连接远程服务，嗅探数据包，并且只显示那些发出带有这些 TCP flag 的数据包的服务。假定其他所有服务都是由于 SYN cookie 而被错误地显示为“开放”。

### 构建 BPF 过滤器

BPF 过滤器需要检查表明数据包传输的特定 flag 值。如果前面提到的那些 flag 处于开启状态，flag 字节有以下取值：

* ACK 和 FIN：`00010001`（0x11）
* ACK：`00010000`（0x10）
* ACK 和 PSH：`00011000`（0x18）

为了清晰起见，这里同时给出了二进制值对应的十六进制值，因为在过滤器中要使用十六进制值。

总而言之，需要检查 TCP 头部的第 14 个字节（以 0 为起点的索引偏移量为 13），只过滤 flag 为 0x11、0x10 或 0x18 的数据包。BPF 过滤器如下：

```text
tcp[13] == 0x11 or tcp[13] == 0x10 or tcp[13] == 0x18
```

太好了，过滤器有了。

### 编写端口扫描器

现在，你将使用这个过滤器构建一个工具：它建立完整的 TCP 连接，并检查三次握手之外是否还有其他数据包传输，以此判断是否有真正的服务在监听。程序如清单 8-6 所示。为简单起见，我们选择不针对效率优化代码。不过，你可以采用类似第 2 章的优化方法，大幅改进这段代码。

```go
var ( ❶
	snaplen  = int32(320)
	promisc  = true
	timeout  = pcap.BlockForever
	filter   = "tcp[13] == 0x11 or tcp[13] == 0x10 or tcp[13] == 0x18"
	devFound = false
	results  = make(map[string]int)
)

func capture(iface, target string) { ❷
	handle, err := pcap.OpenLive(iface, snaplen, promisc, timeout)
	if err != nil {
		log.Panicln(err)
	}
	defer handle.Close()

	if err := handle.SetBPFFilter(filter); err != nil {
		log.Panicln(err)
	}

	source := gopacket.NewPacketSource(handle, handle.LinkType())
	fmt.Println("Capturing packets")
	for packet := range source.Packets() {
		networkLayer := packet.NetworkLayer() ❸
		if networkLayer == nil {
			continue
		}
		transportLayer := packet.TransportLayer()
		if transportLayer == nil {
			continue
		}

		srcHost := networkLayer.NetworkFlow().Src().String() ❹
		srcPort := transportLayer.TransportFlow().Src().String()

		if srcHost != target { ❺
			continue
		}
		results[srcPort] += 1 ❻
	}
}

func main() {

	if len(os.Args) != 4 {
		log.Fatalln("Usage: main.go <capture_iface> <target_ip> <port1,port2,port3>")
	}

	devices, err := pcap.FindAllDevs()
	if err != nil {
		log.Panicln(err)
	}

	iface := os.Args[1]
	for _, device := range devices {
		if device.Name == iface {
			devFound = true
		}
	}
	if !devFound {
		log.Panicf("Device named '%s' does not exist\n", iface)
	}

	ip := os.Args[2]
	go capture(iface, ip) ❼
	time.Sleep(1 * time.Second)

	ports, err := explode(os.Args[3])
	if err != nil {
		log.Panicln(err)
	}

	for _, port := range ports { ❽
		target := fmt.Sprintf("%s:%s", ip, port)
		fmt.Println("Trying", target)
		c, err := net.DialTimeout("tcp", target, 1000*time.Millisecond) ❾
		if err != nil {
			continue
		}
		c.Close()
	}
	time.Sleep(2 * time.Second)

	for port, confidence := range results { ❿
		if confidence >= 1 {
			fmt.Printf("Port %s open (confidence: %d)\n", port, confidence)
		}
	}
}

/* Extraneous code omitted for brevity */
```

*清单 8-6：在 SYN-flood 保护下扫描并处理数据包（[/ch-8/syn-flood/main.go](https://github.com/blackhat-go/bhg/blob/master/ch-8/syn-flood/main.go)）*

概括地说，代码会按端口分组统计数据包的数量，以表示你有多大把握认为该端口确实是开放的。你将使用过滤器，只选择设置了合适 flag 的数据包。匹配的数据包越多，就越有把握认为该端口上有服务在监听。

代码首先定义了整个程序中要用到的几个变量 ❶，包括过滤器，以及一个名为 `results` 的 map，用它来跟踪端口开放的置信度。以目标端口作为键，以匹配数据包的计数作为 map 的值。

接下来定义函数 `capture()` ❷，它接收接口名称和要测试的目标 IP。函数本身以与前面示例相同的方式引导数据包捕获，但必须用不同的代码来处理每个数据包。利用 `gopacket` 的功能提取数据包的网络层和传输层 ❸。如果缺少其中任何一层，就忽略这个数据包；这是因为下一步要检查数据包的源 IP 和源端口 ❹，如果没有传输层或网络层，就得不到这些信息。然后确认数据包的来源是否是你要探测的目标 IP 地址 ❺。如果数据包的来源与 IP 地址不匹配，就跳过后续处理。如果数据包的源 IP 和源端口与目标匹配，就增加该端口的置信度 ❻。对之后的每个数据包重复这个过程，每匹配一次，置信度就增加一次。

在 `main()` 函数中，用一个 goroutine 调用 `capture()` 函数 ❼。使用 goroutine 可以确保抓包和处理逻辑并发执行，不会阻塞。与此同时，`main()` 函数继续解析目标端口，逐个遍历 ❽，并调用 `net.DialTimeout` 对每个端口尝试 TCP 连接 ❾。goroutine 在运行中，主动监视这些连接尝试，寻找表明有服务在监听的数据包。

尝试连接完每个端口后，处理所有结果，只显示置信度为 1 或更高的端口 ❿（即至少有一个数据包与该端口的过滤器匹配）。代码中有几处调用 `time.Sleep()`，以确保留有足够的时间来启动嗅探器并处理数据包。

来看看程序的一次示例运行，如清单 8-7 所示。

```bash
$ go build -o syn-flood && sudo ./syn-flood enp0s5 10.1.100.100 80,443,8123,65530
Capturing packets
Trying 10.1.100.100:80
Trying 10.1.100.100:443
Trying 10.1.100.100:8123
Trying 10.1.100.100:65530
Port 80 open (confidence: 1)
Port 443 open (confidence: 1)
```

*清单 8-7：带有置信度的端口扫描结果*

测试成功地确定了 80 端口和 443 端口是开放的，同时也确认没有服务在 8123 和 65530 端口上监听。（注意，我们在示例中更改了 IP 地址，以保护无辜者。）

可以用几种方式改进这段代码。作为学习练习，我们建议你添加以下增强功能：

1. 从 `capture()` 函数中移除网络层和传输层逻辑以及来源检查，改为在 BPF 过滤器中添加额外参数，确保只捕获来自目标 IP 和端口的数据包。
2. 用并发方式取代端口扫描的顺序逻辑，类似于前几章演示过的做法，这样能提高效率。
3. 不要把代码限制为单个目标 IP，而是允许用户提供 IP 列表或网络块。

## 总结

我们已经完成了对数据包捕获的讨论，主要集中在被动嗅探活动上。在下一章中，我们将重点介绍漏洞利用开发。
