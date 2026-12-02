# 第10章：Go 插件和可扩展工具

## 摘要

许多安全工具都构建为框架（framework）：核心组件带有一层抽象，使你可以轻松扩展其功能。仔细想想，这对安全从业人员其实很有意义。这个行业一直在变化，社区不断发明新的漏洞利用和规避检测的技术，形成一个高度动态且有些难以预测的局面。而借助插件和扩展，工具开发者可以在一定程度上让产品不过时：重用工具的核心组件，免去繁琐的重写，通过可插拔的系统从容应对行业的演进。

这一点，加上社区的大量参与，可以说正是 Metasploit Framework 能够历久弥新的原因。甚至连 Tenable 这样的商业公司，也看到了可扩展产品的价值：Tenable 在其 Nessus 漏洞扫描器中，依靠基于插件的系统来执行特征检查。

在本章中，你将用 Go 创建两个漏洞扫描器扩展。首先使用 Go 原生的插件系统，并显式地把代码编译为共享对象；然后使用嵌入式的 Lua 系统重新构建同一个插件，Lua 的这种方式比 Go 原生插件系统出现得更早。请记住，与用 Java、Python 等其他语言创建插件不同，在 Go 中创建插件是一个相当新的机制。Go 从 1.8 版本开始才原生支持插件，而直到 1.10 版本，才可以把插件创建为 Windows 动态链接库（DLL）。请确保你使用的是最新版本的 Go，这样本章的所有示例才能按预期运行。

## 使用 Go 原生插件系统

在 Go 1.8 之前，这门语言不支持插件，也不支持运行时动态扩展代码。Java 等语言允许程序在执行时加载类文件或 JAR 文件，实例化导入的类型并调用其函数，而 Go 没有提供这样的便利。虽然有时可以通过接口实现等方式扩展功能，但你无法真正动态地加载并执行代码本身，必须在编译期就把它正确地包含进来。例如，下面这段 Java 代码从文件中动态加载一个类，实例化该类，并在实例上调用 `someMethod()`，当时在 Go 中无法复现这种功能：

```java
File file = new File("/path/to/classes/");
URL[] urls = new URL[]{file.toURL()};
ClassLoader cl = new URLClassLoader(urls);
Class clazz = cl.loadClass("com.example.MyClass");
clazz.getConstructor().newInstance().someMethod();
```

幸运的是，较新版本的 Go 能够模拟这一功能，允许开发者显式地把代码编译为插件使用。不过仍有限制：具体来说，在 1.10 版本之前，插件系统只能在 Linux 上工作，所以你只能把可扩展框架部署在 Linux 上。

Go 的插件在构建过程中以共享对象的形式创建。要生成共享对象，输入下面的构建命令，把 `plugin` 作为 `buildmode` 选项的值：

```bash
$ go build -buildmode=plugin
```

或者，要构建 Windows DLL，使用 `c-shared` 作为 `buildmode` 选项：

```bash
$ go build -buildmode=c-shared
```

要构建 Windows DLL，你的程序必须遵循某些导出函数的约定，还必须导入 C 库。这些细节留给你自己去研究。本章基本只关注 Linux 版本的插件，因为我们会在第 12 章演示如何加载和使用 DLL。

编译成 DLL 或共享对象之后，另一个程序就可以在运行时加载并使用这个插件，所有导出的函数都可以访问。要与共享对象导出的功能交互，你需要使用 Go 的 `plugin` 包，其功能简单明了。使用插件的步骤如下：

1. 调用 `plugin.Open(filename string)` 打开共享对象文件，创建一个 `*plugin.Plugin` 实例。
2. 在 `*plugin.Plugin` 实例上调用 `Lookup(symbolName string)`，按名称检索一个 Symbol（即导出的变量或函数）。
3. 使用类型断言，把泛型的 Symbol 转换为程序期望的类型。
4. 按需使用转换后得到的对象。

你可能已经注意到，调用 `Lookup()` 需要使用方提供符号名。这意味着使用方必须有一套预先定义、并且最好公开的命名方案。可以把它看作一种定义好的 API 或通用接口，插件需要遵循它。如果没有标准的命名方案，每增加一个新插件都要修改使用方的代码，这就违背了基于插件的系统的初衷。

在接下来的示例中，你应当让插件定义一个名为 `New()` 的导出函数，它返回某个特定的接口类型。这样就可以把引导过程标准化。拿到一个接口的句柄后，我们就能以可预期的方式调用对象上的函数。

现在开始创建可插拔的漏洞扫描器。每个插件实现各自的特征检查逻辑，主扫描器代码则通过读取文件系统上某个目录中的插件来启动整个流程。为此，你需要两个独立的仓库：一个放插件，另一个放使用这些插件的主程序。

### 创建主程序

先从主程序开始，之后再把插件挂接上去。这有助于你理解编写插件的过程。按下面所示设置仓库的目录结构：

```text
$ tree
.
--- cmd
    --- scanner
        --- main.go
--- plugins
--- scanner
    --- scanner.go
```

`cmd/scanner/main.go` 文件是你的命令行工具，它会加载插件并发起扫描。`plugins` 目录包含所有共享对象，你会动态加载它们，来调用各种漏洞特征检查。`scanner/scanner.go` 文件用来定义插件和主扫描器共用的数据类型。把这些数据放进单独的包里，使用起来会更方便一些。

清单 10-1 展示了 `scanner.go` 文件的内容。（所有以 `/` 为根路径给出的代码清单，都位于 GitHub 仓库 `https://github.com/blackhat-go/bhg/` 中。）

```go
package scanner

// Scanner defines an interface to which all checks adhere
❶ type Checker interface {
	❷ Check(host string, port uint64) *Result
}

// Result defines the outcome of a check
❸ type Result struct {
	Vulnerable bool
	Details    string
}
```

*清单 10-1：定义核心扫描器类型（[/ch-10/plugin-core/scanner/scanner.go](https://github.com/blackhat-go/bhg/blob/master/ch-10/plugin-core/scanner/scanner.go)）*

在这个名为 `scanner` 的包中，你定义了两个类型。第一个是名为 `Checker` 的接口 ❶。该接口定义了唯一的方法 `Check()` ❷，它接收主机和端口两个参数，返回一个指向 `Result` 的指针。`Result` 类型被定义为结构体 ❸，用来记录检查的结果：服务是否存在漏洞？在记录、验证或利用该缺陷时，有哪些相关的细节？

你可以把这个接口看作某种契约或蓝图：只要返回指向 `Result` 的指针，插件就可以随意实现 `Check()` 函数。插件的具体实现逻辑取决于各自的漏洞检查逻辑。例如，检查 Java 反序列化问题的插件可以发出相应的 HTTP 调用，而检查 SSH 默认凭证的插件可以对 SSH 服务发起密码猜测攻击。这就是抽象的力量！

接下来看一下使用这些插件的 `cmd/scanner/main.go`（清单 10-2）。

```go
const PluginsDir = "../../plugins/" ❶

func main() {
	var (
		files []os.FileInfo
		err   error
		p     *plugin.Plugin
		n     plugin.Symbol
		check scanner.Checker
		res   *scanner.Result
	)
	if files, err = ioutil.ReadDir(PluginsDir) ❷; err != nil {
		log.Fatalln(err)
	}

	for idx := range files { ❸
		fmt.Println("Found plugin: " + files[idx].Name())
		if p, err = plugin.Open(PluginsDir + "/" + files[idx].Name()) ❹; err != nil {
			log.Fatalln(err)
		}

		if n, err = p.Lookup("New") ❺; err != nil {
			log.Fatalln(err)
		}

		newFunc, ok := n.(func() scanner.Checker) ❻
		if !ok {
			log.Fatalln("Plugin entry point is no good. Expecting: func New() scanner.Checker{ ... }")
		}
		check = newFunc() ❼
		res = check.Check("10.0.1.20", 8080) ❽
		if res.Vulnerable { ❾
			log.Println("Host is vulnerable: " + res.Details)
		} else {
			log.Println("Host is NOT vulnerable")
		}
	}
}
```

*清单 10-2：运行插件的扫描器客户端（[/ch-10/plugin-core/cmd/scanner/main.go](https://github.com/blackhat-go/bhg/blob/master/ch-10/plugin-core/cmd/scanner/main.go)）*

代码首先定义了插件所在的位置 ❶。这里是硬编码的，你当然可以改进代码，让它从参数或环境变量中读取这个值。接着用这个变量调用 `ioutil.ReadDir(PluginsDir)` 获取文件列表 ❷，然后遍历每个插件文件 ❸。对每个文件，使用 Go 的 `plugin` 包，通过调用 `plugin.Open()` 读取插件 ❹。如果成功，就会得到一个 `*plugin.Plugin` 实例，把它赋值给变量 `p`。然后调用 `p.Lookup("New")`，在插件中查找名为 `New` 的符号 ❺。

正如前面的概述中提到的，这种符号查找约定要求主程序以参数的形式提供符号的明确名称，也就是说，你期望插件中有一个同名的导出符号。在本例中，主程序查找的是名为 `New` 的符号。此外，你很快就会看到，代码期望这个符号是一个函数，它返回前一节讨论过的 `scanner.Checker` 接口的具体实现。

假定插件中有名为 `New` 的符号，接下来对该符号做类型断言，尝试把它转换为 `func() scanner.Checker` 类型 ❻。也就是说，你期望这个符号是一个函数，它返回实现了 `scanner.Checker` 的对象。把转换后的值赋给名为 `newFunc` 的变量，然后调用它，并把返回值赋给变量 `check` ❼。多亏了类型断言，你知道 `check` 满足 `scanner.Checker` 接口，所以它一定实现了 `Check()` 函数。传入目标主机和端口，调用该函数 ❽。返回的结果是 `*scanner.Result`，用变量 `res` 接收，并通过检查它来判断服务是否存在漏洞 ❾。

注意，这个过程是通用的：它利用类型断言和接口构建了一种结构，通过它可以动态地调用插件。代码中没有任何内容专属于某个漏洞特征，或者某种检查漏洞是否存在的方法。相反，你已经把功能抽象到了这样的程度：插件开发者可以创建独立的插件来完成各自的工作单元，而不必了解其他插件，甚至不必深入了解使用它们的应用程序。插件作者唯一需要关心的，就是正确地创建导出的 `New()` 函数，以及一个实现 `scanner.Checker` 的类型。下面来看一个正是这样做的插件。

### 构建密码猜测插件

这个插件（清单 10-3）对 Apache Tomcat Manager 登录入口发起密码猜测攻击。这个入口是攻击者的最爱，因为它常被配置为接受容易猜到的凭证。有了有效凭证，攻击者就能在底层系统上可靠地执行任意代码，对攻击者来说是一次轻松的胜利。

在审查代码时，我们不会介绍漏洞测试的具体细节，因为它实际上只是向特定 URL 发出的一系列 HTTP 请求。我们主要关注如何满足可插拔扫描器的接口要求。

```go
import (
	// Some snipped for brevity
	"github.com/bhg/ch-10/plugin-core/scanner" ❶
)

var Users = []string{"admin", "manager", "tomcat"}
var Passwords = []string{"admin", "manager", "tomcat", "password"}

// TomcatChecker implements the scanner.Check interface. Used for guessing Tomcat creds
type TomcatChecker struct{} ❷

// Check attempts to identify guessable Tomcat credentials
func (c *TomcatChecker) Check(host string, port uint64) *scanner.Result { ❸
	var (
		resp   *http.Response
		err    error
		url    string
		res    *scanner.Result
		client *http.Client
		req    *http.Request
	)
	log.Println("Checking for Tomcat Manager...")
	res = new(scanner.Result) ❹
	url = fmt.Sprintf("http://%s:%d/manager/html", host, port)
	if resp, err = http.Head(url); err != nil {
		log.Printf("HEAD request failed: %s\n", err)
		return res
	}
	log.Println("Host responded to /manager/html request")
	// Got a response back, check if authentication required
	if resp.StatusCode != http.StatusUnauthorized || resp.Header.Get("WWW-Authenticate") == "" {
		log.Println("Target doesn't appear to require Basic auth.")
		return res
	}

	// Appears authentication is required. Assuming Tomcat manager. Guess passwords...
	log.Println("Host requires authentication. Proceeding with password guessing...")
	client = new(http.Client)
	if req, err = http.NewRequest("GET", url, nil); err != nil {
		log.Println("Unable to build GET request")
		return res
	}
	for _, user := range Users {
		for _, password := range Passwords {
			req.SetBasicAuth(user, password)
			if resp, err = client.Do(req); err != nil {
				log.Println("Unable to send GET request")
				continue
			}
			if resp.StatusCode == http.StatusOK { ❺
				res.Vulnerable = true
				res.Details = fmt.Sprintf("Valid credentials found - %s:%s", user, password)
				return res
			}
		}
	}
	return res
}

// New is the entry point required by the scanner
func New() scanner.Checker { ❻
	return new(TomcatChecker)
}
```

*清单 10-3：以原生方式创建 Tomcat 凭证猜测插件（[/ch-10/plugin-tomcat/main.go](https://github.com/blackhat-go/bhg/blob/master/ch-10/plugin-tomcat/main.go)）*

首先，你需要导入前面详细介绍过的 `scanner` 包 ❶。这个包定义了 `Checker` 接口和你要构建的 `Result` 结构体。要创建 `Checker` 的实现，先定义一个名为 `TomcatChecker` 的空结构体类型 ❷。为了满足 `Checker` 接口的实现要求，创建一个与所需签名 `Check(host string, port uint64) *scanner.Result` 相匹配的方法 ❸。你在这个方法中执行所有自定义的漏洞检查逻辑。

由于需要返回 `*scanner.Result`，你先初始化一个，赋值给名为 `res` 的变量 ❹。如果条件满足，即检查验证了存在可猜测的凭证，漏洞得到确认 ❺，就把 `res.Vulnerable` 设置为 `true`，并把 `res.Details` 设置为包含所发现凭证的消息。如果没有发现漏洞，返回的实例中 `res.Vulnerable` 会保持默认状态 `false`。

最后，你定义了必需的导出函数 `New() scanner.Checker` ❻。它符合扫描器调用 `Lookup()` 时设定的预期，也符合实例化插件所定义的 `TomcatChecker` 所需的类型断言和转换。这个基本的入口点只是返回一个新的 `*TomcatChecker`（由于它实现了必需的 `Check()` 方法，所以它恰好就是一个 `scanner.Checker`）。

### 运行扫描器

现在插件和使用它的主程序都已创建完毕，接下来编译插件，使用 `-o` 选项把编译出的共享对象输出到扫描器的插件目录：

```bash
$ go build -buildmode=plugin -o /path/to/plugins/tomcat.so
```

然后运行扫描器（`cmd/scanner/main.go`），确认它能识别并加载插件，并执行插件的 `Check()` 方法：

```bash
$ go run main.go
Found plugin: tomcat.so
2020/01/15 15:45:18 Checking for Tomcat Manager...
2020/01/15 15:45:18 Host responded to /manager/html request
2020/01/15 15:45:18 Host requires authentication. Proceeding with password guessing...
2020/01/15 15:45:18 Host is vulnerable: Valid credentials found - tomcat:tomcat
```

看到了吗？成功了！扫描器能够调用插件中的代码。你可以往插件目录里放任意数量的其他插件，扫描器会尝试读取每一个插件并启动其漏洞检查功能。

我们开发的代码还有不少可以改进的地方，这些改进留给你作为练习。建议你尝试以下几项：

1. 创建一个检查其他漏洞的插件。
2. 增加动态提供主机列表及其开放端口的功能，以便进行更广泛的测试。
3. 增强代码，使其只调用适用的插件。目前代码会对给定的主机和端口调用所有插件，这并不理想。例如，如果目标端口不是 HTTP 或 HTTPS，你就不会想调用 Tomcat 检查。
4. 把插件系统改造为在 Windows 上运行，使用 DLL 作为插件类型。

在下一节中，你将在另一种非官方的插件系统 Lua 中，构建同样的漏洞检查插件。

## 用 Lua 构建插件

使用 Go 原生的 `buildmode` 特性来创建可插拔程序有一些局限，特别是它的可移植性不太好，也就是说，插件可能无法很好地交叉编译。在本节中，我们将介绍一种克服这一缺陷的办法：改用 Lua 来创建插件。Lua 是一种用来扩展各种工具的脚本语言，它本身易于嵌入、功能强大、速度快，而且文档完善。Nmap 和 Wireshark 等安全工具就用它来创建插件，和我们现在要做的一样。更多信息请参阅官方网站 [https://www.lua.org/](https://www.lua.org/)。

要在 Go 中使用 Lua，你需要使用第三方包 `gopher-lua`，它能够直接在 Go 中编译并执行 Lua 脚本。输入下面的命令把它安装到系统上：

```bash
$ go get github.com/yuin/gopher-lua
```

现在要提醒你，可移植性的代价是复杂度的增加。这是因为 Lua 没有隐式的方式去调用你的程序或各种 Go 包中的函数，也不了解你的数据类型。为了解决这个问题，你必须在两种设计模式中选择一种：

1. 调用 Lua 插件中的单一入口点，让插件通过其他 Lua 包去调用任何辅助方法（比如发出 HTTP 请求所需的那些）。这样主程序会很简单，但会降低可移植性，还可能让依赖管理变成一场噩梦。例如，如果某个 Lua 插件需要一个没有作为 Lua 核心包安装的第三方依赖，会怎么样？把插件移到另一个系统上时，它就会失效。同样，如果两个插件需要同一个包的不同版本，又该怎么办？
2. 在主程序中，把辅助函数（例如 `net/http` 包中的函数）封装起来，对外暴露一个外观（façade），插件通过它与主程序交互。当然，这需要你编写大量代码来暴露所有的 Go 函数和类型。不过，代码一旦写好，插件就能以一致的方式复用它。此外，你多少可以不必担心使用第一种设计模式时会遇到的 Lua 依赖问题（当然，插件作者仍有可能使用第三方库而把某些东西弄坏）。

本节余下的部分将采用第二种设计模式：封装你的 Go 函数，暴露出一个 Lua 插件可以访问的外观。这是两种方案中较好的一种（而且，façade 这个词听起来就像你在构建什么非常高级的东西）。

在这个练习中，加载并运行插件的引导性核心 Go 代码都放在一个文件里。为了简单起见，我们特意去掉了 `https://github.com/yuin/gopher-lua/` 示例中使用的一些模式，因为我们觉得其中一些模式（比如使用用户自定义类型）会降低代码的可读性。在实际实现中，为了获得更好的灵活性，你很可能会想采用其中的一些模式，也会想加入更完善的错误检查和类型检查。

你的主程序将定义发出 HTTP GET 和 HEAD 请求的函数，把这些函数注册到 Lua 虚拟机（VM）中，然后从指定的插件目录加载并执行 Lua 脚本。你将构建与上一节相同的 Tomcat 密码猜测插件，这样就能对比两个版本。

### 创建 `head()` HTTP 函数

从主程序开始。首先来看 `head()` HTTP 函数，它封装了对 Go `net/http` 包的调用（清单 10-4）。

```go
func head(l *lua.LState ❶) int {
	var (
		host string
		port uint64
		path string
		resp *http.Response
		err  error
		url  string
	)
	❷ host = l.CheckString(1)
	port = uint64(l.CheckInt64(2))
	path = l.CheckString(3)
	url = fmt.Sprintf("http://%s:%d/%s", host, port, path)
	if resp, err = http.Head(url); err != nil {
		❸ l.Push(lua.LNumber(0))
		l.Push(lua.LBool(false))
		l.Push(lua.LString(fmt.Sprintf("Request failed: %s", err)))
		❹ return 3
	}
	❺ l.Push(lua.LNumber(resp.StatusCode))
	l.Push(lua.LBool(resp.Header.Get("WWW-Authenticate") != ""))
	l.Push(lua.LString(""))
	❻ return 3
}
```

*清单 10-4：为 Lua 创建 `head()` 函数（[/ch-10/lua-core/cmd/scanner/main.go](https://github.com/blackhat-go/bhg/blob/master/ch-10/lua-core/cmd/scanner/main.go)）*

首先要注意，`head()` 函数接收一个指向 `lua.LState` 对象的指针，并返回一个 `int` ❶。这是任何要注册到 Lua VM 的函数所需的签名。`lua.LState` 类型维护着 VM 的运行状态，包括传入 Lua 的参数和从 Go 返回的值，稍后你就会看到。由于返回值包含在 `lua.LState` 实例中，`int` 返回类型表示返回值的个数。这样，你的 Lua 插件就能读取并使用这些返回值。

由于 `lua.LState` 对象 `l` 包含传给函数的所有参数，你通过调用 `l.CheckString()` 和 `l.CheckInt64()` 来读取数据 ❷。（虽然我们的示例用不到，但还有其他 `Check*` 函数，用来处理其他预期的数据类型。）这些函数接收一个整数值，作为所需参数的索引。与从 0 开始索引的 Go 切片不同，Lua 的索引从 1 开始。因此，调用 `l.CheckString(1)` 会获取 Lua 函数调用中提供的第一个参数，并期望它是字符串。你对每个预期的参数都这样做，传入预期值对应的正确索引。对于 `head()` 函数，你期望 Lua 以 `head(host, port, path)` 的形式调用它，其中 `host` 和 `path` 是字符串，`port` 是整数。在更健壮的实现中，你需要在这里增加额外的检查，确保提供的数据有效。

函数接着发出 HTTP HEAD 请求并做一些错误检查。为了向 Lua 调用方返回值，你调用 `l.Push()`，传入一个满足 `lua.LValue` 接口类型的对象，把值压入 `lua.LState` ❸。`gopher-lua` 包中有好几种实现该接口的类型，例如只需调用 `lua.LNumber(0)` 和 `lua.LBool(false)`，就能创建数值和布尔类型的返回值。

在这个例子中，你返回三个值：第一个是 HTTP 状态码，第二个表示服务器是否需要基本认证，第三个是错误信息。我们选择在发生错误时把状态码设为 0。然后返回 3，也就是你压入 `LState` 实例的元素个数 ❹。如果调用 `http.Head()` 没有产生错误，就把返回值压入 `LState` ❺，这次带上有效的状态码，然后检查基本认证并返回 3 ❻。

### 创建 `get()` 函数

接下来创建 `get()` 函数，它和前面的例子一样，封装 `net/http` 包的功能，不过这次发出的是 HTTP GET 请求。除此之外，`get()` 函数与 `head()` 函数一样，都是向目标端点发出 HTTP 请求，结构相当相似。输入清单 10-5 中的代码。

```go
func get(l *lua.LState) int {
	var (
		host     string
		port     uint64
		username string
		password string
		path     string
		resp     *http.Response
		err      error
		url      string
		client   *http.Client
		req      *http.Request
	)
	host = l.CheckString(1)
	port = uint64(l.CheckInt64(2))
	❶ username = l.CheckString(3)
	password = l.CheckString(4)
	path = l.CheckString(5)
	url = fmt.Sprintf("http://%s:%d/%s", host, port, path)
	client = new(http.Client)
	if req, err = http.NewRequest("GET", url, nil); err != nil {
		l.Push(lua.LNumber(0))
		l.Push(lua.LBool(false))
		l.Push(lua.LString(fmt.Sprintf("Unable to build GET request: %s", err)))
		return 3
	}
	if username != "" || password != "" {
		// Assume Basic Auth is required since user and/or password is set
		req.SetBasicAuth(username, password)
	}
	if resp, err = client.Do(req); err != nil {
		l.Push(lua.LNumber(0))
		l.Push(lua.LBool(false))
		l.Push(lua.LString(fmt.Sprintf("Unable to send GET request: %s", err)))
		return 3
	}
	l.Push(lua.LNumber(resp.StatusCode))
	l.Push(lua.LBool(false))
	l.Push(lua.LString(""))
	return 3
}
```

*清单 10-5：为 Lua 创建 `get()` 函数（[/ch-10/lua-core/cmd/scanner/main.go](https://github.com/blackhat-go/bhg/blob/master/ch-10/lua-core/cmd/scanner/main.go)）*

与 `head()` 的实现非常相似，`get()` 函数同样返回三个值：状态码、表示要访问的系统是否需要基本认证的值，以及错误信息。这两个函数唯一真正的区别是，`get()` 函数接收两个额外的字符串参数：用户名和密码 ❶。只要其中任何一个不是空字符串，就假定需要执行基本认证。

现在，你们中有些人可能在想，这样的实现特定得有些奇怪，几乎抵消了插件系统的灵活性、可复用性和可移植性。这些函数仿佛是为某个非常具体的用例（即检查基本认证）而设计的，而不是通用的。毕竟，为什么不返回响应体或 HTTP 头呢？同样，比如说，为什么不接受更完善的参数来设置 cookie、其他 HTTP 头，或者发出带请求体的 POST 请求呢？

答案是简单。这里的实现可以作为构建更健壮方案的起点。然而，创建那样的方案是一项更大的工作，而且在摸索实现细节的过程中，你很可能会迷失代码的目的。因此，我们选择用更基础、更不灵活的方式来实现，让通用的基础概念更容易理解。改进后的实现很可能会暴露复杂的用户自定义类型，用来更完整地表示例如 `http.Request` 和 `http.Response` 类型。这样，你就不必从 Lua 接收和返回多个参数，而可以简化函数签名，减少接收和返回的参数数量。我们鼓励你把这个挑战当作练习来完成，修改代码，使其接收和返回用户自定义的结构体，而不是原始类型。

### 向 Lua VM 注册函数

到目前为止，你已经围绕要使用的 `net/http` 调用实现了封装函数，并创建了这些函数，以便 `gopher-lua` 可以使用它们。不过，你还需要把这些函数真正注册到 Lua VM 中。清单 10-6 中的函数集中完成这一注册过程。

```go
❶ const LuaHttpTypeName = "http"
func register(l *lua.LState) {
	❷ mt := l.NewTypeMetatable(LuaHttpTypeName)
	❸ l.SetGlobal("http", mt)
	// static attributes
	❹ l.SetField(mt, "head", l.NewFunction(head))
	l.SetField(mt, "get", l.NewFunction(get))
}
```

*清单 10-6：向 Lua 注册插件（[/ch-10/lua-core/cmd/scanner/main.go](https://github.com/blackhat-go/bhg/blob/master/ch-10/lua-core/cmd/scanner/main.go)）*

首先定义一个常量，用来唯一标识你在 Lua 中创建的命名空间 ❶。这里使用 `http`，因为这正是你要暴露的功能。在 `register()` 函数中，接收一个指向 `lua.LState` 的指针，并使用这个命名空间常量，通过调用 `l.NewTypeMetatable()` 创建一个新的 Lua 类型 ❷。你将用这个元表（metatable）来跟踪 Lua 可用的类型和函数。

然后，在元表上注册全局名称 `http` ❸。这使得 `http` 这个隐式的包名对 Lua VM 可用。在同一个元表上，你还通过调用 `l.SetField()` 注册了两个字段 ❹，也就是定义了两个在 `http` 命名空间下可用的静态函数 `head()` 和 `get()`。由于它们是静态的，在 Lua 中可以直接通过 `http.get()` 和 `http.head()` 调用，而不必创建 `http` 类型的实例。

正如你在 `SetField()` 调用中可能注意到的，第三个参数是处理 Lua 调用的目标函数，在这里就是你之前实现的 `get()` 和 `head()` 函数。它们被包在对 `l.NewFunction()` 的调用中，该函数接收形如 `func(*LState) int` 的函数，这正是你定义 `get()` 和 `head()` 的形式，并返回 `*lua.LFunction`。由于我们一下子引入了许多数据类型，而你可能对 `gopher-lua` 还不熟悉，这部分可能会有点让人应接不暇。只需明白一点：这个函数注册了全局命名空间和函数名，并在这些函数名与你的 Go 函数之间建立了映射。

### 编写 `main()` 函数

最后，你需要创建 `main()` 函数，由它来协调注册过程并执行插件（清单 10-7）。

```go
❶ const PluginsDir = "../../plugins"

func main() {
	var (
		l     *lua.LState
		files []os.FileInfo
		err   error
		f     string
	)
	❷ l = lua.NewState()
	defer l.Close()
	❸ register(l)
	❹ if files, err = ioutil.ReadDir(PluginsDir); err != nil {
		log.Fatalln(err)
	}

	❺ for idx := range files {
		fmt.Println("Found plugin: " + files[idx].Name())
		f = fmt.Sprintf("%s/%s", PluginsDir, files[idx].Name())
		❻ if err := l.DoFile(f); err != nil {
			log.Fatalln(err)
		}
	}
}
```

*清单 10-7：注册并调用 Lua 插件（[/ch-10/lua-core/cmd/scanner/main.go](https://github.com/blackhat-go/bhg/blob/master/ch-10/lua-core/cmd/scanner/main.go)）*

和 Go 示例中的 `main()` 函数一样，你硬编码了加载插件的目录位置 ❶。在 `main()` 函数中，调用 `lua.NewState()` 创建一个新的 `*lua.LState` 实例 ❷。这个实例是搭建 Lua VM、注册函数和类型、执行任意 Lua 脚本所需的关键对象。然后把这个指针传给你之前创建的 `register()` 函数 ❸，它会在该状态上注册自定义的 `http` 命名空间和函数。接着读取插件目录的内容 ❹，遍历目录中的每个文件 ❺。对每个文件调用 `l.DoFile(f)` ❻，其中 `f` 是文件的绝对路径（译注：原文如此；配套源码中 `PluginsDir` 是相对路径，`f` 实际是由它拼出的相对路径）。这个调用会在已注册了自定义类型和函数的 Lua 状态中执行文件内容。本质上，`DoFile()` 是 `gopher-lua` 提供的方式，让你能像执行独立的 Lua 脚本一样执行整个文件。

### 创建插件脚本

现在来看看用 Lua 编写的 Tomcat 插件脚本（清单 10-8）。

```lua
usernames = {"admin", "manager", "tomcat"}
passwords = {"admin", "manager", "tomcat", "password"}

status, basic, err = http.head("10.0.1.20", 8080, "/manager/html") ❶
if err ~= "" then
    print("[!] Error: "..err)
    return
end
if status ~= 401 or not basic then
    print("[!] Error: Endpoint does not require Basic Auth. Exiting.")
    return
end
print("[+] Endpoint requires Basic Auth. Proceeding with password guessing")
for i, username in ipairs(usernames) do
    for j, password in ipairs(passwords) do
        status, basic, err = http.get("10.0.1.20", 8080, username, password, "/manager/html") ❷
        if status == 200 then
            print("[+] Found creds - "..username..":"..password)
            return
        end
    end
end
```

*清单 10-8：用于 Tomcat 密码猜测的 Lua 插件（[/ch-10/lua-core/plugins/tomcat.lua](https://github.com/blackhat-go/bhg/blob/master/ch-10/lua-core/plugins/tomcat.lua)）*

不必太在意漏洞检查的逻辑。它与你用 Go 创建的插件逻辑基本相同：先用 HEAD 请求对应用程序做指纹识别，再对 Tomcat Manager 入口执行基本的密码猜测。我们重点说明其中两处值得注意的地方。

第一处是调用 `http.head("10.0.1.20", 8080, "/manager/html")` ❶。根据你在状态元表上做的全局和字段注册，你可以调用名为 `http.head()` 的函数而不会收到 Lua 错误。此外，你为这次调用提供了 `head()` 函数要从 `LState` 实例中读取的三个参数。这次 Lua 调用期望得到三个返回值，它们的数量和类型，与你退出 Go 函数之前压入 `LState` 的值一致。

第二处是调用 `http.get()` ❷，与调用 `http.head()` 类似。唯一真正的区别是，你向 `http.get()` 函数传入了用户名和密码参数。回头看你用 Go 实现的 `get()` 函数，就会发现我们正是从 `LState` 实例中读取这两个额外的字符串。

### 测试 Lua 插件

这个示例并不完美，还可以从其他设计考量中获益。但和大多数攻击性工具一样，最重要的是它能工作并解决问题。运行代码即可证明它确实按预期工作：

```bash
$ go run main.go
Found plugin: tomcat.lua
[+] Endpoint requires Basic Auth. Proceeding with password guessing
[+] Found creds - tomcat:tomcat
```

现在你有了一个基本可用的示例，我们鼓励你实现用户自定义类型来改进设计，这样就不必在函数之间传递冗长的参数列表。为此，你可能需要研究如何在结构体上注册实例方法，用来在 Lua 中设置和获取值，或者在特定的实例上调用方法。在这个过程中你会发现，代码会变得复杂得多，因为你要以对 Lua 友好的方式封装大量 Go 功能。

## 总结

和许多设计决策一样，解决问题的办法不止一种。无论是使用 Go 原生的插件系统，还是 Lua 这样的替代语言，你都必须权衡利弊。但不管采用哪种方式，你都可以轻松地扩展 Go 来构建功能丰富的安全框架，尤其是在它加入了原生插件系统之后。

在下一章中，我们将探讨内容丰富的密码学主题，演示各种实现和用例，然后构建一个 RC2 对称密钥暴力破解器。
