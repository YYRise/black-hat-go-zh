# 第11章：实现和攻击密码学

## 摘要

没有密码学的安全讨论是不完整的。组织采用密码学实践，可以帮助保护信息和系统的完整性、机密性和真实性。作为工具开发人员，你可能需要实现加密功能，可能用于 SSL/TLS 通信、相互认证、对称密钥加密或密码哈希。但是，开发人员往往以不安全的方式实现加密功能，这意味着有攻击意识的人可以利用这些弱点，破坏敏感而有价值的数据，例如社保号或信用卡号。

本章演示 Go 中密码学的各种实现，并讨论可以利用的常见弱点。虽然我们会介绍不同的加密函数和代码块，但并不打算探讨密码算法的细微差别或其数学基础。坦率地说，这远远超出了我们对密码学的兴趣（和知识）。如前所述，在未经所有者明确许可的情况下，不要对任何资源或资产尝试本章的任何内容。我们讨论这些内容是出于学习目的，而不是为了协助非法活动。

## 复习密码学的基本概念

在探讨 Go 中的密码学之前，先来回顾几个基本概念。我们尽量讲得简短，免得你昏昏欲睡。

首先，加密（以维护机密性为目的）只是密码学的任务之一。一般来说，加密（encryption）是一个双向函数，你可以用它扰乱数据，之后再还原，取回最初的输入。加密数据的过程使数据在被解密之前毫无意义。

加密和解密都需要把数据和配套的密钥传给加密函数。函数输出的是加密后的数据（称为密文），或原始的可读数据（称为明文）。有多种算法可以做到这一点。对称（symmetric）算法在加密和解密时使用同一个密钥，而非对称（asymmetric）算法在加密和解密时使用不同的密钥。你可能会用加密来保护传输中的数据，或存储敏感信息（例如信用卡号）以便日后解密，这可能是为了方便将来的购买，或用于欺诈监控。

另一方面，哈希（hashing）是一个单向过程，用来对数据做数学上的扰乱。你可以把敏感信息传给哈希函数，得到固定长度的输出。使用强算法（例如 SHA-2 系列算法）时，不同输入产生相同输出的概率极低，也就是发生碰撞的可能性很小。由于哈希不可逆，它常用来代替在数据库中存储明文密码，也用于执行完整性校验，以判断数据是否被更改过。如果需要让两个相同输入的输出变得模糊或随机，可以使用盐（salt）。盐是一个随机值，在哈希过程中用来区分两个相同的输入。盐常用于密码存储，因为它使碰巧使用相同密码的多个用户仍然得到不同的哈希值。

密码学还提供了对消息进行认证的方法。消息认证码（message authentication code，MAC）是由一种特殊的单向加密函数产生的输出。这个函数使用数据本身、一个密钥和一个初始化向量，并生成一个不太可能发生碰撞的输出。消息的发送者执行该函数生成 MAC，然后把 MAC 作为消息的一部分一起发送。接收方在本地计算 MAC，并与收到的 MAC 比较。两者匹配，说明发送方拥有正确的密钥（即发送方是真实的），并且消息没有被更改（即保持了完整性）。

好了！现在你对密码学的了解，应该足以理解本章的内容了。必要时，我们会讨论与具体主题相关的更多细节。先来看看 Go 的标准加密库。

## 了解标准加密库

在 Go 中实现加密的妙处在于，你可能用到的大多数加密功能都来自标准库。其他语言通常依赖 OpenSSL 或其他第三方库，而 Go 的加密功能是官方仓库的一部分。这使得加密的实现相对简单，因为不必安装会污染开发环境的笨重依赖项。官方有两个独立的仓库。

自成一体的 `crypto` 包含有多个子包，用于最常见的加密任务和算法。例如，可以用 `aes`、`des` 和 `rc4` 子包实现对称密钥算法；用 `dsa` 和 `rsa` 子包实现非对称加密；用 `md5`、`sha1`、`sha256` 和 `sha512` 子包实现哈希。这并不是完整的列表，另外还有用于其他加密功能的子包。

除了标准的 `crypto` 包，Go 还有一个官方的扩展包，包含各种补充的加密功能：`golang.org/x/crypto`。其中的功能包括更多的哈希算法、加密算法和实用工具。例如，该包中有用于 bcrypt 哈希的 `bcrypt` 子包（哈希密码和敏感数据的一种更好、更安全的替代方案）、用于生成合法证书的 `acme/autocert`，以及方便通过 SSH 协议通信的 SSH 子包。

内置的 `crypto` 包和补充的 `golang.org/x/crypto` 包之间唯一真正的区别是，`crypto` 包遵循更严格的兼容性要求。另外，要使用 `golang.org/x/crypto` 中的任何子包，需要先输入以下命令安装：

```bash
$ go get -u golang.org/x/crypto/bcrypt
```

Go 官方 `crypto` 包中所有功能和子包的完整列表，请参阅官方文档 `https://golang.org/pkg/crypto/` 和 `https://godoc.org/golang.org/x/crypto/`。

接下来的几节将深入探讨各种加密实现。你将看到如何用 Go 的加密功能做一些不太光彩的事情，例如破解密码哈希、使用静态密钥解密敏感数据，以及暴力破解弱加密算法。你还将用这些功能创建工具，使用 TLS 保护传输中的通信、检查数据的完整性和真实性，并执行相互认证。

## 探索哈希

如前所述，哈希是一种单向函数，根据变长输入生成固定长度、概率上唯一的输出。你无法反推哈希值来取回原始输入。哈希通常用来存储那些以后不再需要原始明文的信息，或用来跟踪数据的完整性。例如，存储明文密码是糟糕的做法，而且通常没有必要；你应该存储哈希（最好加盐，以确保重复值之间的随机性）。

我们用两个例子来演示 Go 中的哈希。第一个例子尝试通过离线字典攻击来破解给定的 MD5 或 SHA-512 哈希（译注：原文如此，下面的示例实际针对的是 SHA-256）。第二个例子演示 bcrypt 的实现。如前所述，bcrypt 是一种更安全的算法，用于哈希密码等敏感数据。该算法还有降低自身速度的特性，这使得破解密码更加困难。

### 破解 MD5 或 SHA-256 哈希

清单 11-1 是哈希破解代码。（本书中以 `/` 为根的所有代码清单，都在 GitHub 仓库 `https://github.com/blackhat-go/bhg/` 中。）由于哈希不能直接反推，代码会尝试猜测哈希的明文：先为常见单词（取自单词列表）生成哈希，再把生成的哈希值与手头的哈希比较。如果两个哈希匹配，就很可能猜到了明文。

```go
var md5hash = "77f62e3524cd583d698d51fa24fdff4f" ❶
var sha256hash = "95a5e1547df73abdd4781b6c9e55f3377c15d08884b11738c2727dbd887d4ced"

func main() {
	f, err := os.Open("wordlist.txt") ❷
	if err != nil {
		log.Fatalln(err)
	}
	defer f.Close()

	scanner := bufio.NewScanner(f) ❸
	for scanner.Scan() {
		password := scanner.Text()

		hash := fmt.Sprintf("%x", md5.Sum([]byte(password))) ❹
		if hash == md5hash { ❺
			fmt.Printf("[+] Password found (MD5): %s\n", password)
		}

		hash = fmt.Sprintf("%x", sha256.Sum256([]byte(password))) ❻
		if hash == sha256hash { ❼
			fmt.Printf("[+] Password found (SHA-256): %s\n", password)
		}
	}

	if err := scanner.Err(); err != nil {
		log.Fatalln(err)
	}
}
```

*清单 11-1：破解 MD5 和 SHA-256 哈希（[/ch-11/hashes/main.go](https://github.com/blackhat-go/bhg/blob/master/ch-11/hashes/main.go)）*

首先定义两个保存目标哈希值的变量 ❶：一个是 MD5 哈希，另一个是 SHA-256 哈希。假设你在后渗透阶段获得了这两个哈希，现在要确定生成它们的输入（明文密码），也就是经过哈希算法运算后得到它们的那个输入。通常可以通过检查哈希值本身的长度来判断所用的算法。找到与目标匹配的哈希后，你就知道找到了正确的输入。

要尝试的输入列表保存在你之前创建的字典文件中。另外，在谷歌上搜索也能找到常用密码的字典文件。要检查 MD5 哈希，先打开字典文件 ❷，然后在文件描述符上创建 `bufio.Scanner` ❸，逐行读取。每行是一个要检查的密码。把当前密码传给 `md5.Sum(input []byte)` 函数 ❹。该函数生成原始字节形式的 MD5 哈希值，因此用 `fmt.Sprintf()` 函数和格式字符串 `%x` 将其转换为十六进制字符串。毕竟，`md5hash` 变量保存的是目标哈希的十六进制字符串。转换后的值才能与目标哈希值比较 ❺。如果两个哈希匹配，程序会向 stdout 输出一条成功消息。

计算和比较 SHA-256 哈希的过程与此类似，实现与 MD5 的代码非常相似。唯一真正的区别是，`sha256` 包中有用于计算各种 SHA 哈希长度的附加函数。这里不调用 `sha256.Sum()`（这个函数并不存在），而是调用 `sha256.Sum256(input []byte)` ❻，强制使用 SHA-256 算法计算哈希。与 MD5 的例子一样，将原始字节转换为十六进制字符串，再比较 SHA-256 哈希，看是否匹配 ❼。

### 实现 bcrypt

下一个示例展示如何使用 bcrypt 加密和验证密码。与 SHA 和 MD5 不同，bcrypt 是专为密码哈希设计的，对应用设计者来说，它比 SHA 或 MD5 系列更好。bcrypt 默认包含盐，还有一个成本因子，使算法的运行更加耗费资源。该成本因子控制内部加密函数的迭代次数，从而增加破解密码哈希所需的时间和精力。尽管仍然可以使用字典或暴力攻击来破解密码，但（时间上的）成本会显著增加，从而打消在时间敏感的后渗透阶段进行破解的念头。随着时间推移，还可以提高成本来应对计算能力的提升。这使它能够适应未来的破解攻击。

清单 11-2 创建了一个 bcrypt 哈希，然后验证明文密码是否与给定的 bcrypt 哈希匹配。

```go
import (
	"log"
	"os"

	"golang.org/x/crypto/bcrypt" ❶
)

var storedHash = "$2a$10$Zs3ZwsjV/nF.KuvSUE.5WuwtDrK6UVXcBpQrH84V8q3Opg1yNdWLu" ❷

func main() {
	var password string
	if len(os.Args) != 2 {
		log.Fatalln("Usage: bcrypt password")
	}
	password = os.Args[1]

	hash, err := bcrypt.GenerateFromPassword( ❸
		[]byte(password),
		bcrypt.DefaultCost,
	)
	if err != nil {
		log.Fatalln(err)
	}
	log.Printf("hash = %s\n", hash)

	err = bcrypt.CompareHashAndPassword([]byte(storedHash), []byte(password)) ❹
	if err != nil {
		log.Println("[!] Authentication failed")
		return
	}
	log.Println("[+] Authentication successful")
}
```

*清单 11-2：比较 bcrypt 哈希（[/ch-11/bcrypt/main.go](https://github.com/blackhat-go/bhg/blob/master/ch-11/bcrypt/main.go)）*

本书的大多数代码示例都省略了包的导入。在这个示例中我们把它们列了出来，是为了明确表示这里使用的是补充的 Go 包 `golang.org/x/crypto/bcrypt` ❶，因为 Go 的内置 crypto 包中没有 bcrypt 功能。然后初始化变量 `storedHash` ❷，它保存一个预先计算好的、经过编码的 bcrypt 哈希。这是一个刻意构造的例子；我们没有把示例代码连接到数据库去取值，而是出于演示目的硬编码了一个值。例如，这个变量可以代表你在数据库某一行中发现的值，该行存储着某个前端 Web 应用的用户认证信息。

接下来，你要根据明文密码生成一个 bcrypt 编码的哈希。`main()` 函数从命令行参数读取密码，然后调用两个不同的 bcrypt 函数。第一个函数 `bcrypt.GenerateFromPassword()` ❸ 接受两个参数：一个表示明文密码的字节切片，以及一个成本值。在这个例子中，我们传入常量 `bcrypt.DefaultCost`，使用包的默认成本，在撰写本文时该值为 10。函数返回编码后的哈希值，以及产生的任何错误。

你调用的第二个 bcrypt 函数是 `bcrypt.CompareHashAndPassword()` ❹，它在幕后替你完成哈希比较。它接受 bcrypt 编码的哈希和明文密码（均为字节切片）。该函数解析编码的哈希，以确定成本和盐，然后用这些值和明文密码生成一个 bcrypt 哈希。如果生成的哈希与从编码后的 `storedHash` 值中提取的哈希匹配，就说明提供的密码与创建 `storedHash` 时使用的密码一致。

这与你对 SHA 和 MD5 进行密码破解时使用的方法相同：让给定的密码通过哈希函数，再把结果与存储的哈希比较。这里与 SHA 和 MD5 不同，我们没有显式比较生成的哈希，而是检查 `bcrypt.CompareHashAndPassword()` 是否返回错误。如果有错误，就说明计算出的哈希不匹配，因此用来计算它们的密码也不匹配。

下面是两次示例运行。第一次是不正确密码的输出：

```bash
$ go run main.go someWrongPassword
2020/08/25 08:44:01 hash = $2a$10$YSSanGl8ye/NC7GDyLBLUO5gE/ng51l9TnaB1zTChWq5g9i09v0AC
2020/08/25 08:44:01 [!] Authentication failed
```

第二次是正确密码的输出：

```bash
$ go run main.go someC0mpl3xP@ssw0rd
2020/08/25 08:39:29 hash = $2a$10$XfeUk.wKeEePNAfjQ1juXe8RaM/9EC1XZmqaJ8MoJB29hZRyuNxz.
2020/08/25 08:39:29 [+] Authentication successful
```

观察细致的读者可能会注意到，认证成功时显示的哈希值与你硬编码在 `storedHash` 变量中的值并不一致。请回想一下，代码调用的是两个独立的函数。`GenerateFromPassword()` 函数使用随机盐生成编码的哈希，盐不同，相同的密码会产生不同的哈希，因此两者不同。`CompareHashAndPassword()` 函数使用与存储的哈希相同的盐和成本来执行哈希算法，所以得到的哈希与 `storedHash` 变量中的哈希相同。

## 认证消息

现在把重点转向消息认证。交换消息时，你需要同时验证数据的完整性和远程服务的真实性，确保数据真实且未被篡改。消息在传输过程中是否被未经授权的来源更改过？消息是由授权的发送方发出的，还是被其他实体伪造的？

可以使用 Go 的 `crypto/hmac` 包解决这些问题，该包实现了带密钥的哈希消息认证码（Keyed-Hash Message Authentication Code，HMAC）标准。HMAC 是一种加密算法，可以用来检查消息是否被篡改，并验证来源的身份。它使用哈希函数，并使用一个共享的密钥，只有被授权生成有效消息或数据的各方才应拥有该密钥。没有这个共享密钥的攻击者，无法合理地伪造出有效的 HMAC 值。

在某些编程语言中实现 HMAC 可能有些棘手。例如，有些语言会强制你逐字节手动比较收到的哈希值和计算出的哈希值。如果逐字节比较过早中止，开发人员可能会在这个过程中无意引入时序差异；攻击者可以通过测量消息处理时间来推断出预期的 HMAC。此外，开发人员有时会认为 HMAC（以消息和密钥为输入）与“把密钥拼在消息前面再取哈希”是一回事。然而，HMAC 的内部机制与单纯的哈希函数不同。如果不明确使用 HMAC，开发人员就会让应用暴露在长度扩展攻击之下，攻击者可以借此伪造消息和有效的 MAC。

对我们 Gopher 来说幸运的是，`crypto/hmac` 包使得以安全的方式实现 HMAC 功能相当容易。来看一个实现。注意，下面的程序比典型的用例简单得多，典型用例可能涉及某种形式的网络通信和消息传递。在大多数情况下，你会针对 HTTP 请求参数或其他通过网络传输的消息来计算 HMAC。在清单 11-3 所示的示例中，我们省略了客户端与服务器之间的通信，只关注 HMAC 功能。

```go
var key = []byte("some random key") ❶

func checkMAC(message, recvMAC []byte) bool { ❷
	mac := hmac.New(sha256.New, key) ❸
	mac.Write(message)
	calcMAC := mac.Sum(nil)

	return hmac.Equal(calcMAC, recvMAC) ❹
}

func main() {
	// In real implementations, we’d read the message and HMAC value from network source
	message := []byte("The red eagle flies at 10:00") ❺
	mac, _ := hex.DecodeString("69d2c7b6fbbfcaeb72a3172f4662601d1f16acfb46339639ac8c10c8da64631d") ❻
	if checkMAC(message, mac) { ❼
		fmt.Println("EQUAL")
	} else {
		fmt.Println("NOT EQUAL")
	}
}
```

*清单 11-3：使用 HMAC 进行消息认证（[/ch-11/hmac/main.go](https://github.com/blackhat-go/bhg/blob/master/ch-11/hmac/main.go)）*

程序首先定义用于 HMAC 加密函数的密钥 ❶。这里我们硬编码了这个值，但在实际实现中，该密钥应受到充分保护，并且是随机的。它还会在端点之间共享，也就是说，消息的发送方和接收方使用同一个密钥。由于这里没有实现完整的客户端-服务器功能，我们把这个变量当作已经被充分共享来使用。

接下来，定义 `checkMAC()` 函数 ❷，它接受消息和收到的 HMAC 作为参数。消息接收者会调用这个函数，检查收到的 MAC 值是否与本地计算的值匹配。首先调用 `hmac.New()` ❸，向它传入 `sha256.New`（一个返回 `hash.Hash` 实例的函数）和共享密钥。在这个例子中，`hmac.New()` 函数使用 SHA-256 算法和你的密钥初始化 HMAC，并把结果赋给名为 `mac` 的变量。然后就可以用这个变量计算 HMAC 哈希值，就像前面的哈希示例中那样。这里分别调用 `mac.Write(message)` 和 `mac.Sum(nil)`。结果就是本地计算出的 HMAC，存储在名为 `calcMAC` 的变量中。

下一步是判断本地计算的 HMAC 值是否等于收到的 HMAC 值。为了以安全的方式做到这一点，调用 `hmac.Equal(calcMAC, recvMAC)` ❹。许多开发人员倾向于调用 `bytes.Compare(calcMAC, recvMAC)` 来比较字节切片。问题在于，`bytes.Compare()` 执行的是字典序比较，会遍历并比较给定切片的每个元素，直到发现差异或到达切片末尾。完成比较所需的时间，会随 `bytes.Compare()` 是在第一个元素、最后一个元素还是两者之间的某处遇到差异而变化。攻击者可以测量这种时间差异，推断出预期的 HMAC 值，并伪造一个会被合法处理的请求。`hmac.Equal()` 函数通过让比较耗时几乎恒定的方式比较切片，解决了这个问题。函数在哪里发现差异都无所谓，因为处理时间的变化微不足道，不会产生明显或可察觉的规律。

`main()` 函数模拟从客户端接收消息的过程。如果真的是在接收消息，你需要从传输的数据中读取并解析出 HMAC 和消息的值。由于这里只是模拟，我们改为硬编码收到的消息 ❺ 和收到的 HMAC ❻，并对 HMAC 的十六进制字符串解码，使其表示为 `[]byte`。然后用 `if` 语句调用 `checkMAC()` 函数 ❼，把收到的消息和 HMAC 传给它。如前所述，`checkMAC()` 函数使用收到的消息和共享密钥计算 HMAC，并返回一个 `bool` 值，表示收到的 HMAC 与计算出的 HMAC 是否匹配。

尽管 HMAC 确实同时提供了真实性和完整性保证，但它不能确保机密性。你无法确定消息本身是否没有被未经授权的资源看到。下一节通过探索和实现各种类型的加密来解决这个问题。

## 加密数据

加密可能是最广为人知的密码学概念。毕竟，隐私和数据保护因为备受瞩目的数据泄露事件而得到大量新闻报道，而这些泄露往往源于组织以未加密的形式存储用户密码和其他敏感数据。即使没有媒体关注，加密也应该引起黑帽和开发人员的兴趣。毕竟，了解基本过程和实现，可能就是一次获利丰厚的数据泄露与一次令人沮丧、中断攻击杀伤链的受阻之间的区别。下一节介绍各种形式的加密，包括每种加密的有用应用和使用场景。

### 对称密钥加密

加密之旅将从可以说是最直接的形式——对称密钥加密开始。在这种形式中，加密和解密函数使用同一个密钥。Go 使对称密码学变得相当简单，因为它的默认包或扩展包支持大多数常用算法。

为简洁起见，我们把对称密钥加密的讨论限定在一个实用的示例上。假设你已经攻破了一个组织。你完成了必要的权限提升、横向移动和网络侦察，获得了一台电子商务 Web 服务器和后端数据库的访问权限。数据库中有金融交易，但这些交易中使用的信用卡号显然是加密的。你检查 Web 服务器上的应用源代码，确定该组织使用的是高级加密标准（Advanced Encryption Standard，AES）加密算法。AES 支持多种工作模式，每种模式在注意事项和实现细节上略有不同。这些模式不可互换，解密所用的模式必须与加密所用的模式完全相同。

在这个场景中，假设你已确定应用以密码块链接（Cipher Block Chaining，CBC）模式使用 AES。那么，我们来编写一个解密这些信用卡号的函数（清单 11-4）。假设对称密钥已在应用中硬编码，或在配置文件中静态设置。在阅读本示例时，请记住，对于其他算法或密码，你需要调整这个实现，但这是一个很好的起点。

```go
func unpad(buf []byte) []byte { ❶
	// Assume valid length and padding. Should add checks
	padding := int(buf[len(buf)-1])
	return buf[:len(buf)-padding]
}

func decrypt(ciphertext, key []byte) ([]byte, error) { ❷
	var (
		plaintext []byte
		iv        []byte
		block     cipher.Block
		mode      cipher.BlockMode
		err       error
	)

	if len(ciphertext) < aes.BlockSize { ❸
		return nil, errors.New("Invalid ciphertext length: too short")
	}

	if len(ciphertext)%aes.BlockSize != 0 { ❹
		return nil, errors.New("Invalid ciphertext length: not a multiple of blocksize")
	}

	iv = ciphertext[:aes.BlockSize] ❺
	ciphertext = ciphertext[aes.BlockSize:]

	if block, err = aes.NewCipher(key); err != nil { ❻
		return nil, err
	}

	mode = cipher.NewCBCDecrypter(block, iv) ❼
	plaintext = make([]byte, len(ciphertext))
	mode.CryptBlocks(plaintext, ciphertext) ❽
	plaintext = unpad(plaintext) ❾

	return plaintext, nil
}
```

*清单 11-4：AES 填充和解密（[/ch-11/aes/main.go](https://github.com/blackhat-go/bhg/blob/master/ch-11/aes/main.go)）*

代码定义了两个函数：`unpad()` 和 `decrypt()`。`unpad()` 函数 ❶ 是我们拼凑出来的一个实用函数，用于在解密后删除填充数据。这是必要的步骤，但超出了本次讨论的范围。更多信息请查阅公钥密码学标准（Public Key Cryptography Standards，PKCS）#7 填充。它与 AES 相关，因为它用于确保数据具有正确的块对齐。对于这个示例，只需知道稍后需要用这个函数来清理数据。该函数本身假设了一些事实，而在真实场景中你会希望明确验证它们。具体来说，你需要确认填充字节的值是否有效、切片偏移量是否有效，以及结果的长度是否合适。

最有趣的逻辑在 `decrypt()` 函数 ❷ 中，它接受两个字节切片：需要解密的密文，以及用于解密的对称密钥。该函数先执行一些验证，确认密文长度至少与块大小相等 ❸。这是必要的步骤，因为 CBC 模式加密使用初始化向量（initialization vector，IV）来引入随机性。这个 IV 就像密码哈希中的盐一样，不需要保密。IV 与单个 AES 块的长度相同，在加密时被加到密文前面。如果密文长度小于预期的块大小，说明密文有问题，或缺少 IV。还要检查密文长度是否为 AES 块大小的倍数 ❹。否则，解密会失败得很彻底，因为 CBC 模式要求密文长度是块大小的倍数。

完成验证检查后，就可以着手解密密文了。如前所述，IV 加在密文前面，所以首先要做的是从密文中提取 IV ❺。使用 `aes.BlockSize` 常量取出 IV，然后通过 `ciphertext = ciphertext[aes.BlockSize:]` 把 `ciphertext` 变量重新定义为密文的其余部分。现在，加密数据已与 IV 分开了。

接下来调用 `aes.NewCipher()`，向它传入对称密钥 ❻。这会初始化 AES 分组密码，并将其赋给名为 `block` 的变量。然后调用 `cipher.NewCBCDecrypter(block, iv)` ❼，指示 AES 密码以 CBC 模式运行，并将结果赋给名为 `mode` 的变量。（`crypto/cipher` 包中还有用于其他 AES 模式的初始化函数，但这里只使用 CBC 解密。）接着调用 `mode.CryptBlocks(plaintext, ciphertext)` ❽ 解密 `ciphertext` 的内容，并将结果存入 `plaintext` 字节切片。最后调用 `unpad()` 实用函数 ❾ 删除 PKCS #7 填充，并返回结果。如果一切顺利，这应该就是信用卡号的明文值。

运行该程序的示例会产生预期的结果：

```bash
$ go run main.go
key        = aca2d6b47cb5c04beafc3e483b296b20d07c32db16029a52808fde98786646c8
ciphertext = 7ff4a8272d6b60f1e7cfc5d8f5bcd047395e31e5fc83d062716082010f637c8f21150eabace62
--snip--
plaintext  = 4321123456789090
```

注意，我们没有在这段示例代码中定义 `main()` 函数。为什么没有呢？因为在陌生环境中解密数据会有各种潜在的细微差别和变化。例如，密文和密钥值是编码过的，还是原始二进制？如果是编码过的，是十六进制字符串还是 Base64？数据可以在本地访问，还是需要从数据源中提取，或者需要与硬件安全模块交互？关键在于，解密很少是复制粘贴就能完成的工作，通常需要对算法、模式、数据库交互和数据编码有一定程度的了解。因此，我们选择把你引向答案，同时期待你在时机成熟时，不可避免地自己把它弄明白。

只要对对称密钥加密有一点了解，就能让你的渗透测试成功率高很多。例如，根据我们窃取客户端源代码仓库的经验，我们发现人们经常使用 AES 加密算法，模式要么是 CBC，要么是电子密码本（Electronic Codebook，ECB）。ECB 模式有一些固有的弱点，而 CBC 如果实现不正确，也好不到哪里去。密码学可能很难理解，所以开发人员常常以为所有加密算法和模式的效果都一样，对其中的细微之处一无所知。尽管我们不认为自己是密码学家，但我们所了解的，已经足以在 Go 中安全地实现加密，并利用别人有缺陷的实现。

尽管对称密钥加密比非对称加密快，但它存在固有的密钥管理难题。毕竟，要使用它，你必须把同一个密钥分发给所有对数据执行加密或解密功能的系统或应用。你必须安全地分发密钥，往往还要遵循严格的流程和审计要求。此外，仅依赖对称密钥加密，会使任意客户端无法（例如）与其他节点建立加密通信。没有好的办法来协商密钥，许多常见的算法和模式也没有认证或完整性保证。（见下方注 1。）这意味着，任何获得密钥的人，无论是被授权的还是恶意的，都可以继续使用它。

这就是非对称密码学的用武之地。

> **注 1**：某些工作模式，例如伽罗瓦/计数器模式（Galois/Counter Mode，GCM），提供完整性保证。

### 非对称密码学

对称密钥加密的许多问题，都可以通过非对称（或公钥）密码学解决，它使用两个独立但在数学上相关的密钥：一个公开，另一个保密。用私钥加密的数据只能用公钥解密，用公钥加密的数据只能用私钥解密。如果私钥得到妥善保护并保持私密，那么用公钥加密的数据就仍然是机密的，因为解密它需要严加保管的私钥。不仅如此，你还可以用私钥来认证用户。例如，用户可以用私钥对消息签名，公众则可以用公钥解开这个签名。

于是，你可能会问：“有什么代价呢？如果公钥密码学提供了所有这些保证，我们为什么还要有对称密钥密码学？”问得好！公钥加密的问题在于速度，它比对称加密慢得多。为了两全其美（并避开最坏的情况），你经常会发现组织采用混合方式：初始通信的协商使用非对称加密，建立一条加密通道，通过它创建并交换一个对称密钥（通常称为会话密钥，session key）。由于会话密钥相当小，用公钥加密来完成这个过程几乎不需要什么开销。然后，客户端和服务器都有一份会话密钥的副本，用它来加快后续的通信。

来看公钥密码学的几个常见用例，具体来说，是加密、签名验证和相互认证。

#### 加密和签名验证

在第一个示例中，你将使用公钥密码学对消息进行加密和解密。你还将创建逻辑来对消息签名，并验证该签名。为简单起见，这些逻辑都放在一个 `main()` 函数中。这旨在向你展示核心功能和逻辑，以便你自己去实现。在真实场景中，这个过程会稍微复杂一些，因为你很可能有两个远程节点相互通信。这些节点必须交换公钥。幸运的是，这个交换过程不需要与交换对称密钥相同的安全保证。回想一下，任何用公钥加密的数据，只能由与之相关的私钥解密。所以，即使你发动中间人攻击来拦截公钥交换和后续通信，也无法解密用同一个公钥加密的任何数据。只有私钥才能解密。

来看清单 11-5 所示的实现。在查看示例的过程中，我们会详细说明其中的逻辑和加密功能。

```go
func main() {
	var (
		err                                              error
		privateKey                                       *rsa.PrivateKey
		publicKey                                        *rsa.PublicKey
		message, plaintext, ciphertext, signature, label []byte
	)

	if privateKey, err = rsa.GenerateKey(rand.Reader, 2048); err != nil { ❶
		log.Fatalln(err)
	}
	publicKey = &privateKey.PublicKey ❷

	label = []byte("")
	message = []byte("Some super secret message, maybe a session key even")
	ciphertext, err = rsa.EncryptOAEP(sha256.New(), rand.Reader, publicKey, message, label) ❸
	if err != nil {
		log.Fatalln(err)
	}
	fmt.Printf("Ciphertext: %x\n", ciphertext)

	plaintext, err = rsa.DecryptOAEP(sha256.New(), rand.Reader, privateKey, ciphertext, label) ❹
	if err != nil {
		log.Fatalln(err)
	}
	fmt.Printf("Plaintext: %s\n", plaintext)

	h := sha256.New()
	h.Write(message)
	signature, err = rsa.SignPSS(rand.Reader, privateKey, crypto.SHA256, h.Sum(nil), nil) ❺
	if err != nil {
		log.Fatalln(err)
	}
	fmt.Printf("Signature: %x\n", signature)

	err = rsa.VerifyPSS(publicKey, crypto.SHA256, h.Sum(nil), signature, nil) ❻
	if err != nil {
		log.Fatalln(err)
	}
	fmt.Println("Signature verified")
}
```

*清单 11-5：非对称（公钥）加密（[/ch-11/public-key/main.go](https://github.com/blackhat-go/bhg/blob/master/ch-11/public-key/main.go)）*

该程序演示了两个独立但相关的公钥加密功能：加密/解密和消息签名。首先通过调用 `rsa.GenerateKey()` 函数生成一个公钥/私钥对 ❶。你向该函数传入一个随机 reader 和密钥长度作为输入参数。假设随机 reader 和密钥长度足以生成密钥，结果就是一个 `*rsa.PrivateKey` 实例，其中有一个字段的值是公钥。现在你有了一个可用的密钥对。为了方便，把公钥赋给它自己的变量 ❷。

该程序每次运行都会生成这个密钥对。在大多数情况下（例如 SSH 通信），你只会生成一次密钥对，然后把密钥保存到磁盘上。私钥会被妥善保管，公钥则分发给各个端点。这里我们跳过密钥的分发、保护和管理，只关注加密功能。

创建好密钥后，就可以开始用它们加密了。调用函数 `rsa.EncryptOAEP()` ❸，它接受一个哈希函数、一个用于填充和随机性的 reader、你的公钥、要加密的消息，以及一个可选的标签。该函数返回错误（如果输入导致算法失败）和密文。然后，你可以把相同的哈希函数、一个 reader、私钥、密文和标签传给函数 `rsa.DecryptOAEP()` ❹。该函数使用私钥解密密文，并返回明文结果。

注意，这里是用公钥加密消息。这确保只有私钥的持有者才有能力解密数据。接下来，调用 `rsa.SignPSS()` ❺ 创建数字签名。你再次向它传入一个随机 reader、私钥、所用的哈希函数、消息的哈希值，以及一个表示其他选项的 `nil` 值。该函数返回错误和得到的签名值。就像人的 DNA 或指纹一样，这个签名可以唯一地标识签名者的身份（即私钥）。任何持有公钥的人都可以验证签名，不仅能确定签名的真实性，还能验证消息的完整性。要验证签名，把公钥、哈希函数、哈希值、签名和其他选项传给 `rsa.VerifyPSS()` ❻。注意，这里传给该函数的是公钥，而不是私钥。想要验证签名的端点无法访问私钥，如果输入了错误的密钥值，验证也不会成功。签名有效时，`rsa.VerifyPSS()` 函数返回 `nil`，无效时返回错误。

下面是该程序的一次示例运行。它的表现符合预期：用公钥加密消息，用私钥解密，并验证签名：

```bash
$ go run main.go
Ciphertext: a9da77a0610bc2e5329bc324361b480ba042e09ef58e4d8eb106c8fc0b5
--snip--
Plaintext: Some super secret message, maybe a session key even
Signature: 68941bf95bbc12edc12be369f3fd0463497a1220d9a6ab741cf9223c6793
--snip--
Signature verified
```

接下来，看看公钥密码学的另一种应用：相互认证。

#### 相互认证

相互认证是客户端和服务器相互认证对方的过程。它们通过公钥密码学来完成：客户端和服务器都生成公钥/私钥对，交换公钥，并使用公钥来验证对方端点的真实性和身份。要完成这一壮举，客户端和服务器都必须做一些前期工作来设置授权，明确定义各自打算用来验证对方的公钥值。这个过程的缺点是管理开销：必须为每个节点创建唯一的密钥对，并确保服务器和客户端节点都有适当的数据，以便正确地进行下去。

首先，你要先搞定创建密钥对这项管理任务。你会把公钥存储为自签名的、PEM 编码的证书。我们用 `openssl` 工具来创建这些文件。在服务器上，输入以下命令来创建服务器的私钥和证书：

```bash
$ openssl req -nodes -x509 -newkey rsa:4096 -keyout serverKey.pem -out serverCrt.pem -days 365
```

`openssl` 命令会提示你输入各种信息，在这个示例中，你可以随意填写。该命令会创建两个文件：`serverKey.pem` 和 `serverCrt.pem`。文件 `serverKey.pem` 包含你的私钥，你应该保护好它。`serverCrt.pem` 文件包含服务器的公钥，你会把它分发给每个连接的客户端。

对于每个连接的客户端，运行与上面类似的命令：

```bash
$ openssl req -nodes -x509 -newkey rsa:4096 -keyout clientKey.pem -out clientCrt.pem -days 365
```

该命令同样生成两个文件：`clientKey.pem` 和 `clientCrt.pem`。与服务器的输出一样，你应该保护好客户端的私钥。证书文件 `clientCrt.pem` 将被传送到服务器，并由你的程序加载。这样就可以配置并将客户端标识为授权端点。你必须为每个其他客户端创建、传送并配置证书，这样服务器才能识别并明确授权它们。

在清单 11-6 中，你将搭建一个 HTTPS 服务器，它要求客户端提供合法的、已授权的证书。

```go
func helloHandler(w http.ResponseWriter, r *http.Request) { ❶
	fmt.Printf("Hello: %s\n", r.TLS.PeerCertificates[0].Subject.CommonName) ❷
	fmt.Fprint(w, "Authentication successful")
}

func main() {
	var (
		err        error
		clientCert []byte
		pool       *x509.CertPool
		tlsConf    *tls.Config
		server     *http.Server
	)

	http.HandleFunc("/hello", helloHandler)

	if clientCert, err = ioutil.ReadFile("../client/clientCrt.pem"); err != nil { ❸
		log.Fatalln(err)
	}
	pool = x509.NewCertPool()
	pool.AppendCertsFromPEM(clientCert) ❹

	tlsConf = &tls.Config{ ❺
		ClientCAs:  pool,
		ClientAuth: tls.RequireAndVerifyClientCert,
	}
	tlsConf.BuildNameToCertificate() ❻

	server = &http.Server{
		Addr:      ":9443",
		TLSConfig: tlsConf, ❼
	}
	log.Fatalln(server.ListenAndServeTLS("serverCrt.pem", "serverKey.pem")) ❽
}
```

*清单 11-6：搭建相互认证服务器（[/ch-11/mutual-auth/cmd/server/main.go](https://github.com/blackhat-go/bhg/blob/master/ch-11/mutual-auth/cmd/server/main.go)）*

在 `main()` 函数之外，程序定义了 `helloHandler()` 函数 ❶。正如我们在第 3 章和第 4 章中讨论过的，处理器函数接受一个 `http.ResponseWriter` 实例和 `http.Request` 本身。这个处理器相当无聊。它记录收到的客户端证书的通用名（common name）❷。通过检查 `http.Request` 的 `TLS` 字段，并深入到证书的 `PeerCertificates` 数据，就可以访问通用名。处理器函数还会向客户端发送一条消息，表明认证成功。

但是，如何定义哪些客户端是被授权的，又如何认证它们呢？这个过程相当轻松。首先从客户端先前创建的 PEM 文件中读取客户端的证书 ❸。由于可能有多个授权的客户端证书，你要创建一个证书池，并调用 `pool.AppendCertsFromPEM(clientCert)` 把客户端证书添加到池中 ❹。对于每个要认证的其他客户端，都执行这一步。

接下来，创建 TLS 配置。显式地把 `ClientCAs` 字段设置为你的证书池，并把 `ClientAuth` 配置为 `tls.RequireAndVerifyClientCert` ❺。该配置定义了授权客户端池，并要求客户端先正确地标识自己，才允许继续。调用 `tlsConf.BuildNameToCertificate()`，使客户端的通用名和主题备用名（subject alternate name，即为其生成证书的域名）正确映射到对应的证书 ❻。然后定义 HTTP 服务器，显式地设置你的自定义配置 ❼，并调用 `server.ListenAndServeTLS()` 启动服务器，把先前创建的服务器证书和私钥文件传给它 ❽。注意，服务器代码中并没有用到客户端的私钥文件。就像我们之前说过的，私钥始终是私密的；服务器仅使用客户端的公钥，就能识别并授权客户端。这正是公钥密码学的精妙之处。

可以使用 `curl` 来验证服务器。如果你生成并提供一个伪造的、未经授权的客户端证书和密钥，会收到一条详细的消息告诉你这一点：

```bash
$ curl -ik -X GET --cert badCrt.pem --key badKey.pem \
  https://server.blackhat-go.local:9443/hello
curl: (35) gnutls_handshake() failed: Certificate is bad
```

在服务器上你也会得到一条更详细的消息，类似这样：

```text
http: TLS handshake error from 127.0.0.1:61682: remote error: tls: unknown certificate authority
```

另一方面，如果你提供有效的证书，以及与服务器池中配置的证书相匹配的密钥，就能在成功认证时享受一小段荣耀时刻：

```bash
$ curl -ik -X GET --cert clientCrt.pem --key clientKey.pem \
  https://server.blackhat-go.local:9443/hello
HTTP/1.1 200 OK
Date: Fri, 09 Oct 2020 16:55:52 GMT
Content-Length: 25
Content-Type: text/plain; charset=utf-8

Authentication successful
```

这条消息告诉你，服务器按预期工作。

现在来看看客户端（清单 11-7）。你可以在与服务器相同或不同的系统上运行客户端。如果在不同的系统上，需要把 `clientCrt.pem` 传送到服务器，把 `serverCrt.pem` 传送到客户端。

```go
func main() {
	var (
		err              error
		cert             tls.Certificate
		serverCert, body []byte
		pool             *x509.CertPool
		tlsConf          *tls.Config
		transport        *http.Transport
		client           *http.Client
		resp             *http.Response
	)

	if cert, err = tls.LoadX509KeyPair("clientCrt.pem", "clientKey.pem"); err != nil { ❶
		log.Fatalln(err)
	}

	if serverCert, err = ioutil.ReadFile("../server/serverCrt.pem"); err != nil { ❷
		log.Fatalln(err)
	}

	pool = x509.NewCertPool()
	pool.AppendCertsFromPEM(serverCert) ❸

	tlsConf = &tls.Config{ ❹
		Certificates: []tls.Certificate{cert},
		RootCAs:      pool,
	}
	tlsConf.BuildNameToCertificate() ❺

	transport = &http.Transport{ ❻
		TLSClientConfig: tlsConf,
	}
	client = &http.Client{ ❼
		Transport: transport,
	}

	if resp, err = client.Get("https://server.blackhat-go.local:9443/hello"); err != nil { ❽
		log.Fatalln(err)
	}
	if body, err = ioutil.ReadAll(resp.Body); err != nil { ❾
		log.Fatalln(err)
	}
	defer resp.Body.Close()

	fmt.Printf("Success: %s\n", body)
}
```

*清单 11-7：相互认证的客户端（[/ch-11/mutual-auth/cmd/client/main.go](https://github.com/blackhat-go/bhg/blob/master/ch-11/mutual-auth/cmd/client/main.go)）*

许多证书的准备和配置工作与服务器代码中的做法相似：创建证书池，并准备主题名和通用名。由于不会把客户端证书和密钥当作服务器来使用，所以这里调用 `tls.LoadX509KeyPair("clientCrt.pem", "clientKey.pem")` 加载它们，供后面使用 ❶。你还要读取服务器证书，并把它添加到你希望允许的证书池中 ❷。然后，使用证书池 ❸ 和客户端证书来构建 TLS 配置 ❹，并调用 `tlsConf.BuildNameToCertificate()` 把域名绑定到各自对应的证书 ❺。

由于创建的是 HTTP 客户端，你必须定义一个传输（transport）❻，并将其与 TLS 配置关联起来。然后就可以用这个传输实例创建 `http.Client` 结构体 ❼。如我们在第 3 章和第 4 章中讨论的，你可以用这个客户端，通过 `client.Get("https://server.blackhat-go.local:9443/hello")` 发出 HTTP GET 请求 ❽。

此时，所有的奇妙之处都发生在幕后。相互认证正在进行：客户端和服务器相互认证对方。如果认证失败，程序会返回错误并退出。否则，你读取 HTTP 响应体并将其显示到 stdout ❾。运行客户端代码会产生预期的结果，具体来说，就是没有抛出任何错误，并且认证成功：

```bash
$ go run main.go
Success: Authentication successful
```

服务器的输出如下所示。回想一下，你已将服务器配置为向标准输出记录一条问候消息。这条消息包含从证书中提取的、已连接客户端的通用名：

```bash
$ go run main.go
Hello: client.blackhat-go.local
```

现在你有了一个可运行的相互认证示例。为了加深理解，我们鼓励你修改前面的示例，让它们通过 TCP 套接字工作。

在下一节中，你将把精力投入到一个更阴险的目的上：暴力破解 RC2 加密算法的对称密钥。

## 暴力破解 RC2

RC2 是罗恩·里维斯特（Ron Rivest）于 1987 年创建的对称密钥分组密码。在政府建议的推动下，设计者使用了 40 位加密密钥，这使该密码弱到美国政府能够暴力破解密钥并解密通信。它为大多数通信提供了充分的机密性，但允许政府窥探（例如）与外国实体之间的通信。当然，早在 20 世纪 80 年代，暴力破解密钥需要强大的计算能力，只有资金雄厚的国家或专业组织才有能力在合理的时间内解密。快进 30 年，今天，普通的家用计算机可以在几天或几周内暴力破解一个 40 位密钥。

所以，管他呢，让我们来暴力破解一个 40 位密钥。

### 开始

在深入代码之前，先做好铺垫。首先，Go 的标准加密库和扩展加密库中，都没有可供外部使用的 RC2 包。不过，Go 有一个内部包。你无法在外部程序中直接导入内部包，所以必须另想办法来使用它。

其次，为了让事情简单，你会对数据做一些平时不愿做的假设。具体来说，你会假设明文数据的长度是 RC2 块大小（8 字节）的倍数，以免被处理 PKCS #5 填充这类管理任务搅乱逻辑。处理填充与本章前面用 AES 做的事情类似（见清单 11-4），但你需要更仔细地验证内容，以维护要处理的数据的完整性。你还会假设密文是一个加密的信用卡号。你将通过验证得到的明文数据来检查候选密钥。在这个例子中，验证数据包括确保文本是数字，然后对其进行 Luhn 校验（Luhn check），这是一种验证信用卡号和其他敏感数据的方法。

接下来，假设你能够确定（也许是通过窃取文件系统数据或源代码）数据是使用 40 位密钥、以 ECB 模式加密的，且没有初始化向量。RC2 支持可变长度的密钥，并且由于它是分组密码，可以在不同的模式下运行。在最简单的 ECB 模式下，数据块独立于其他块进行加密。这会使你的逻辑更直接一些。最后，尽管你可以选择用非并发的实现来破解密钥，但并发实现的性能要好得多。与其迭代地构建，先展示非并发版本再展示并发版本，不如我们直接构建并发版本。

现在安装几个必需的包。首先，从 `https://github.com/golang/crypto/blob/master/pkcs12/internal/rc2/rc2.go` 获取官方的 Go RC2 实现。你需要把它安装到本地工作区，以便导入到你的暴力破解工具中。正如我们前面提到的，该包是内部包，也就意味着默认情况下，外部包无法导入和使用它。这有点取巧，但这样可以避免使用第三方实现，或者（想想都发抖）自己编写 RC2 密码代码。如果把它复制到你的工作区，未导出的函数和类型就成了你的开发包的一部分，从而可以访问它们。

还要安装用于执行 Luhn 校验的包：

```bash
$ go get github.com/joeljunstrom/go-luhn
```

Luhn 校验会对信用卡号或其他身份标识数据计算校验和，以判断它们是否有效。你会使用现成的包，它的文档非常完善，还能省去重复造轮子的功夫。

现在可以编写代码了。你需要遍历整个密钥空间（40 位）的每一种组合，用每个密钥解密密文，然后验证结果：结果必须只包含数字字符，并且能通过 Luhn 校验。你将使用生产者/消费者模型来管理工作：生产者把密钥推送到通道中，消费者从通道中读取密钥并执行相应的操作。工作本身就是一个密钥值。当你找到一个能产生通过验证的明文的密钥（说明找到了信用卡号）时，就向每个 goroutine 发出信号，让它们停止工作。

这个问题的一个有趣挑战是如何遍历密钥空间。在我们的解决方案中，使用 `for` 循环来遍历，遍历的是以 `uint64` 值表示的密钥空间。正如你将看到的，挑战在于 `uint64` 在内存中占 64 位。因此，要把 `uint64` 转换为 40 位（5 字节）的 `[]byte` RC2 密钥，就需要裁掉 24 位（3 字节）不必要的数据。希望看过代码之后，这个过程会变得清晰。我们会慢慢来，把程序拆成几个部分，逐个讲解。清单 11-8 是程序的开头。

```go
import (
	"crypto/cipher"
	"encoding/binary"
	"encoding/hex"
	"fmt"
	"log"
	"regexp"
	"sync"

	luhn "github.com/joeljunstrom/go-luhn" ❶

	"github.com/bhg/ch-11/rc2-brute/rc2" ❷
)

var numeric = regexp.MustCompile(`^\d{8}$`) ❸

type CryptoData struct { ❹
	block cipher.Block
	key   []byte
}
```

*清单 11-8：导入 RC2 暴力破解类型（[/ch-11/rc2-brute/main.go](https://github.com/blackhat-go/bhg/blob/master/ch-11/rc2-brute/main.go)）*

我们在这里列出了 import 语句，是为了提请注意第三方 `go-luhn` 包 ❶ 的引入，以及你从 Go 内部仓库克隆的 `rc2` 包 ❷ 的引入。你还编译了一个正则表达式 ❸，用来检查得到的明文块是否为 8 字节的数字数据。

请注意，你检查的是 8 字节的数据，而不是 16 字节，尽管信用卡号的长度是 16 字节。之所以检查 8 字节，是因为这是 RC2 块的长度。你将逐块解密密文，因此可以检查解密出的第一个块是否为数字。如果该块的 8 个字节不全是数字，就可以有把握地推断出这不是信用卡号，完全可以跳过第二个密文块的解密。这点小小的性能改进，在执行数百万次之后，会显著减少所需的时间。

最后，定义一个名为 `CryptoData` ❹ 的类型，用来存储密钥和一个 `cipher.Block`。你将用这个结构体来定义工作单元，即由生产者创建、由消费者处理的单元。

### 生产工作

来看看生产者函数（清单 11-9）。把这个函数放在前面代码清单的类型定义之后。

```go
func generate(start, stop uint64, out chan<- *CryptoData, done <-chan struct{}, wg *sync.WaitGroup) { ❶
	wg.Add(1) ❷
	go func() { ❸
		defer wg.Done() ❹
		var (
			block cipher.Block
			err   error
			key   []byte
			data  *CryptoData
		)
		for i := start; i <= stop; i++ { ❺
			key = make([]byte, 8)
			select { ❻
			case <-done: ❼
				return
			default: ❽
				binary.BigEndian.PutUint64(key, i) ❾
				if block, err = rc2.New(key[3:], 40); err != nil {
					log.Fatalln(err)
				}
				data = &CryptoData{
					block: block,
					key:   key[3:],
				}
				out <- data ❿
			}
		}
	}()

	return
}
```

*清单 11-9：RC2 生产者函数（[/ch-11/rc2-brute/main.go](https://github.com/blackhat-go/bhg/blob/master/ch-11/rc2-brute/main.go)）*

生产者函数名为 `generate()` ❶。它接受两个 `uint64` 变量，用来定义生产者要在其上创建工作的那一段密钥空间（基本上就是它们将生成密钥的范围）。这样你就可以拆分密钥空间，把其中的一部分分配给每个生产者。

该函数还接受两个通道：一个 `*CryptoData` 只写通道，用于把工作推送给消费者；以及一个通用的 `struct` 通道，用于接收来自消费者的信号。第二个通道是必需的，例如，识别出正确密钥的消费者可以借此明确通知生产者停止生产。如果问题已经解决，再创建更多工作就毫无意义了。最后，函数接受一个 `WaitGroup`，用于跟踪和同步生产者的执行。对于每个并发运行的生产者，你都执行 `wg.Add(1)` ❷，告诉 `WaitGroup` 启动了一个新的生产者。

你在一个 goroutine 中填充工作通道 ❸，其中包含一个 `defer wg.Done()` 调用 ❹，在 goroutine 退出时通知 `WaitGroup`。这样可以避免稍后在 `main()` 函数中继续执行时发生死锁。你使用 `start` 和 `stop` 的值，通过 `for` 循环遍历密钥空间的一个子部分 ❺。循环的每次迭代都会递增 `i` 变量，直到达到结束偏移量。

如前所述，密钥空间是 40 位，而 `i` 是 64 位。理解这个大小差异至关重要。Go 中没有 40 位的原生类型，只有 32 位或 64 位类型。由于 32 位装不下 40 位的值，所以需要改用 64 位类型，并在以后处理多出来的 24 位。如果能用 `[]byte` 而不是 `uint64` 来遍历整个密钥空间，也许就能避免这个难题。但那样做很可能需要一些古怪的位运算，可能会让示例过于复杂。因此，我们还是来处理长度上的细微差别。

在循环内部，你使用了一个 `select` 语句 ❻，乍一看可能有点傻，因为它操作的是通道数据，不符合典型语法。你用它通过 `case <-done` ❼ 来检查 `done` 通道是否已关闭。如果通道已关闭，就执行 `return` 语句退出 goroutine。当 `done` 通道没有关闭时，就执行 `default` 分支 ❽，创建定义工作所需的加密实例。具体来说，调用 `binary.BigEndian.PutUint64(key, i)` ❾，把 `uint64` 值（当前密钥）写入名为 `key` 的 `[]byte`。

尽管我们之前没有明确指出，但你把 `key` 初始化成了一个 8 字节的切片。那么，明明只处理 5 字节的密钥，为什么要把切片定义为 8 字节呢？这是因为 `binary.BigEndian.PutUint64` 接受的是 `uint64` 值，它需要一个长度为 8 字节的目标切片，否则会抛出索引越界错误。它无法把一个 8 字节的值放进 5 字节的切片。所以，你给它一个 8 字节的切片。请注意，在其余的代码中，你只用到 `key` 切片的最后 5 个字节；即使前 3 个字节是零，一旦把它们包含进去，仍会破坏加密函数的正确执行。这就是你最初调用 `rc2.New(key[3:], 40)` 来创建密码的原因：这样会丢弃那 3 个无关的字节，同时还传入密钥的长度（以位为单位）：40。你使用得到的 `cipher.Block` 实例和相关的密钥字节创建一个 `CryptoData` 对象，并把它写入 `out` 工作通道 ❿。

这就是生产者的代码。注意，在这一部分中，你只是在准备所需的相关密钥数据。函数中没有任何地方真正尝试解密密文。这项工作将在消费者函数中完成。

### 执行工作并解密数据

现在来看消费者函数（清单 11-10）。同样，把这个函数添加到与先前代码相同的文件中。

```go
func decrypt(ciphertext []byte, in <-chan *CryptoData, done chan struct{}, wg *sync.WaitGroup) { ❶
	size := rc2.BlockSize
	plaintext := make([]byte, len(ciphertext))
	wg.Add(1) ❷
	go func() {
		defer wg.Done() ❸
		for data := range in { ❹
			select {
			case <-done: ❺
				return
			default: ❻
				data.block.Decrypt(plaintext[:size], ciphertext[:size]) ❼
				if numeric.Match(plaintext[:size]) { ❽
					data.block.Decrypt(plaintext[size:], ciphertext[size:]) ❾
					if luhn.Valid(string(plaintext)) && numeric.Match(plaintext[size:]) { ❿
						fmt.Printf("Card [%s] found using key [%x]\n", plaintext, data.key)
						close(done)
						return
					}
				}
			}
		}
	}()
}
```

*清单 11-10：RC2 消费者函数（[/ch-11/rc2-brute/main.go](https://github.com/blackhat-go/bhg/blob/master/ch-11/rc2-brute/main.go)）*

消费者函数名为 `decrypt()` ❶，接受几个参数。它接收你希望解密的密文。它还接受两个独立的通道：一个名为 `in` 的只读 `*CryptoData` 通道，你将把它用作工作队列；以及一个名为 `done` 的通道，用于发送和接收明确的取消信号。最后，它还接受一个名为 `wg` 的 `*sync.WaitGroup`，用于管理消费者工作者，非常像生产者的实现。你通过调用 `wg.Add(1)` ❷ 告诉 `WaitGroup` 启动了一个工作者。这样，你就能跟踪和管理所有正在运行的消费者。

接下来，在 goroutine 内部调用 `defer wg.Done()` ❸，这样当 goroutine 函数结束时，就会更新 `WaitGroup` 的状态，使运行中的工作者数量减一。你需要这套 `WaitGroup` 机制，才能在任意数量的工作者之间同步程序的执行。稍后你会在 `main()` 函数中使用 `WaitGroup` 来等待 goroutine 完成。

消费者使用 `for` 循环 ❹，反复从 `in` 通道读取 `CryptoData` 工作结构体。通道关闭时，循环停止。回想一下，这个通道由生产者填充。稍后你会看到，在生产者遍历完各自的密钥空间子部分，并把相应的加密数据推送到工作通道之后，这个通道就会关闭。因此，消费者会一直循环，直到生产者完成生产。

像生产者代码中那样，你在 `for` 循环中使用 `select` 语句检查 `done` 通道是否已关闭 ❺，如果已关闭，就明确通知消费者停止进一步的工作。当识别出有效的信用卡号时，某个工作者会关闭这个通道，稍后我们会讨论这一点。你的 `default` 分支 ❻ 负责执行加密相关的繁重工作。首先，它解密密文的第一个块（8 字节）❼，检查得到的明文是否为 8 字节的数字值 ❽。如果是，说明你得到了一个潜在的卡号，于是继续解密第二个密文块 ❾。你通过访问从通道中读到的 `CryptoData` 工作对象里的 `cipher.Block` 字段来调用这些解密函数。回想一下，生产者使用从密钥空间中取出的唯一密钥值实例化了这个结构体。

最后，你根据 Luhn 算法验证整个明文，并验证第二个明文块是 8 字节的数字值 ❿。如果这些检查都成功，你就可以相当有把握地认为找到了一个有效的信用卡号。你把卡号和密钥显示到 stdout，并调用 `close(done)`，向其他 goroutine 发出信号，表明你已经找到了要找的东西。

### 编写 main 函数

至此，你已经有了生产者函数和消费者函数，它们都可以并发执行。现在，把它们整合到 `main()` 函数中（清单 11-11），它将与前面的清单出现在同一个源文件中。

```go
func main() {
	var (
		err        error
		ciphertext []byte
	)

	if ciphertext, err = hex.DecodeString("0986f2cc1ebdc5c2e25d04a136fa1a6b"); err != nil { ❶
		log.Fatalln(err)
	}

	var prodWg, consWg sync.WaitGroup ❷
	var min, max, prods = uint64(0x0000000000), uint64(0xffffffffff), uint64(75)
	var step = (max - min) / prods

	done := make(chan struct{})
	work := make(chan *CryptoData, 100)
	if (step * prods) < max { ❸
		step += prods
	}
	var start, end = min, min + step
	log.Println("Starting producers...")
	for i := uint64(0); i < prods; i++ { ❹
		if end > max {
			end = max
		}
		generate(start, end, work, done, &prodWg) ❺
		end += step
		start += step
	}
	log.Println("Producers started!")
	log.Println("Starting consumers...")
	for i := 0; i < 30; i++ { ❻
		decrypt(ciphertext, work, done, &consWg) ❼
	}
	log.Println("Consumers started!")
	log.Println("Now we wait...")
	prodWg.Wait() ❽
	close(work)
	consWg.Wait() ❾
	log.Println("Brute-force complete")
}
```

*清单 11-11：RC2 的 `main()` 函数（[/ch-11/rc2-brute/main.go](https://github.com/blackhat-go/bhg/blob/master/ch-11/rc2-brute/main.go)）*

`main()` 函数对以十六进制字符串表示的密文进行解码 ❶。接下来，创建几个变量 ❷。首先创建 `WaitGroup` 变量，用于跟踪生产者和消费者 goroutine。你还定义了几个 `uint64` 值，分别记录 40 位密钥空间中的最小值（0x0000000000）、最大值（0xffffffffff），以及你打算启动的生产者数量，这里是 75。你用这些值计算一个步长（step）或范围，它表示每个生产者要遍历的密钥数量，因为你的目的是把这些工作均匀地分配给所有生产者。你还创建了一个 `*CryptoData` 工作通道和一个 `done` 信号通道。你会把它们传给生产者函数和消费者函数。

由于要做基本的整数运算来计算生产者的步长值，如果密钥空间的大小不是所启动生产者数量的倍数，就有可能丢失一些数据。为了解决这个问题，同时避免为了调用 `math.Ceil()` 而转换成浮点数时丢失精度，你要检查最大密钥（`step * prods`）是否小于整个密钥空间的最大值（0xffffffffff）❸。如果是，密钥空间中就有少数几个值没有被计入。你只需增加 `step` 值来弥补这个缺口。你初始化两个变量 `start` 和 `end`，用来维护拆分密钥空间时可以使用的起始偏移量和结束偏移量。

无论如何，得出偏移量和步长的计算并不精确，这可能导致代码搜索到允许的最大密钥空间之外。不过，你在用于启动每个生产者的 `for` 循环 ❹ 中修正了这个问题。在循环中，如果结束步长值 `end` 超出了允许的最大密钥空间值，就对它进行调整。循环的每次迭代都会调用生产者函数 `generate()` ❺，并把生产者要遍历的密钥空间起始偏移量（`start`）和结束偏移量（`end`）传给它。你还把 `work` 和 `done` 通道，以及生产者的 `WaitGroup` 传给它。调用该函数之后，你移动 `start` 和 `end` 变量，为下一个要传给新生产者的密钥空间范围做好准备。这就是把密钥空间拆分成更小、更易处理的部分的方式，程序可以并发处理这些部分，而 goroutine 之间不会有重复的工作。

生产者启动之后，使用 `for` 循环创建工作者 ❻。在这个例子中创建了 30 个。每次迭代都调用 `decrypt()` 函数 ❼，把密文、`work` 通道、`done` 通道和消费者的 `WaitGroup` 传给它。这样就启动了并发的消费者，随着生产者创建工作，消费者开始拉取并处理工作。

遍历整个密钥空间需要时间。如果处理不当，`main()` 函数必然会在发现密钥或耗尽密钥空间之前退出。因此，你需要确保生产者和消费者有足够的时间遍历整个密钥空间，或找到正确的密钥。这就是 `WaitGroup` 的用武之地。调用 `prodWg.Wait()` ❽ 阻塞 `main()` 函数，直到生产者完成任务。回想一下，如果生产者耗尽了密钥空间，或通过 `done` 通道明确取消了处理，就算完成了任务。完成之后，你显式地关闭 `work` 通道，这样消费者就不会在持续尝试从中读取数据时死锁。最后，调用 `consWg.Wait()` ❾ 再次阻塞 `main()`，让 `WaitGroup` 中的消费者有足够的时间处理完 `work` 通道中剩余的所有工作。

### 运行程序

你的程序已经完成了！如果运行它，应该会看到下面的输出：

```bash
$ go run main.go
2020/07/12 14:27:47 Starting producers...
2020/07/12 14:27:47 Producers started!
2020/07/12 14:27:47 Starting consumers...
2020/07/12 14:27:47 Consumers started!
2020/07/12 14:27:47 Now we wait...
2020/07/12 14:27:48 Card [4532651325506680] found using key [e612d0bbb6]
2020/07/12 14:27:48 Brute-force complete
```

程序启动生产者和消费者，然后等待它们执行。找到信用卡时，程序会显示明文卡号和用于解密该卡的密钥。因为我们假设这个密钥是所有卡的万能密钥，所以我们提前中断了执行，并通过画一幅自画像来庆祝成功（此处未展示）。

当然，根据密钥值的不同，在家用计算机上暴力破解可能会花费大量时间，想想几天甚至几周。对于前面的示例运行，我们缩小了密钥空间，以便更快地找到密钥。不过，在一台 2016 年的 MacBook Pro 上完全耗尽密钥空间大约需要七天。对于在笔记本电脑上运行的快速而粗糙的解决方案来说，这还不算太糟。

## 总结

对安全从业者来说，密码学是一个重要的课题，尽管学习曲线可能很陡。本章介绍了对称和非对称加密、哈希、使用 bcrypt 处理密码、消息认证、相互认证以及暴力破解 RC2。在下一章中，我们将深入探讨如何攻击 Microsoft Windows。
