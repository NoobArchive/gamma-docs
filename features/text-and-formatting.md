# 文本渲染与格式化

> 实现:`Gamma::CGRichParser`(`libShellClient.so`,符号 `_ZN5Gamma12CGRichParser*`)、
> `Gamma::CGRichWnd` / `CRichWndParser`。
> 证据:`CGRichParser::AddText` / `AddSpecial` / `AddChar` / `ResetStyle` /
> `NewLine` 反编译,以及 `config/dictionary/*.txt` 的实际用词。

## 1. 适用范围

`#` 富文本只由 **`CGRichWnd`** 解析:

- `CGRichWnd::DrawWndText` → `CGRichParser::Draw`;
- 普通 `CGWnd::DrawText` / `CGButton::DrawText` 直接走 `CSmthFont::DrawText`,
  **不会**解释 `#` 代码(所以按钮标题里的 `#R` 会原样显示,除非控件本身是
  `CGRichWnd` 模板)。

`CGRichParser::AddText` 逐字节扫描;`\r` 被忽略,`\n` 与 `#r` 等价换行,
其余字符按 UTF-8 交给 `AddChar`。`#` 后没有可识别字母时按普通字符处理。

## 2. 代码表

以下均来自 `CGRichParser::AddSpecial` 的 switch 分支。

### 2.1 颜色

| 代码 | 含义 | ARGB |
|---|---|---|
| `#cAARRGGBB` | 文字颜色 | 8 位十六进制;也接受 `#cRRGGBB`(自动补 `FF`) |
| `#eAARRGGBB` | 文字底色/描边色 | 8 位十六进制 |
| `#R` | 红 | `FFFF0000` |
| `#G` | 绿 | `FF00FF00` |
| `#B` | 蓝 | `FF0000FF` |
| `#Y` | 黄 | `FFFFFF00` |
| `#K` | 黑 | `FF000000` |
| `#W` | 白 | `FFFFFFFF` |
| `#A` | 浅绿 | `FF9CF46C` |
| `#M` | 橙红 | `FFFF1200` |
| `#N` | 米黄 | `FFFFFE91` |
| `#V` | 紫 | `FF8000FF` |

`#c` 的十六进制解析最多 8 位;6 位时补不透明 `FF`。实际字典几乎都用 8 位,
例如 `#cffde0000`、`#cfffff770`、`#cff5186ff`。`#c(` 是另一种语法,见 2.4。

### 2.2 字体与排版

| 代码 | 含义 | 备注 |
|---|---|---|
| `#f<00-99>` | 字号(px) | **只读 2 位十进制**;`#f` 或 `#f0` 恢复默认字号。`#f100` 会解析成 `#f10` + 字面 `0` |
| `#s<num>` | 字间距 | `#s` 恢复默认字间距 |
| `#l<num>` | 行高 | `#l` 恢复默认行高 |
| `#b` | **切换闪烁** | 不是粗体;再按一次关闭 |
| `#b<0-999>` | 打开闪烁并写入一个非零值 | 数字只作为“非零开关”;闪烁周期固定 1000ms。`#b0` 在关闭状态下仍会开启(内部存 -1) |
| `#u` | 切换下划线 | |
| `#o` / `#p` / `#q` | **未实现** | `AddSpecial` 对这三个字母直接 `return 0`,会按普通字符显示,不会改样式 |
| `#r` | 换行 | 行高 = 当前最大字高 + 2 |
| `#n` | 清除样式 | 恢复默认文字色/底色,关闭闪烁、下划线;不重置字号/字距/行高 |
| `#{` … `#}` | 保存/恢复样式块 | 可嵌套;`#}` 恢复颜色、底色、字号、字距、行高、闪烁、下划线、超链接 |
| `##` | 字面量 `#` | |

### 2.3 段落对齐:`#P0` … `#P8`

`#P` 读取一位数字(0..8,越界按 8),用 `CGRichParser::SetStyle` 写入
`CGWnd::GetStyle()` 的高位对齐标志。实测映射:

| 代码 | style 位 | 对齐 |
|---|---|---|
| `#P0` | `0x08000000` | 水平左 + 垂直底 |
| `#P1` | `0x09000000` | 水平中 + 垂直底 |
| `#P2` | `0x0A000000` | 水平右 + 垂直底 |
| `#P3` | `0x04000000` | 水平左 + 垂直中 |
| `#P4` | `0x05000000` | 水平中 + 垂直中 |
| `#P5` | `0x06000000` | 水平右 + 垂直中 |
| `#P6` | `0x00000000` | 水平左 + 垂直顶 |
| `#P7` | `0x01000000` | 水平中 + 垂直顶 |
| `#P8` | `0x02000000` | 水平右 + 垂直顶 |

`SetStyle` 会保留 `0x03000008` 这组已有位,只替换对齐部分。

### 2.4 超链接与内嵌资源

| 代码 | 含义 |
|---|---|
| `#c(<payload>)` | 从这里开始一段超链接,`payload` 是点击后传给 Lua 的链接 ID |
| `#c()` | 结束当前超链接 |
| `#i<hex>` / `#<decimal>` | 插入内嵌图标;`#i` 走十六进制,`#数字` 走十进制(最多 4 位) |
| `#F<resource>#` | 切换内嵌字体/资源(扫描到下一个 `#`),现用文本未出现 |

超链接由 `CGRichWnd` 的 `GM_WM_RICH_CLICK_ID` 事件接收,
Lua 侧在 `CGRichWnd:OnHyperLinkClick` 里取出 `GetHyperLinkIDString`,
再交给 `CGameClient.m_CmdMgr:TriggerHyperLink`。聊天/赛事邀请的
`#u#c(链接)正文#c()` 就是这种用法。

`#F` 在 `AddSpecial` 里调用 `CResourceManager::CreateResource` 并把结果写入
解析器的字体槽;它会临时把 `#` 改成 NUL 再恢复,因此资源名里不能含 `#`。

### 2.5 `#b` 的实测修正:它是闪烁,不是粗体

`CRichText` 构造时把 `#b` 的值存到 `+56`。`CRichText::Draw` 里:

```c
if (*(int *)(this + 56) != 0) {
    t = GUIMgr->GetTime();
    int d = abs(t % 1000 - 500);
    color *= d / 500.0f;
}
```

所以它做的是 **1000ms 周期、三角波透明度** 的闪烁:

- `#b` 在关闭状态 → 打开;再 `#b` → 关闭;
- `#b<数字>` 只在“从关闭变打开”时读取数字;数字本身不改变周期,
  只要求非零(`#b0` 内部会存 `-1`,仍然是开);
- 已经开启时再写 `#b<数字>` 会直接关闭,数字被忽略。

当年玩家用 `#b` 做闪烁公告/闪烁文字,就是这个机制,不是字体加粗。

### 2.6 `#f` 只读两位

`AddSpecial` 的 `#f` 调用:

```c
GetNumber(a3 + 1, &len, 2);   // 最多 2 位十进制
```

因此:

```text
#f36     -> 36
#f99     -> 99
#f100    -> 字号 10，后面的 "0" 当普通字符显示
#f0      -> 恢复默认字号
#f       -> 恢复默认字号
```

公告栏/聊天里想用 100 以上的字号,引擎不支持;只能换更小的 UI 或
用图片。

### 2.7 `#i` / `#<decimal>` 内嵌图标的来源

`#i` / `#数字` 最终调用 `CRichIcon` 构造:

```c
CRichIcon(index, GUIMgr, iconID, ...);
// 内部：
imageList = CGUIMgr::GetRichIcon(iconID);
```

`GetRichIcon(id)` 查的是 `CGUIMgr` 的 rich-icon 表,表项由
`CGUIMgr::AddRichIcon(id, texture, rects, count, scale, tips)` 注册。
游戏侧注册入口在:

```lua
-- misc/ShellClientLua/CGameClient.lua
LoadLuaConfig( self:GetGameSettingPath() .. "iconconfig.lua",
               IconMgr, IconMgr.LoadIconConfig, false );
```

`CIconManager:LoadIconConfig` 遍历 `g_data_iconconfig`,把
`sFrameRects`(分号分隔的 left;top;right;bottom)转成 float buffer,
再调用 `AddRichIcon(k, sFileName, buffer, 1, nScale, "")`。

`config/iconconfig.lua` 的结构(参考爆彩童话的现成文件):

```lua
local t = g_data_iconconfig or {}

local l = {
    { "gui/tex/my_icons.tex", "0;0;32;32", 1.0 },
    { "gui/tex/my_icons.tex", "32;0;64;32", 1.0 },
}

t[1001] = l[1]
t[1002] = l[2]

g_data_iconconfig = t

-- 文件末尾还有 sFileName/sFrameRects/nScale 的 metatable 映射
```

添加步骤:

1. 把图标画进一张 `.tex` 图集,放到 `gui/tex/`(例如 `my_icons.tex`);
2. 在 `config/iconconfig.lua` 里加一条 `{文件, "左;上;右;下", 缩放}`;
3. 用唯一的数字 ID 映射:`t[1001] = l[N]`;
4. 文本里写 `#i3E9`(十六进制,0x3E9 = 1001)或 `#1001`(十进制);
   注意 `#i1001` 是十六进制 0x1001 = 4097,不是 1001;
5. 只在 `CGRichWnd` 里有效;ID 不存在时 `GetRichIcon` 返回 null,
   `CRichIcon::Draw` 直接不画,没有占位图。

`config/iconconfig.txt`(`nID/sTextureFileName/nLeft/nTop/nRight/nBottom`)
是另一张表,给 `CIconManager:SetIconToRichButton` / `CRichIconWnd` 的
按钮图标用,不是 `#i` 的 rich-icon 表。粉刷匠 `gx_dump` 里能看到
`iconconfig.txt`,但 **没有 `iconconfig.lua`**(Re0 日志里也出现过
`GET /data/config/iconconfig.lua 404`),所以当前 dump 直接测试 `#i`
很可能看不到图标;实际客户端需要把生成的 `iconconfig.lua` 补进
`config/`。爆彩童话的 `config/iconconfig.lua` 可以作为格式参考。

`#F<resource>#` 不是图标,它切换的是字体/资源槽;不要把它当图片用。

## 3. 实际用法

`config/dictionary/*.txt`(UTF-16 `id<TAB>文本`)里出现最多的是:

```text
#cffde0000未解锁#n
#u#cfffff770%s#u#n
#f36当前分数：#f0#P0(没有足够空格...)
#{#f80#cff5186ff#effead9b1%d#}
#r#r1.1 ...
```

统计(仅 `gx_dump` 文本):

| 代码 | 次数 |
|---|---:|
| `#r` | 526 |
| `#c` | 138 |
| `#n` | 111 |
| `#u` | 110 |
| `#f` | 26 |
| `#e` | 16 |
| `#R` | 13 |
| `#P` | 9 |
| `#{` / `#}` | 各 4 |
| `#Y` | 4 |

`#s` / `#l` / `#i` / `#F` 在粉刷匠的字典里没有实际用例,主要由引擎/
其他 Gamma 项目保留。`#b` 也不在字典里,但玩家/运营会在公告栏、
聊天等 `CGRichWnd` 文本里手动写 `#b` 做闪烁;`#o/#p/#q` 则是
未实现,写了只会原样显示。

## 4. 渲染器注意事项

做静态预览或文本提取时:

1. `#c...` / `#e...` 是 8 位十六进制,`#R` 等是固定 ARGB;
2. `#P` 改的是窗口对齐而不是文本内容;
3. `#c(` 里的内容是链接 ID,不是可见文字;`#c()` 之前的所有字符才是链接正文;
4. `#n` 不会恢复字号,长文本里 `#f36...#n` 之后仍是 36px,需要显式 `#f0`;
5. `#r` 换行会带上“当前行最大字高 + 2”的行距,不是固定行高。

> 参考:`Gamma引擎相关/gammaray-py/src/deltaxutils/gamma_formats.py`
> 的 `rich_to_plain()` 目前只做最小剥离;要精确排版需按上表实现状态机。
