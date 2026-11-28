# DeltaXUtils 代码整洁度评估（重构后）

> 评估对象：`gammaray-py/src/deltaxutils`
> 首次评估：2026-11-20 ｜ 重构后复查：2026-11-28
> 工具：`ast` 统计 + `uvx ruff check`

## 1. 重构结果

原先 3,349 行 / 130 函数的 `gamma_formats.py` 已按格式拆到
`deltaxutils/classes/`；`gamma_models.py` 同样拆成 `classes/models/`。
两个旧文件只保留 **兼容 re-export + 直接运行入口**。

| 文件 | 行数 | 内容 |
|---|---:|---|
| `classes/cli_formats.py` | 1,009 | 旧版格式 CLI（命令注册/打印） |
| `classes/gui.py` | 770 | `.gui` 解析、Pillow 渲染、Godot JSON |
| `classes/eft.py` | 499 | `.eft` 解析 |
| `classes/tex.py` | 497 | `.tex` / ATF / 旧版纹理 |
| `classes/models/glb.py` | 390 | glTF 2.0 写出 |
| `classes/eqp.py` | 315 | `.eqp` + 皮肤表 |
| `classes/models/ams.py` | 289 | `.ams` piece 树 |
| `classes/models/anf.py` | 215 | `.anf` / 四元数 |
| `classes/models/cli.py` | 164 | 模型 CLI |
| `classes/models/common.py` | 145 | 打包顶点/法线 |
| `classes/package.py` | 142 | `.r` / filelist |
| `classes/mtr.py` | 138 | `.mtr` |
| `classes/models/ans.py` | 119 | 骨架/绑定 |
| `classes/imaging.py` | 107 | PNG / DXT |
| `classes/common.py` | 101 | `CCommonFileHead` / 文本 |
| `gamma_formats.py` | 169 | 兼容 shim |
| `gamma_models.py` | 59 | 兼容 shim |

## 2. 已完成的 P0

- `gamma_formats.py` / `gamma_models.py` 不再包含实现，只做 re-export；
- `CCommonFileHead` 有了与 `libShellClient` 对应的名字，旧 `CommonFileHead` 保留别名；
- 去掉了 `import texture2ddecoder` 失败时的 stdout 打印（改为静默降级，
  真正需要时在转换结果里报 `etc2 needs texture2ddecoder`）；
- `pyproject.toml` 增加 `target-version = "py310"`，`ruff check src` 通过；
- 机械修复了 E701/E702、导入排序、`__all__` 排序、UTF-8 coding 声明等。

## 3. 剩余问题

以 `ruff --select BLE001,SIM115,RUF046,B023,RUF059,S110,RUF012` 统计
整个 `src/`：**143 条**（含尚未迁移的构建/工具模块）。

| 规则 | 数量 | 说明 |
|---|---:|---|
| `BLE001` | 49 | `except Exception`；批量工具合理，但解析回归会被掩盖 |
| `SIM115` | 42 | `open()` 未用 `with`；`Path.read_bytes()` 可消掉大部分 |
| `RUF046` | 22 | 多余 `int()` |
| `RUF059` | 15 | 未使用解包变量 |
| `B023` | 8 | 闭包捕获循环变量（当前均为同步调用） |
| `S110` | 5 | `try/except/pass` |
| `RUF012` | 2 | `TexFile.LEGACY_BPP` / `LEGACY_BLOCK` 只读字典 |

结构上还剩：

1. `render_gui`（381 行）与 `_eft_unit`（140 行）仍偏大；
2. `_GuiReader` / `_EftReader` 各有一套 u8/u16/u32/string，可抽公共 reader；
3. 没有类型标注 / pytest 金样本，回归仍靠手工跑 213 gui、754 eft 等；
4. `cli_formats.py` 仍有 1,009 行，主要是 argparse 注册和打印逻辑，
   可以再拆成 `cli/{tex,package,gui,eft,mtr,eqp}.py`；
5. `rpack.py` / `texbuild.py` / `pkg_*` / `gmz_unpack.py` 仍在顶层，
   属于“构建/工具”而非“格式类”，可在下一轮统一搬进 `classes/`。

## 4. 建议顺序

| 优先级 | 动作 | 风险 |
|---|---|---|
| P0 | `open()` → `with` / `Path.read_bytes()`；去掉多余 `int()` | 低 |
| P1 | `BLE001` 按格式收窄到 `ValueError` / `struct.error` / `OSError` | 中 |
| P1 | 抽 `classes/reader.py`，合并 `_GuiReader` / `_EftReader` | 中 |
| P2 | 拆 `render_gui` / `_eft_unit` / `cli_formats.py` | 中高 |
| P3 | 金样本测试（213 gui / 754 eft / 67 mtr / 5 eqp / pack 往返） | 低 |

## 5. 结论

**从“单文件逆向工作台”变成了有边界的小型格式库：约 8/10。**

最大收益已经拿到：

- 改一个格式只需要开一个 100–500 行的模块；
- GammaRay 与旧命令行共用同一套实现，行为没有分叉；
- 新格式可以按 `classes/<name>.py` 增量加入，不必再滚 3,000 行。

剩下的主要是机械清理（`open` / 异常 / `int()`）和两个大函数，
不影响当前功能，可以按模块逐步做。
