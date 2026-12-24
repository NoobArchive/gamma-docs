# Native 异常处理 - stub

Gamma Native 代码的异常处理流程，非 Lua 层

以下是一个乐观的处理结果，给出了GammaException，相应源码/行数/时间/signal 以及更重要的backtrace打印


CGameAppClient_20180414_0_7022.log
```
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
CGameAppClient_Err_20180414_0_7022.log

```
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

但很多时候，事情并不如人意

《粉刷匠大作战》频发崩溃和无响应问题，同时几乎完全没有任何错误日志输出

笔者仅在此种abort的情况见过完整的 GammaException 输出

很多时候libShellClient.so 在空指针崩溃时连 recv signal 11 都打不出，直接闪退，Android 生成 tombstore

在当代 Android 设备，查看粉刷匠的 tombstore backtrace 信息还需要 setenforce 0 才可以完整显示堆栈函数名，这本身还需要 ROOT 权限，使得在普通玩家的设备无能为力

粉刷匠项目本身的代码很多地方都没有判断指针为空，导致各种崩溃问题，玩家体验极差

更多时候应对无响应问题完全是无能为力



