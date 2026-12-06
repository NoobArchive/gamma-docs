# Android 低内存回调

结论:粉刷匠 1.3.3 的 Android `OnLowMemory` 路径**只打日志**,
不会自动 GC、清资源缓存或调用 Lua。`CGameClient:OnLowMemory()` 为空
不是漏写,而是 native 层根本没有把回调接到 Lua。

## 1. 调用链

```text
Android ANativeActivity.onLowMemory
  -> Gamma::CAndroidApp::OnLowMemory
       log "OnLowMemory begin"
       WriteCommand(9)
       log "OnLowMemory end"
  -> 主线程 ProcessCommand
       AndroidCmdHandler(9)
         -> DispatchMessage(0, 2308, 0, 0)
  -> SWindowContext::ProcessInput
       log "Low memory warning!!!!"
       vtable+72(...)
  -> CMainWnd::OnLowMemory
       -> CBaseAppEx 虚函数 +124
            CGameAppClient::OnLowMemory   // 空函数
```

相关 native 函数:

| 函数 | 行为 |
|---|---|
| `CAndroidApp::OnLowMemory` | 只 `__android_log_print` + `WriteCommand(9)` |
| `CAndroidApp::AndroidCmdHandler` | case 9 -> `DispatchMessage(..., 2308, 0, 0)` |
| `CGammaWindow::OnLowMemory` | 空 |
| `CBaseAppEx::OnLowMemory` | 空 |
| `CGameAppClient::OnLowMemory` | 空 |
| `CMainWnd::OnLowMemory` | 调 `CBaseAppEx` 的虚函数,最终落到空实现 |

`CGammaFileMgr::ReleaseCache(bool)` / `CPackageMgr::ReleaseCache(bool)` 存在,
但**不在这条低内存路径上**;1.3.3 里没有找到调用点。

## 2. Lua 侧为什么是空的

`misc/ShellClientLua/CGameClient.lua`:

```lua
function CGameClient:OnLowMemory()
end
```

即使这里写了逻辑也不会执行:`CGameAppClient::OnLowMemory` 没有
`CScript::RunFunction("CGameClient.OnLowMemory")`,也没有把事件塞进
`g_App.m_EventDispatcher`。所以它是**死回调**。

## 3. 实际会发生什么

- 引擎只产生两行日志:
  - `OnLowMemory begin` / `OnLowMemory end`
  - `Low memory warning!!!!`
- 不释放 `.r` 包、不卸载贴图、不跑 Lua GC;
- 如果 Android 内存继续紧张,由系统 LMK 直接杀进程;
- 没有“低内存自动降画质/清缓存”的机制。

## 4. 如果要自己做

需要在 native 的 `CGameAppClient::OnLowMemory` 里加:

```c
CGammaFileMgr::Instance()->ReleaseCache(true);
CScriptLua::GCAll();
// 以及 CResourceManager 的未引用资源释放
```

或者在 `CMainWnd::OnLowMemory` 里调用 Lua 全局函数。只改 Lua
`CGameClient:OnLowMemory()` 没有用,因为没有人调用它。

> 对 Re0/现代化客户端来说,更现实的是在 Java 层监听
> `onTrimMemory` / `onLowMemory`,主动降分辨率、清纹理缓存,
> 不要依赖 1.3.3 的 native 空实现。
