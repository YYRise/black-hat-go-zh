# 第6章：与 SMB 和 NTLM 交互

## 摘要

在前面的章节中，我们考察了网络通信中常用的几种协议，包括原生 TCP、HTTP 和 DNS。这些协议对攻击者来说都有有趣的用例。网络协议种类繁多，我们将以 Server Message Block（SMB）协议来结束对网络协议的讨论。可以说，它是后渗透阶段对 Windows 最有用的协议。

SMB 可能是本书中最复杂的协议。它有多种用途，但通常用于在网络上共享文件、打印机和串口等资源。对于有攻击思维的读者来说，SMB 允许分布式网络节点通过命名管道进行进程间通信。换言之，你可以在远程主机上执行任意命令。PsExec 的基本原理就是这样，它是一个 Windows 工具，用来在本地执行远程命令。

SMB 还有其他几个有趣的用例，特别是它处理 NT LAN Manager（NTLM）身份验证的方式。NTLM 是 Windows 网络中大量使用的质询-响应（challenge-response）安全协议。这些用例包括远程密码猜测、基于哈希的认证（即哈希传递）、SMB 中继以及 NBNS/LLMNR 欺骗。要把这些攻击全部讲清楚，需要一整本书的篇幅。

本章先详细讲解如何在 Go 中实现 SMB，然后利用这个 SMB 包执行远程密码猜测，使用哈希传递技术仅凭密码的哈希就成功验证自己的身份，并破解密码的 NTLMv2 哈希。

## SMB 包

在写作本书时，Go 还没有官方的 SMB 包。我们自己创建了一个，适合本书使用的版本在 [https://github.com/blackhat-go/bhg/blob/master/ch-6/smb/](https://github.com/blackhat-go/bhg/blob/master/ch-6/smb/)。本章不会展示这个包的全部细节，但你仍然会学到如何解读 SMB 规范，以创建“说 SMB”所必需的二进制通信。这与前面的章节不同，那时我们只是简单地复用完全兼容的现成软件包。你还会学到如何使用反射（reflection）技术在运行时检查接口的数据类型，并为任意 Go 结构体的字段定义标签，用来编码和解码复杂的任意数据，同时保证未来的消息结构和数据类型仍可扩展。

我们构建的 SMB 库只支持基本的客户端通信，但代码库相当庞大。我们会给出 SMB 包中的相关示例，帮助你完全理解 SMB 认证等通信和任务是如何工作的。

## 理解 SMB

和 HTTP 一样，SMB 是一种应用层协议，网络节点可以用它彼此通信。HTTP 1.1 使用可读的 ASCII 文本通信，SMB 则不同，它是一种二进制协议，混合使用定长和变长、按位置排列以及小端序的字段。SMB 有多个版本，也称为方言（dialect），即 2.0、2.1、3.0、3.0.2 和 3.1.1。每种方言的表现都优于前一种。由于不同方言的处理方式和要求各不相同，客户端和服务器必须事先就使用哪种方言达成一致，这一步在初始消息交换期间完成。

通常，Windows 系统支持多种方言，并选择客户端和服务器都支持的最新方言。Microsoft 提供了表 6-1，列出了协商过程中各个 Windows 版本会选择的方言。（Windows 10 和 WS 2016 未在图中显示，它们协商的是 SMB 3.1.1。）

表 6-1：各 Windows 版本协商的 SMB 方言

| 操作系统 | Windows 8.1 WS 2012 R2 | Windows 8 WS 2012 | Windows 7 WS 2008 R2 | Windows Vista WS 2008 | 更早版本 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Windows 8.1 WS 2012 R2 | SMB 3.02 | SMB 3.0 | SMB 2.1 | SMB 2.0 | SMB 1.0 |
| Windows 8 WS 2012 | SMB 3.0 | SMB 3.0 | SMB 2.1 | SMB 2.0 | SMB 1.0 |
| Windows 7 WS 2008 R2 | SMB 2.1 | SMB 2.1 | SMB 2.1 | SMB 2.0 | SMB 1.0 |
| Windows Vista WS 2008 | SMB 2.0 | SMB 2.0 | SMB 2.0 | SMB 2.0 | SMB 1.0 |
| 更早版本 | SMB 1.0 | SMB 1.0 | SMB 1.0 | SMB 1.0 | SMB 1.0 |

本章使用 SMB 2.1 方言，因为大多数现代 Windows 版本都支持它。

### 理解 SMB 安全令牌

SMB 消息中包含安全令牌（token），用来对网络中的用户和机器进行身份验证。与选择 SMB 方言的过程非常相似，身份验证机制也是通过一系列 Session Setup 消息来选择的，客户端和服务器借此就双方都支持的身份验证类型达成一致。Active Directory 域通常使用 NTLM 安全支持提供者（NTLM Security Support Provider，NTLMSSP），这是一种按位置排列的二进制协议，它把 NTLM 密码哈希与质询-响应令牌结合起来，对网络中的用户进行身份验证。质询-响应令牌好比对一个问题的加密回答，只有知道正确密码的实体才能正确回答。虽然本章只关注 NTLMSSP，但 Kerberos 也是一种常见的身份验证机制。

把身份验证机制与 SMB 规范本身分离，使 SMB 可以根据域和企业的安全要求以及客户端-服务器的支持情况，在不同环境中使用不同的身份验证方法。然而，这种分离也使得在 Go 中实现更加困难，因为身份验证令牌采用抽象语法标记 1（Abstract Syntax Notation One，ASN.1）编码。本章不需要你对 ASN.1 了解太多，只需知道它是一种二进制编码格式，与通用 SMB 使用的按位置排列的二进制编码不同。这种混合编码增加了复杂性。

要实现一个足够智能的 SMB，必须理解 NTLMSSP：它需要有选择地编码和解码消息字段，同时还要考虑到同一条消息中相邻的字段可能采用不同的编码或解码方式。Go 有可用于二进制编码和 ASN.1 编码的标准包，但 Go 的 ASN.1 包并不是为通用场景设计的，所以你必须留意其中的一些细微之处。

## 搭建 SMB 会话

客户端和服务器按以下步骤成功建立 SMB 2.1 会话，并选定 NTLMSSP 作为身份验证机制：

1. 客户端向服务器发送 Negotiate Protocol 请求，消息中包含客户端支持的方言列表。
2. 服务器回复 Negotiate Protocol 响应消息，指明服务器选择的方言，之后的消息都将使用该方言。响应中还包含服务器支持的身份验证机制列表。
3. 客户端选择一种受支持的身份验证类型，例如 NTLMSSP，并利用该信息创建 Session Setup 请求消息发送给服务器。消息中含有一个封装的安全结构，表明这是一个 NTLMSSP Negotiate 请求。
4. 服务器回复 Session Setup 响应消息。该消息表明还需要进一步处理，并包含服务器质询令牌。
5. 客户端计算用户的 NTLM 哈希（以域名、用户名和密码作为输入），再将其与服务器质询、客户端随机质询和其他数据结合，生成质询响应，放入新的 Session Setup 请求消息发送给服务器。与步骤 3 中的消息不同，这次封装的安全结构表明这是一个 NTLMSSP Authenticate 请求。服务器据此区分这两种 Session Setup SMB 请求。
6. 服务器与权威资源交互（例如，使用域凭证进行身份验证时，权威资源是域控制器），将客户端提供的质询-响应信息与权威资源计算出的值进行比较。如果两者匹配，客户端即通过身份验证。服务器向客户端回复 Session Setup 响应消息，表明登录成功。该消息包含唯一的会话标识符，客户端可以用它来跟踪会话状态。
7. 客户端发送其他消息来访问文件共享、命名管道、打印机等；每条消息都带有会话标识符作为引用，服务器据此验证客户端的身份验证状态。

现在你可能开始体会到 SMB 有多复杂，也能理解为什么既没有标准的 Go 包，也没有第三方 Go 包实现 SMB 规范。我们不打算面面俱到地讨论所创建的库的每个细节，而是只关注其中的几个结构、消息或独特之处，它们可以帮助你实现自己的、定义明确的网络协议。本章不会给出大量的代码清单，只讨论其中的精华部分，避免信息过载。

你可以参考以下相关规范，但不必逐一阅读。通过谷歌搜索就能找到它们的最新修订版。

**MS-SMB2**：我们尽力遵循的 SMB2 规范。这是最主要的规范，其中封装了用于执行身份验证的通用安全服务应用程序接口（Generic Security Service Application Programming Interface，GSS-API）结构。

**MS-SPNG 和 RFC 4178**：GSS-API 规范，MS-NLMP 数据就封装在其中，该结构采用 ASN.1 编码。

**MS-NLMP**：用于理解 NTLMSSP 身份验证令牌结构和质询-响应格式的规范，包含计算 NTLM 哈希和身份验证响应令牌等内容的公式和具体细节。与外层的 GSS-API 容器不同，NTLMSSP 数据不采用 ASN.1 编码。

**ASN.1**：使用 ASN.1 格式编码数据的规范。

在讨论包中有趣的代码片段之前，你应该先了解为实现可用的 SMB 通信需要克服的一些挑战。

### 对结构体字段使用混合编码

前面提到过，SMB 规范要求消息中的大部分数据采用按位置排列的二进制编码，字节序为小端，字段有定长也有变长。但有些字段需要使用 ASN.1 编码，它用显式标记的标识符来表示字段的索引、类型和长度。问题在于，这些要编码的 ASN.1 子字段很多是可选的，在消息字段中也没有固定的位置或顺序。下面的例子能帮你看清这个难点。

清单 6-1 是一个假想的 `Message` 结构体，它就带有这些难点。

```go
type Foo struct {
	X int
	Y []byte
}

type Message struct {
	A int  // Binary, positional encoding
	B Foo  // ASN.1 encoding as required by spec
	C bool // Binary, positional encoding
}
```

*清单 6-1：一个需要对不同字段使用不同编码的假想结构体*

问题的关键在于，`Message` 结构体中的所有类型没法用同一种编码方案来编码：`Foo` 类型的 `B` 要求使用 ASN.1 编码，其他字段却不是。

#### 编写自定义的序列化和反序列化接口

<!-- 待译：PDF 第 164 页，"Recall from previous chapters…" 起的两段，引出清单 6-2 -->

```go
type BinaryMarshallable interface { ❶
	MarshalBinary(*Metadata) ([]byte, error) ❷
	UnmarshalBinary([]byte, *Metadata) error ❸
}
```

*清单 6-2：要求实现自定义序列化和反序列化方法的接口定义*

<!-- 待译：PDF 第 164 页，清单 6-2 之后的一段（❶❷❸ 的说明） -->

#### 封装接口

<!-- 待译：PDF 第 164 页，"Any type that implements the BinaryMarshallable interface…" 一段，引出清单 6-3 -->

```go
func marshal(v interface{}, meta *Metadata) ([]byte, error) {
	--snip--
	bm, ok := v.(BinaryMarshallable) ❶
	if ok {
		// Custom marshallable interface found.
		buf, err := bm.MarshalBinary(meta) ❷
		if err != nil {
			return nil, err
		}
		return buf, nil
	}
	--snip--
}

--snip--

func unmarshal(buf []byte, v interface{}, meta *Metadata) (interface{}, error) {
	--snip--
	bm, ok := v.(BinaryMarshallable) ❸
	if ok {
		// Custom marshallable interface found.
		if err := bm.UnmarshalBinary(buf, meta) ❹; err != nil {
			return nil, err
		}
		return bm, nil
	}
	--snip--
}
```

*清单 6-3：使用类型断言执行自定义的数据序列化和反序列化（[/ch-6/smb/smb/encoder/encoder.go](https://github.com/blackhat-go/bhg/blob/master/ch-6/smb/smb/encoder/encoder.go)）*

<!-- 待译：PDF 第 165 页，"Listing 6-3 details only a subsection…" 一段（❶–❹ 的说明） -->

#### 强制使用 ASN.1 编码

<!-- 待译：PDF 第 165 页，"Forcing ASN.1 Encoding" 下的一段，引出清单 6-4 -->

```go
func (f *Foo) MarshalBinary(meta *encoder.Metadata) ([]byte, error) {
	buf, err := asn1.Marshal(*f) ❶
	if err != nil {
		return nil, err
	}
	return buf, nil
}

func (f *Foo) UnmarshalBinary(buf []byte, meta *encoder.Metadata) error {
	data := Foo{}
	if _, err := asn1.Unmarshal(buf, &data) ❷; err != nil {
		return err
	}
	*f = data
	return nil
}
```

*清单 6-4：为 ASN.1 编码实现 `BinaryMarshallable` 接口*

<!-- 待译：PDF 第 165–166 页，清单 6-4 之后到 "Understanding Metadata and Referential Fields" 之前的段落 -->
