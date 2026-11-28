# 敏感词过滤(Ultra Say Filter)

> 实现:`Gamma::CUSFilter`(`libShellClient.so`)。
> 数据:`config/ultra_say_filter.txt`,由 `CGameAppClient::LoadCfg` 在启动时
> 调 `CUSFilter::Load` 载入。
> 本文只以 `_agent-sandbox/gx_dump/config/ultra_say_filter.txt` 为样本,
> 不引用其他项目的词库内容。

## 1. 文件格式

样本是 **UTF-8(带 BOM)的 TSV**,12 行(1 行表头 + 11 条测试词),
322 个字符,约 516 字节:

```text
nID	sString	nChatFilter	nRoleFilter	nNameFilter	nMailFilter
```

| 列 | 含义 |
|---|---|
| `nID` | 行号,仅用于编辑/排序 |
| `sString` | 词条本身 |
| `nChatFilter` | 聊天过滤模式 |
| `nRoleFilter` | 角色名过滤模式 |
| `nNameFilter` | 其他名字/昵称过滤模式 |
| `nMailFilter` | 邮件过滤模式 |

模式值(`CUSFilter::OnLoadedEnd` 只认这三个):

| 值 | 含义 |
|---:|---|
| `0` | 该场景不启用 |
| `1` | **子串匹配**:出现即替换/拒绝 |
| `2` | **整串匹配**:只有输入与词条完全相等才替换/拒绝 |

样本 11 条的分布:

```text
nChatFilter  0:7  1:3  2:1
nRoleFilter  0:5  1:4  2:2
nNameFilter  0:6  1:2  2:3
nMailFilter  0:8  1:2  2:1
```

可见它是一份覆盖三种模式的**功能测试样本**,不是完整运营词库。

## 2. 载入

`CUSFilter::OnLoadedEnd`:

1. 用 `CTabFile` 读 TSV,表头按列名取值;
2. 每条记录保存 `sString`、字节长度、字符数,以及 4 个模式字节;
3. 额外追加 33 条单字符规则(ASCII `1..32` 与 `127`):
   - 角色名/其他名字 = 子串模式(`1`);
   - 聊天/邮件 = 关闭(`0`);
   - 也就是名字里禁止控制字符,但聊天允许;
4. 对所有“至少一个模式非 0”的词条建一个索引,过滤时按场景只遍历对应索引。

`CUSFilter::Load` 走 `GammaFileMgr` 的 `config/ultra_say_filter.txt`。
文件缺失会抛异常(`File '...' Not Exist!!!`),不会静默跳过。

## 3. 匹配与替换

### `Filter(buffer, size, type)`

用于**聊天内容**:直接把缓冲区里的命中词替换掉。

- `type` 取 `eFilter_Chat`(0)…`eFilter_Mail`(3);
- 先 `strnlen(buffer, size-1)`;
  - 如果 `size-1` 内没有 NUL,认为输入被截断/溢出,整段填成掩码字符并补 NUL;
- 模式 `1`:用 `GammaStrHelper::StrStr` 找子串,命中后:
  - 把命中段填成掩码字符;
  - 把后面的文本前移,保持字符串长度缩短;
  - 继续找下一次命中;
- 模式 `2`:`strcmp` 整串相等才把整段填成掩码;
- 掩码字符默认是 **`?`(0x3F)**,由 `CUSFilter::SetMask` 修改(Lua 可调用);
- 如果词条里含 `#`,`StrStr` 会关闭“跳过富文本标签”的行为,按字面匹配;
  不含 `#` 时,匹配会跳过 `#R`、`#c...` 等标签,避免把颜色代码算进正文。

### `CheckString(text, size, type)`

用于**昵称、公会名、公会宣言、个性签名**等“不允许出现”的场景:

- 命中任意模式 `1` 子串或模式 `2` 整串,返回 `0`(失败);
- 否则返回 `1`(通过);
- 不修改原字符串。

Lua 侧的实际调用:

| 位置 | 类型 |
|---|---|
| `CGameClient` 改昵称 | `eFilter_RoleName` |
| `CHeadWnd` 个性签名 | `eFilter_Chat` |
| `CWndClan` / `CWndCreateClan` / `CWndSetClanInfo` 公会名/宣言 | `eFilter_Chat` |
| `CInstantMessageDataMgr:FilterChar` 聊天正文 | `eFilter_Chat` + `Filter` |

`eFilter_OtherName` / `eFilter_Mail` 在粉刷匠客户端 Lua 里没有直接调用,
但服务端/其他 Gamma 项目可以复用同一张表。

## 4. 行为细节

- 匹配是**逐字节、区分大小写**的;没有自动 lower-case。
  需要覆盖大小写时,词库必须自己列出变体。
- 替换按“字符数”填掩码,但前移按字节长度处理;UTF-8 多字节词条在
  长文本中间可能出现尾部残留字节。样本词条以 ASCII 为主,未触发这个问题。
- `#` 的两种含义:
  - 词条不含 `#`:过滤时跳过富文本标签,只匹配可见文字;
  - 词条含 `#`:按字面匹配,可用于拦截 `#c...` 一类代码注入。
- `CheckString` 只判断“是否存在”,不会告诉你命中了哪一条;运营排查需要
  在服务端另做记录。

## 5. 与 `appstring.txt` 的关系

`appstring.txt` 里的 `invalidsignature` 等是**更新/校验提示文本**,与
`ultra_say_filter.txt` 无关。两者都由 `CAppUpdateMgr` / `CUSFilter` 在启动
阶段读取,但用途分别是 UI 文案和输入过滤。
