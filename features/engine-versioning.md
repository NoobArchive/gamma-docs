# Gamma 引擎的版本与版本控制

> 结论先说:**Gamma 没有一个统一的“引擎语义版本号”**。
> 引擎运行库的 PE `FileVersion` 是固定的 `1.0.0.1`(2010),
> 真正随代码变化的是手游更新器里的 **SVN revision**
> (`etc/version.inf` 的 `[svn] engine` / `implib`)。
> `Gamma::CVersion` 是给 App/数据/包用的 5 段版本类型,不是引擎版本。
> 文件格式另有自己的版本字段。
>
> 样本:
> - 古域2 `D:\game\guyu2`(Win32,0.9.12.32)
> - 粉刷匠 `1.1.6.6` / `1.3.3.4.7`(`libShellClient.so`)

## 1. 先分清六种“版本”

| 种类 | 存在哪里 | 例子 | 是否引擎版本 |
|---|---|---|---|
| PE 文件版本 | Gamma DLL / ShellClient.exe 的版本资源 | `GammaCommon2.dll` = `1.0.0.1`;`ShellClient.exe` = `0.8.5.0` | 否,静态资源 |
| 模块/壳版本 | `CAppUpdateMgr::GetModuleVersion` 里硬编码 | `1.1.6.6`、`1.3.3.4.7` | 否,项目版本 |
| 客户端/原生版本 | `etc/version.inf` 的 `[client] ver`,或 Android App 版本 | `1.1.6.6`、`1.3.2.4` | 否 |
| 数据版本 | `assets/version.inf` 的 `[Data] Version` | `1.3.3.4.7` | 否 |
| 引擎/资源/配置修订 | `etc/version.inf` 的 `[svn]` | `engine = 27479`、`implib = 27479` | **是,但是 SVN revision** |
| 文件格式版本 | 资源头 / 包索引 | `.pkg` v0/v1、`.tex` `0x2712`、`.gui` `0x2714` | 否 |

## 2. `Gamma::CVersion`:5 段 64 位版本

`libShellClient.so` 里有完整的 `Gamma::CVersion` 符号:

```text
CVersion::CVersion(char const*)
CVersion::FromString(char const*)
CVersion::GetMajor() / GetMinor() / GetBuild() / GetRevision() / GetReserve()
CVersion::GetLow32() / GetHigh32()
CVersion::Less() / Equal() / Greater()
CBaseApp::SetVersion(unsigned long long)
```

`FromString` 最多解析 5 段(多出的截断),每段 `GammaA2I`,然后打包成 8 字节。
按内存布局和导出符号,字段是:

```text
bit 56-63 : reserve   (字符串第 1 段)
bit 48-55 : major     (字符串第 2 段)
bit 32-47 : minor     (字符串第 3 段)
bit 16-31 : revision  (字符串第 4 段)
bit  0-15 : build     (字符串第 5 段)
```

字符串转换运算符(`operator std::string`)会按
`reserve.major.minor.revision.build` 的顺序拼回字符串,
所以 `1.3.3.4.7` 的实际字段是:

```text
1.3.3.4.7  -> reserve=1 major=3 minor=3 revision=4 build=7
0.9.12.32  -> reserve=0 major=9 minor=12 revision=32 build=0
1.3.2.4    -> reserve=1 major=3 minor=2 revision=4 build=0
```

字段名与常见的 `major.minor.build.revision` 直觉不一致:第一段是
`reserve`(样本里是 0 或 1),第二段才是 `major`。这里按符号名记录,
不按版本号的习惯顺序解释。`Less/Equal/Greater` 直接比较 64 位整数,
因此字符串的字典序与数值序一致。

这正好覆盖《粉刷匠》的 `1.3.3.4.7` 和古域2 的 `0.9.12.32`。
但它是**通用版本容器**,不是“引擎版本”:

- `CAppUpdateMgr::GetModuleVersion` 每个版本硬编码自己的项目版本:
  - `1.1.6.6` 的 `.so` 里直接是 `CVersion(this, "1.1.6.6")`;
  - `1.3.3.4.7` 的 `.so` 里直接是 `CVersion(this, "1.3.3.4.7")`。
- `CAppUpdateMgr::GetNativeVersion` 取 `[client] ver`,没有就用
  `Gamma::GetNativeModuleVersion()`。
- `CGameAppClient::GetDataVersion` 取更新器里的数据版本。
- `CCommonFileHead::GetVersion` 取的是资源头的格式版本。

`Gamma::GetNativeModuleVersion()` 在 Android 上转到
`CAndroidApp::GetVersion()`;这个值还会通过 JNI 传给崩溃 SDK
(`SetAppVersion`),用途是崩溃上报,不是引擎渲染/脚本版本。

## 3. 真正的引擎修订:`[svn] engine`

手游包里的 `assets/etc/version.inf` 长这样(粉刷匠 1.3.3.4.7):

```ini
[client]
ver = 1.3.2.4
[svn]
src = 5654
res = 4754
cfg = 3614
engine = 27479
implib = 27479
```

`CAppUpdateMgr::Init`:

1. 打开 `version.inf`;
2. 读 `[client] ver` 作为 native version;
3. 遍历 `[svn]` 的所有 key,把 `path -> revision(int)` 存进
   `std::map`;
4. 拼更新检查 URL:
   `&client_version=` / `&package_version=` / `&shell_version=`。

`CAppUpdateMgr::GetSvnVersion(path)` 就是查这个 map;
`CGameAppClient::GetSvnVersion(path)` 是对外包装。
`OnNewCodeVersionRetrieved` 里用:

```c
Review.Version == GetSvnVersion("src")
```

判断是否走审核/热更分支。也就是说,代码更新是**按 SVN revision 比对**的,
不是按 `1.3.3.4.7` 这种语义版本。

### 3.1 粉刷匠各版本的 engine revision

| 包 | `[Data] Version` | `[client] ver` | `engine` / `implib` |
|---|---|---|---|
| 1.1.6.6 | 1.1.6.6 | 1.1.6.6 | 20336 |
| 1.1.6.8 | 1.1.6.8 | 1.1.6.6 | 20336 |
| 1.1.6.10 | 1.1.6.10 | 1.1.6.10 | 20336 |
| 1.1.7.1 | 1.1.7.1 | 1.1.7.1 | 23753 |
| 1.1.19 | 1.1.19 | 1.1.19 | 24732 |
| 1.1.20 | 1.1.20 | 1.1.19 | 24804 |
| 1.1.24 | 1.1.24 | 1.1.22 | 25104 |
| 1.2.3 | 1.2.3 | 1.2.0 | 25487 |
| 1.3.0.1 | 1.3.0.1 | 1.2.0 | 26128 |
| 1.3.2 | 1.3.2 | 1.3.2 | 26640 |
| 1.3.3.4.7 | 1.3.3.4.7 | 1.3.2.4 | 27479 |

`engine` 和 `implib` 始终相同;`src`/`res`/`cfg` 各自独立递增。
这说明:

- 引擎代码和游戏逻辑/资源是**分开提交、分开取 revision**的;
- `engine=27479` 是 2018-05 粉刷匠最终版的引擎代码修订号;
- 项目版本(`[Data] Version`)与引擎 revision 不是一一对应,
  同一引擎 revision 可以服务多个项目版本。

## 4. 引擎本体有没有版本 API?

把 `GammaCommon2.dll` 的 248 个导出扫一遍,和版本有关的只有:

```text
?GetVersion@CCommonFileHead@Gamma@@QBEIXZ
```

这是 `CCommonFileHead` 的**资源头版本**,不是引擎版本。
`GammaCommon2.dll` 里没有 `CVersion` 类,也没有
`GetGammaVersion` / `GammaVersion` / `EngineVersion` 之类的导出。

`GammaGraphic.dll` 里的 `PS_VERSION` / `VS_VERSION` 是 D3DX shader
编译器版本,`CIDFontVersion` 是 FreeType 字体版本,都是第三方库字段。

所以:

- **核心引擎 DLL 不暴露引擎版本号**;
- 引擎修订只在构建/更新系统的 `[svn] engine` 里;
- `CVersion` 在 Shell/App 层,不在 `GammaCommon2.dll` 的导出表里。

## 5. `May 17 2018 14:31:30` 是什么

在粉刷匠 1.3.3.4.7 的 `libShellClient.so` 里,这段字符串的上下文是:

```text
GammaException:
CreateProfile with exist name!!
D:\16a_fenshuajiang\src\engine\cpp\src\GammaCommon\GammaProfile.cpp
May 17 2018
14:31:30
```

`May 17 2018` 和 `14:31:30` 是两个独立的 C 字符串,紧跟在
`GammaProfile.cpp` 路径后面。这是 MSVC 的 `__DATE__` / `__TIME__`,
也就是 `GammaProfile.cpp` 这个翻译单元的编译时间,不是版本号。

它只能说明:**2018-05-17 14:31:30 编译过 `GammaProfile.cpp`**。
同一批 `.so` 里其他文件可能是不同时间编译的;`__DATE__` 不是链接时间,
更不是引擎 revision。

## 6. 古域2:编译时间最新,但代码分支更旧

古域2 的 `version.inf` 只有:

```ini
[Version]
ID = 0.9.12.32
```

没有 `[client] ver`,也没有 `[svn]`。`ShellClient.exe` 里:

```text
svn            0 处
implib         0 处
engine         0 处
version.inf    0 处
```

也就是说,古域2 的 Win32 分支**没有手游更新器那套 `[svn]` 版本比对**;
能看到的 `CVersion` 用途是 `EDataVersion` / `GetDataVersion` /
`SetDataVersion` 这类数据版本;PE 版本资源是另一套,不走 `CVersion`。

这解释了你的观察:

- 古域2 的 PE 时间戳是 2024-04-24,只说明**有人在 2024 年重新编译了
  这个老分支**,不说明引擎代码比粉刷匠新;
- 古域2 用的还是 `.pkg` v0/v1、`.tex` `0x2712`、`.gui` `0x2714`、
  `.mtr` `0x2712/0x2713`;
- 粉刷匠 1.3.x 已经换成 `.r` + filelist,并带 `[svn] engine=27479`
  的更新器;
- 所以“编译时间”与“代码年龄/格式版本”是两件事。

| | 古域2 0.9.12.32 | 粉刷匠 1.3.3.4.7 |
|---|---|---|
| 容器 | `.pkg` v0/v1 | `.r` + filelist |
| 资源头 | `.tex` `0x2712`、`.gui` `0x2714` | 后续 `.r` 资源体系 |
| 更新器 | 无 `[svn]` 比对 | `[svn] engine=27479` |
| 版本文件 | `version.inf [Version] ID` | `assets/version.inf [Data]` + `etc/version.inf [client]/[svn]` |
| 构建时间 | 2024-04-24(重编译) | 2018-05-17/18 |

另外,古域2 的 `ShellClient.exe` FileVersion 还停在 `0.8.5.0`,
而 `version.inf` 已经是 `0.9.12.32`;PE 版本资源同样不能当客户端版本。

## 7. 结论

1. **没有统一的 Gamma 引擎语义版本。**
2. **引擎修订用 SVN revision 跟踪**,在手游的
   `etc/version.inf [svn] engine` / `implib`;粉刷匠最终版是 `27479`。
3. **`CVersion` 是 App/数据/包的 5 段 64 位版本类型**,不是引擎版本;
   `GetModuleVersion` 只是把项目版本硬编码进壳。
4. **核心引擎 DLL 只暴露 `CCommonFileHead::GetVersion`**,即文件头版本。
5. **`May 17 2018 14:31:30` 是 `GammaProfile.cpp` 的编译时间**,不是版本。
6. **古域2 的 2024 重编译是老分支重编译**;它没有 `[svn]` 更新器,
   格式也比粉刷匠旧。

## 8. 待确认

1. `[svn] engine` 的仓库地址/分支命名(客户端只存 revision,不存 URL);
2. 古域2 分支在 2016 年构建时对应的 engine revision(客户端未记录);
3. `implib` 与 `engine` 始终相同,是同一仓库的两个标签还是复制值;
4. `CVersion` 的 `reserve` 字段语义(样本里古域2 是 `0`,
   粉刷匠 1.x 是 `1`;可能是代次/平台位,但没有证据)。
