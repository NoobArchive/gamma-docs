# Native 异常处理 (Windows)

> 适用对象：Gamma 引擎 Windows 版（古域2，`D:\game\guyu2\bin\release`）的 native 代码。
> 主要文件：`ShellClient.exe`（image base `0x400000`）、`GammaCommon2.dll`
> （image base `0x10000000`）、`DumpClient.dll`、`dbghelp.dll`、`BugCommit.exe`。
> 均为 PE32 / x86；文中同时给出 RVA 与 VA（`VA = ImageBase + RVA`）。
> Android 侧见 [`native-exception-handling-android.md`](native-exception-handling-android.md)。

## 1. 结论摘要

Windows 版和 Android 版共用同一套 Gamma `GammaException` / `DebugAddress2Symbol` /
`DebugGenMiniDump` / `PrintStack` 接口名，但**崩溃捕获的实现完全不同**：

- Windows 没有 POSIX signal，走 **Win32 SEH / NTSTATUS**。`ShellClient.exe` 在初始化时用
  `SetUnhandledExceptionFilter(0x40e500)` 安装顶层未处理异常过滤器；访问违例
  （`0xC0000005`，相当于 Android 的 SIGSEGV）、除零、断点、C++ 未捕获异常等都从这里走。
- 过滤器调用 `GammaCommon2.dll` 的 `Gamma::DebugGenMiniDump(_EXCEPTION_POINTERS*, wchar_t const*, bool)`。
  这个函数**真的写 `.dmp` 文件**：`CreateFileW` + `dbghelp!MiniDumpWriteDump`
  （`MiniDumpNormal` 或 `MiniDumpWithFullMemory`），而不是像 Android 1.3.3 那样只打印一行
  `Cur Stack:<地址>`。
- 栈回溯/符号化走本地 `dbghelp.dll` 的 `StackWalk64` / `SymFromAddr` /
  `SymLoadModule64` / `EnumerateLoadedModules64`，不依赖已经被现代 Android 移除的
  `libcorkscrew.so`。
- `ShellClient.exe` 崩溃过滤器还会生成 `.grd` 辅助文件，并按配置启动一个新的
  `ShellClient.exe ... dump` 子进程；子进程识别末尾 `dump` 参数后加载 `DumpClient.dll`，
  调用其导出 `StartDump`（用于 dump 后续处理/上报）。
- `GammaException` 在 Windows 上除了写日志外还会弹 `MessageBoxW`：按最后一个 bool
  参数不同，走“错误框 + ExitProcess(0)”或“Abort/Retry/Ignore 对话框
  （Abort→`abort()`，Retry→`DebugBreak()`，Ignore→继续）”。

整体上 Windows 版的崩溃可观测性明显好于 Android 1.3.3：访问违例不会被刻意排除，
minidump 和 dbghelp 符号栈都是真实存在的；但它同样不是 async-signal-safe 语义下的
保护（只是普通异常上下文），而且过滤器本身假设崩溃时堆/引擎对象仍可用。

---

## 2. 安装时机

`ShellClient.exe` 初始化代码 `0x40D669–0x40D68D`：

```asm
40D669  push   0x40E500                ; 顶层未处理异常过滤器
40D66E  mov    word ptr [ebp+0x309E0], bx
40D675  call   dword ptr [0x9D2B54]    ; SetUnhandledExceptionFilter
40D67B  ...
40D687  mov    [ebp+0xF8], eax         ; 保存旧过滤器返回值
```

`[app+0xF8]` 保存 `SetUnhandledExceptionFilter` 返回的旧 filter；过滤器函数本体在
`ShellClient.exe` `0x40E500`（IDB 中命名为 `TopLevelExceptionFilter`）。此时初始化
已进行到应用对象/日志/网络配置附近；在此之前发生的崩溃仍可能没有自定义 dump。

另外两处 `SetUnhandledExceptionFilter` 调用（`0x96633E`、`0x9663C8`）来自
MSVC CRT（VS2005 / MSVCR80）的 security cookie 失败路径和 C++ 异常过滤器，
不是业务崩溃 dump 的主路径：

- `0x966270`（以及 `GammaCommon2!0x10020572`）是 `__report_gsfailure`：
  构造 `EXCEPTION_RECORD`（code `0xC0000409` = `STATUS_STACK_BUFFER_OVERRUN`），
  `SetUnhandledExceptionFilter(0)` 后直接调用 `UnhandledExceptionFilter`，最后
  `TerminateProcess`。即 `/GS` 栈保护失败通常不会被业务过滤器接管，而是 CRT 自己
  处理并终止。
- `0x966386` 检查异常码 `0xE06D7363`（MSVC C++ EH）等，是 CRT 的内部 filter。

---

## 3. 顶层未处理异常过滤器 `ShellClient.exe!0x40E500`

函数带回溯帧指针/安全 cookie，入口从 `[ebp+8]` 取 `_EXCEPTION_POINTERS*`
（`EXCEPTION_RECORD*` + `CONTEXT*`），返回 `1`（`EXCEPTION_EXECUTE_HANDLER`）。

主要流程（按反汇编）：

1. 取 `CGameAppClient::Inst`（`0x911540`），调用一个应用清理/准备例程
   `0x41B580`（检查 `app+0x30ABC/+0x30AC0` 等句柄，尝试等待/结束已有子进程，
   关闭句柄；可理解为崩溃前清理已有 dump/辅助进程）。
2. 构造 dump 文件名和命令行：
   - 从 `CAddress`（`app+0x30A9C`）取服务器地址/端口：
     `GammaNetwork!CAddress::GetAddress`（IAT `0x9D2A78`）、
     `CAddress::GetPort`（IAT `0x9D2A68`）；
   - 取 `EXCEPTION_RECORD->ExceptionAddress`（`[ExceptionRecord+0xC]`）；
   - 用宽字符格式 `%s%s.%x`（`0x9D8D40`）与 `.dmp`（`0x9D8D50`）拼出 `.dmp` 路径；
   - 另拼一个命令/参数串（`0x9D8CF8` 的格式
     ` %s %d %s %s %s.%x %s %s dump`，末尾带 `dump`）。
3. 调用导入的 `Gamma::DebugGenMiniDump`（IAT `0x9D2184`）：

   ```asm
   push  byte ptr [app+0x30C02]   ; fullMemDump 开关
   lea   eax,  [esp+...]          ; 宽字符 .dmp 文件名
   push  eax
   push  ebx                      ; _EXCEPTION_POINTERS*
   call  dword ptr [0x9D2184]     ; Gamma::DebugGenMiniDump
   add   esp, 0xC
   ```

   `app+0x30C02` 对应配置/命令里的 `FullMemDump` / `SetFullMemDump`
   （字符串见 `0x9D8BBC`、`0x9F0CAB`）：为真时 `MiniDumpWithFullMemory`，否则普通
   minidump。

4. 当 `sub_91A4A0(...)` 返回真时，还会生成 `.grd` 文件：以 `%s.grd`（`0x9D8D5C`）
   路径打开 `std::ofstream`，写入一段崩溃上下文/状态字符串后 `flush`/`close`；
   条件不满足时跳过此步。
5. 若 `[app+0x30C02] == 0`，拼出 `%sShellClient.exe`（`0x9D8D6C`）作为可执行路径，
   用 `CreateProcessW`（IAT `0x9D2B88`）启动一个新进程，命令行末尾仍是上面构造的
   `dump` 参数串；失败时 `printf` 打印 `GetLastError`。子进程入口附近
   `ShellClient.exe!0x41D3B0` 会检查命令行末参数是否为宽字符串 `dump`
   （`0x9DBECC`）：匹配时执行
   `LoadLibraryW("DumpClient.dll" 0x9DBED8)` → `GetProcAddress("StartDump" 0x9DBEF8)`
   → 调用 `StartDump(...)` → `FreeLibrary`。`DumpClient.dll` 还链接
   `GammaNetwork!CreateNetWork` 与 `GammaCommon2!GetGammaFileMgr`，导出 `StartDump`
   （RVA `0x1320`），负责 dump 的后续处理/上报。
6. 清理 C++ 对象后返回 `1`；Windows 在过滤器返回 `EXCEPTION_EXECUTE_HANDLER` 后
   终止进程。

> 注意：过滤器在**崩溃线程的普通异常分发上下文**里运行（不是 POSIX 信号处理上下文），
> 所以可以安全地做文件 I/O、C++ 对象、弹窗等；但如果崩溃已经破坏堆/栈或发生在
> 过滤器安装之前，它自身也可能失败。

---

## 4. `Gamma::DebugGenMiniDump`（GammaCommon2.dll）

导出表：RVA `0x13110` / VA `0x10013110`：

```text
?DebugGenMiniDump@Gamma@@YAXPAU_EXCEPTION_POINTERS@@PB_W_N@Z
```

导出包装（`0x10013110`）把参数整理后跳到内部实现 `0x1001B7B0`：

- 入口寄存器约定：`EAX` = dump 路径宽字符串，`CL` = fullMemDump 布尔；
  `_EXCEPTION_POINTERS*` 作为栈参数传入（`0x10013110` 先 `push` 它）。
- 内部逻辑：

  ```c
  HANDLE h = CreateFileW(path,
                         GENERIC_WRITE,          // 0x40000000
                         0,                      // 不共享
                         NULL,
                         CREATE_ALWAYS,          // 4
                         FILE_FLAG_WRITE_THROUGH,// 0x80000000
                         NULL);
  if (!h) return;

  MINIDUMP_EXCEPTION_INFORMATION mei;
  mei.ThreadId          = GetCurrentThreadId();
  mei.ExceptionPointers = ep;
  mei.ClientPointers    = FALSE;

  MiniDumpWriteDump(GetCurrentProcess(),
                    GetCurrentProcessId(),
                    h,
                    fullMemDump ? MiniDumpWithFullMemory /*2*/ : MiniDumpNormal /*0*/,
                    &mei, NULL, NULL);
  CloseHandle(h);
  ```

  对应反汇编调用：
  - `CreateFileW` IAT `0x10023058`
  - `GetCurrentThreadId` `0x10023070`
  - `GetCurrentProcessId` `0x10023074`
  - `GetCurrentProcess` `0x10023068`
  - `MiniDumpWriteDump` IAT `0x10023324`（`0x100208C8` 是 jmp thunk）
  - `CloseHandle` `0x10023020`

- 返回值被忽略，也没有失败日志；创建文件失败或 `MiniDumpWriteDump` 失败时静默返回。
- `dbghelp.dll` 是随游戏目录一起发布的本地 2018 版 DLL（同目录 `dbghelp.dll`），
  不依赖系统版本。
- 与 Android 1.3.3 对比：Android 的 `Gamma::DebugGenMiniDump`（`0x27d2d8`）只输出
  `Cur Stack:<栈地址十进制>`，不创建文件；Windows 版真正生成 `.dmp`。

---

## 5. 栈回溯与符号化（dbghelp）

`GammaCommon2.dll` 导出一组与 Android 同名的函数：

| RVA | VA | 符号 | 作用 |
|---:|---:|---|---|
| `0x13110` | `0x10013110` | `Gamma::DebugGenMiniDump` | 写 minidump |
| `0x13130` | `0x10013130` | `Gamma::DebugAddress2Symbol` | 单地址符号化 |
| `0x13150` | `0x10013150` | `Gamma::GetStack` | 抓调用栈 |
| `0x13170` | `0x10013170` | `Gamma::PrintStack(ushort,int,ostream&)` | 抓栈并打印到流（与 Android `0x27d444` 对应） |
| `0x131C0` | `0x100131C0` | `Gamma::PrintStack(void**,uint,int,ostream&)` | 打印 `[addr]symbol:line` |
| `0x13390` | `0x10013390` | `Gamma::PrintStack2File` | 打印 `symbol()[0x地址]` 到 `FILE*` |
| `0x134C0` | `0x100134C0` | `Gamma::GammaException` | 格式化错误/写日志/弹窗 |

实现要点：

- `Gamma::GetStack` 调用内部 `0x1001B830`，使用 dbghelp：
  `StackWalk64`（IAT `0x10023330`）、`SymFunctionTableAccess64`（`0x1002332C`）、
  `SymGetModuleBase64`（`0x10023334`）；用 `EnterCriticalSection`/`LeaveCriticalSection`
  保护全局符号状态（`0x10023044/0x10023048`）。
- 首次使用时通过 `EnumerateLoadedModules64`（IAT `0x10023338`）的回调
  `0x1001B6A0` 对各模块调用 `SymLoadModule64`（`0x10023320`），并在
  `SymInitialize`（`0x10023328`）初始化符号处理器；初始化失败时把错误写入
  `Gamma::GetLogStream`。
- `Gamma::DebugAddress2Symbol`（内部 `0x1001B6F0`）调用 `SymFromAddr` 填
  `SYMBOL_INFO`，再用 `strncpy` 拷出符号名；找不到时输出空名，不会崩溃。
- `PrintStack` 逐帧输出 `[0x地址]符号名`，首帧可附传入的伪行号；格式与 Android
  完全一致，只是底层符号源换成 dbghelp。
- 二进制里保留了 PDB 路径字符串
  `d:\guyu\src\bin\releasedll\GammaCommon2.pdb`（`0x23968`）；发行目录通常没有
  PDB，因此函数名/行号完整度取决于 dbghelp 能从模块导出表/调试信息恢复多少，
  但 `.dmp` 里的原始地址、模块列表和寄存器是完整可用的（可离线配合 PDB/符号服务器
  或 IDB 分析）。

---

## 6. `Gamma::GammaException`（GammaCommon2!0x100134C0）

与 Android 相同，参数是 7 个：`msg, file, date, time, line, func, abortFlag`
（IDA 可能把第一个参数显示为 `this`）。行为：

1. 拼合 `GammaException: ` 前缀（字符串 `0x100235F0`）和各字段（msg、源文件名、
   日期、时间、行号、函数名）；
2. 写入 `Gamma::GetLogStream()`（内部 `0x1001ECD0`）；
3. 按最后一个 bool 参数（反汇编中位于 `[esp+0x1A4]`）走 UI：

   - **`abortFlag != 0`**：调用
     `MessageBoxW(NULL, text, L"Exception" /*0x10023604*/, MB_ICONERROR /*0x10*/)`；
     如果用户点 OK（返回 `IDOK == 1`）→ `ExitProcess(0)`；关闭窗口等非 1 返回值则
     清理后返回。
   - **`abortFlag == 0`**：调用
     `MessageBoxW(NULL, text, L"Exception", MB_ICONERROR | MB_ABORTRETRYIGNORE /*0x12*/)`：
     - `IDABORT (3)` → `abort()`；
     - `IDRETRY (4)` → `DebugBreak()`（`int 3`，会触发未处理断点异常，进而通常
       进入顶层 dump filter）；
     - `IDIGNORE (5)` → 忽略对话框继续执行。

对比 Android 1.3.3：Android 的 `GammaException` 只写日志，`abortFlag` 为真时直接
`abort()` → SIGABRT → `CBaseApp::SigHandler` 打印 `recv signal 6` 后 `raise(9)`；
没有 MessageBox 交互，也没有真正的 dump 文件。

---

## 7. 其他与崩溃收集相关的组件

- **`DumpClient.dll`**：导出 `StartDump`（RVA `0x1320`）。`ShellClient.exe` 在
  命令行末参数为 `dump` 时动态加载它并调用 `StartDump`。其导入包含
  `mscoree.dll`（混合模式/托管），以及 `GammaNetwork!CreateNetWork`、
  `GammaCommon2!GetGammaFileMgr`，并带有一串 `====...dump begin...` 提示字符串；
  负责 crash dump/诊断数据的后续处理与上报。
- **`BugCommit.exe`**：独立的 bug 反馈/提交工具（`ShellClient.exe` 字符串中有
  `BugCommit.exe`、`bug_commit_url`、`bug.games.changyou`、`Launch BugCommit Failed!` 等）；
  另有 `CS2C_NotifyCrashClient`、`CS2C_SetFullDump` 等协议/Lua 命令可与
  crash/dump 开关交互。
- **MSVC CRT security cookie**：`GammaCommon2!0x10020572` 与 `ShellClient!0x966270`
  的 `__report_gsfailure` 在栈溢出时构造 `0xC0000409`
  (`STATUS_STACK_BUFFER_OVERRUN`) 并直接 `UnhandledExceptionFilter` +
  `TerminateProcess`，绕过/替换业务过滤器（与 Android `__stack_chk_fail`→SIGABRT
  的路径不同）。

---

## 8. 与 Android 手游行为对照

| 项目 | Windows（古域2） | Android（粉刷匠 1.3.3） |
|---|---|---|
| 异常模型 | Win32 SEH / NTSTATUS（如 access violation `0xC0000005`） | POSIX signal（`SIGSEGV=11` 等） |
| 顶层捕获 | `ShellClient.exe` 安装 `SetUnhandledExceptionFilter(0x40E500)`，访问违例默认进入 | `CBaseApp::Init` 安装 `sigaction`，但 `CGameAppClient::GetDumpSignal` 删除了 `SIGSEGV(11)` |
| 崩溃文件 | `GammaCommon2!DebugGenMiniDump` → `CreateFileW` + dbghelp `MiniDumpWriteDump` 真实写 `.dmp`（可 FullMemory） | `DebugGenMiniDump` 空壳，只打印 `Cur Stack:<栈地址>`，不生成文件 |
| 栈回溯 | dbghelp `StackWalk64` + `SymFromAddr` 等；本地随包 `dbghelp.dll` 可用 | 依赖 Android 4.x 私有 `libcorkscrew.so`；现代 Android 无此库，backtrace 为空 |
| 符号化 | `DebugAddress2Symbol` → `SymFromAddr`；可配合 PDB/导出符号 | `get_backtrace_symbols`（旧 libcorkscrew） |
| dump 后续 | 写 `.grd` + 启动 `ShellClient.exe ... dump` 子进程 → `DumpClient!StartDump` | 无；Java 侧另有 SDO crash SDK JNI 接口，但 native 信号路径不调用 |
| `GammaException` | 写日志 + `MessageBoxW`（ExitProcess / Abort-Retry-Ignore→abort/DebugBreak/继续） | 写日志 + `abort()` → SIGABRT handler → `raise(9)` |
| 栈保护失败 | MSVC `/GS` `__report_gsfailure`（`0xC0000409`，直接 `UnhandledExceptionFilter`/`TerminateProcess`） | `__stack_chk_fail` → SIGABRT 等 |
| SIGSEGV/访问违例可见性 | 能进过滤器并产出 `.dmp`（除非崩溃发生在过滤器安装前/过滤器自身失败） | 无 `recv signal 11`、无应用日志，通常只有系统 tombstone（MuMu 下 PC 还常落在 Houdini 翻译缓存） |

---

## 9. 备注与局限

- 与 Android 一样，`GammaException` 主要仍是引擎底层使用；玩法逻辑的访问违例依赖
  顶层 SEH filter，不会变成 `GammaException`。
- Windows 过滤器在 `0x40D675` 才安装；在它之前的启动崩溃（例如 CRT/初始化早期）
  不会生成业务 `.dmp`。
- 顶层 filter 内调用了 `CGameAppClient::Inst`、`CAddress`、`std::string`、
  `sprintf`/`snwprintf`、`CreateProcessW` 等；若访问违例本身已破坏堆/全局对象状态，
  filter 可能失败或二次异常，此时只能依赖系统 WER/调试器。
- 本文地址基于 `D:\game\guyu2\bin\release` 现有 PE 文件；如需精确到指令可在
  `GammaCommon2.dll.i64` / `ShellClient.exe.i64` 中对照同 VA。
