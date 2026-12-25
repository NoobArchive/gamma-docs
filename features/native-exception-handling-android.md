# Native 异常处理 (Android)

> 适用对象：Gamma ShellClient native 代码（`libShellClient.so`，非 Lua 层）。
> 主要结论来自《粉刷匠大作战》v1.3.3.4.7（`libShellClient.so` build-id
> `4f02bab4278c9b6884d3b43259a6e6f854843caf`）。
> 崩溃隐患清单见 [`../products/battleofpainter/crash-hazards.md`](../products/battleofpainter/crash-hazards.md)。

## 1. 结论摘要

Gamma ShellClient 的 native 崩溃处理并不是一套完整的异常/崩溃捕获系统，而是两条互相独立的路径：

1. **C++ 主动报错 `Gamma::GammaException`**：只用于引擎自身的初始化/资源/渲染/网络底层错误，格式化输出错误信息、源文件、编译日期时间、行号、函数名，然后按最后一个参数决定是否 `abort()`。游戏玩法逻辑（`CPlayer` / `CManor` / 协议 handler）不使用它。
2. **POSIX 信号处理器 `Gamma::CBaseApp::SigHandler`**：在 `CBaseApp::Init` 一开始安装；只处理一张硬编码信号表中的部分信号，其中 **`CGameAppClient::GetDumpSignal` 特意把 `SIGSEGV(11)` 从表中移除了**。所以大多数空指针崩溃连 `recv signal 11` 都不会打印，直接交给 Android `debuggerd` / tombstone。

信号处理器本身还依赖 Android 早已移除的 `libcorkscrew.so` 来 unwind 栈；在现代 Android 上即使命中它，通常也只剩几行日志、没有可用 backtrace。而且它在信号上下文里调用 iostream / 堆分配 / 符号化，**不是 async-signal-safe**，存在把崩溃变成卡死/无响应的风险。

这三点叠加起来，正好解释粉刷匠的两个现象：

- 几乎看不到 native 错误日志（SIGSEGV 不接管；接管的信号又 unwind 失败）；
- 空指针/野指针崩溃频发，但拿不到堆栈（只能靠 root 后的 tombstone 或注入 hook）。

---

## 2. 启动链路与安装时机

```
gamma_main (0x385b24)
  -> 构造全局 CGameAppClient (0x385944, 全局对象位于 0x5FFE28)
  -> CGameApp::Init (0x335da8)
       -> CBaseApp::Init (0x32ea24)
            -> 第一个虚调用 (**this)(this) = CBaseApp::InstallSigHandler (0x32dfb4)
               （在加载目录/配置、打开日志文件之前）
            -> 读取 client_config.xml / directory.xml
            -> OpenLogFile 后设置 AppLog/ErrLog、日志文件
  -> CBaseApp::Run (0x32e5d8)
```

要点：

- vtable 布局（`CBaseApp` vtable 对象指针从 `0x542b70` 开始）：
  `+0x00` = `InstallSigHandler`、`+0x04` = `GetDumpSignal`、
  `+0x08` = `GetIgnoreSignal`、`+0x0C` = `GetTerminateSignal`。
- 安装发生在 `CBaseApp::Init` 的最开头（`0x32ea5e` 处 `ldr r3,[this]; ldr r3,[r3]; blx r3`），
  因此在**日志系统配置完成之前**信号处理器就已就位；启动早期崩溃可能不会写入
  `CGameAppClient_*.log`。
- `CGameAppClient` 构造链
  `CGameAppClient::CGameAppClient -> CGameApp::CGameApp(..., true) ->
  CBaseAppEx::CBaseAppEx(this, "client_config.xml", 3, true, true, true) ->
  CBaseApp::CBaseApp(..., a5=true)`，把 `CBaseApp+232`（Dump 开关）默认设为 `true`。
- `CBaseApp::Init` 读取 `client_config.xml` 的 `<EnableDump>` 可覆盖 `CBaseApp+232`；
  1.3.3 的 `client_config.xml` 没有该节点，因此默认保持开启。
  `<OpenLogFile>` 在 1.3.3 中为 `1`，正常启动后会打开 `CGameAppClient_*.log` /
  `CGameAppClient_Err_*.log`。

---

## 3. 信号处理实现

### 3.1 相关符号（1.3.3）

| 地址 | 符号 | 作用 |
|---:|---|---|
| `0x27f560` | `Gamma::SSignalContext::OnSignal(int, siginfo*, void*)` | libc 信号入口，查 `g_SignalContext[sig]` 并跳转 |
| `0x27f580` | `Gamma::InstallSignalHandler(int, void(*)(int,void*))` | 登记 handler 数组并 `sigaction` |
| `0x27f638` | `Gamma::IgnoreSignal(int)` | `sigaction(sig, SIG_IGN)` |
| `0x27f6c8` | `Gamma::RaiseSignal(int)` | `raise()` thunk |
| `0x5fadfc` | `Gamma::g_SignalContext` | 255 项 `void*` 处理函数表 |
| `0x32dfb4` | `Gamma::CBaseApp::InstallSigHandler()` | 安装三组信号 |
| `0x32df08` | `Gamma::CBaseApp::GetDumpSignal(int*, uint)` | 基类 dump 信号表 |
| `0x32df5c` | `Gamma::CBaseApp::GetIgnoreSignal(int*, uint)` | 忽略信号表 |
| `0x32de8c` | `Gamma::CBaseApp::GetTerminateSignal(int*, uint)` | 终止信号表 |
| `0x387924` | `CGameAppClient::GetDumpSignal(int*, uint)` | 覆盖：从基类表中删除 `11 (SIGSEGV)` |
| `0x32e420` | `Gamma::CBaseApp::SigHandler(int, void*)` | 崩溃日志/栈打印 |
| `0x32e244` / `0x32e252` | 信号跳板 | `sub_32E252` -> `SigHandler`；`sub_32E244` -> 置退出标志 |

### 3.2 `InstallSignalHandler` 细节

- 把 handler 存入 `g_SignalContext[sig]`（仅 `sig <= 0xFE`）。
- 构造 `struct sigaction`：`sa_handler = SSignalContext::OnSignal`，
  `sa_flags = 0x80000004` = **`SA_SIGINFO | SA_RESETHAND`**。
  - 没有 `SA_ONSTACK`，也没有为信号另外申请备用栈；栈溢出/栈损坏类崩溃无法可靠处理。
  - 返回 `sigaction` 失败时会 `PrintStack` 并 `__cxa_throw("system call sigaction failed.")`。
- `SSignalContext::OnSignal` 的反汇编（`0x27f560`）：

  ```asm
  cmp   r0, #0xfe
  ...
  ldr   r3, [g_SignalContext, r0, lsl #2]
  cbz   r3, default
  mov   r1, r2          ; 只把 ucontext 传给 handler，siginfo 被丢掉
  pop.w {r4, lr}
  bx    r3
  ```

  即 handler 实际收到 `(sig, ucontext)`，不是标准 `siginfo_t*`。

### 3.3 三组信号表

`CBaseApp::InstallSigHandler` 按顺序安装：
`GetDumpSignal` → `GetIgnoreSignal` → `GetTerminateSignal`；同一信号后安装的会覆盖先安装的。

`CBaseApp::GetDumpSignal` 原始表：

```
16, 29, 30, 31, 4, 11, 6, 7, 5, 24, 25
```

`CGameAppClient::GetDumpSignal` 遍历该表，找到 `11` 后把表尾元素搬过来并 `result--`，**只删掉 `SIGSEGV`**。
因此实际进入 dump 路径的列表是：

```
16, 29, 30, 31, 4, 6, 7, 5, 24, 25
```

`GetIgnoreSignal` 表（设为 `SIG_IGN`）：

```
8, 3, 10, 12, 14, 26, 27, 29, 30, 1, 13
```

因为 ignore 在 dump 之后安装，`29 (SIGIO)` 和 `30 (SIGPWR)` 最终被忽略，dump handler 被覆盖。
`GetTerminateSignal` 表只有 `15 (SIGTERM)`，handler 是 `sub_32E244`：把 `CBaseApp+245`
置 1，下一次 `CBaseApp::UpdateOneFrame` 检查到该标志后调用 `Close()`（vtable+`0x4C`），
属于正常退出请求。

整理成名字：

| 分类 | 信号 | 最终行为 |
|---|---|---|
| 进入 `CBaseApp::SigHandler` | `4 SIGILL`、`5 SIGTRAP`、`6 SIGABRT`、`7 SIGBUS`、`16 SIGSTKFLT`、`24 SIGXCPU`、`25 SIGXFSZ`、`31 SIGSYS` | 打印日志 + 尝试打印栈 + `raise(9)` |
| 被忽略 | `1 SIGHUP`、`3 SIGQUIT`、`8 SIGFPE`、`10 SIGUSR1`、`12 SIGUSR2`、`13 SIGPIPE`、`14 SIGALRM`、`26 SIGVTALRM`、`27 SIGPROF`、`29 SIGIO`、`30 SIGPWR` | `SIG_IGN` |
| 正常退出 | `15 SIGTERM` | 置退出标志，下一帧 `Close()` |
| 未接管（走系统默认） | **`11 SIGSEGV`**、`2 SIGINT` 等其余信号 | Android/bionic 默认动作 / debuggerd tombstone |

**`SIGSEGV(11)` 被 `CGameAppClient::GetDumpSignal` 删除是 1.3.3 的关键行为。**
仅从代码能看到“删除”这一事实；目的无法从二进制确认（可能是为了避开 Android
debuggerd/某些设备上的递归信号问题，也可能只是未完成的调试配置）。但效果很明确：
所有空指针/野指针 SIGSEGV 都不会经过 Gamma 日志系统。

### 3.4 `CBaseApp::SigHandler`（`0x32e420`）流程

以进入 handler 的 `sig` 为参数：

1. `Gamma::GetLogStream()`：
   - 输出 `recv signal <sig>` 并 flush；
   - 输出 `Gen core dump with signal: <sig>` 并 flush。
2. 用 `time/localtime`、`CBaseApp` 中保存的版本字段、`getpid()` 拼出 core 文件名：

   ```c
   sprintf(buf, "%s_%d.%d.%d.%d.%d_%d_%4d-%02d-%02d-%02d.%02d.%02d.core", ...);
   ```

3. 如果 `CBaseApp+232`（EnableDump，默认 `1`）非 0，调用
   `Gamma::DebugGenMiniDump(ucontext, filename, enableFlag)`（`0x27d2d8`）。
   在 1.3.3 Android 版中该函数**什么 dump 都不生成**，只打印：

   ```text
   Cur Stack:<当前栈上局部地址的十进制值>
   ```

   文件名 `*.core` 只被算出并传入，实际没有使用。stub 日志里的
   `Cur Stack:2037253444`（`0x796e0544`）就是栈地址，不是调用栈，也不是 core 文件。
4. 调用 `Gamma::PrintStack(2048, 353, GetLogStream())`（`0x27d444`）：
   - `operator new[](4 * 2048)`；
   - `CGammaDebug::GetStack`（`0x26a198`）用 `unwind_backtrace` /
     `get_backtrace_symbols` 抓帧并过滤；
   - 逐帧输出 `[0xADDR]符号名`；第一帧后附加 `:353`（`353` 是 `SigHandler`
     传入的伪行号，不是实际源码行）。
5. `Gamma::RaiseSignal(9)` = `raise(SIGKILL)` 结束进程。
   - 不是重新抛出原信号；被接管的信号（如 SIGABRT）走完这里就被 `SIGKILL` 杀掉。
   - 不走 Android debuggerd 的 tombstone 生成路径；只有未接管的 SIGSEGV 等信号会生成 tombstone。

### 3.5 为什么现代 Android 上看不到 backtrace

`Gamma::CGammaDebug` 的构造函数（`0x26a0b4`）在 `CMgrInstance` 初始化时：

```c
v2 = dlopen("libcorkscrew.so", 0);
if (v2) {
    unwind_backtrace        = dlsym(v2, "unwind_backtrace");
    get_backtrace_symbols   = dlsym(v2, "get_backtrace_symbols");
    free_backtrace_symbols  = dlsym(v2, "free_backtrace_symbols");
}
```

`libcorkscrew.so` 是 Android 4.x/早期 5.x 的私有库，现代 Android 已移除
（tombstone 里能看到的是 `libbacktrace.so` / `libunwindstack.so`）。
`dlopen` 失败时三个函数指针全为 `NULL`，于是：

- `CGammaDebug::GetStack` 开头 `if (*(DWORD*)this == 0) return 0;` → 返回 0 帧；
- `PrintStack` 的循环一次都不执行，**没有任何符号化栈帧输出**；
- 即使人工调用 `DebugAddress2Symbol`，`this->get_backtrace_symbols == NULL`
  时也不会填符号名。

这和旧的 2018 年日志 `CGameAppClient_20180414_*.log` 里能打印完整符号栈的情况不同：
那份日志能打印出来是因为当时设备上还有 `libcorkscrew.so`。
在 re0hook 的 SIGILL 实测日志里只剩了 `recv signal 4` / `Gen core dump with signal: 4`
（以及可能的一行 `Cur Stack:` 地址），没有可用的 backtrace。

### 3.6 信号处理器本身的风险

- **非 async-signal-safe**：`SigHandler` 内部使用 C++ iostream、`operator new[]`、
  字符串/时间函数、`PrintStack`、`unwind_backtrace` 等。如果信号恰好打断
  malloc/log 锁或正在写日志的线程，handler 可能死锁或再次崩溃，表现为卡死/无响应，
  而不是干净退出。
- **没有备用信号栈**：`SA_ONSTACK` 未设置，栈溢出/栈指针被破坏时 handler 无法运行。
- **`SA_RESETHAND` 只对已安装信号有效**，且 SIGSEGV 根本没安装。
- `GetIgnoreSignal` 把 `SIGFPE` 等直接忽略，也会掩盖某些底层错误。
- 在信号里调用 `raise(9)` 直接 SIGKILL：被接管信号不会留下 tombstone，
  现场信息只剩 `recv signal` 日志（以及可能不存在的 backtrace）。

---

## 4. `Gamma::GammaException`（`0x27d538`）

它不是 C++ `throw`，而是一个普通函数/日志封装，真实参数是：

```c
GammaException(const char* msg, const char* file, const char* date,
               const char* time, uint line, const char* func, bool abortIt);
```

实际 ARM 调用约定：`r0=msg, r1=file, r2=date, r3=time`，栈上传
`line, func, abortIt`（IDA 反编译把第一个参数识别成 `this`，实际没有对象）。

行为：

1. 取 `file` 的 basename（`\`/`/` 都支持）；
2. 拼进 `TGammaStrStream`，字段依次为：`msg`、basename、`date`、`time`、
   `Line:<line>`、`func`；
3. 输出到 `Gamma::GetLogStream()`（**正常日志流**，不是 `_Err`）：

   ```text
   GammaException: 
   Can not support this device!!
   GammaGraphic.cpp
   Mar 26 2018
   08:47:26
   Line:22
   CreateGraphic
   ```

4. 若 `abortIt == true`，调用 `abort()` → 触发 SIGABRT → 进入上面的 `SigHandler`
   → 打印 `recv signal 6` 等 → `raise(9)`；若为 false 则只记录并返回。

### 4.1 调用点分布（1.3.3：37 个静态调用点）

全部位于引擎底层，**游戏逻辑里没有**：

- `CProfileMgr::CreateProfile`
- `CGraphicGL::OnSufaceChanged`、`CRenderTargetGL::OnRestore`、
  `CGraphic::CreateDefaultVertexFormat`、`CGraphic::DrawPrimitive`
- `Gamma::CreateGraphic`（`0x2b5b04`，例如 `CGraphic::Create` 返回
  `"Can not support this device!!"` / `"Can not CreateUtilRes"` 等）
- 各种顶点编解码模板
  `TVertexDecompress<1..8>::LoadVertex / SaveVetex`、`GetVertexSize`、
  `LoadVertex`、`SaveVetex`
- `CResourceContainer::AddRes`
- `CGConnecterTCP::Send`
- `CSyncDataDef::RegistSynBlock`

也就是说，玩法代码里的空指针、数组越界、UAF **不会**产生 `GammaException` 文本，
只会直接 SIGSEGV（且被放过）。

### 4.2 与 `_Err` 日志的关系

stub 里的 `CGameAppClient_Err_*.log` 堆栈来自错误路径**在调用 GammaException 之前**
主动执行的 `PrintStack(256, line, GetErrStream())`，不是 `GammaException` 自己打印的。
例如 `Gamma::CreateGraphic` 错误分支（`0x2b5b64` 起）：

```asm
bl    GetErrStream
movs  r1, #0x16               ; 行号 22
bl    PrintStack              ; PrintStack(256, 22, errStream) -> _Err 日志
...
ldr   r0, [error string]      ; "Can not support this device!!"
movs  r3, #1                  ; abortIt = true
bl    GammaException          ; 写正常日志流
```

`CGraphic::Create` 返回错误字符串，`Gamma::CreateGraphic` 负责 `PrintStack` 到
ErrStream 并调用 `GammaException`；`GammaException` 的输出只会在正常的
`CGameAppClient_*.log` 里。

### 4.3 其他引擎异常/断言

- 仍有少量 `__cxa_throw` 路径（`sigaction` 失败、`CGraphic::Create` 中图形线程
  创建失败、加载 `directory.xml` / 配置失败等），抛出字符串字面量；`gamma_main`
  与 `CAndroidApp::MainThread` 未见 catch，最终会走 `std::terminate` / `abort()`，
  同样落到 SIGABRT。
- `Gamma::_GlobalAssertDefault`（`0x27d278`）只是把
  `<expr> in file <file>:<line>` 写进日志流；断言回调可通过
  `SetGlobAssertFun` 替换，默认实现不负责中止。

---

## 5. Android 侧崩溃上报 SDK

Java 侧配置了盛大自己的崩溃上报（`assets/submit_data_config.json`，
`operation_type:3` 对应 crash report 端点 `bu-cra-report.sdo.com`），
native 通过 `CAndroidSDKInterface::Init`（`0x3c6858`）绑定 JNI 方法
`SetCrashJNIInfo`、`InitCrashSubmitDataConfig`、`InvokeCrashHandler`，
登录/支付路径通过 `GCrashSetUserID` 设置用户 ID。

这些只是 SDK 的 JNI 接口；**Gamma 的 native 信号处理器不调用它们**。
SIGSEGV/野指针发生在 native 时进程直接被系统杀掉，这套上报是否记录取决于
Java/第三方 SDK 实现，不是本章讨论的 native 异常处理链路。

---

## 6. 为什么“几乎没有错误日志”

按优先级归纳：

1. **SIGSEGV 不在 dump 信号表里**：`CGameAppClient::GetDumpSignal` 删除 `11`，
   空指针崩溃不会打印 `recv signal 11`，也不会有 `GammaException`。
2. **`libcorkscrew.so` 缺失**：即使信号被接管（例如 SIGABRT/SIGILL），
   `CGammaDebug::GetStack` 直接返回 0，backtrace 为空；只剩
   `recv signal N` / `Gen core dump with signal: N`（和最多一行 `Cur Stack:<栈地址>`）。
3. **`DebugGenMiniDump` 不生成文件**：所谓 core dump 只是打印一个十进制栈地址。
4. **信号处理在 `Init` 最开头安装，但日志文件系统在 `Init` 后面才配置**：启动早期
   崩溃可能没有日志文件可写。
5. **`GammaException` 只覆盖引擎底层**：既不覆盖玩法逻辑，也不会用于空指针防御。
6. **handler 自身非 async-signal-safe**：崩溃时可能卡死，被系统按 ANR/无响应杀掉，
   既不落日志也不落 tombstone。
7. **tombstone 符号化门槛**：真机需要 root + 关 SELinux/`setenforce 0` 才能看到
   完整符号；模拟器（Houdini）下崩溃 PC 常落在翻译缓存匿名段，需要靠寄存器/栈上的
   guest 返回地址换算到 `libShellClient.so` 偏移（Re0 的 `parse_tb.py` 就是按这个思路做的）。

---

## 7. 现场日志示例（2018 年 v1.3.2.4 / MuMu Android 4.4）

以下为历史日志（当时 `libcorkscrew` 可用），保留了 `GammaException` 与 SIGABRT
处理器的完整输出，可用来对照上面的流程。

`CGameAppClient_20180414_0_7022.log`：

```text
(裁剪末尾)
2018-04-14_13:38:06-       626 CApp::OnMainWndCreated() end......	625
2018-04-14_13:38:06-       626 CApp::OnRendererCreated() start......	626
2018-04-14_13:38:06-       629 Android graphic Create!
2018-04-14_13:38:06-       698 WriteCommand:6
2018-04-14_13:38:06-       797 GammaException: 
2018-04-14_13:38:06-       797 Can not support this device!!
2018-04-14_13:38:06-       797 GammaGraphic.cpp
2018-04-14_13:38:06-       797 Mar 26 2018
2018-04-14_13:38:06-       797 08:47:26
2018-04-14_13:38:06-       797 Line:22
2018-04-14_13:38:06-       798 CreateGraphic
2018-04-14_13:38:08-      2865 recv signal 6
2018-04-14_13:38:08-      2866 Gen core dump with signal: 6
2018-04-14_13:38:08-      2866 Cur Stack:2037253444
2018-04-14_13:38:08-      2882 [0x1527badd]Gamma::GammaException(char const*, char const*, char const*, char const*, unsigned int, char const*, bool):353
2018-04-14_13:38:08-      2882 [0x1526d527]Gamma::CLog::CheckDate()
2018-04-14_13:38:08-      2882 [0x1526d62d]Gamma::gammastream<Gamma::log_type>::overflow(int)
2018-04-14_13:38:08-      2883 [0x1525ee05]Gamma::TGammaStrStream<char, std::char_traits<char> >::overflow(int)
2018-04-14_13:38:08-      2883 [0x1527bad3]Gamma::GammaException(char const*, char const*, char const*, char const*, unsigned int, char const*, bool)
2018-04-14_13:38:08-      2883 [0x152b3f9f]Gamma::CreateGraphic(Gamma::CGammaWindow*, Gamma::EGraphicType)
2018-04-14_13:38:08-      2883 [0x15304c09]Gamma::CRenderer::Init(Gamma::CGammaWindow*)
2018-04-14_13:38:08-      2883 [0x1538c031]CGameRenderer::Init(Gamma::CGammaWindow*)
2018-04-14_13:38:08-      2884 [0x15306a5b]Gamma::CResourceManager::Register(unsigned int, void*, Gamma::CGammaRootFile* (*)(void*), std::string (*)(char const*))
2018-04-14_13:38:08-      2884 [0x15305ccf]Gamma::CGammaRootFile* Gamma::CResourceManager::CreateRes<Gamma::CMapFile>(Gamma::CResourceManager*)
2018-04-14_13:38:08-      2884 [0x152ca655]Gamma::CGammaRootFile::GetResNameFromFileName(char const*)
2018-04-14_13:38:08-      2884 [0x1527dc83]Gamma::GetProcessTime()
2018-04-14_13:38:08-      2884 [0x15305925]Gamma::CRenderer::CRenderer(unsigned int, float)
2018-04-14_13:38:08-      2887 [0x15382b43]CGameAppClient::CreateRenderer()
2018-04-14_13:38:08-      2888 [0x1532d987]Gamma::CBaseAppEx::OnMainWndCreated()
2018-04-14_13:38:08-      2888 [0x1532d931]Gamma::CBaseAppEx::OnMainWndCreated()
2018-04-14_13:38:08-      2888 [0x1526a795]Gamma::SWindowContext::ProcessInput(Gamma::CGammaWindow*, unsigned int, unsigned int, unsigned int, unsigned int)
2018-04-14_13:38:08-      2888 [0x1526a6b1]Gamma::SWindowContext::ProcessInput(Gamma::CGammaWindow*, unsigned int, unsigned int, unsigned int, unsigned int)
2018-04-14_13:38:08-      2888 [0x1526046f]Gamma::CAndroidApp::DispatchMessage(unsigned int, unsigned int, unsigned int, unsigned int)
2018-04-14_13:38:08-      2889 [0x15260781]Gamma::CAndroidApp::AndroidCmdHandler(int)
2018-04-14_13:38:08-      2889 [0x15263d9f]Gamma::CAndroidApp::ProcessCommand()
2018-04-14_13:38:08-      2889 [0x15263e0d]Gamma::CAndroidApp::AndroidMessagePump()
2018-04-14_13:38:08-      2889 [0x1532c917]Gamma::CBaseApp::UpdateOneFrame()
2018-04-14_13:38:08-      2889 [0x1532c963]Gamma::CBaseApp::Run()
2018-04-14_13:38:08-      2889 [0x15263faf]Gamma::CAndroidApp::MainThread()
```

`CGameAppClient_Err_20180414_0_7022.log`（错误路径调用
`PrintStack(256, 22, GetErrStream())` 的输出，首帧带 `:22`）：

```text
2018-04-14_13:38:06   [0x1538c031]CGameRenderer::Init(Gamma::CGammaWindow*):22
2018-04-14_13:38:06   [0x15306a5b]Gamma::CResourceManager::Register(unsigned int, void*, Gamma::CGammaRootFile* (*)(void*), std::string (*)(char const*))
2018-04-14_13:38:06   [0x15305ccf]Gamma::CGammaRootFile* Gamma::CResourceManager::CreateRes<Gamma::CMapFile>(Gamma::CResourceManager*)
2018-04-14_13:38:06   [0x152ca655]Gamma::CGammaRootFile::GetResNameFromFileName(char const*)
2018-04-14_13:38:06   [0x1527dc83]Gamma::GetProcessTime()
2018-04-14_13:38:06   [0x15305925]Gamma::CRenderer::CRenderer(unsigned int, float)
2018-04-14_13:38:06   [0x15382b43]CGameAppClient::CreateRenderer()
2018-04-14_13:38:06   [0x1532d987]Gamma::CBaseAppEx::OnMainWndCreated()
2018-04-14_13:38:06   [0x1532d931]Gamma::CBaseAppEx::OnMainWndCreated()
2018-04-14_13:38:06   [0x1526a795]Gamma::SWindowContext::ProcessInput(Gamma::CGammaWindow*, unsigned int, unsigned int, unsigned int, unsigned int)
2018-04-14_13:38:06   [0x1526a6b1]Gamma::SWindowContext::ProcessInput(Gamma::CGammaWindow*, unsigned int, unsigned int, unsigned int, unsigned int)
2018-04-14_13:38:06   [0x1526046f]Gamma::CAndroidApp::DispatchMessage(unsigned int, unsigned int, unsigned int, unsigned int)
2018-04-14_13:38:06   [0x15260781]Gamma::CAndroidApp::AndroidCmdHandler(int)
2018-04-14_13:38:06   [0x15263d9f]Gamma::CAndroidApp::ProcessCommand()
2018-04-14_13:38:06   [0x15263e0d]Gamma::CAndroidApp::AndroidMessagePump()
2018-04-14_13:38:06   [0x1532c917]Gamma::CBaseApp::UpdateOneFrame()
2018-04-14_13:38:06   [0x1532c963]Gamma::CBaseApp::Run()
2018-04-14_13:38:06   [0x15263faf]Gamma::CAndroidApp::MainThread()
```

> 对照 1.3.3：
> - `GammaException` 的 7 段文本一致；行号参数来自调用点（上面是 `22`）。
> - `recv signal 6` / `Gen core dump` / `Cur Stack` / backtrace 来自
>   `CBaseApp::SigHandler`；首帧后的 `:353` 是传给 `PrintStack` 的伪行号。
> - 1.3.3 上如果 `libcorkscrew.so` 不可用，`[0x...]符号` 这些行都为空；
>   如果触发的是 SIGSEGV，连 `recv signal 11` 都不会出现。
