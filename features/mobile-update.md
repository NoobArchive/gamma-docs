# 手游端更新/加载器

自 2015 年《全民猎妖》开始,所有手游通用。

《爆彩童话》《贪吃蛇乐园》《粉刷匠大作战》UI 资源可互换;直到《粉刷匠大作战》
最终版本仍有全民猎妖残留。

> 实现:`CAppUpdateMgr` / `CUpdateWnd` / `CLoadingUI`(`libShellClient.so`)。
> 配置:`etc/appstring.txt`、`etc/version.inf`、`etc/client_config.xml`、
> `etc/directory.xml`、`etc/logo*.inf`。

## 1. 启动与更新链路

1. `CAppUpdateMgr::Init` 读取:
   - `etc/appstring.txt` 到字符串表;
   - `etc/version.inf` 的 `[client] ver` 与 `[svn]` 各键;
   - `etc/client_config.xml`(资源搜索路径、窗口尺寸等);
   - `etc/directory.xml` 的 `DataPath`。
2. 拼出更新检查 URL,参数包括 `time`、`client_version`、`package_version`、
   `shell_version`、`user_param`、渠道 PID/GID。
3. 拉取服务端 INI(`OnNewCodeVersionRetrieved`),读取:
   - `Media.Code` / `Media.SDKType` → 写入 `media_code` / `media_sdk_type`;
   - `UpdateInfo.URL` → `CAppUpdateMgr` 的更新地址;
   - `ServerList.URL` → `server_list`;
   - `Data.URL` → `netmusic_path`;
   - `ChannelShare.URL` → `channel_share`;
   - `Review.Version` / `Review.Path` → 审核/热更分支;
   - `AndroidCode`、`AndroidCoreCode_armeabi-v7a` 两个包段:
     `Version` / `Size` / `Md5` / `URL`,以及 `AndroidCode.Signature`;
   - `Silent.Size`、`Stat.ActiveUrl` 等运营字段。
4. 比较本地 `version.inf` 的 `[svn]` 与包版本,决定是否下载;
   下载后解 LZMA、写 cache、重启加载新模块。
   `[svn]` 的 `engine`/`implib` 是引擎的 SVN revision,不是语义版本;
   详见 [`engine-versioning.md`](engine-versioning.md)。
5. 资源侧仍由 `filelist_<Data.Version>.r` + 热更新 cache 驱动,
   详见 [`../formats/package.md`](../formats/package.md)。

`etc/directory.xml` 里粉刷匠的正式 `DataPath`:

```text
http://bop.webpatch.sdg-china.com/fenshuajiang/versioninfs/
```

该地址只提供版本检查/服务器列表一类的 INI,不直接分发 filelist 或资源包;
资源更新走另一套 filelist/cache 逻辑。

## 2. 检查更新画面

`CUpdateWnd::OnCreated` 先尝试 `etc/UpdateVideo.264` + `UpdateVideo.mp3`:
存在就播放视频,播完进入 logo 幻灯片;不存在则直接走 logo。

logo 规则(`CUpdateWnd::OnPlayEnd` / `DrawWndBackground`):

- 文件对:`logo0.jpg` + `logo0.inf`,`logo1.jpg` + `logo1.inf`……直到缺号;
- `logoN.inf` 的 `[Size] Width/Height`:
  - `0` = 使用原图尺寸/由另一边保持比例;
  - `0 < 值 <= 1` = 屏幕宽/高的比例;
  - `> 1` = 像素;
- `[Option] Time` = 该张显示时长(ms);`< 0` 表示等待点击/回调;
- `logo0` 缺失时使用内嵌的 8293 字节默认图,不会黑屏退出。

内嵌图在 `libShellClient.so` 的 `.rodata`:

- 1.3.3 armeabi-v7a:VA/文件偏移 `0x5283A0`;`CUpdateWnd::OnPlayEnd`
  在 `logo0.jpg` 打不开时设 `size=8293`、`buffer=&unk_5283A0`;
- 1.1.16.1 armeabi-v7a:`0x4D65C8`;1.1.19:`0x4E7618`;
- 前 8292 字节是完整 JPEG(以 `FF D9` 结束),第 8293 字节是 `0`;
- 256x128 RGB,就是默认的“GAMMA”字标;
- 直接从对应 offset 截 8293 字节即可还原成 `.jpg`。
  这个默认图只用于 `logo0`, `logo1` 及以后没有 fallback。

`etc/logo0.inf` 实测:

```ini
[Size]
Width = 0
Height = 0.3
[Option]
Time = 2000
```

即 logo 按屏幕高度的 30% 等比缩放。**同一张 `logo0` 纹理还会被拉伸成整个
更新窗口的背景**,再在中间画一次按比例缩放的 logo(见 `DrawWndBackground`
的两次 `RenderDefault2D`)。因此:

- 图片必须自带能铺满全屏的黑色/不透明背景,否则拉伸后整屏颜色会变;
- 已知可用尺寸是 `256x128`(粉刷匠/爆彩童话/贪吃蛇乐园)和
  `512x128`(全民猎妖/雷霆射击);
- 其他尺寸/比例不一定会被引擎拒绝,但会让“黑色背景”看起来被破坏,
  这是双次绘制 + 比例缩放的结果,不是解码失败。

## 3. 版本检测失败允许继续加载

这是 1.1.6.6–1.2.x 与 1.3.x 的一个明确代码差异,不是配置项。

`CAppUpdateMgr::OnNewCodeVersionRetrieved(this, ini)` 在 **服务端 INI 为空**
(`ini == nullptr`)时:

### 1.1.6.6 / 1.2.3(均已反编译)

1.1.6.6:

```c
if (ini == nullptr) {
    result = 0;
    this[208] = 0;
    GammaFileMgr()->Load("pkgroot:/version.inf", "", 0);
}
return result;
```

1.2.3 的同一条分支只是结构体偏移不同(`this+160`),逻辑相同:

```c
this[160] = 0;
result = 0;
GammaFileMgr()->Load("pkgroot:/version.inf", "", 0);
```

- 不调用 `ShowLoadingMsg`;
- 把标志字节 `this+208` 置 0;
- 直接加载本地 `pkgroot:/version.inf`;
- 更新器返回失败,但启动流程继续用包内资源。

### 1.3.x(粉刷匠 1.3.3.4.7)

```c
if (ini == nullptr) {
    result = 0;
    ShowLoadingMsg(1);      // 1 = versionfailed
}
return result;
```

`CLoadingUI` 的字符串表索引 1 正是 `versionfailed`:

```text
#R版本下载失败,无法下载版本,请检查网络连接
```

所以 1.3.x 在版本检查失败时停在错误框,不再回退本地 `version.inf`。
1.1.6.6 的这条分支没有 `invalidsignature` / `ShowSignatureInvalidMsg`
引用(这两个符号从 1.1.7.1 二测初版才出现),也印证它是更早的“宽松启动”逻辑。

> 结论:想恢复“版本检测失败仍可进游戏”,不能只改 `appstring.txt`;
> 需要在 `OnNewCodeVersionRetrieved` 的空 INI 分支去掉 `ShowLoadingMsg(1)`,
> 并补上 `pkgroot:/version.inf` 的本地加载。

## 4. 文件校验功能

先说结论:**粉刷匠没有对本地资源做逐文件哈希校验**;它做的是
“下载包 MD5 + APK 签名”两层校验,而且只在更新流程里生效。

### 4.1 下载包 MD5

`CAppUpdateMgr::CheckMd5(ECodeType, data, size)`:

- 从 `this + 24*type + 144` 取服务端给的期望 MD5;
- 对下载到的包算 MD5,转成小写十六进制比较;
- 不一致 → `ShowLoadingMsg(3)` → `programfailed`
  (`#R程序下载失败,无法下载程序,请检查网络连接`)。

调用点只有 `OnNewCoreCodeLoaded`(核心代码包),不是每个 `.r` 资源包。

### 4.2 APK 签名

`OnNewCodeVersionRetrieved` 读取 `AndroidCode.Signature`:

```c
GetApplicationSignature(buf);          // Java PackageManager 签名
this[97] = (strcmp(buf, serverSignature) == 0);
```

- 服务端没给 `Signature` 时,`this[97]` 保持 1;
- 下载/安装前若 `this[97] == 0`,调用
  `CUpdateWnd::ShowSignatureInvalidMsg(CAppUpdateMgr::OpenOfficalURL)`;
- `CLoadingUI::OnSignatureInvalidMsg` 把 `appstring.txt` 的
  `invalidsignature` 设为提示文本,按钮回调打开 `officalurl`。

`invalidsignature` 原文:

```text
#r#r#r1.您的游戏包可能是在非正常渠道下载，导致无法更新；
#r2.点击下方#R 【确定】 #n按钮，下载#R官方最新包#n；
#r3.您也可以加入官方Q群：#R656889474#n 获取更多信息。#n
```

### 4.3 为什么看起来“没有校验”

- 本地 `assets`/cache 里的 `.r` 只在 filelist 层做**大小**核对
  (`fl-verify` 的 `size_mismatch`),没有逐文件 SHA/MD5;
- 签名校验只在服务端返回 `AndroidCode.Signature` 且走更新下载时触发;
- 服务器早已下线,正常启动不会进入这段逻辑;
- 所以改包/替换资源不会被客户端哈希拦截,能启动与否主要取决于
  filelist 的版本号、包大小和路径是否匹配。

`filelistfailed` 是 filelist 拉取/解析失败,不是哈希失败;
`programfailed` 才是下载包 MD5 失败;两者不要混用。

## 5. appstring.txt

`etc/appstring.txt` 是 **UTF-16LE(带 BOM)的两列 TSV**:

```text
title<TAB>节奏粉刷匠
reconnect<TAB>正在重新连接...
```

`CAppUpdateMgr::Init` 逐行读入 `std::map<string,string>`;之后所有更新/加载
UI 都通过 `CAppUpdateMgr::GetString(key)` 取文案。

| key | 用途 |
|---|---|
| `title` | 应用/加载框标题 |
| `reconnect` | 重连提示 |
| `nospace` | 存储空间不足 |
| `invalidsignature` | APK 签名不匹配 |
| `officalurl` | 签名失败时“确定”打开的官网 |
| `versionfailed` | 版本检查失败 |
| `filelistfailed` | filelist 下载/解析失败 |
| `programfailed` | 程序包下载/MD5 失败 |
| `extractfailed` | 解压失败 |
| `createappfailed` / `saveappfailed` / `installfailed` / `rebootfailed` | 安装/重启失败 |
| `needupdate` / `needupdatewifi` | 资源更新流量提示 |
| `checkversion` / `updateapp` / `extractres` / `updateres` / `loadingres` | 进度文案 |
| `update_ver` / `update_size` / `update_wifitip` | 版本/大小/WiFi 提示 |

### `title` 到底是什么

`CGameAppClient::OnQueryTitle` 覆盖了 `Gamma::CBaseApp::OnQueryTitle`
(默认返回 `"CApp"`),返回的就是 `appstring.txt` 的 `title`:

```c
const char *CGameAppClient::OnQueryTitle(...) {
    return CAppUpdateMgr::GetString("title");
}
```

它是**引擎向平台层查询应用标题**的接口:

- Windows 构建用它作窗口标题;
- Android 的 launcher 名称来自 `AndroidManifest.xml` / `resources.arsc`,
  不是这个字段;
- 更新/加载对话框也直接把 `title` 设到 `CLoadingMsgTips` 的 `title` 控件。

所以“节奏粉刷匠”在改名“粉刷匠大作战”后仍留在 `title` 里,是
**窗口/加载框标题没有跟着改**,不是游戏名回退。它也不影响包名、渠道名或
服务器识别。

## 6. 跨项目复用

更新器/加载 UI 是 Gamma 手游的公共壳子:

- 《爆彩童话》《贪吃蛇乐园》《粉刷匠大作战》用 `etc/gui/cfg/jieya1.gui`
  + `messagebox_gengxin.gui` + `etc/gui/tex/*` 这套加载 UI;
- 《全民猎妖》《雷霆射击》没有 `etc/gui`,直接用 `etc/loading_*.tex` /
  `logo*.jpg`(`雷霆` 另有 `loginlogo.tex`);
- 粉刷匠最终包同时保留了两套文件,但实际只引用 `etc/gui`;
  `etc/loading_0..4.tex` 是未使用资产,详见
  [`../products/battleofpainter/unused-assets.md`](../products/battleofpainter/unused-assets.md);
- `logo0.inf` 目前只在粉刷匠包里见到;其他项目没有 `.inf`,走默认
  Width=0 / Height=0.3 / Time=1000;
- 1.3.3.4.7 的更新器仍保留 `AndroidCode` / `AndroidCoreCode_armeabi-v7a`
  两段包结构,即使服务器已不再下发。

## 7. 只支持 HTTP,不支持 HTTPS

这是部署更新服务器时最容易踩的坑:**Gamma 手游更新器只发明文 HTTP,
不要给它纯 HTTPS 地址。**

`libShellClient.so` 里的 HTTP 读取在 `CFileReader::ReadFromHttp`:
它直接 `socket()` / `connect()` 到 `CAddressHttp::GetAddr()` 解析出的
地址,然后拼 `GET`,没有任何 TLS 层。请求模板是:

```text
GET <url> HTTP/1.1\r\n
HOST:<host>\r\n
Accept:*/*\r\n
Content-Length: 0\r\n
Connection: Keep-Alive\r\n
\r\n
```

它只做明文 socket + `HTTP/1.1` 解析,没有:

- `https://` 字符串(整个 `.so` 为 0 处);
- `CONNECT` 代理/TLS 握手;
- OpenSSL / mbedTLS / libcurl;
- Java `HttpsURLConnection` / okhttp。

字符串里能看到的 `TLS` 是 C++ 的 thread-local storage / `TLS init function`,
`SSL` 多半是 `lossless` 之类的子串,不是 TLS 协议。

Win32 侧要分开看:

- `Patcher.exe` 导入 `WININET`(`InternetReadFile`),
  `ShellClient.exe` 导入 `InternetOpen` / `HttpSendRequest`;
  WinINet 本身是支持 HTTPS 的;
- 但 `ShellClient.exe` 里唯一的 `https://` 是
  `https://gfb.gameflier.com/Billing/ingame/index_new.asp`,
  是台湾游戏新干线的计费页,不是 Gamma 更新器;
- `Patcher.exe` 本身没有 `http`/`https` 字面量,它读 `Launch.inf`;
- 古域2 的 `Launch.inf` 三项全是 `http://gy2.joyegame.com/patchs/...`。

所以准确的说法是:**手游更新器明确只支持 HTTP;Win32 patcher 理论上
可能走 WinINet 的 HTTPS,但没有实测,发布配置仍然是 HTTP。**

服务端也能验证“有的主机就是只开 HTTP”:

| URL | HTTP | HTTPS |
|---|---|---|
| `res.fsj.mqgamer.com/fsj_serverlist.txt` | 200 | ECONNRESET |
| `www.joyegame.com/` | 200(nginx 404 页) | TLS handshake failed |
| `gy2.joyegame.com/` | 200 | 200(网站本身支持,不代表客户端支持) |
| `d.guyu.games/` | 405(openresty) | 405(openresty) |

> `res.fsj.mqgamer.com` 现在已经是用户自己的服务,这里只用来证明
> “该主机只开 HTTP”,不是妙趣 2017 年的原始内容。

> 261206： 我 vps 忘续费了，卧槽
> res.fsj.mqgamer.com & fsj.mqgamer.com 暂时下线

所以:

- 手游更新器/资源站至少保留一个 `http://` 入口;
- 如果手游服务器只监听 443,客户端会在 `ReadFromHttp` 阶段失败;
- 测服务器存活时,HTTP 和 HTTPS 要分开测,不能用 HTTPS 失败推断“服务没了”。
