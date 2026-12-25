# Native 异常处理 (Windows)
古域2 GammaCommon2.dll 亦见 Gamma::DebugGenMiniDump(_EXCEPTION_POINTERS *,wchar_t const *,bool)

调研其与粉刷匠等 Android 手游的行为差别，首先很显然地相比 posix 平台的 signal，Windows 自己有一套 NTSTATUS

stub