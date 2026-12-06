# 启动流程与 `config/dictionary`

结论:引擎进入 Lua 之前,最后一个**同步准备的数据**就是
`config/dictionary/*.txt`;紧接着就 `AsyncRequire("GameClientLoader")`。
如果更新器没有拿到任何资源包,`OnAllPackageDownloaded` 会直接跳到
`OnUpdateFinished`,于是日志看起来像“只加载了 dictionary 就开始跑”。
这不是一种“词典模式”,而是包列表为空/不完整时的退化路径。

## 1. `gamma_main`

```text
gamma_main
  -> CSDKAdapter::GetEtcPath("pkgroot:/etc/")
       // Android 实现原样返回 "pkgroot:/etc/"
  -> CGameApp::Init(etcPath, "CGameAppClient", argc, argv)
       -> CBaseApp::Init
            Load directory.xml
            Load client_config.xml
            RootPath      = external:/cache/
            ScriptPath    = misc/          (+272)
            DesignerPath  = config/        (+276)
            DataPath      = http://...
            SearchPathProgrammer = ShellClientLua/?.lua
                                   ShellCommonLua/?.lua
  -> CBaseApp::Run()
```

注意:`pkgroot:/etc/` 是 `appstring.txt`、`version.inf`、`loading_*.tex` 等
**etc 目录**;策划表/词典用的是 `DesignerPath` = `config/`,不要混。

## 2. 更新器的分支

`CAppUpdateMgr::OnAllPackageDownloaded`:

```text
if (没有待加载的包) {
    log "OnSwfStarted"
    CGameAppClient::OnUpdateFinished()   // 直接开始
} else {
    // 先加载队列里的包,加载完再走 OnUpdateFinished
}
```

“没有待加载的包”在以下情况会出现:

- `filelist_<Data.Version>.r` 为空、缺失或被裁成只剩表头;
- 所有分片都标记为已是最新,更新器没有把任何包放进加载队列;
- 只解出了一部分 `assets/`(例如只有 `config/dictionary`),filelist 却
  没有对应分片。

所以日志里“只出现 dictionary”并不能说明引擎只想加载词典,只能说明
**它没经过正常的包加载阶段**。

## 3. `OnUpdateFinished`

`CGameAppClient::OnUpdateFinished` 依次做:

```text
+668 = 1
base = *(this + 276)          // DesignerPath,1.3.3 是 "config/"
for i = 0..15:
    name = "dictionary/" + "0123456789abcdef"[i] + ".txt"
    GammaFileMgr->LoadAsync(base + name, CDictionaryLoader)
CStringConfig::Load(base, 0)  // 拼成 config/string.txt
CScript::RunString("AsyncRequire( \"GameClientLoader\" )")
```

`CDictionaryLoader` 是 `OnUpdateFinished` 里的局部类,回调只做:

```cpp
Gamma::CDictionary::Inst()->Load(fileName);
delete this;
```

也就是说:

- 词典是 16 个分片:`config/dictionary/0.txt` … `9.txt`、`a.txt` … `f.txt`;
  经 `pkgroot:` 根解析后,日志里一般显示为
  `pkgroot:/config/dictionary/<hex>.txt`;
- 每个分片独立加载,空分片可以是只有 `FF FE` BOM 的 2 字节文件;
- `CStringConfig` 只加载 `config/string.txt`;
- 之后立刻进入 Lua,不再等其它配置表。

## 4. `AsyncRequire` / `GameClientLoader`

`CGameAppClient::AsyncRequire(name)`:

```text
for each path in searchPaths:        // ScriptPath + SearchPathProgrammer/Designer
    file = path 里把 '?' 换成 name
    if file 存在:
        GammaFileMgr->LoadAsync(file, CGameAppClient+584)
        return file
return nullptr
```

`CGameAppClient::OnLoadedEnd(const char*)`:

```text
if (+669 == 0) {
    +669 = 1
    CScript::RunFile("GameClientLoader")   // 第一次
} else {
    Lua: OnGameClientLoaded(fileName)      // 之后每个 require
}
```

`GameClientLoader.lua` 会替换全局 `require`,再 `require "GameClientRequire"`;
后者逐个 `require "CGameClient"` 等模块。

### 文件缺失时到底发生什么

- `AsyncRequire` 返回 `nullptr` 时,**不会**触发加载回调;
- 如果 `GameClientLoader` 本身找不到,就永远进不了 Lua 模块图,
  画面停在 loading;
- 如果 `GameClientLoader` 在、但它 `require` 的某个文件找不到,
  `AsyncRequire` 返回 nil,`GameClientLoader.lua` 里的
  `s_tblAllLoaded[szName] = tblLoading` 会对 nil 键赋值,触发 Lua 错误
  (`table index is nil`);`CScriptLua::RunFile` 的 `lua_pcall` 捕获后
  只写日志/栈;
- `CScriptLua::LoadFile` 对找不到的文件会 push
  `"Cannot find the file <name>"`,所以日志里通常能看到这一句;
- `CGameAppClient::OnError` 是空函数,引擎自己不会因此 `abort`;
  如果外层启动器/热更新壳把“加载回调失败/Lua 报错”当致命错误,
  才会表现为“立即报错退出”。

## 5. dictionary 文件格式

`config/dictionary/*.txt` 是 **UTF-16LE TSV**(带 `FF FE` BOM),
`CTabFile` 读取,每行两列:

```text
<key>\t<value>\r\n
```

样本 `0.txt` 开头:

```text
00000001\t[UTF-16 文本]
00000002\t...
```

`CDictionary::Load`:

```text
CTabFile file;
if (!file.Load(path) || file.Height() == 0)
    return 0;                       // 缺文件/空文件静默失败
for each row:
    key   = StrToKey(col0)
    value = col1
    if key != -1:
        map[key] = value
记录已加载文件名(去目录,只留 basename)
```

`StrToKey` 把十进制/十六进制字符串转成整数 key;`g_Dictionary:GetValue(id)`
在 Lua 里用于 `.sce` 的区域名、UI 文本等。词典缺一个分片只会让对应 key
查不到,不会让引擎崩溃。

> `ultra_say_filter.txt` 不是 dictionary 分片,不要混在一起处理。

## 6. 为什么“只加载 dictionary”会紧接报错

把启动顺序连起来看:

```text
gamma_main
  -> 更新器: 没有包 -> OnUpdateFinished
       -> 16 × config/dictionary/*.txt
       -> config/string.txt
       -> AsyncRequire("GameClientLoader")
            -> 找不到 misc/ShellClientLua/GameClientLoader.lua
            -> 无回调,或 Lua "Cannot find the file ..." / "table index is nil"
```

所以“刚读完词典就开跑”是 `OnAllPackageDownloaded` 的空包分支 + 立即
`AsyncRequire` 共同造成的;真正的原因是 **Lua 脚本/配置包没有就位**,
不是 dictionary 本身。

修复方向:

1. 保留与 `version.inf` 的 `[Data] Version` 同名的 `filelist_*.r`,
   并确保里面的包分片实际存在;
2. 或者不打包,把 `misc/ShellClientLua/`、`misc/ShellCommonLua/`、
   `config/` 按逻辑路径直接放进 `assets/`(见
   [`../formats/package.md`](../formats/package.md) §6);
3. 不要删 `config/dictionary`;空分片可以保留 2 字节 BOM;
4. 如果只想验证启动,至少保证 `GameClientLoader.lua`、`GameClientRequire.lua`、
   `CGameClient.lua` 和它们 require 的第一层文件存在。
