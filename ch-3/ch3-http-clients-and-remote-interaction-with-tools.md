# 第3章：HTTP 客户端以及与工具的远程交互

## 摘要

在第 2 章中，你学习了如何借助各种技术发挥 TCP 的威力，创建可用的客户端和服务器。本章是探讨 OSI 模型较高层各种协议的系列章节中的第一章。鉴于 HTTP 在网络中的普遍性、与宽松的出站（egress）控制之间的关联，以及它整体上的灵活性，我们就从 HTTP 开始。

本章专注于客户端。首先介绍构建和自定义 HTTP 请求并接收响应的基础知识。然后，你将学习如何解析结构化的响应数据，让客户端能够检查这些信息，从中找出可操作或相关的数据。最后，你将通过构建与各种安全工具和资源交互的 HTTP 客户端，把这些基础知识用起来。你开发的客户端将查询并使用 Shodan、Bing 和 Metasploit 的 API，并以类似元数据搜索工具 FOCA 的方式搜索和解析文档元数据。

## Go 中的 HTTP 基础

尽管你不需要全面了解 HTTP，但在开始之前，最好先掌握一些基础知识。

首先，HTTP 是*无状态协议*：服务器本身不会为每个请求维护状态。状态是通过多种方式来跟踪的，可能包括会话标识符、cookie、HTTP 标头（header）等。客户端和服务器都有责任正确地协商和验证这些状态。

其次，客户端和服务器之间的通信可以是同步的，也可以是异步的，但都以请求/响应的周期运行。你可以在请求中加入若干选项和标头，来影响服务器的行为，从而构建出可用的 Web 应用程序。最常见的情况是，服务器托管一些文件，由 Web 浏览器渲染，生成图形化、有条理且风格化的数据呈现。但服务端点可以返回任意类型的数据。API 通常使用更结构化的数据编码进行通信，例如 XML、JSON 或 MSGRPC。在某些情况下，获取到的数据可能是二进制格式，代表某个供下载的任意类型文件。

最后，Go 提供了一些便捷函数，让你能够快速轻松地构建 HTTP 请求并发送给服务器，随后获取并处理响应。借助前几章学到的一些机制，你会发现，处理结构化数据的约定在与 HTTP API 交互时极为方便。

### 调用 HTTP API

我们先从基本的请求开始讨论 HTTP。Go 的 `net/http` 标准包中有几个便捷函数，可以快速轻松地发送 POST、GET 和 HEAD 请求，这三个可以说是你最常用的 HTTP 动词。这些函数的形式如下：

```go
Get(url string) (resp *Response, err error)
Head(url string) (resp *Response, err error)
Post(url string, bodyType string, body io.Reader) (resp *Response, err error)
```

每个函数都接收一个字符串形式的 URL 作为参数，并将其用作请求的目的地。`Post()` 函数比 `Get()` 和 `Head()` 稍微复杂一些。`Post()` 多了两个参数：`bodyType` 是一个字符串，用作请求体的 Content-Type HTTP 标头（通常是 `application/x-www-form-urlencoded`）；另一个是 `io.Reader`，你在第 2 章已经学过。

你可以在清单 3-1 中看到这些函数的示例实现。（所有清单的代码都位于所提供的 GitHub 仓库 https://github.com/blackhat-go/bhg/ 的对应路径下。）请注意，POST 请求根据表单值创建请求体，并设置 Content-Type 标头。无论哪种情况，读完响应体中的数据后，你都必须关闭它。

```go
r1, err := http.Get("http://www.google.com/robots.txt")
// Read response body. Not shown.
defer r1.Body.Close()
r2, err := http.Head("http://www.google.com/robots.txt")
// Read response body. Not shown.
defer r2.Body.Close()
form := url.Values{}
form.Add("foo", "bar")
r3, err = http.Post❶(
	"https://www.google.com/robots.txt",
	❷"application/x-www-form-urlencoded",
	strings.NewReader(form.Encode()❸),
)
// Read response body. Not shown.
defer r3.Body.Close()
```

*清单 3-1：`Get()`、`Head()` 和 `Post()` 函数的示例实现（[/ch-3/basic/main.go](https://github.com/blackhat-go/bhg/blob/master/ch-3/basic/main.go)）*

`Post()` 函数调用 ❶ 采用了相当常见的模式：将 Content-Type 设置为 `application/x-www-form-urlencoded` ❷，同时对表单数据进行 URL 编码 ❸。

Go 还有一个用于 POST 请求的便捷函数 `PostForm()`，它省去了设置这些值以及手动编码每个请求的繁琐工作；其语法如下：

```go
func PostForm(url string, data url.Values) (resp *Response, err error)
```

如果想用 `PostForm()` 函数替换清单 3-1 中的 `Post()` 实现，可以使用类似清单 3-2 中的代码。

```go
form := url.Values{}
form.Add("foo", "bar")
r3, err := http.PostForm("https://www.google.com/robots.txt", form)
// Read response body and close.
```

*清单 3-2：使用 `PostForm()` 函数替代 `Post()`（[/ch-3/basic/main.go](https://github.com/blackhat-go/bhg/blob/master/ch-3/basic/main.go)）*

遗憾的是，对于其他 HTTP 动词，例如 PATCH、PUT 或 DELETE，并没有这样的便捷函数。你主要会用这些动词与 RESTful API 交互。RESTful API 对服务器应当如何以及为何使用这些动词给出了一般性的指导，但这些并非一成不变，在动词的使用上，HTTP 就像西部拓荒时代一样自由。事实上，我们常常琢磨着创建一个所有操作都只用 DELETE 的新 Web 框架，名字就叫 `DELETE.js`，它肯定会登上 Hacker News 的热门榜单。读到这里，就表示你同意不去抄袭这个点子！

### 生成请求

要使用这些动词生成请求，可以用 `NewRequest()` 函数创建 `Request` 结构体，随后用客户端的 `Do()` 方法将其发送出去。我们保证，它比听起来要简单。`http.NewRequest()` 的函数原型如下：

```go
func NewRequest(❶method, ❷url string, ❸body io.Reader) (req *Request, err error)
```

你需要把 HTTP 动词 ❶ 和目标 URL ❷ 作为前两个字符串参数提供给 `NewRequest()`。与清单 3-1 中的第一个 POST 示例很像，你可以选择性地提供请求体：将一个 `io.Reader` 作为第三个也是最后一个参数传入 ❸。

清单 3-3 展示了一个不带 HTTP 请求体的调用，即 DELETE 请求。

```go
req, err := http.NewRequest("DELETE", "https://www.google.com/robots.txt", nil)
var client http.Client
resp, err := client.Do(req)
// Read response body and close.
```

*清单 3-3：发送 DELETE 请求（[/ch-3/basic/main.go](https://github.com/blackhat-go/bhg/blob/master/ch-3/basic/main.go)）*

接着，清单 3-4 展示了带有 `io.Reader` 请求体的 PUT 请求（PATCH 请求与之类似）。

```go
form := url.Values{}
form.Add("foo", "bar")
var client http.Client
req, err := http.NewRequest(
	"PUT",
	"https://www.google.com/robots.txt",
	strings.NewReader(form.Encode()),
)
resp, err := client.Do(req)
// Read response body and close.
```

*清单 3-4：发送 PUT 请求（[/ch-3/basic/main.go](https://github.com/blackhat-go/bhg/blob/master/ch-3/basic/main.go)）*

标准的 Go `net/http` 库中包含若干函数，可以在请求发送到服务器之前对其进行处理。在本章的实战示例中，你会学到一些更相关、更实用的变体。不过在此之前，我们先演示如何对服务器返回的 HTTP 响应做一些有意义的处理。

### 使用结构化响应解析

在上一节中，你学习了在 Go 中构建和发送 HTTP 请求的机制。那些示例都略过了响应的处理，暂时基本上忽略了它。但是，检查 HTTP 响应的各个组成部分是任何 HTTP 相关任务的关键环节，例如读取响应体、访问 cookie 和标头，或者只是检查 HTTP 状态码。

清单 3-5 改进了清单 3-1 中的 GET 请求，用来显示状态码和响应体，这里是 Google 的 robots.txt 文件。它使用 `ioutil.ReadAll()` 函数从响应体中读取数据，做了一些错误检查，然后将 HTTP 状态码和响应体打印到标准输出。

```go
❶ resp, err := http.Get("https://www.google.com/robots.txt")
if err != nil {
	log.Panicln(err)
}
// Print HTTP Status
fmt.Println(resp.Status❷)

// Read and display response body
body, err := ioutil.ReadAll(resp.Body❸)
if err != nil {
	log.Panicln(err)
}
fmt.Println(string(body))
❹ resp.Body.Close()
```

*清单 3-5：处理 HTTP 响应体（[/ch-3/basic/main.go](https://github.com/blackhat-go/bhg/blob/master/ch-3/basic/main.go)）*

收到响应后（在上面的代码中命名为 `resp` ❶），你可以通过访问导出的 `Status` 字段 ❷ 获取状态字符串（例如 `200 OK`）；还有一个类似的 `StatusCode` 字段，只访问状态字符串中的整数部分，示例中没有展示。

`Response` 类型包含一个导出的 `Body` 字段 ❸，其类型为 `io.ReadCloser`。`io.ReadCloser` 是一个接口，它既是 `io.Reader`，又是 `io.Closer`，也就是说，它要求实现 `Close()` 函数，用来关闭读取器并执行清理工作。具体细节并不重要；你只需要知道，从 `io.ReadCloser` 读取完数据后，需要对响应体调用 `Close()` 函数 ❹。使用 `defer` 来关闭响应体是常见的做法；这能确保在函数返回之前关闭响应体。

现在运行程序，查看状态和响应体：

```bash
$ go run main.go
200 OK
User-agent: *
Disallow: /search
Allow: /search/about
Disallow: /sdch
Disallow: /groups
Disallow: /index.html?
Disallow: /?
Allow: /?hl=
Disallow: /?hl=*&
Allow: /?hl=*&gws_rd=ssl$
Disallow: /?hl=*&*&gws_rd=ssl
--snip--
```

如果需要解析更多结构化数据（很可能会需要），可以按照第 2 章介绍的约定读取响应体并解码。例如，假设你正在与一个使用 JSON 通信的 API 交互，其中有一个端点（比如 `/ping`）返回下面的响应，表示服务器状态：

```json
{"Message":"All is good with the world","Status":"Success"}
```

你可以使用清单 3-6 中的程序与该端点交互并解码 JSON 消息。

```go
package main

import (
	"encoding/json"
	"log"
	"net/http"
)

❶ type Status struct {
	Message string
	Status  string
}

func main() {
	❷ res, err := http.Post(
		"http://IP:PORT/ping",
		"application/json",
		nil,
	)
	if err != nil {
		log.Fatalln(err)
	}

	var status Status
	❸ if err := json.NewDecoder(res.Body).Decode(&status); err != nil {
		log.Fatalln(err)
	}
	defer res.Body.Close()
	log.Printf("%s -> %s\n", status.Status❹, status.Message❺)
}
```

*清单 3-6：解码 JSON 响应体（[/ch-3/basic-parsing/main.go](https://github.com/blackhat-go/bhg/blob/master/ch-3/basic-parsing/main.go)）*

代码首先定义了一个名为 `Status` 的结构体 ❶，其中包含预期的服务器响应元素。`main()` 函数先发送 POST 请求 ❷，然后解码响应体 ❸。之后，你就可以像平常一样使用 `Status` 结构体，访问导出的字段 `Status` ❹ 和 `Message` ❺。

这种解析结构化数据类型的过程，对其他编码格式同样适用，比如 XML，甚至是二进制表示。你先定义一个结构体来表示预期的响应数据，然后把数据解码到该结构体中。解析其他格式的细节和具体实现，留给你自己去研究。

接下来的几节将应用这些基本概念，帮助你构建与第三方 API 交互的工具，以增强对抗技术和侦察能力。

## 构建与 Shodan 交互的 HTTP 客户端

在对某个组织开展任何经过授权的对抗活动之前，优秀的攻击者都会从侦察开始。通常，这始于不向目标发送数据包的被动技术；这样一来，活动几乎不可能被发现。攻击者会利用各种来源和服务，包括社交网络、公共记录和搜索引擎，来获取与目标有关的潜在有用信息。

令人难以置信的是，在连环攻击的场景中结合环境上下文之后，看似无害的信息会变得多么关键。例如，一个泄露详细错误消息的 Web 应用程序，单独来看可能只被视为低危。但是，如果这些错误消息暴露了企业的用户名格式，而该组织的 VPN 只使用单因素认证，那么这些错误消息就可能提高通过猜测密码攻破内部网络的可能性。在收集信息的同时保持低调，可以确保目标的警觉性和安全态势保持不变，从而提高攻击成功的可能性。

Shodan（[https://www.shodan.io/](https://www.shodan.io/)）自称“世界上第一个互联网连接设备搜索引擎”，它维护着一个可搜索的联网设备和服务数据库，其中包含产品名称、版本、区域设置等元数据，从而为被动侦察提供便利。你可以把 Shodan 看作扫描数据的存储库，尽管它的功能远不止于此。

### 回顾构建 API 客户端的步骤

在接下来的几节中，你将构建一个与 Shodan API 交互的 HTTP 客户端，解析结果并显示相关信息。首先，你需要一个 Shodan API key，它在你注册 Shodan 网站后获得。在撰写本书时，最低档位的费用相当低廉，所提供的额度足够个人使用，所以去注册吧。Shodan 偶尔会推出折扣价，如果想省几块钱，就多留意一下。

现在，从网站获取你的 API key，并将其设置为环境变量。只有当你把 API key 保存在变量 `SHODAN_API_KEY` 中时，下面的示例才能原样运行。如果需要帮助来设置变量，请参考操作系统的用户手册，或者更好的办法是查看第 1 章。

在研究代码之前，请先明白，本节演示的是如何创建一个客户端的精简实现，而不是功能完备的全面实现。不过，你现在构建的基础脚手架，可以让你根据需要轻松扩展所演示的代码，以实现其他 API 调用。

你构建的客户端将实现两个 API 调用：一个用于查询订阅额度信息，另一个用于搜索包含某个字符串的主机。后一个调用用于识别主机，例如匹配某个特定产品的端口或操作系统。

幸运的是，Shodan API 简单明了，返回结构良好的 JSON 响应。这使它成为学习 API 交互的一个很好的起点。下面是准备和构建 API 客户端的典型步骤的概览：

1. 查阅服务的 API 文档。
2. 为代码设计合理的结构，以降低复杂性和重复。
3. 根据需要，用 Go 定义请求或响应的类型。
4. 创建辅助函数和类型，简化初始化、认证和通信，以减少冗长或重复的逻辑。
5. 构建客户端，由它调用 API 的使用方函数和类型。

我们不会在本节中明确指出每个步骤，但你应该把这个列表当作开发的指南。先从快速查阅 Shodan 网站上的 API 文档开始。文档很简短，但已提供了创建客户端程序所需的一切。

### 设计项目结构

构建 API 客户端时，应当对其进行结构设计，让函数调用和逻辑自成一体。这样你就可以把这些实现作为库在其他项目中复用，将来就不必重复造轮子了。为复用性而构建，会稍微改变项目的结构。对于 Shodan 示例，项目结构如下：

```bash
$ tree github.com/blackhat-go/bhg/ch-3/shodan
github.com/blackhat-go/bhg/ch-3/shodan
|---cmd
|   |---shodan
|       |---main.go
|---shodan
    |---api.go
    |---host.go
    |---shodan.go
```

`main.go` 文件定义 `main` 包，主要作为你要构建的 API 的使用方；在本例中，你主要用它来与客户端实现交互。

`shodan` 目录下的文件——`api.go`、`host.go` 和 `shodan.go`——定义了 `shodan` 包，其中包含与 Shodan 通信所需的类型和函数。这个包将成为你的独立库，可以导入到各种项目中。

### 清理 API 调用

在仔细阅读 Shodan API 文档时，你可能已经注意到，每个暴露的函数都需要你发送 API key。尽管你完全可以把这个值传给自己创建的每个使用方函数，但这种重复的操作会变得乏味。对于基础 URL（[https://api.shodan.io/](https://api.shodan.io/)），无论是硬编码还是逐处处理，情况也一样。例如，像下面的代码片段那样定义 API 函数，需要你向每个函数传入 token 和 URL，这并不优雅：

```go
func APIInfo(token, url string) { --snip-- }
func HostSearch(token, url string) { --snip-- }
```

不如选择一种更惯用的方案，既能少敲些代码，又可以说让代码更易读。为此，创建一个 `shodan.go` 文件，并输入清单 3-7 中的代码。

```go
package shodan

❶ const BaseURL = "https://api.shodan.io"

❷ type Client struct {
	apiKey string
}

❸ func New(apiKey string) *Client {
	return &Client{apiKey: apiKey}
}
```

*清单 3-7：Shodan `Client` 的定义（[/ch-3/shodan/shodan/shodan.go](https://github.com/blackhat-go/bhg/blob/master/ch-3/shodan/shodan/shodan.go)）*

Shodan 的 URL 被定义为常量 ❶；这样，你可以在实现函数中方便地访问和复用它。如果 Shodan 哪天更改了 API 的 URL，你只需修改这一处，就能修正整个代码库。接下来，你定义了一个 `Client` 结构体，用来在多次请求之间保存你的 API token ❷。最后，代码定义了一个 `New()` 辅助函数，它以 API token 为输入，创建并返回一个已初始化的 `Client` 实例 ❸。现在，你不再把 API 代码写成任意的函数，而是将它们创建为 `Client` 结构体的方法，这样可以直接从实例中获取所需数据，而不必依赖过于冗长的函数参数。你可以把 API 函数调用（稍后会讨论）改成如下形式：

```go
func (s *Client) APIInfo() { --snip-- }
func (s *Client) HostSearch() { --snip-- }
```

由于它们是 `Client` 结构体的方法，你可以通过 `s.apiKey` 取得 API key，通过 `BaseURL` 取得 URL。调用这些方法的唯一前提是先创建 `Client` 结构体的实例。你可以使用 `shodan.go` 中的 `New()` 辅助函数来做到这一点。

### 查询 Shodan 订阅

现在你要开始与 Shodan 交互了。根据 Shodan API 文档，查询订阅计划信息的调用如下：

```text
https://api.shodan.io/api-info?key={YOUR_API_KEY}
```

返回的响应类似于下面的结构。显然，具体的值会因你的计划详情和剩余的订阅额度而不同。

```json
{
  "query_credits": 56,
  "scan_credits": 0,
  "telnet": true,
  "plan": "edu",
  "https": true,
  "unlocked": true
}
```

首先，你需要在 `api.go` 中定义一个类型，用来把 JSON 响应反序列化（unmarshal）成 Go 结构体。没有它，你就无法处理或查询响应体。在本例中，将该类型命名为 `APIInfo`：

```go
type APIInfo struct {
	QueryCredits int    `json:"query_credits"`
	ScanCredits  int    `json:"scan_credits"`
	Telnet       bool   `json:"telnet"`
	Plan         string `json:"plan"`
	HTTPS        bool   `json:"https"`
	Unlocked     bool   `json:"unlocked"`
}
```

Go 让结构体与 JSON 的对应变得轻松愉快。正如第 1 章所示，你可以使用一些很棒的工具“自动”解析 JSON，替你填充各个字段。对于结构体上的每个导出字段，你都可以用结构体标签明确定义对应的 JSON 元素名称，以确保数据被正确映射和解析。

接下来，你需要实现清单 3-8 中的函数，它向 Shodan 发出 HTTP GET 请求，并把响应解码到 `APIInfo` 结构体中：

```go
func (s *Client) APIInfo() (*APIInfo, error) {
	res, err := http.Get(fmt.Sprintf("%s/api-info?key=%s", BaseURL, s.apiKey))❶
	if err != nil {
		return nil, err
	}
	defer res.Body.Close()

	var ret APIInfo
	if err := json.NewDecoder(res.Body).Decode(&ret)❷; err != nil {
		return nil, err
	}
	return &ret, nil
}
```

*清单 3-8：发起 HTTP GET 请求并解码响应（[/ch-3/shodan/shodan/api.go](https://github.com/blackhat-go/bhg/blob/master/ch-3/shodan/shodan/api.go)）*

这段实现简短而精悍。你首先向 `/api-info` 资源发出 HTTP GET 请求 ❶，完整的 URL 由全局常量 `BaseURL` 和 `s.apiKey` 构建而成。然后将响应解码到 `APIInfo` 结构体中 ❷，并返回给调用者。

在编写利用这段崭新逻辑的代码之前，先构建第二个更有用的 API 调用，即主机搜索，你会把它添加到 `host.go` 中。根据 API 文档，请求和响应如下：

```text
https://api.shodan.io/shodan/host/search?key={YOUR_API_KEY}&query={query}&facets={facets}
{
    "matches": [
    {
        "os": null,
        "timestamp": "2014-01-15T05:49:56.283713",
        "isp": "Vivacom",
        "asn": "AS8866",
        "hostnames": [ ],
        "location": {
            "city": null,
            "region_code": null,
            "area_code": null,
            "longitude": 25,
            "country_code3": "BGR",
            "country_name": "Bulgaria",
            "postal_code": null,
            "dma_code": null,
            "country_code": "BG",
            "latitude": 43
        },
        "ip": 3579573318,
        "domains": [ ],
        "org": "Vivacom",
        "data": "@PJL INFO STATUS CODE=35078 DISPLAY="Power Saver" ONLINE=TRUE",
        "port": 9100,
        "ip_str": "213.91.244.70"
    },
    --snip--
    ],
    "facets": {
        "org": [
        {
            "count": 286,
            "value": "Korea Telecom"
        },
        --snip--
        ]
    },
    "total": 12039
}
```

与你刚实现的第一个 API 调用相比，这个调用复杂得多。不仅请求需要多个参数，而且 JSON 响应还包含嵌套的数据和数组。在下面的实现中，你将忽略 `facets` 选项及其数据，转而专注于基于字符串的主机搜索，只处理响应中的 `matches` 元素。

和之前一样，先构建处理响应数据的 Go 结构体；将清单 3-9 中的类型输入到你的 `host.go` 文件中。

```go
type HostLocation struct {
	City         string  `json:"city"`
	RegionCode   string  `json:"region_code"`
	AreaCode     int     `json:"area_code"`
	Longitude    float32 `json:"longitude"`
	CountryCode3 string  `json:"country_code3"`
	CountryName  string  `json:"country_name"`
	PostalCode   string  `json:"postal_code"`
	DMACode      int     `json:"dma_code"`
	CountryCode  string  `json:"country_code"`
	Latitude     float32 `json:"latitude"`
}

type Host struct {
	OS        string       `json:"os"`
	Timestamp string       `json:"timestamp"`
	ISP       string       `json:"isp"`
	ASN       string       `json:"asn"`
	Hostnames []string     `json:"hostnames"`
	Location  HostLocation `json:"location"`
	IP        int64        `json:"ip"`
	Domains   []string     `json:"domains"`
	Org       string       `json:"org"`
	Data      string       `json:"data"`
	Port      int          `json:"port"`
	IPString  string       `json:"ip_str"`
}

type HostSearch struct {
	Matches []Host `json:"matches"`
}
```

*清单 3-9：主机搜索响应的数据类型（[/ch-3/shodan/shodan/host.go](https://github.com/blackhat-go/bhg/blob/master/ch-3/shodan/shodan/host.go)）*

代码定义了三个类型：

* **HostSearch**：用于解析 `matches` 数组
* **Host**：表示 `matches` 中的单个元素
* **HostLocation**：表示 host 中的 `location` 元素

注意，这些类型可能并没有定义所有的响应字段。Go 能够优雅地处理这种情况，允许你只用自己关心的 JSON 字段来定义结构。因此，我们的代码能够正常解析 JSON，同时只包含与示例最相关的字段，代码也更短。为了初始化并填充该结构体，你要定义清单 3-10 中的函数，它与你在清单 3-8 中创建的 `APIInfo()` 方法类似。

```go
func (s *Client) HostSearch(q string❶) (*HostSearch, error) {
	res, err := http.Get( ❷
		fmt.Sprintf("%s/shodan/host/search?key=%s&query=%s", BaseURL, s.apiKey, q),
	)
	if err != nil {
		return nil, err
	}
	defer res.Body.Close()

	var ret HostSearch
	if err := json.NewDecoder(res.Body).Decode(&ret)❸; err != nil {
		return nil, err
	}
	return &ret, nil
}
```

*清单 3-10：解码主机搜索的响应体（[/ch-3/shodan/shodan/host.go](https://github.com/blackhat-go/bhg/blob/master/ch-3/shodan/shodan/host.go)）*

其流程和逻辑与 `APIInfo()` 方法完全一样，区别在于：这里以搜索字符串作为参数 ❶，在传入搜索词的同时向 `/shodan/host/search` 端点发出调用 ❷，并把响应解码到 `HostSearch` 结构体中 ❸。

对于每个想要交互的 API 服务，你都要重复这个定义结构体和实现函数的过程。我们不在这里浪费宝贵的篇幅，而是直接跳到最后一步：创建使用你的 API 代码的客户端。

### 创建客户端

你将采用极简的方式创建客户端：以命令行参数接收搜索词，然后调用 `APIInfo()` 和 `HostSearch()` 方法，如清单 3-11 所示。

```go
func main() {
	if len(os.Args) != 2 {
		log.Fatalln("Usage: shodan searchterm")
	}
	apiKey := os.Getenv("SHODAN_API_KEY")❶
	s := shodan.New(apiKey)❷
	info, err := s.APIInfo()❸
	if err != nil {
		log.Panicln(err)
	}
	fmt.Printf(
		"Query Credits: %d\nScan Credits:  %d\n\n",
		info.QueryCredits,
		info.ScanCredits)

	hostSearch, err := s.HostSearch(os.Args[1])❹
	if err != nil {
		log.Panicln(err)
	}

	❺ for _, host := range hostSearch.Matches {
		fmt.Printf("%18s%8d\n", host.IPString, host.Port)
	}
}
```

*清单 3-11：使用 `shodan` 包（[/ch-3/shodan/cmd/shodan/main.go](https://github.com/blackhat-go/bhg/blob/master/ch-3/shodan/cmd/shodan/main.go)）*

首先从 `SHODAN_API_KEY` 环境变量中读取 API key ❶。然后用该值初始化一个新的 `Client` 结构体 ❷，即 `s`，随后用它调用 `APIInfo()` 方法 ❸。接着调用 `HostSearch()` 方法，传入作为命令行参数获取的搜索字符串 ❹。最后，遍历结果，显示与查询字符串匹配的那些服务的 IP 和端口值 ❺。下面的输出是搜索字符串 `tomcat` 的一次运行示例：

```bash
$ SHODAN_API_KEY=YOUR-KEY go run main.go tomcat
Query Credits: 100
Scan Credits:  100

    185.23.138.141    8081
   218.103.124.239    8080
     123.59.14.169    8081
      177.6.80.213    8181
    142.165.84.160   10000
--snip--
```

你会想要给这个项目加上错误处理和数据验证，但作为使用新 API 获取并显示 Shodan 数据的示例，它已经足够好了。现在你有了一个可以轻松扩展的可用代码库，可以支持并测试 Shodan 的其他功能。

## 与 Metasploit 交互

Metasploit 是一个用于执行各种对抗技术的框架，涵盖侦察、漏洞利用、命令与控制、持久化、网络横向移动、payload 的创建与投递、权限提升等。更棒的是，该产品的社区版是免费的，可以在 Linux 和 macOS 上运行，并且维护活跃。Metasploit 是任何对抗行动都必不可少的工具，也是渗透测试人员使用的基础工具，它暴露了一个远程过程调用（RPC）API，允许远程使用其功能。

在本节中，你将构建一个与远程 Metasploit 实例交互的客户端。与你构建的 Shodan 代码非常相似，你开发的 Metasploit 客户端也不会全面实现所有可用功能，而是作为基础，你可以根据需要在其上扩展更多功能。我们认为你会发现它的实现比 Shodan 示例更复杂，这使得与 Metasploit 的交互成为更具挑战性的进阶内容。

### 搭建环境

在继续本节之前，如果你还没有 Metasploit 社区版，请先下载并安装。启动 Metasploit 控制台，并通过 Metasploit 中的 `msgrpc` 模块启动 RPC 监听器。然后设置服务器主机（RPC 服务器将在其上监听的 IP）和密码，如清单 3-12 所示。

```bash
$ msfconsole
msf > load msgrpc Pass=s3cr3t ServerHost=10.0.1.6
[*] MSGRPC Service:  10.0.1.6:55552
[*] MSGRPC Username: msf
[*] MSGRPC Password: s3cr3t
[*] Successfully loaded plugin: msgrpc
```

*清单 3-12：启动 Metasploit 和 msgrpc 服务器*

为了让代码更便于移植，并避免硬编码，请将下面的环境变量设置为你为 RPC 实例定义的值。这与你在第 58 页“创建客户端”一节中为与 Shodan 交互而设置 Shodan API key 的做法类似。

```bash
$ export MSFHOST=10.0.1.6:55552
$ export MSFPASS=s3cr3t
```

现在，你应该已经让 Metasploit 和 RPC 服务器运行起来了。

由于漏洞利用和 Metasploit 使用的细节超出了本书的范围（见下方注 1），我们假设你凭借纯粹的机智和诡计，已经攻陷了一台远程 Windows 系统，并利用 Metasploit 的 Meterpreter payload 进行高级的后渗透活动。在这里，你的工作重点是如何与 Metasploit 进行远程通信，列出并操作已建立的 Meterpreter 会话。正如我们之前提到的，这部分代码有点繁琐，所以我们有意把它精简到最低限度，刚好够你拿去按特定需求进行扩展。

> **注 1**：如果需要漏洞利用方面的辅助和练习，可以考虑下载并运行 Metasploitable 虚拟镜像，其中包含若干可用于训练的可利用漏洞。

遵循与 Shodan 示例相同的项目路线：查阅 Metasploit API，把项目布局成库的形式，定义数据类型，实现客户端 API 函数，最后构建一个使用该库的测试程序。

首先，在 Rapid7 官方网站（[https://metasploit.help.rapid7.com/docs/rpc-api/](https://metasploit.help.rapid7.com/docs/rpc-api/)）上查阅 Metasploit API 开发者文档。其暴露的功能非常丰富，你几乎可以远程完成任何本地交互能做的事情。与使用 JSON 的 Shodan 不同，Metasploit 使用 MessagePack 通信，这是一种紧凑高效的二进制格式。由于 Go 没有标准的 MessagePack 包，你将使用一个功能齐全的社区实现。在命令行中执行下面的命令来安装它：

```bash
$ go get gopkg.in/vmihailenco/msgpack.v2
```

在代码中，你将用 `msgpack` 来引用这个实现。不必太在意 MessagePack 规范的细节。你很快就会看到，构建一个可用的客户端，你只需要对 MessagePack 本身了解很少的东西。Go 的出色之处之一，就是隐藏了许多这样的细节，让你转而专注于业务逻辑。你需要了解的，是如何给类型定义加上注解，使它们“对 MessagePack 友好”。除此之外，发起编码和解码的代码与其他格式（如 JSON 和 XML）相同。

接下来，创建目录结构。在这个示例中，你只使用两个 Go 文件：

```bash
$ tree github.com/blackhat-go/bhg/ch-3/metasploit-minimal
github.com/blackhat-go/bhg/ch-3/metasploit-minimal
|---client
|   |---main.go
|---rpc
    |---msf.go
```

`msf.go` 文件位于 `rpc` 包中，你将用 `client/main.go` 来实现并测试所构建的库。

### 定义目标

现在，你需要定义目标。为简洁起见，只实现与 RPC 交互的代码，并发出一个用于获取当前 Meterpreter 会话列表的 RPC 调用，也就是 Metasploit 开发者文档中的 `session.list` 方法。请求格式定义如下：

```json
[ "session.list", "token" ]
```

内容极简；它期望接收要调用的方法名和一个 token。这里的 token 值只是占位符。如果你通读文档，会发现这是一个认证 token，在成功登录 RPC 服务器后颁发。Metasploit 为 `session.list` 方法返回的响应格式如下：

```text
{
"1" => {
    'type' => "shell",
    "tunnel_local" => "192.168.35.149:44444",
    "tunnel_peer" => "192.168.35.149:43886",
    "via_exploit" => "exploit/multi/handler",
    "via_payload" => "payload/windows/shell_reverse_tcp",
    "desc" => "Command shell",
    "info" => "",
    "workspace" => "Project1",
    "target_host" => "",
    "username" => "root",
    "uuid" => "hjahs9kw",
    "exploit_uuid" => "gcprpj2a",
    "routes" => [ ]
    }
}
```

该响应以 map 的形式返回：Meterpreter 会话标识符是键，会话详情是值。

我们来构建处理请求和响应数据的 Go 类型。清单 3-13 定义了 `sessionListReq` 和 `SessionListRes`。

```go
❶ type sessionListReq struct {
	❷ _msgpack struct{} `msgpack:",asArray"`
	Method   string
	Token    string
}

❸ type SessionListRes struct {
	ID          uint32 `msgpack:",omitempty"`❹
	Type        string `msgpack:"type"`
	TunnelLocal string `msgpack:"tunnel_local"`
	TunnelPeer  string `msgpack:"tunnel_peer"`
	ViaExploit  string `msgpack:"via_exploit"`
	ViaPayload  string `msgpack:"via_payload"`
	Description string `msgpack:"desc"`
	Info        string `msgpack:"info"`
	Workspace   string `msgpack:"workspace"`
	SessionHost string `msgpack:"session_host"`
	SessionPort int    `msgpack:"session_port"`
	Username    string `msgpack:"username"`
	UUID        string `msgpack:"uuid"`
	ExploitUUID string `msgpack:"exploit_uuid"`
}
```

*清单 3-13：Metasploit 会话列表的类型定义（[/ch-3/metasploit-minimal/rpc/msf.go](https://github.com/blackhat-go/bhg/blob/master/ch-3/metasploit-minimal/rpc/msf.go)）*

你使用请求类型 `sessionListReq` ❶，把结构化数据序列化为 MessagePack 格式，使其与 Metasploit RPC 服务器的预期一致，具体来说，就是包含一个方法名和一个 token 值。注意，这些字段上没有任何描述符。数据是以数组而非 map 的形式传递的，所以 RPC 接口期望的不是键/值格式的数据，而是按位置排列的值数组。这就是为什么你省略了这些属性的注解，不需要定义键名。然而，默认情况下，结构体会被编码为 map，键名由属性名推断而来。要禁用这一行为并强制编码为按位置排列的数组，你需要添加一个名为 `_msgpack` 的特殊字段，并使用 `asArray` 描述符 ❷，明确指示编码器/解码器把数据当作数组处理。

`SessionListRes` 类型 ❸ 将响应字段与结构体属性一一对应。如前面的示例响应所示，这些数据本质上是一个嵌套的 map。外层 map 是会话标识符到会话详情的映射，内层 map 是会话详情，以键/值对表示。与请求不同，响应并不是按位置排列的数组结构，而是每个结构体属性都使用描述符来显式命名，并与 Metasploit 的表示形式相互映射。代码把会话标识符也作为结构体的一个属性。不过，由于标识符的实际值是外层 map 的键，它将以略有不同的方式填充，所以你加上了 `omitempty` 描述符 ❹，让该数据成为可选的，使其不影响编码或解码。这样就把数据展平了，你不必再处理嵌套的 map。

### 获取有效 token

现在，你只剩下一件事没做：获取有效的 token 值，用于上面的请求。为此，你需要对 `auth.login()` API 方法发出登录请求，它期望的格式如下：

```json
["auth.login", "username", "password"]
```

你需要把 `username` 和 `password` 替换成在初始设置中、在 Metasploit 里加载 `msgrpc` 模块时所用的值（回想一下，你已把它们设为环境变量）。假设认证成功，服务器会返回下面的消息，其中包含可用于后续请求的认证 token。

```text
{ "result" => "success", "token" => "a1a1a1a1a1a1a1a1" }
```

认证失败则产生如下响应：

```text
{
    "error" => true,
    "error_class" => "Msf::RPC::Exception",
    "error_message" => "Invalid User ID or Password"
}
```

为保险起见，我们再创建一个通过注销使 token 失效的功能。该请求包含方法名、认证 token，以及第三个可选参数；由于在这个场景中用不着，你会忽略它：

```json
[ "auth.logout", "token", "logoutToken"]
```

成功的响应如下所示：

```text
{ "result" => "success" }
```

### 定义请求和响应方法

就像为 `session.list()` 方法的请求和响应构造 Go 类型那样，你需要对 `auth.login()` 和 `auth.logout()` 做同样的事情（见清单 3-14）。道理与之前相同：使用描述符强制将请求序列化为数组，并把响应当作 map 处理：

```go
type loginReq struct {
	_msgpack struct{} `msgpack:",asArray"`
	Method   string
	Username string
	Password string
}

type loginRes struct {
	Result       string `msgpack:"result"`
	Token        string `msgpack:"token"`
	Error        bool   `msgpack:"error"`
	ErrorClass   string `msgpack:"error_class"`
	ErrorMessage string `msgpack:"error_message"`
}

type logoutReq struct {
	_msgpack    struct{} `msgpack:",asArray"`
	Method      string
	Token       string
	LogoutToken string
}

type logoutRes struct {
	Result string `msgpack:"result"`
}
```

*清单 3-14：Metasploit 登录和注销的类型定义（[/ch-3/metasploit-minimal/rpc/msf.go](https://github.com/blackhat-go/bhg/blob/master/ch-3/metasploit-minimal/rpc/msf.go)）*

值得注意的是，Go 会动态地序列化登录响应，只填充实际出现的字段，这意味着你可以用同一种结构体格式同时表示登录成功和登录失败。

### 创建配置结构体和 RPC 方法

在清单 3-15 中，你要把定义好的类型真正用起来，创建向 Metasploit 发出 RPC 命令所需的方法。与 Shodan 示例一样，你还要定义一个任意的类型，用来保存相关的配置和认证信息。这样，你就不必显式地、反复地传入主机、端口和认证 token 这些常见元素。相反，你将使用该类型并在其上构建方法，使这些数据隐式可用。

```go
type Metasploit struct {
	host  string
	user  string
	pass  string
	token string
}

func New(host, user, pass string) *Metasploit {
	msf := &Metasploit{
		host: host,
		user: user,
		pass: pass,
	}

	return msf
}
```

*清单 3-15：Metasploit 客户端的定义（[/ch-3/metasploit-minimal/rpc/msf.go](https://github.com/blackhat-go/bhg/blob/master/ch-3/metasploit-minimal/rpc/msf.go)）*

现在你有了一个结构体，并且为方便起见，还有一个名为 `New()` 的函数，用于初始化并返回新的结构体。

### 执行远程调用

现在，你可以在 `Metasploit` 类型上构建方法，来执行远程调用。为避免大量重复代码，在清单 3-16 中，你先构建一个方法，负责序列化、反序列化和 HTTP 通信的逻辑。这样，你就不必在构建的每个 RPC 函数中都包含这些逻辑了。

```go
func (msf *Metasploit) send(req interface{}, res interface{})❶ error {
	buf := new(bytes.Buffer)
	❷ msgpack.NewEncoder(buf).Encode(req)
	❸ dest := fmt.Sprintf("http://%s/api", msf.host)
	r, err := http.Post(dest, "binary/message-pack", buf)❹
	if err != nil {
		return err
	}
	defer r.Body.Close()

	if err := msgpack.NewDecoder(r.Body).Decode(&res)❺; err != nil {
		return err
	}

	return nil
}
```

*清单 3-16：带有可复用序列化和反序列化逻辑的通用 `send()` 方法（[/ch-3/metasploit-minimal/rpc/msf.go](https://github.com/blackhat-go/bhg/blob/master/ch-3/metasploit-minimal/rpc/msf.go)）*

`send()` 方法接收类型为 `interface{}` 的请求参数和响应参数 ❶。使用这种接口类型，你可以把任意的请求结构体传入该方法，随后将其序列化并发送给服务器。你不是显式地返回响应，而是通过 `res interface{}` 参数来填充数据：把解码后的 HTTP 响应写入它所指向的内存位置。

接下来，使用 `msgpack` 库对请求进行编码 ❷。这样做的逻辑与其他标准的结构化数据类型一致：先通过 `NewEncoder()` 创建编码器，然后调用 `Encode()` 方法。这会让 `buf` 变量中填入请求结构体经 MessagePack 编码后的表示。编码完成后，利用 `Metasploit` 接收器 `msf` 中的数据构建目标 URL ❸。使用该 URL 发出 POST 请求，显式地将内容类型设置为 `binary/message-pack`，并把请求体设置为序列化后的数据 ❹。最后，对响应体进行解码 ❺。正如前面提到的，解码后的数据会被写入传入该方法的响应接口所指向的内存位置。数据的编码和解码过程无需显式知道请求或响应的结构体类型，这使它成为一个灵活、可复用的方法。

在清单 3-17 中，你可以看到这套逻辑的精华所在。

```go
func (msf *Metasploit) Login()❶ error {
	ctx := &loginReq{
		Method:   "auth.login",
		Username: msf.user,
		Password: msf.pass,
	}
	var res loginRes
	if err := msf.send(ctx, &res)❷; err != nil {
		return err
	}
	msf.token = res.Token
	return nil
}

func (msf *Metasploit) Logout()❸ error {
	ctx := &logoutReq{
		Method:      "auth.logout",
		Token:       msf.token,
		LogoutToken: msf.token,
	}
	var res logoutRes
	if err := msf.send(ctx, &res)❹; err != nil {
		return err
	}
	msf.token = ""
	return nil
}

func (msf *Metasploit) SessionList()❺ (map[uint32]SessionListRes, error) {
	req := &sessionListReq{Method: "session.list", Token: msf.token}
	❻ res := make(map[uint32]SessionListRes)
	if err := msf.send(req, &res)❼; err != nil {
		return nil, err
	}

	❽ for id, session := range res {
		session.ID = id
		res[id] = session
	}
	return res, nil
}
```

*清单 3-17：Metasploit API 调用的实现（[/ch-3/metasploit-minimal/rpc/msf.go](https://github.com/blackhat-go/bhg/blob/master/ch-3/metasploit-minimal/rpc/msf.go)）*

你定义了三个方法：`Login()` ❶、`Logout()` ❸ 和 `SessionList()` ❺。每个方法都遵循相同的通用流程：创建并初始化请求结构体，创建响应结构体，然后调用辅助函数 ❷❹❼ 发送请求并接收解码后的响应。`Login()` 和 `Logout()` 方法会操作 `token` 属性。各方法逻辑之间唯一显著的差异出现在 `SessionList()` 方法中：你把响应定义为 `map[uint32]SessionListRes` ❻，并遍历该响应来展平这个 map ❽，把 `ID` 属性设置到结构体上，而不是维护一个嵌套的 map。

请记住，`session.list()` RPC 函数需要有效的认证 token，这意味着你必须先登录，`SessionList()` 方法的调用才能成功。清单 3-18 使用 Metasploit 接收器结构体来访问 token，而它此时还不是有效值，只是一个空字符串。由于你在这里开发的代码功能并不完备，你可以直接在 `SessionList()` 方法内部显式调用 `Login()` 方法，但是，对于之后实现的每一个需要认证的方法，你都得检查是否存在有效的认证 token，并显式调用 `Login()`。这不是好的编码实践，因为你会花大量时间重复本可以写成（比如）引导流程一部分的逻辑。

你已经实现了一个用于引导的函数 `New()`，所以下面来修补这个函数，看看把认证纳入流程后的新实现是什么样子（见清单 3-18）。

```go
func New(host, user, pass string) (*Metasploit, error)❶ {
	msf := &Metasploit{
		host: host,
		user: user,
		pass: pass,
	}

	if err := msf.Login()❷; err != nil {
		return nil, err
	}

	return msf, nil
}
```

*清单 3-18：在初始化客户端时嵌入 Metasploit 登录（[/ch-3/metasploit-minimal/rpc/msf.go](https://github.com/blackhat-go/bhg/blob/master/ch-3/metasploit-minimal/rpc/msf.go)）*

修补后的代码在返回值中加入了 error ❶，用来提示可能出现的认证失败。此外，逻辑中还加入了对 `Login()` 方法的显式调用 ❷。只要使用这个 `New()` 函数来实例化 `Metasploit` 结构体，你的各个需要认证的方法调用就能获得有效的认证 token。

### 创建实用程序

这个示例接近尾声了，你的最后一项工作是创建实用程序，用上你崭新的库。将清单 3-19 中的代码输入到 `client/main.go` 中，运行它，然后见证奇迹。

```go
package main

import (
	"fmt"
	"log"
	"os"

	"github.com/blackhat-go/bhg/ch-3/metasploit-minimal/rpc"
)

func main() {
	host := os.Getenv("MSFHOST")
	pass := os.Getenv("MSFPASS")
	user := "msf"

	if host == "" || pass == "" {
		log.Fatalln("Missing required environment variable MSFHOST or MSFPASS")
	}

	msf, err := rpc.New(host, user, pass)❶
	if err != nil {
		log.Panicln(err)
	}
	❷ defer msf.Logout()

	sessions, err := msf.SessionList()❸
	if err != nil {
		log.Panicln(err)
	}
	fmt.Println("Sessions:")
	❹ for _, session := range sessions {
		fmt.Printf("%5d  %s\n", session.ID, session.Info)
	}
}
```

*清单 3-19：使用我们的 msfrpc 包（[/ch-3/metasploit-minimal/client/main.go](https://github.com/blackhat-go/bhg/blob/master/ch-3/metasploit-minimal/client/main.go)）*

首先，引导 RPC 客户端并初始化一个新的 `Metasploit` 结构体 ❶。记住，你刚刚更新了这个函数，让它在初始化期间执行认证。接下来，通过发出对 `Logout()` 方法的延迟调用 ❷，确保执行适当的清理。它会在 `main` 函数返回或退出时运行。然后，调用 `SessionList()` 方法 ❸，并遍历该响应，列出可用的 Meterpreter 会话 ❹。

代码量不小，但幸运的是，实现其他 API 调用的工作量应该会大大减少，因为你只需定义请求和响应类型，并构建发出远程调用的库方法。下面是直接由我们的客户端实用程序产生的输出示例，显示了一个已建立的 Meterpreter 会话：

```bash
$ go run main.go
Sessions:
    1 WIN-HOME\jsmith @ WIN-HOME
```

就是这样。你已经成功创建了一个库和客户端实用程序，用来与远程 Metasploit 实例交互，并获取可用的 Meterpreter 会话。接下来，你将进入搜索引擎响应抓取和文档元数据解析的领域。

## 使用 Bing 抓取并解析文档元数据

正如我们在 Shodan 一节中强调的，在正确的上下文中审视，相对无害的信息可能变得至关重要，从而提高你对某个组织的攻击成功的可能性。员工姓名、电话号码、电子邮件地址和客户端软件版本这类信息，往往最受重视，因为它们提供了具体或可操作的信息，攻击者可以直接利用，或借此设计出更有效、针对性更强的攻击。由一款名为 FOCA 的工具所推广的信息来源之一，就是文档元数据。

应用程序会在保存到磁盘的文件结构中存放任意信息。在某些情况下，这些信息可能包括地理坐标、应用程序版本、操作系统信息和用户名。更妙的是，搜索引擎有高级查询过滤器，可以让你检索某个组织的特定文件。本章的其余部分将构建一个工具，它抓取（或者像我的律师所说的，“索引”）Bing 搜索结果，检索目标组织的 Microsoft Office 文档，随后提取相关的元数据。

### 搭建环境与规划

在深入细节之前，先说明目标。首先，你只关注 Office Open XML 文档，即以 xlsx、docx、pptx 等结尾的文档。尽管你当然也可以包含旧版的 Office 数据类型，但其二进制格式会使复杂度呈指数级上升，既增加代码复杂度，又降低可读性。处理 PDF 文件也是如此。此外，你开发的代码不会处理 Bing 的分页，只解析首页的搜索结果。我们鼓励你把这一点加到你的示例中，并探索 Open XML 之外的文件类型。

为什么不直接使用 Bing 搜索 API 来构建，而要抓取 HTML 呢？因为你已经知道如何构建与结构化 API 交互的客户端。抓取 HTML 页面有其实际的用例，特别是在不存在 API 的情况下。与其重复你已经掌握的内容，不如借此机会介绍一种提取数据的新方法。你将使用一个优秀的包 `goquery`，它模仿了 `jQuery` 的功能；jQuery 是一个 JavaScript 库，具有直观的语法，用于遍历 HTML 文档并从中选取数据。先从安装 `goquery` 开始：

```bash
$ go get github.com/PuerkitoBio/goquery
```

幸运的是，这是完成开发所需的唯一前置软件。你将使用标准的 Go 包与 Open XML 文件交互。这些文件尽管有这样的文件类型后缀，实际上是 ZIP 归档文件，解压后包含 XML 文件。元数据存储在归档文件 `docProps` 目录下的两个文件中：

```bash
$ unzip test.xlsx
$ tree
--snip--
|---docProps
|   |---app.xml
|   |---core.xml
--snip--
```

`core.xml` 文件包含作者信息以及修改详情。其结构如下：

```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<cp:coreProperties xmlns:cp="http://schemas.openxmlformats.org/package/2006/metadata/core-properties"
                   xmlns:dc="http://purl.org/dc/elements/1.1/"
                   xmlns:dcterms="http://purl.org/dc/terms/"
                   xmlns:dcmitype="http://purl.org/dc/dcmitype/"
                   xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
    <dc:creator>Dan Kottmann</dc:creator>❶
    <cp:lastModifiedBy>Dan Kottmann</cp:lastModifiedBy>❷
    <dcterms:created xsi:type="dcterms:W3CDTF">2016-12-06T18:24:42Z</dcterms:created>
    <dcterms:modified xsi:type="dcterms:W3CDTF">2016-12-06T18:25:32Z</dcterms:modified>
</cp:coreProperties>
```

`creator` ❶ 和 `lastModifiedBy` ❷ 元素是主要关注的对象。这些字段包含员工姓名或用户名，可用于社会工程学或猜测密码的行动。

`app.xml` 文件包含创建该 Open XML 文档所用的应用程序类型和版本的详细信息。其结构如下：

```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<Properties xmlns="http://schemas.openxmlformats.org/officeDocument/2006/extended-properties"
            xmlns:vt="http://schemas.openxmlformats.org/officeDocument/2006/docPropsVTypes">
    <Application>Microsoft Excel</Application>❶
    <DocSecurity>0</DocSecurity>
    <ScaleCrop>false</ScaleCrop>
    <HeadingPairs>
        <vt:vector size="2" baseType="variant">
            <vt:variant>
                <vt:lpstr>Worksheets</vt:lpstr>
            </vt:variant>
            <vt:variant>
                <vt:i4>1</vt:i4>
            </vt:variant>
        </vt:vector>
    </HeadingPairs>
    <TitlesOfParts>
        <vt:vector size="1" baseType="lpstr">
            <vt:lpstr>Sheet1</vt:lpstr>
        </vt:vector>
    </TitlesOfParts>
    <Company>ACME</Company>❷
    <LinksUpToDate>false</LinksUpToDate>
    <SharedDoc>false</SharedDoc>
    <HyperlinksChanged>false</HyperlinksChanged>
    <AppVersion>15.0300</AppVersion>❸
</Properties>
```

你主要关心其中的几个元素：`Application` ❶、`Company` ❷ 和 `AppVersion` ❸。版本号本身与 Office 的版本名称（如 Office 2013、Office 2016 等）并没有明显的对应关系，但该字段与更易读、更为人熟知的名称之间确实存在逻辑上的映射。你开发的代码将维护这个映射。

### 定义 metadata 包

在清单 3-20 中，在一个名为 `metadata` 的新包里定义与这些 XML 数据集相对应的 Go 类型，并把代码放在名为 `openxml.go` 的文件中，每个想要解析的 XML 文件对应一种类型。然后添加一个数据映射和一个便捷函数，用于确定与 `AppVersion` 对应的、可识别的 Office 版本。

```go
type OfficeCoreProperty struct {
	XMLName        xml.Name `xml:"coreProperties"`
	Creator        string   `xml:"creator"`
	LastModifiedBy string   `xml:"lastModifiedBy"`
}

type OfficeAppProperty struct {
	XMLName     xml.Name `xml:"Properties"`
	Application string   `xml:"Application"`
	Company     string   `xml:"Company"`
	Version     string   `xml:"AppVersion"`
}

var OfficeVersions❶ = map[string]string{
	"16": "2016",
	"15": "2013",
	"14": "2010",
	"12": "2007",
	"11": "2003",
}

func (a *OfficeAppProperty) GetMajorVersion()❷ string {
	tokens := strings.Split(a.Version, ".")❸

	if len(tokens) < 2 {
		return "Unknown"
	}
	v, ok := OfficeVersions❹[tokens[0]]
	if !ok {
		return "Unknown"
	}
	return v
}
```

*清单 3-20：Open XML 类型定义和版本映射（[/ch-3/bing-metadata/metadata/openxml.go](https://github.com/blackhat-go/bhg/blob/master/ch-3/bing-metadata/metadata/openxml.go)）*

定义好 `OfficeCoreProperty` 和 `OfficeAppProperty` 类型之后，再定义一个 map，即 `OfficeVersions`，用来维护主版本号与可识别的发布年份之间的对应关系 ❶。为了使用这个 map，在 `OfficeAppProperty` 类型上定义一个方法 `GetMajorVersion()` ❷。该方法分割 XML 数据中的 `AppVersion` 值，以取得主版本号 ❸，随后使用该值和 `OfficeVersions` 这个 map 来检索发布年份 ❹。

### 将数据映射到结构体

现在，你已经构建好了处理和检查所关注的 XML 数据的逻辑和类型，可以编写代码来读取相应的文件，并把内容赋值给你的结构体了。为此，定义 `NewProperties()` 和 `process()` 函数，如清单 3-21 所示。

```go
func NewProperties(r *zip.Reader) (*OfficeCoreProperty, *OfficeAppProperty, error) {❶
	var coreProps OfficeCoreProperty
	var appProps OfficeAppProperty

	for _, f := range r.File {❷
		switch f.Name {❸
		case "docProps/core.xml":
			if err := process(f, &coreProps)❹; err != nil {
				return nil, nil, err
			}
		case "docProps/app.xml":
			if err := process(f, &appProps)❺; err != nil {
				return nil, nil, err
			}
		default:
			continue
		}
	}
	return &coreProps, &appProps, nil
}

func process(f *zip.File, prop interface{}) error {❻
	rc, err := f.Open()
	if err != nil {
		return err
	}
	defer rc.Close()
	if err := ❼xml.NewDecoder(rc).Decode(&prop); err != nil {
		return err
	}
	return nil
}
```

*清单 3-21：处理 Open XML 归档文件及其中嵌入的 XML 文档（[/ch-3/bing-metadata/metadata/openxml.go](https://github.com/blackhat-go/bhg/blob/master/ch-3/bing-metadata/metadata/openxml.go)）*

`NewProperties()` 函数接收一个 `*zip.Reader`，它代表 ZIP 归档文件的 `io.Reader` ❶。使用该 `zip.Reader` 实例，遍历归档中的所有文件 ❷，检查文件名 ❸。如果文件名与两个属性文件名之一匹配，就调用 `process()` 函数 ❹❺，传入该文件，以及你希望填充的任意结构体类型，即 `OfficeCoreProperty` 或 `OfficeAppProperty`。

`process()` 函数接收两个参数：一个 `*zip.File` 和一个 `interface{}` ❻。与你开发的 Metasploit 工具类似，这段代码接收通用的 `interface{}` 类型，使文件内容可以赋值给任何数据类型。这提高了代码的复用性，因为 `process()` 函数中没有任何与具体类型相关的内容。在函数内部，代码读取文件的内容，并把 XML 数据反序列化到结构体中 ❼。

### 用 Bing 搜索和接收文件

现在，你已经拥有打开、读取、解析和提取 Office Open XML 文档所需的全部代码，也知道了需要对这些文件做什么。接下来，你需要弄清楚如何使用 Bing 搜索和检索文件。下面是你应当遵循的行动计划：

1. 向 Bing 提交搜索请求，使用适当的过滤器来检索目标结果。
2. 抓取 HTML 响应，提取其中的 HREF（链接）数据，以获得文档的直接 URL。
3. 针对每个文档的直接 URL 提交 HTTP 请求。
4. 解析响应体，创建 `zip.Reader`。
5. 将 `zip.Reader` 传入你已开发的代码，以提取元数据。

下面的几节将按顺序讨论这些步骤。

首要任务是构建一个搜索查询模板。与 Google 非常相似，Bing 也包含高级查询参数，可以用来按众多变量过滤搜索结果。这些过滤器大多以 `filter_type: value` 的格式提交。我们不去解释所有可用的过滤器类型，而是只关注有助于实现目标的那些。下面的列表包含你需要的三个过滤器。注意，你还可以使用其他过滤器，但在撰写本书时，它们的行为有些难以预测。

* **site**：用于将结果过滤到某个特定的域
* **filetype**：用于根据资源的文件类型过滤结果
* **instreamset**：用于过滤结果，使其只包含某些文件扩展名

下面是一个从 nytimes.com 检索 docx 文件的示例查询：

```text
site:nytimes.com && filetype:docx && instreamset:(url title):docx
```

提交该查询后，在浏览器中看一眼结果的 URL。它应该类似于图 3-1。这之后可能还会出现其他参数，但它们对本例来说无关紧要，可以忽略。

既然已经知道了 URL 和参数格式，你就可以查看 HTML 响应了，但首先需要确定文档链接位于文档对象模型（Document Object Model，DOM）的什么位置。你可以直接查看源代码，也可以少些猜测，直接使用浏览器的开发者工具。下图显示了通往目标 HREF 的完整 HTML 元素路径。你可以像图 3-1 那样使用元素检查器，快速选中链接以显示其完整路径。

![图 3-1](images/3-1.jpg)

*图 3-1：浏览器开发者工具显示完整的元素路径*

有了这条路径信息，你就可以使用 `goquery` 系统地提取所有与该 HTML 路径匹配的数据元素。闲话少说！清单 3-22 把所有内容整合在一起：检索、抓取、解析和提取。将此代码保存到 `main.go` 中。

```go
❶ func handler(i int, s *goquery.Selection) {
	url, ok := s.Find("a").Attr("href")❷
	if !ok {
		return
	}

	fmt.Printf("%d: %s\n", i, url)
	res, err := http.Get(url)❸
	if err != nil {
		return
	}

	buf, err := ioutil.ReadAll(res.Body)❹
	if err != nil {
		return
	}
	defer res.Body.Close()

	r, err := zip.NewReader(bytes.NewReader(buf)❺, int64(len(buf)))
	if err != nil {
		return
	}

	cp, ap, err := metadata.NewProperties(r)❻
	if err != nil {
		return
	}

	log.Printf(
		"%25s %25s - %s %s\n",
		cp.Creator,
		cp.LastModifiedBy,
		ap.Application,
		ap.GetMajorVersion())
}

func main() {
	if len(os.Args) != 3 {
		log.Fatalln("Missing required argument. Usage: main.go domain ext")
	}
	domain := os.Args[1]
	filetype := os.Args[2]

	❼ q := fmt.Sprintf(
		"site:%s && filetype:%s && instreamset:(url title):%s",
		domain,
		filetype,
		filetype)
	❽ search := fmt.Sprintf("http://www.bing.com/search?q=%s", url.QueryEscape(q))
	doc, err := goquery.NewDocument(search)❾
	if err != nil {
		log.Panicln(err)
	}

	s := "html body div#b_content ol#b_results li.b_algo div.b_title h2"
	❿ doc.Find(s).Each(handler)
}
```

*清单 3-22：抓取 Bing 结果并解析文档元数据（[/ch-3/bing-metadata/client/main.go](https://github.com/blackhat-go/bhg/blob/master/ch-3/bing-metadata/client/main.go)）*

你创建了两个函数。第一个是 `handler()`，它接受一个 `goquery.Selection` 实例 ❶（在本例中，它将由锚点 HTML 元素填充），并查找和提取 `href` 属性 ❷。该属性包含指向 Bing 搜索所返回文档的直接链接。随后，代码使用该 URL 发出 GET 请求来检索文档 ❸。假设没有出错，接着读取响应体 ❹，并用它创建 `zip.Reader` ❺。回想一下，你之前在 `metadata` 包中创建的 `NewProperties()` 函数需要一个 `zip.Reader`。现在你有了合适的数据类型，把它传给该函数 ❻，属性就会从文件中填充出来并打印到屏幕上。

`main()` 函数引导并控制整个流程；你通过命令行参数向它传入域名和文件类型。然后，该函数使用这些输入数据构建带有适当过滤器的 Bing 查询 ❼。过滤字符串被编码后用于构建完整的 Bing 搜索 URL ❽。搜索请求通过 `goquery.NewDocument()` 函数发送，该函数隐式地发出 HTTP GET 请求，并返回 HTML 响应文档的 `goquery` 友好表示 ❾。该文档可以用 `goquery` 来检查。最后，使用你通过浏览器开发者工具识别出的 HTML 元素选择器字符串，查找并遍历匹配的 HTML 元素 ❿。对每个匹配的元素，都会调用你的 `handler()` 函数。

运行这段代码的示例输出类似如下：

```bash
$ go run main.go nytimes.com docx
0: http://graphics8.nytimes.com/packages/pdf/2012NAIHSAnnualHIVReport041713.docx
2020/12/21 11:53:50     Jonathan V. Iralu     Dan Frosch - Microsoft Macintosh Word 2010
1: http://www.nytimes.com/packages/pdf/business/Announcement.docx
2020/12/21 11:53:51     agouser               agouser - Microsoft Office Outlook 2007
2: http://www.nytimes.com/packages/pdf/business/DOCXIndictment.docx
2020/12/21 11:53:51     AGO                   Gonder, Nanci - Microsoft Office Word 2007
3: http://www.nytimes.com/packages/pdf/business/BrownIndictment.docx
2020/12/21 11:53:51     AGO                   Gonder, Nanci - Microsoft Office Word 2007
4: http://graphics8.nytimes.com/packages/pdf/health/Introduction.docx
2020/12/21 11:53:51     Oberg, Amanda M       Karen Barrow - Microsoft Macintosh Word 2010
```

现在，你可以针对某个特定域，搜索并提取所有 Open XML 文件的文档元数据了。我鼓励你扩展这个示例：加入遍历 Bing 多页搜索结果的逻辑，支持 Open XML 之外的其他文件类型，并改进代码，使其能并发下载已识别出的文件。

## 总结

本章向你介绍了 Go 中基本的 HTTP 概念，你用它们创建了与远程 API 交互的可用工具，并抓取了任意的 HTML 数据。在下一章中，你将继续 HTTP 这一主题，学习创建服务器而非客户端。
