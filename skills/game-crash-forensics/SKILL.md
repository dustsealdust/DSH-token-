---
name: game-crash-forensics
description: 当用户反复启动游戏就崩溃、或读档崩溃、或"某个 mod 一开就崩"时使用。把"看游戏错误日志→定位崩溃点→区分 mod 冲突 / 存档数据 / 引擎 bug"固化成流水线：时间线取证、minidump 解析、存档解包、探针 mod（C# + Harmony）编译部署、补丁归属表、A/B 陷阱清单。适用于任何留日志/留 dump 的 Windows 单机游戏（Bannerlord、Total War、P 社、UE/Unity 等），以骑砍 2 为完整战例。
---

# 游戏崩溃取证（通用流水线）

目标：从"一启动就崩 / 一读档就崩"走到"指名到具体 mod 或具体数据"，并且不浪费轮次。

## 0. 铁律（先读）

- **每次启动游戏 3~5 分钟**（启动 25s + 读档 40~60s + 崩溃 + 杀进程）。先取证再启动；能离线做的（解包存档、扫 XML、读 dump、比日志）绝不在游戏里做。
- **同一手段失败 2 次就停**，换方向或汇报，不要无限重试。
- **每次重启游戏前必须问用户**。
- 日志里的"模块列表"常是**存档里记录的清单**，不是实际加载。**实际加载只看进程命令行**：`Get-CimInstance Win32_Process -Filter "name='X.exe'"`。
- 源文件含中文只用 Python/UTF-8 写；PowerShell `Set-Content` 会按 ANSI 解码再写 UTF8，把中文变乱码并吞引号（`CS1010: 常量中有换行符`）。

## 1. 时间线取证（离线，0 次启动）

1. 找齐三样：`logs/*.txt`（引擎日志）、`crashes/<时间戳>/`（dump + 崩溃时拷的存档 + `crash_tags.txt`）、`watchdog_*.txt`。
2. 按 mtime 排序，确认用户说的是哪一次崩溃（用户往往只说"又崩了"）。
3. 日志尾部倒着读，最后 10 行通常就是崩溃点（`Loading Save Game`、`Before Daily Tick`、`HandleResume`…）。
4. 先读 `crash_tags.txt`：里面有实际启动参数 `[Runtime][Arguments]`、模块版本、运行时长，比 dump 便宜得多。

判断"是不是同一个 bug"：看崩溃前最后一条业务日志是否同类，不要看 GUI 表现。

## 2. minidump 解析（离线）

- 文件头 `sig=504d444d`(MDMP)，按 stream 解析，不必装 WinDbg。自写约 150 行 Python（`mdmp.py`）即可得到 `EXCEPTION_CODE`、`param0/param1`、`FAULTING MODULE`、`RSP`、模块表、线程表、栈扫描（从 RSP 起扫 4~8KB，过滤 clr/ntdll/KERNELBASE 帧，只留游戏 dll 的 `module+offset`）。
- **异常码速查**：
  - `0xC0000005` 访问违规，`param1` 是故障地址；`param1=0x55` 之类小值 → 典型"拿空对象当指针读第一个字段"。
  - `0xE0434352` CLR 托管异常，`param0` 是 HRESULT：`0x80004003`=E_POINTER(空引用)。
  - 每次崩溃 `param0` 变了 → 不是同一个崩法，别混查。
- dump 里几乎没有 C# 符号，**托管栈只能靠探针**。

## 3. 存档 / 数据取证（离线）

- 先确认"坏的是存档还是加载过程"，这决定后续所有方向。
- 常见容器：`[int32 头长度][JSON 头][raw deflate 负载]`，`zlib.decompressobj(-15)` 直接解。
- payload 能做：某 id 出现几次、周围字节类型（对象记录 vs 普通字符串）、多档比对、扫 mod 类型名字符串。
- **教训**：不要因为"某 mod 的类型出现在存档里"就定罪，那只说明它存了数据。
- **关键判据**：同一个 id 在所有存档里形态一致 → 存档没异常，问题在加载过程。

## 4. 探针 mod（杀手锏）

dump 只给 native 地址时，写只读探针挂进游戏拿托管栈。

```csharp
public class SubModule : MBSubModuleBase {
    protected override void OnSubModuleLoad() {          // 钩子越早越好
        AppDomain.CurrentDomain.FirstChanceException += (o, e) => {
            var n = e.Exception.GetType().Name;
            if (n != "NullReferenceException" && n != "KeyNotFoundException") return;
            Log.W("EXC " + n + "\n" + Stack(12));
        };
        new Harmony("ZZProbe").Patch(target,
            prefix: new HarmonyMethod(typeof(SubModule).GetMethod("Pre", BindingFlags.Static|BindingFlags.NonPublic)));
    }
    public override void OnGameLoaded(Game g, object init) { /* 读档后统计/修复 */ }
}
```

**编译（Windows 内置 csc）**

```
C:\Windows\Microsoft.NET\Framework64\v4.0.30319\csc.exe /nologo /target:library /platform:x64 @resp.rsp /out:out.dll src.cs
```

- 带空格路径必须走响应文件 `resp.rsp`（每行 `/r:"完整路径"`），否则 `CS2001: 未能找到源文件"&"`。
- 不引用原生 dll（如 `TaleWorlds.Native.dll`），否则 `CS0009: 试图加载格式不正确的程序`。
- 需要 `netstandard.dll`（`...\Framework64\v4.0.30319\netstandard.dll`）。
- dll 被运行中的游戏占用 → `CS0016` / `Device or resource busy`；`Stop-Process` 常无效，用 `taskkill /F /T /PID <pid>`。

**部署**：`Modules/<Id>/bin/Win64_Shipping_Client/<Dll>.dll` + `SubModule.xml`。XML 必须与已知能用的模块同构（`<Version value="v1.0.0"/>` 三段式，缺了报 `Wrong version as string`；乱加 `Official`/`DefaultModule` 会静默不加载）。
**启动**：`-WorkingDirectory` 必须是 `bin\Win64_Shipping_Client`，用根目录立刻 `exit code 25`。

## 5. 补丁归属表（谁改了这个方法）

- Harmony 正确入口是 `HarmonyLib.HarmonySharedState`（`typeof(Harmony).Assembly.GetType("HarmonyLib.HarmonySharedState")`），不是 `Harmony.GetPatchInfo`（后者键不匹配，永远空）。
- `PatchInfo` 的集合是**字段** `prefixes/postfixes/transpilers/finalizers`；`Patch.owner` 与 `Patch.patchMethod` 也是**字段**。
- 输出 `方法 ==> prefix by <owner> :: <patchMethod>`，owner 再映射 SubModule.xml 的 Id。
- 别被骗：`xxx_Patch2` 是"同方法两个补丁"，不是两个 mod；一个 mod 打 1700+ 补丁在大型 mod 很常见。

## 6. A/B 两大陷阱

- **缺模块读不进档**：想关一半 mod 做二分时，存档会因缺模块直接读不进来，这不是 bug 复现。
- **干净环境做不了对照**：只留官方模块同样读不进档。要么全模块 + 运行时开关，要么别做。

**运行时开关**：对已挂的 patch 按 owner 再挂一个 `return false` 前缀即可屏蔽，不必改 mod 列表。先确认开关真生效（日志打 `method=?` / `skipped=0` 就是没生效）。

## 7. 别把"绕过"说成"修好"

- 让 `GetTotalWage` 返回 0、跳过 `CalculatePerkEffects`、在 UI 构造器替换坏对象 —— 都是 **shim**，用户撤掉模块就复发，必须明确说明。
- 真修只有三类：修数据（存档/配置）、修触发源（肇事 mod）、修版本（DLC/游戏/框架不匹配）。
- 三者都做不到时，如实说"这档报不了，环境层限制"，并给最小代价方案 + 备份位置。

## 8. 报告模板

```
【结论】崩在 X，原因是 Y（mod Z / 存档数据 / 版本缺失）
【证据】崩溃点日志 3 行 + 栈 3 帧 + 时间戳
【已排除】A（依据）、B（依据）
【下一步】A 方案（能玩但副作用 X）/ B 方案（真修，风险 Y）
【环境现状】进程状态 / 模块列表 / 备份路径
```

## 9. 战例：Bannerlord 1.5.7（2026-11-23 实录）

- **现象 A（启动即崩）**：`RT_core`（"真实士兵"）内置 War Sails DLC 补丁程序集，而 DLC 文件缺 31 GB（`appmanifest_261550.acf` 记 31.4 GB，实际磁盘少约 35 GB）。关掉即可进游戏。
- **现象 B（读档必崩、崩点漂移）**：`imperial_recruit` / `imperial_infantryman` / `imperial_trained_infantryman` / `imperial_trained_archer` / `imperial_archer` / `imperial_veteran_archer` 在读档时经 `MBObjectBase.OnBeforeLoad()` → `MBObjectManager.TryRegisterObjectWithoutInitialization` 被登记成未初始化空壳，队伍名册/志愿兵池持有其引用；`Campaign.OnInitialize` 收尾的 `UnregisterNonReadyObjects()` 再扫一遍。任何消费者一碰即 NRE（算工资、悬停提示、招募、日结口粮）。
- 取证顺序：dump 异常码交替（`0xE0434352/0x80004003` 与 `0xC0000005/param1=0x55`）→ 探针拿栈 → 定位具体队伍（`lord_1_3_party_1` 名册第 33~38 格）→ 补丁归属表（2559 个被补丁方法）→ 存档解包证明 9 个档形态一致、存档无异常。
- 未落地原因：空壳产生于读档早期（正规对象尚未注册），`OnGameLoaded` 修太晚；跳过 `UnregisterNonReadyObjects` 会破坏读档。最终建议常驻 shim 或开新档。
- 可复用资产：`mdmp.py`（minidump 解析）、`savhdr.py`（存档头 + deflate 解包）、探针骨架、`resp.rsp` 编译模板。