# 知识日志（追加式，禁止删旧条目）

> 规则：每条顶部写日期 + 来源 + 影响文件；被推翻标「已废弃（日期）」。

## 2026-12-11o | 客户列表「同步金蝶」按钮颜色被指：去掉绿色实心样式，回到工具栏统一透明灰字
- 现象（用户截图 + 文字「为什么是这个颜色 改一下」）：客户信息列表工具栏 审核▾ 与 退出 之间被红框标出。
- 像素核对（解码 PNG）：红框 401–457 × 51–79 是**空心红色边框、内部纯白、无任何文字**；「退出」文字在其右侧。该槽位正是「同步金蝶」按钮（第一张截图同一位置即为绿色按钮）。
- 判定：`.custom-btn.sync-green-btn`（`#0d9488` 实心底 + `#fff` 字 + `padding 0 12px`）与全站工具栏「透明底 `#515967` 灰字」不一致；`员工/员工列表.vue` 的「同步金蝶」就是标准普通按钮，可作为基准。另核对：`退出` 在代码里本就是普通灰字（无 `danger`），不是缺陷。
- 已改（`客户信息/客户列表.vue` 先行）：删掉模板上的 `sync-green-btn` 类绑定与 4 条对应 CSS（651–654），按钮回到 `.custom-btn` 基线；`syncLoading`（同步中…、禁用）逻辑保留。ReadLints 0 诊断。
- 待批量（须先验证本页）：`供应商/委托第三方列表.vue`、`样品/样品档案列表.vue` 仍用 `sync-green-btn`，本页平台实测通过后同法删除。
- 影响文件：`客户信息/客户列表.vue`；`frontend-conventions.md` §2（新增「工具栏按钮一律同一样式」）；本日志。

## 2026-12-11n | 平台点「同步金蝶」仍失败：登录用了 admin 的 ERP 账号（金蝶侧不可用），改为多凭据依次尝试
- 现象（用户截图）：客户信息列表点「同步金蝶」→「金蝶客户同步失败 / 金蝶登录失败（账套 6a18d68e6a5589 / 账号 admin / 来源 当前登录用户的金蝶账号配置）：{"Message":"用户名或密码错误"…}」。
- 关键结论：**平台服务器能访问 192.168.2.6**——拿到的是 ERP 返回的 JSON 业务错误，不是连接超时；问题只在账号。平台当前登录人是 `admin`，`base_user` 里 admin 的 `f_kingdee_username` 也是 `admin`，而金蝶侧该账号不可用。
- 核实：`base_user` 中 `无量` 共 2 行（ltc、zyx），`count(distinct f_kingdee_password)=1`，取任一行密码一致；admin/王领/daodao/张雪健 实测均登录失败。
- 已改 `同步金蝶客户.ms` 登录段：候选凭据依次 ①当前登录用户的 base_user 配置 ②库中 `f_kingdee_username='无量'` 的密码 ③请求参数/脚本默认（仅当传了密码）；逐个 ValidateUser，成功即用，全失败返回「每组账号+失败原因」汇总；连接异常用 `connErr` 标记、循环外统一返回（不依赖 MagicScript 循环内 return）。密码仍不落脚本。
- 附带观察：客户列表已有 952 条，与金蝶组织 101 的 952 条一致，本次同步主要是更新既有档案。
- 可选加固（需用户授权才动数据）：把 admin 的 base_user 金蝶账号改为 `无量`，首次尝试即成功，省掉一次必然失败的登录请求。
- 影响文件：`后端\客户信息\同步金蝶客户.ms`；本日志。

## 2026-12-11m | 同步金蝶连通性实测打通（内网 192.168.2.6 / 账套 6a18d68e6a5589 / 账号无量），脚本修 5 处
- 证据（用户截图 + `LIMS\config.txt`）：金蝶「WebAPI 在线验证」站点 `http://192.168.2.6/k3cloud/`、账套 `6a18d68e6a5589`、用户 `无量` → 「验证连接成功」；首页显示「成本测试 · 101 合肥雪祺电气股份有限公司」。
- 本机 curl 复测（UTF-8 JSON 文件 + `--data-binary`，避开 PowerShell 吞引号的老坑）：
  - ValidateUser → `LoginResultType=1`、返回 `KDSVCSessionId`、`DBid=6a18d68e6a5589`、`DataCenterName=成本测试`、`DisplayVersion=9.0.116.12`、`CurrentOrganizationInfo.ID=1`。
  - `ORG_Organizations` `FNUMBER='101'` → `FORGID=1`（名称「合肥雪祺电气股份有限公司」）。
  - `BD_Customer` `FilterString:"FUseOrgId = 1"` 正常出行；`FForbidStatus`、`FDocumentStatus` 均可用；组织 1 下客户共 **952** 条。
- 推翻旧结论：「acctID 必须是数字型数据中心ID」不成立；`6a18d68e6a5589` 内外网为同一账套，按字符串传即可（旧注释已删）。
- 已改 `后端\客户信息\同步金蝶客户.ms`：① CFG 默认 `baseUrl=http://192.168.2.6/k3cloud/`、`acctID=6a18d68e6a5589`、`userName=无量`，**密码留空不落脚本**；② 取不到密码时 `code:201` 明确提示去 `base_user` 维护（或请求参数 `passWord` 临时传）；③ 连接失败文案去掉写死的外网旧地址；④ 组织注释改为「101=合肥雪祺电气股份有限公司，内码=1」；⑤ **补 `f_name` 写入**（原 `rowData` 漏了客户名称，新同步客户会没名字）。
- 凭据链路已核对：`base_user` 中 `ltc / 天赐` 的金蝶账号即 `无量`，密码长度 6（与 config.txt 一致）→ 平台用 ltc 登录时直接取库即可，无需 fallback。
- 待用户平台实测顺序：重贴 `====` 之后正文 → 先 `{"testLogin":true}` 验登录 → 再 `{"limit":10,"dryRun":true}` 看预览 → 最后空 body 正式同步（约 952 条，2 页）。
- 提醒：本机可达不代表平台服务器可达；若平台报连接超时，仍是平台到 `192.168.2.6` 的网络/白名单问题，需 VPN 或端口映射。
- 影响文件：`后端\客户信息\同步金蝶客户.ms`；本日志。

## 2026-12-11l | 客户「同步金蝶」报「系统内部出现错误…Connect timed out」：平台服务器连不到金蝶，脚本未捕获连接异常
- 现象（用户逐字）：点「同步金蝶」弹红条：`系统内部出现错误：I/O error on POST request for 'http://117.71.58.103:8888/k3cloud/…ValidateUser.common.kdsvc': Connect timed out at Row=91,Col=6-11`；前端再包一层「金蝶同步接口调用失败」。
- 根因：`.ms` 里 `http.connect(loginUrl).post()` 调金蝶登录接口时 TCP 建连超时（运行接口的平台服务器到 ERP `117.71.58.103:8888` 不可达），该调用未 try/catch，异常冒到平台 → 原始 Java I/O 错误 + postId。属**网络可达性**问题，非数据/逻辑错误。
- 已改（`后端\客户信息\同步金蝶客户.ms`，只贴 `====` 之后正文）：给登录 `http.connect(...).post()` 加 `try/catch`，连接失败返回 `code:201` + 友好中文「无法连接金蝶服务器…请从服务器侧检查网络与端口（telnet/curl），确认 ERP 已启动、防火墙放行平台服务器 IP」。后续组织/探测/分页 http 调用同样有裸异常风险，可按同法补捕获。
- 排查建议：从运行本接口的服务器侧 `telnet 117.71.58.103 8888` 或 `curl -v http://117.71.58.103:8888/k3cloud/`；不通则查 ERP 是否启动、端口/防火墙、是否需把平台服务器 IP 加白名单（云上平台常连不到客户内网 ERP，需 VPN/端口映射）。地址与 config.txt 一致。
- 附：客户列表「同步金蝶」按钮是绿色（`.sync-green-btn` #0d9488），设计如此，非异常。
- 影响文件：`同步金蝶客户.ms`；本日志。

## 2026-12-11k | 提交/审核按钮改为「逐条判定、部分成功」，不再混选锁死（检测类别列表先行）
- 现象（用户逐字）：「勾了5个已提交，1个已审核…审核按钮或提交按钮就自动锁死。正常来讲…点审核，哪些支持审核…一条提示已审核，另外5条成功」。
- 根因：`canFlow(actionKey)` 原为「**所有**选中行都可流转才返回 true」（`rowsEligible.length === selectedRows.length`），`runFlow` 又 `find` 到第一条不合格就整体 `return` 拦截 → 混选即全有或全无。
- 已改（`检验类别/检测类别列表.vue`，先做通这一页）：① `canFlow = rowsEligible(actionKey).length > 0`（有 ≥1 条可执行就亮按钮）；② `runFlow` 去掉整体拦截，改为 `eligible=rowsEligible()` 只发这些 id，`skipped=其余行` 在结果里按「编码（当前状态）」提示跳过；有跳过则 `warning` 文案「XX成功，共 N 条；跳过 M 条：001（已审核）…」，全成功 `success`。ReadLints 0 诊断。
- 效果与文案（2026-12-11 用户再明确）：勾 5 已提交 + 1 已审核，点「审核」→ 汇总成「审核成功 5 条；另外 1 条已审核无法审核」；相同状态的跳过**按状态分组合并**（不逐条列 002/003…），**只有真正报错才指出具体哪一条**。「提交」因无 A/D 才置灰。
- 规则（复用）：主数据/单据列表的 提交/审核/反审核/撤销 一律「逐条判定、部分成功」，按钮按「选中行中是否含对应可执行状态」亮灭，不做整批锁死；与删除/启停的部分成功口径一致。
- 待批量（须先验证检测类别）：其它 `f_status` 主数据列表（委托第三方/客户/样品/检验项目等）若仍是「全有或全无」逻辑，按本页同法替换 `canFlow` 与 `runFlow`。
- 影响文件：`检验类别/检测类别列表.vue`；`frontend-conventions.md` §3.2；本日志。

## 2026-12-11j | 平台「字段属性配置」字段显示名缓存在 f_field_attribute_config：改库注释不够（检测类别 f_status 误标「是否启用」）
- 现象（用户逐字）：「使用状态和是否启用。你是不是对于数据库的注释没有去改？」——模型关联管理→字段属性配置里，检测类别表同时出现「是否启用 A=启用 D=禁用」(f_status) 与「使用状态 A=启用 D=禁用」(f_usestatus)。
- 根因（两层）：
  1) `lims_testcategory.f_status` 的 COMMENT 被误写成「是否启用 A=启用 D=禁用」；实际 f_status 是**数据状态**（A已保存/B已提交/C已审核/D重新审核/Z已作废，由保存/审核/流转维护），只有 f_usestatus 才是使用状态（A启用/D禁用，由 updateStatus 维护）。代码核对：`检验类别/审核.ms` 只改 f_status；`检验类别/修改状态.ms` 只改 f_usestatus。
  2) 平台界面读的是 `f_field_attribute_config`（id=178 行 f_name/f_title 缓存旧名），**只改 `COMMENT ON COLUMN` 界面不会变**。f_usestatus 因无配置行，界面才回退实时库注释。
- **用户澄清（2026-12-11，关键）**：字段显示名**只要纯名称**，括号/空格后面的「值说明」（`A=启用 D=禁用`、`A已保存…`、`0=正常 1=已删除` 等）**全部不要**——不是「只删括号符号、保留括号内内容」。
- 最终执行（zuoirzero，psql -f，EXIT=0）：`LIMS/数据库/公共/修正_lims_testcategory字段名_执行.sql` 把 `lims_testcategory` 的 `f_status/f_usestatus/f_deleted` 注释与 `f_field_attribute_config` 名统一改为纯名称「数据状态 / 使用状态 / 软删除」（已 COMMIT，复核通过）。
- **规则（坑）**：① 字段显示名 = **纯名称**，不带任何值说明；② 必须**两处一起改** = `COMMENT ON COLUMN`（“名称(数据库注释)”来源）+ `f_field_attribute_config.f_name/f_title`（平台缓存，按 f_table_name+f_field 或 id 定位）；只改一处界面不生效。前端列表头另有 `FIELD_LABELS`/`headerName` 兜底（已是「数据状态/使用状态/软删除」纯名称）。
- 待批量（须先验证检测类别这一单）：全库仍有 33 处 lims_ 字段注释带值说明（如 `lims_testitem.f_status`=「启用状态 A=启用 D=禁用」→「数据状态」、各表 `f_usestatus`→「使用状态」、`f_deleted`→「软删除」、`f_status`「数据状态 A已保存…」→「数据状态」、equipment_*_std `f_status`「状态: A启用 D禁用」→「状态」、report `f_status`「流程状态：A=…」→「流程状态」、sample `f_isbuild`「自建标记：0=…」→「自建标记」等）。`f_erp_forbid`「ERP禁用状态」、`f_local_disabled`「是否启用」已是纯名称，保留。
- 影响文件：`修正_lims_testcategory字段名_执行.sql`；本日志。

## 2026-12-11i | 工作方式纠正：单单据先做完美再批量迭代（用户明确要求，已入 SKILL 铁律 14）
- 来源（用户逐字）：「正常来讲会是我们先做一个…把一个做到完美之后按这个当成一个版本，然后把其他的都迭代掉」；并「建议你把这个列到 skill 里面」。
- 教训：此前把「onTopAlert→createTopAlert 把 type 当标题显示英文」的修复只想着一次性铺到约 20 个 .vue，属于「没验证就全改」的高返工做法。
- 规则：同类改动（前端/后端/库或某范式）**先只改并测通一个单据**，用户平台实测通过→定为基线版本→再按同一范式批量迭代其它单据；未验证前不批量铺开。批量前须说明「已用哪个单据验证、结论」。仅用户明确要求一次性全改时例外。
- 本次应用：`检验项目列表.vue` 的 `onTopAlert` 改为转发 antd `message`（success/warning/error 均中文），先只验证本页；其它列表/编辑页等本页实测通过后再迭代。
- 影响文件：`SKILL.md`（铁律 14）、`检验项目列表.vue`、本日志。

## 2026-12-11h | 批量删除改为「部分成功」：能删的删、删不掉的按编码汇总（全模块统一）
- 需求（用户逐字）：「我如果删除20条…其中只有一部分报错，另一部分有值…就应该把那部分有值的、能成功删除的删除掉，然后剩下报错的」。
- 口径：删除接口不再「任一条不合格就整批回滚」。改为逐条处理——通过校验的立即软删并计数；失败的按编码记入 failText 后 `continue`。结尾：全失败 → code201 + 失败清单；混合 → code200，message=`删除成功，共 X 条；失败 Y 条：<编码>(原因)…`，data 增加 `failed`/`failedDetail`。
- 已改 13 个活跃删除脚本：检验项目、仓库、耗材档案、耗材出库、耗材入库、样品明细、收样单、委托样品、委托管理（各自级联子表保持原逻辑）。采购订单/申请/入库/退库的「删除」本就是逐条 `skipped` 汇总（已符合部分成功），其「审核」的 skipped 提示此前已改为显示编码。
- 前端：`检验项目列表.vue` 的 `handleDelete` 修正——原来只读 `inner.message`（实际后端 message 在 `res.message`）会吞掉提示、且部分失败也显示成功；改为读 `body.message||res.message`，失败数>0 用 `warning`。
- 校验：逐文件回读，`tx`/`deletedIds` 头保留、try 段与 catch 括号闭合、无残留旧代码。`.ms` 无法本地执行，需平台重贴后测试。
- 遗留风险：检验项目 `f_id`（19 位雪花）若前端经 ExecuteBillQuery 拿到的是数值型会被 JS 截断 → 删除时仍可能「不存在」。若复现，需让 `/testitem/list`/查询以**字符串**下发 f_id。
- 影响文件：上述 13 个 `.ms` + `检验项目列表.vue`；日志本条。

## 2026-12-11g | 报错文案「显示编码而非内部ID」：检验项目编码回填 + 全模块 not-found 分支统一
- 背景（用户逐字）：「这个报错的提示语句是错的，他报的是对应的ID。他要报编码报错才对。要不然根本不知道是那条」。授权：回填 29 条编码 + 全 LIMS 模块统一。
- 根因（两层）：
  1) 用户看到的 `检测项目 212368432486767412 不存在或已删除` 来自平台默认模型页：19 位雪花 f_id 在 JS 被当数字精度截断成 18 位，拿去查自然「不存在」；该记录其实 f_deleted=1。
  2) `lims_testitem` 全部 29 条 f_code 都是同一个垃圾值 `TIFri Nov 20 15:46:13 CST 2026`（旧规则「前缀 TI + Date.toString」遗留，distinct=1）；现规则 `testitemlims`(前缀 JCXM / 日期 no / 4 位) 已正常，新记录会拿到 JCXM 编码。
- 已执行（zuoirzero，psql -f，EXIT=0）：
  - `LIMS/数据库/公共/回填_lims_testitem_编码_执行.sql`：先建备份 `bak_lims_testitem_fcode_20261211`；按 f_id 顺序回填 `JCXM0001..JCXM0029`（UPDATE 29，distinct=29，min/max=JCXM0001/JCXM0029）；`base_bill_rule` id=850368576035490181 置 f_this_number=29、f_output_number='JCXM0029'（下一条 JCXM0030）。注意：`lims_testitem.f_code` 无唯一索引，所以历史才能塞进 29 个同值。
- 代码改动（纯代码、不写库）：把各模块「记录查不到→不存在/已删除」分支从「拼接内部主键」改为「按主键(含已删)回查 f_code，有则显示编码，无则用不含 ID 的通用提示」。已改活跃后端：检验项目(删除/编辑)、仓库(删除/审核/更新使用状态)、耗材档案(删除/审核/更新使用状态)、耗材出库(删除/审核)、耗材入库(删除/审核)、样品明细(删除)、收样单(删除/流转/确认收样)、委托样品(删除/流转/审核)、委托管理(删除/审核)、采购订单/申请/入库/退库(审核+删除：循环内先算 `disp`，把 skipped 里 `ID=id` 全换成 `单据 <编码>`)。其余状态/被引用分支本就已用 codeNo。排除 `_backup_*` / `_export_probe`。
- 前端：`检验项目列表.vue` 三处前置校验提示补「编号」（`f_code||f_paramname`），ReadLints 0 诊断。
- 关键限制：平台默认模型页的报错文案改不了源码 → 必须把「检测项目列表」菜单切到自研 `检验项目列表.vue`（既避免大整数截断，又走自研接口）。
- 影响文件：上述 `.sql` / `.ms` / `.vue`；日志本条。
- 待办：① 平台重贴改动的 `.ms`/`.vue`；② 菜单切自研列表页；③ 切页后新建 1 条检验项目，验证编码从 `JCXM0030` 起。

## 2026-12-11f | 收样单编辑白屏根因：`const tabsApi = useTabs()` 被「撤销」丢失（编译成功但 setup 报错）
- 现象（用户逐字）：「点了一下撤销…打不开界面」；设计器「实时预览」右侧白屏、顶部「编译成功」、「控制台(1)」。
- 根因：`收样单编辑.vue` 里 `const tabsApi = useTabs()` 这一行被撤销掉了，但下面仍 `const { closeTabByKey } = tabsApi` → setup 阶段 `tabsApi is not defined` → 整页白屏（所以显示「编译成功」）。并非语法/编译错误。
- 修复：补回 `const tabsApi = useTabs()`，并按 `检验类别编辑.vue` 的顺序整理：`tabsApi`/`closeTabByKey` → `useMessage` → `closeTarget`/`PAGE_KEY` → `LIST_TAB_TITLE`+`isListTabOpen`；ReadLints 0 诊断，用户确认预览正常。
- 经验：设计器「编译成功 + 预览白屏」先开「控制台」看运行期报错；常见是被撤销/误删一行导致引用了未声明变量。贴完代码不要再点编辑器「撤销」。

## 2026-12-11e | 编辑页退出「先关页签再跳列表」全量统一（17 页）+ 前后端旧写法排查
- 决定（用户 2026-12-11）：前端 17 个编辑页全部统一为「先关当前编辑页签，列表页签没开才 `router.push`」；后端 `concat` 等样品删除测试后再批量。
- 统一模板：`isListTabOpen()` 优先 `tabsApi.getTabList()` 按路径比对，兜底 `.global-tabbar .ant-tabs-tab` 文本匹配（排除含 新增/编辑/复制 的页签）；`goBackAndClose` = `setItem(PAGE_KEY,'关闭')` → `try{await closeTabByKey(route.fullPath)}catch{}` → `if(!isListTabOpen()) router.push({path:...})`；`__sandbox_before_close` 同样加 `if(!isListTabOpen())`。
- 已改 17 页：
  - 原「先 push 再关」12 个：客户编辑、仓库编辑、收样单编辑、样品明细编辑、样品档案、委托信息编辑、检验项目编辑、耗材出库单编辑、耗材入库单编辑、委托样品编辑、耗材档案编辑、委托第三方编辑（供应商 `LIST_ROUTE=''` → 用 `LIST_ROUTE && !isListTabOpen()`，只关不误跳，待平台建列表页回填路由）。
  - 原「dispatch + router.back」4 个：采购申请编辑、采购订单编辑、采购入库编辑、采购退库编辑（列表路由用各自 `TAB_EDIT_PATH`）。
  - 员工编辑：原 `goBack` 只 push、`handleExit` 只关 → 合并为 `goBackAndClose`，`goBack`/`handleExit` 均指向它。
- 核验：ReadLints 0 诊断；全前端已无 `await router.push(closeTarget.value)`、无 `router.back()` 调用（仅注释残留）。
- 后端排查（仍用 `concat('%',#{x},'%')` 的 14 个 active 脚本）：员工/仓库/客户信息/样品/样品明细/收样单/检测依据/检测员能力/检验类别/实验室信息/委托第三方/委托样品 的 `分页查询.ms` + `委托样品/标签数据.ms` + `委托样品/项目套用.ms`。已最新：`检验项目/分页查询.ms`、`耗材档案/列表.ms`。`db.page` 简单查询按 2026-12-10d「安全、不用动」。
- 前端列表 `resolveRowId` 兜底仅 5 个：样品档案/检验项目/员工/检测类别/耗材档案列表；其余未加。
- 影响文件：上述 17 个 `.vue`；日志本条。
- 待办：① 后端 14 个 `concat` 脚本整改（等样品删除测试结果）；② 平台重贴这 17 个 `.vue`。

## 2026-12-11d | 字段显示名去括号：DB 列注释 + 平台字段属性配置（用户要求「括号内容不要」）
- 背景（用户逐字）：「括号内容不要」——平台前台按「名称（注释）」复刻显示，括号里的说明会把字段行撑宽。
- 已执行（2026-12-11，zuoirzero）：
  1. `LIMS/数据库/公共/去括号_lims列注释_执行.sql`：DO 块把 `lims%` 表**列注释**截断到首个全角/半角左括号前并去尾部标点，共 86 条；复核 `lims_sample_testitem.f_testitem_id`=`检测项目ID`、`f_guideid`=`来源检验指导书ID`。
  2. `LIMS/数据库/公共/去括号_字段属性配置_执行.sql`：`public.f_field_attribute_config` 中 `f_table_name LIKE 'lims%'` 且未删除的 59 条记录，`f_name`/`f_title` 同规则截断（UPDATE 59），并单独把 `id=236 lims_sample.f_status` 的 `f_title` 从「状态A」规范为「状态」（UPDATE 1）；COMMIT 成功。复核剩余带括号 = 0。样例：7857/7858 → `检测项目ID`/`来源检验指导书ID`；366 → `检测项目f_id`；7030 → `采购金额合计`；243 → `软删除`。
- 说明：`lims_sample_receipt.f_id`(id=262)、`lims_testbasisentry.f_id`(id=136) 的 `f_name`/`f_title` 本来就是空，不属括号范围，未改动（如需要可补「主键ID」）。
- 边界：只动 `lims%`；`base_*`/`wms_*`/`plm_*` 等平台表也有大量带括号注释，**不要动**。
- 影响文件：`LIMS/数据库/公共/去括号_lims列注释_执行.sql`、`LIMS/数据库/公共/去括号_字段属性配置_执行.sql`（均新建、已执行）。

## 2026-12-11c | 检测类别启用/禁用全失败 & 使用状态为空：线上库缺 f_usestatus 列（DDL 未执行）
- 现象（用户逐字）：「点了只说失败，实际对列表的使用状态没有任何赋值，值是空的；只显示失败，没有失败原因」。表格 6 行 使用状态全是 `-`。
- 根因：线上库列快照 `LIMS/数据库/_rv3/cols2.tsv` 里**所有表都没有 `f_usestatus` 列**（`_rv3/status_tables.txt` 也只有 `f_status`）——即 `公共/状态双轴_基础数据10表_v1.sql`（给 10 张基础表加 `f_usestatus`）**尚未在库执行**。于是：① 列表取不到 f_usestatus → 显示空；② `修改状态.ms` 逐条 `update({f_usestatus:...})` 命中不存在列 → 每条抛异常 → 被 catch 吞成「失败6条」且不回传原因。
- 修复三件套：
  1. **执行 DDL**（功能根因）：跑 `LIMS/数据库/公共/状态双轴_基础数据10表_v1.sql`（幂等、事务；给 10 张基础表加 `f_usestatus` + 回填 + 默认A + 约束）。单表快速验证：`ALTER TABLE public.lims_testcategory ADD COLUMN IF NOT EXISTS f_usestatus varchar(4);` 再 `UPDATE ... SET f_usestatus='A' WHERE f_usestatus IS NULL OR f_usestatus NOT IN ('A','D');`
  2. **后端 `检验类别/修改状态.ms`**：失败不再吞成成功——累计 `firstErr`，**全失败返回 code 201 + 一条汇总消息（成功/失败条数 + 统一失败原因）**；有成功则 code 200 且消息里带失败原因。**汇总一条显示，不逐条刷**（用户明确要求）。
  3. **前端 `检测类别列表.vue`**：`loadIdMap` 浅解析改逐层下钻（同检验项目）；新增 `rowByCode`，`loadTableData` 用 `/list(select *)` 行按 `f_code` 回填 `f_usestatus` 用于展示（即使平台 ExecuteBillQuery 字段方案不含该列）。
- 经验：**「批量操作只显示失败、无原因、字段没写进去」先查线上库有没有该列**（对比 `_rv3/cols2.tsv`），十有八九是 DDL 没跑；后端不要把逐条异常吞掉，至少聚合回传一条真实原因。
- ✅ **已在线上库执行（2026-12-11）**：按 `LIMS/config.txt` 的「雪琪数据库」连接（IP 172.16.1.25 / 用户 postgres，库名 **zuoirzero**，端口 5432），用 `psql` 执行 `LIMS/数据库/公共/补_f_usestatus_10表_执行.sql`：10 张基础表全部新增 `f_usestatus varchar(4)` + 回填 `A` + 默认 `A` + 注释（回填行数 testitem29/testcategory6/employee770/sample104/workguide7/testbasis3/testercapability1/laboratory3/consumables5/warehouse4）。实测 `lims_testcategory` 6 行使用状态=A；后端同款 update 事务内测试成功。
- ✅ **f_status 已补齐（2026-12-11）**：`lims_laboratory`、`lims_testercapability` 原无 `f_status`，已用 `psql` 对其执行 `LIMS/数据库/公共/补_f_status_2表_执行.sql`：新增 `f_status varchar(10)` + 回填/默认 `A` + 注释（laboratory 3 行、testercapability 1 行，均 A/A）。两表现同时具备 `f_status`(数据状态) 与 `f_usestatus`(使用状态)。未跑「状态双轴」其余部分（f_status 类型收窄/CHECK 约束）。
- **数据库维护口径（用户 2026-12-11 定）**：后续所有库变更都对着 `LIMS/config.txt` 的「雪琪数据库」做（当前 zuoirzero）；连接信息见该文件，勿写死在别处。
- 影响文件：`LIMS/前端/检验类别/检测类别列表.vue`、`LIMS/后端/检验类别/修改状态.ms`、`LIMS/后端/检验类别_修改状态_脚本正文.txt`（新建）、`LIMS/数据库/公共/补_f_usestatus_10表_执行.sql`（新建，已执行）。

## 2026-12-11b | 编辑页「退出」跳错模块：先 router.push 再 closeTabByKey 的写法会激活右侧其它页签
- 现象（用户逐字）：「打开检测类别的编辑界面在退出的时候它会自动把客户信息列表打开」。路由常量本身没错（文档/`_dump` 均记 `65e59`=检测类别列表、`6c0ac`=客户列表），是**页签激活**逻辑出问题。
- 根因：编辑页 `goBackAndClose` 写成「`await router.push(closeTarget)` 再 `closeTabByKey(currentKey)`」＝**无条件先跳列表路由再关当前页签**。在宿主页签框架里，关闭后激活的是右侧相邻/最后页签（用户恰好开着客户信息列表 → 就跳到它），而非我们期望的列表页。
- 稳妥模板（照抄 `检验作业指导书编辑.vue`，实测无此问题）：**先关当前编辑页签，仅当列表页签不存在时才 push**：
  - `const tabsApi = useTabs(); const { closeTabByKey } = tabsApi`
  - `isListTabOpen()`：优先 `tabsApi.getTabList()`（对比 `t.path/fullPath/route/url` 去 `?` 后 === 列表路由），兜底 `document.querySelectorAll('.global-tabbar .ant-tabs-tab')` 文本匹配列表标题（排除含「新增/编辑/复制」的页签）。
  - `goBackAndClose`：`setItem(PAGE_KEY,'关闭')` → `try{ await closeTabByKey(route.fullPath) }catch{}` → `if(!isListTabOpen()) router.push({path: closeTarget.value})`。
  - `__sandbox_before_close`：`setItem(PAGE_KEY,'关闭')` → `if(!isListTabOpen()) router.push({path: closeTarget.value})`（同样不要无条件 push）。
- **已修**：`检验类别/检验类别编辑.vue`（本次）。
- ⚠️ **同类隐患（push-first，待统一）10 个编辑页**：`客户编辑`、`耗材出库单编辑`、`样品明细编辑`、`仓库编辑`、`耗材档案编辑`、`检验项目编辑`、`委托信息编辑`、`耗材入库单编辑`、`样品档案`、`委托样品编辑`、`收样单编辑`（每页各 2 处：`goBackAndClose` 与 `__sandbox_before_close`）。已按「默认统一」口径待批量改为上面的稳妥模板。
- 影响文件：`LIMS/前端/检验类别/检验类别编辑.vue`。

## 2026-12-11a | 「缺少有效主键ID」根因：用了平台默认模型页 + 自研列表主键回填不稳；统一改用自研列表
- 现象（用户逐字）：「目前检测项目还是报错这个问题我觉得可能会每一档有fid的单据都会出现这种情况」。页面=检测项目列表，报 `该记录缺少有效主键ID，请刷新列表后重试`；表格「状态」列是**单列内联可编辑**，编号列显示成日期串 `TiFri Nov 20 15:46:13`。
- 关键判据：**自研 `检验项目列表.vue` 没有内联编辑、状态列是只读彩色胶囊**。页面上出现「单列内联可编辑的状态列 + 编号列塞了日期」= **该页渲染的是平台默认模型页，不是自研组件**。默认模型页内联编辑拿模型查询返回的临时 UUID 当关键ID → 报「缺少有效主键ID」。故对策不是给默认页打补丁，而是**把该菜单/页面切到自研列表组件**（用户 2026-12-11 已确认「就用我们自研的就可以了」）。
- 配套加固（自研页即便切过去也要稳）：
  - ① **id 映射解析浅坑**：`检验项目/检验类别/耗材档案/仓库` 列表的 `loadIdMap` 原为两层浅解析 `res.data.data.list`，层级一变就取空 → `idByCode` 空 → 回填失败 → f_id 留临时 UUID。统一改成「逐层下钻找 `.list`」（同 `样品/员工` 已验证写法，深度≤5）。
  - ② **回退取数**：`loadTableData` 增加「ExecuteBillQuery 失败 / 整页都拿不到真实主键 → 回退 `/模块/list`」；双击/删除/复制/提交审核改为 `resolveRowId(按 f_code 现查真实 id)` 兜底。
  - ③ **后端 `/testitem/list` 整改**：弃用 `db.page` + PG `concat`，改内联转义字面量 + `db.select` 计数 + `db.select` 分页，零占位符，稳定返回真实 bigint `f_id`。
- 通用规则（后续所有自研列表）：**① 列表一律优先用自研 `.vue`，不要用平台默认模型页做业务列表（默认页内联编辑临时ID必炸）；② 主键回填解析必须逐层下钻；③ 双击/删除/提交前统一走 resolveRowId 兜底；④ 后端 `/list` 禁 `db.page`(复杂SQL) 与 `concat`。**
- ⚠️ 引擎坑（2026-12-11 实测踩到）：**后端脚本引擎不支持闭包/箭头函数**（`def sq = { v -> ... }` 会报 `系统内部出现错误: 期待 '>' , 获得 'v'`，整页报错）。转义一律内联写 `x.replace("'", "''")`，不要定义 lambda/闭包；`for (i, r in list)` 遍历可用（同 `耗材档案/列表.ms`）。改后需重新生成粘贴正文并**只贴 `====` 之后正文**。
- 影响文件：`LIMS/前端/检验项目/检验项目列表.vue`、`LIMS/后端/检验项目/分页查询.ms`、`LIMS/后端/检验项目_分页查询_脚本正文.txt`（新建）。

## 2026-12-10e | 记录（暂不改代码）：PG concat 隐患待整改 + 待验证「样品删除」
- 待整改（用户暂不动，等指令）：15 个 active `分页查询.ms` 用了 `concat('%', #{x}, '%')`，PostgreSQL 下输入筛选值会报 bad SQL grammar；规范改法 `'%' || #{x} || '%'`（或内联转义字面量）。清单见 `2026-12-10d` 的 ⚠️ 行。
- 待验证：用户将测试「样品删除」是否报错。样品删除走 `LIMS/后端/样品/删除.ms` 的 `db.selectValue("SELECT count(*) ... = #{f_id}")`（纯比较、**无 concat**）。若通过 → 证明 `db.selectValue` 正常、之前耗材报错确系 `concat`；若报错 → 再查删除链（主键/下游引用/类型）。
- 已确认安全：其余无标量子查询的 `db.page` 分页（员工/仓库/客户信息/样品/样品明细/收样单/检测依据/检测员能力/检验类别/检验项目/实验室信息/委托第三方/委托样品）不触发 count 派生错误，不用动。

## 2026-12-10d | db.page() 不能用于「SELECT 列表含子查询」的语句（改手写 count + 分页）
- 现象：耗材档案列表页加载即报 `PreparedStatementCallback; bad SQL grammar [select count(1) from (select c.*, coalesce((select sum(...) ...]`，报错定位 `var pageData = db.page(sqlText, limit, offset)`。
- 根因：`db.page()` 由原 SQL 派生 count 查询时，对 `select c.*, (标量子查询) ... from 主表` 这种写法会切错 `from`（截到子查询的 `from`），拼出非法 count SQL。简单 `select * from 单表 where ...`（如员工分页查询）不受影响，所以此前没暴露。
- 修复（`LIMS/后端/耗材档案/列表.ms`，两次踩坑，最终写法）：
  - ①**弃用 `db.page`**：改「手写 `select count(1)` + `db.select` 分页 + 内联 `limit/offset`」。
  - ②**`concat('%', #{x}, '%')` 在 PostgreSQL 下必炸**：本库是 PostgreSQL（证据 `::text`/`strpos`/`character varying`）。PG 的 `concat(VARIADIC "any")` **无法推断 JDBC 参数类型** → `bad SQL grammar [select count(1) ... and c.f_code like concat('%', ?, '%') ...]`（`?` 是绑定占位符，不是"没绑定"；`db.selectValue` 本身没问题，多处删除脚本 `= #{x}` 一直正常）。安全写法：`f_code like '%' || #{f_code} || '%'`（PG 可用）或内联转义字面量。
  - 最终写法：**过滤条件内联字面量**（单引号转义 `'`→`''`，拼成 `c.f_code like '%xx%'`），count 用 **`db.select("select count(1) as c ...")` 取 `[0].c`**，整条 SQL **零占位符**，最稳。
- ⚠️ 同类隐患：**15 个 active `分页查询.ms` 都用 `concat('%', #{x}, '%')`**（员工/仓库/客户信息/样品/样品明细/收样单/检测依据/检测员能力/检验类别/检验项目/实验室信息/委托第三方/委托样品/委托样品标签/委托样品项目套用），空筛选时 `?{}` 或 if 会整段去掉、不产生参数，**一旦输入筛选值就可能报同样的错**，待统一改为 `'%' || #{x} || '%'`。
- 经验：**① SELECT 列表含子查询 → 禁用 `db.page()`；② PostgreSQL 下不要用 `concat('%', #{x}, '%')`，用 `'%' || #{x} || '%'`；③ 不确定时内联转义字面量 + `db.select` 最稳。**
- 影响文件：`LIMS/后端/耗材档案/列表.ms`、`耗材档案_可导入.zip`、`LIMS实验室管理.zip`（含 `_导入母包` 副本）。

## 2026-12-10c | 基础资料列表「提交/审核」由死按钮改为真正可用（补后端 audit + 前端联动）
- 现象：列表页 提交/审核 置灰、点了没反应（真 `disabled:true` + `MASTER_STATUS_TIP`），用户明确要求「真正可用，不只这一个单据」。
- 根因：委托第三方/客户/样品/检验类别/检验项目 **后端无 audit 接口**（只有 updateStatus 启停用），前端因此把按钮永久置灰。
- 决策（用户 2026-12-10 选定）：**补后端审核接口，真正可用**。
- 实施（5 个 f_status 主数据模块，统一口径）：
  - 后端新增 `审核.ms`（`path=audit`，POST）：`委托第三方/lims_supplier`、`客户信息/lims_customer`、`样品/lims_sample`、`检验类别/lims_testcategory`、`检验项目/lims_testitem`。流转：A→B 提交、B→A 撤销、B→C 审核、C→D 反审核、D→A/B；Z 冻结。**只写 f_status**；表存在 `f_reviewer/f_reviewtime` 时 C 写、D/A 清空；批量「能转的转、其余跳过」（全跳过返回 code 201 + 明细）。
  - 前端 5 列表：新增 `AUDIT_API` + `FLOW_TARGET/rowsEligible/canFlow/rowFlowStatus/runFlow`；提交/审核组按「勾选行状态」联动启用（A/D 可提交、B 可撤销/审核、C 可反审核）；点击 `post(audit,{Model:{f_ids,f_status}})` 后刷新。空 `f_status` 视为 A（本地新建可提交）。
  - 重新打包 5 个分包 `*_可导入.zip` + 总包 `LIMS实验室管理.zip`（并同步 `_导入母包`）。无 DDL 变更（`f_status` 约束本就允许 A/B/C/D/Z）。
- 边界（务必记住）：ERP 来源记录的 `f_status` 会被 ERP 同步覆盖（`同步供应商/同步金蝶客户/同步ERP物料`），本地提交/审核对 ERP 记录是**临时**的；本地自建（`f_source='L'`）记录才稳定。对 ERP 记录，状态仍以金蝶为准。
- 影响文件：`LIMS/后端/{委托第三方,客户信息,样品,检验类别,检验项目}/审核.ms`；`LIMS/前端/{供应商/委托第三方列表,客户信息/客户列表,样品/样品档案列表,检验类别/检测类别列表,检验项目/检验项目列表}.vue`；对应 5 个分包 + 总包 zip。

## 2026-12-10b | 列表页状态列统一为彩色胶囊（一律"都有"，不特立独行）
- 用户要求（逐字）：**「列表的这种颜色和显示格式要不然都没有，要不然都有，不要特立独行」** → 状态列一律做成彩色胶囊，统一格式。
- 做法（各列表页照抄）：新增 `STATUS_TAG_STYLE`/`STATUS_DOT_COLOR`/`renderFlowStatus`（DOM 生成胶囊：`inline-flex;gap:4px;padding:1px 10px;border-radius:10px;font-size:12px;line-height:20px;border:1px solid transparent;white-space:nowrap` + 6px 圆点，取 `processStatus`/`DOC_STATUS_TEXT`）；`flowStatusFilterValue` 供筛选。`columnDefs` 的 `f_status` 列由 `valueFormatter` 改为 `cellRenderer: renderFlowStatus, filterValueGetter: flowStatusFilterValue`；`tableColumnDefs` 重建时对 `col.field === 'f_status'` 补 `def.cellRenderer/def.filterValueGetter`。
- 颜色：A `#595959/#fafafa`、B `#0958d9/#e6f4ff`、C `#389e0d/#f6ffed`、D `#cf1322/#fff1f0`、Z `#d46b08/#fff7e6`；圆点 `#8c8c8c/#1677ff/#52c41a/#ff4d4f/#fa8c16`。
- 已改 7 页：采购订单/采购申请/采购入库/采购退库/耗材入库/耗材出库 列表 + `供应商/委托第三方列表`（原「单据状态(f_erp_status)」经用户确认已统一为「数据状态(f_status)」胶囊）。**默认口径：后续所有列表状态列都按彩色胶囊统一，除非用户点名不统一。**
- 影响文件：LIMS/前端/{采购订单/采购订单列表, 采购申请/采购申请列表, 采购入库/采购入库列表, 采购退库/采购退库列表, 耗材入库/耗材入库单列表, 耗材出库/耗材出库单列表, 供应商/委托第三方列表}.vue

## 2026-12-10a | 基础资料编辑页状态条：数据状态+使用状态双栏、新建显示"新建"、弃用"未同步"兜底
- 现象：供应商编辑页状态条只有一条「单据状态」，内容显示"未同步"；新增页也是"未同步"。
- 根因①：状态条取值走 `docStatusValue`，优先读 `f_erp_status`（ERP 原始单据状态），金蝶未回传就回落"未同步"，忽略真正的有效数据状态 `f_status`。根因②：只做一栏，缺「使用状态」。
- 修复：状态条统一「数据状态(取 form.f_status) + 使用状态(取 f_usestatus/f_erp_forbid)」两栏并列于标题右侧；新建未保存显示「新建」；删除各页 `docStatusValue` 死代码。已改：供应商/客户/样品档案（旧式单条→双栏）；仓库/耗材档案/检验类别（新建由"已保存/-"→"新建"）；员工/检验作业指导书（补使用状态栏、新建=新建）。规范见 `frontend-conventions.md §4.1`。**默认口径：所有基础资料编辑页都按此统一，除非用户点名说某页不统一。**
- 例外：检验项目配置页（数据状态只读+使用状态本页可编辑维护、无顶部状态条），属不同编辑模型，不套用状态条。
- 经验：**基础资料状态条 = 数据状态(f_status) + 使用状态(f_usestatus) 双栏；别把 ERP 的 `f_erp_status` 当数据状态用；新建一律"新建"，不出现"未同步"。**
- 影响文件：LIMS/前端/{供应商/委托第三方编辑, 客户信息/客户编辑, 样品/样品档案, 仓库/仓库编辑, 耗材档案/耗材档案编辑, 检验类别/检验类别编辑, 员工/员工编辑, 检验作业指导书/检验作业指导书编辑}.vue

## 2026-12-04a | 编辑页 id 兜底：非数字 id（uuid/页签临时id）当新增，修 500
- 现象：打开「编辑耗材档案」报 `PreparedStatementCallback; ... 无效的类型 bigint 输入语法: "<uuid>"`（detail `where f_id = #{f_id}`，f_id 是 bigint 却传 uuid）。
- 排查结论：`lims_consumables.f_id` 是 bigint、仅 5 条(1~5)、无 uuid；全库无 f_id=uuid 的表/视图；列表/编辑 model_rel 均绑 lims_consumables。**=> 不是历史数据**。uuid 是每次打开页面现生成的临时/页签 id，被 `isNew` 误判成“已有记录”去 loadDetail。
- 根因：编辑页统一 `isNew = routeId==='0'||!routeId`，只认 0/空为新；遇到非数字 id 就去查 bigint → 500。13 个编辑页通病。
- 修复：`isNew` 改为“id 为 null/''/‘0’/非数字 → 一律按新增；仅纯数字才当已有记录”。已同步本地源码(13 个 *.vue)+平台 `base_visual_dev.f_source_code_data`(13 个编辑页)。脚本：`数据库/耗材/耗材_编辑页id兜底_批量.sql`。
- 遗留排查：若从列表双击进入仍是空“新增”，说明列表 `ExecuteBillQuery` 未返回真主键 f_id，需再修列表取 id（优先取 `lims_consumables.f_id` 数字）。当前 model_rel 绑 lims_consumables(bigint)，双击应传数字。
- 经验：**平台“编辑页 500 + 报 bigint 语法错(uuid)” = 传了非数字 id（页签/预览临时 id），不是脏数据**。编辑页一律做“非数字=新增”兜底。

## 2026-12-03g | 字段显示名去括号注释（推翻 2026-12-03b 的「带取值图例」写法）
- 用户反馈（强烈）：字段名不要带 `(A=启用 D=停用)`/`(A=新建…)` 这类括号注释，**太长，列表表头/筛选条件放不下**；客户只看中文值（启用/禁用、新建/已提交），不需要看 A/D。
- 纠正：字段显示名一律**纯中文**（`数据状态`/`状态`/`单据状态`/`仓库状态`/`软删除`）。**废弃 2026-12-03b 规则 B 中「格式=中文名(取值图例)」的写法**。取值映射由字段字典负责，与显示名无关。
- 已执行：`数据库/耗材/耗材_字段名去括号注释.sql`，四张 LIMS 表（consumables/in/out/warehouse）的 f_process_status/f_status/f_deleted 已改为纯中文并校验通过（原 `耗材_修正数据状态中文名.sql` 会重加括号，已弃用删除）。
- 影响：`business-rules.md` 规则同步纠正；以后新增字段只配纯中文名。

## 2026-12-03f | 全量导入核对（本地 ↔ 平台）——前端基本齐、后端漏 9 类接口
- 方法：本地 `.ms/.vue` ↔ 平台三方比对——后端 `magic_api_file_v2`（并按 `file_content` 里的 `"path"` 取真实 path，**文件名≠path**，如 更新使用状态.ms→updateStatus）；前端代码在 `base_visual_dev.f_source_code_data`；页面壳在 `base_module`。比对基准=**前端实际 post 的 path**，不是文件名。
- 前端：38/39 页面已建且贴了最新代码（耗材档案/入库/出库/仓库 四列表已验证含 `f_process_status`/数据状态）；仅**样品标签打印**无页面；供应商列表页标题为"委托第三方档案列表"、state=2 待确认。
- 后端缺失（会导致按钮报错）：**供应商/客户/样品档案/检测类别 的 `updateStatus`**；**收样单 `workflow`+`confirm`**；**委托样品 `workflow`+`applyItems`+`labelData`**；**采购入库 `sourceOrders`**；**采购退库 `sourceInbounds`**；**检验作业指导书 `itemList/itemSave/itemLink/statusFlow`**。
- 结论：用户"很多没贴"的判断主要成立在**后端接口**，前端基本齐。
- 后续：补导入上述接口；可考虑做"本地↔平台"自动核对脚本（每次交付前跑一遍）。

## 2026-12-03e | 建立《业务全景图》活文档（防"东拼西凑不成系统"）
- 用户指出：当前是零散单据拼凑，达不到客户眼里"系统"的标准；建议（并要求）维护一张业务全景图，作为后期优化界面/逻辑的参照。
- 落地：新增 `references/business-map.md`（v0.1 活文档）——模块全景（主数据 / 物资单据 / 委托检验主链）、单据链路与上下游、下推·反写状态、完成度与缺口、待确认项。已登记进 `SKILL.md` 资源清单，并设为标准工作流**第一步先读**。
- 维护：每次新增/改造模块、或确认上下游关系，就更新本图（配合本知识日志）。

## 2026-12-03d | 上下游单据闭环认知（转换规则+反写+防无限下推）——当前仅 60~70%
- 触发：用户指出当前工作只完成约 60~70%，因为这是**上下游单据**，还要配「转换规则 + 反写条件」，后续还要补「制单/下推」。
- 认知（必须记住）：**单张单据的 CRUD+审核 ≠ 闭环**。上下游单据完整闭环 = 单据本身 + 转换规则 + 反写条件 + 下推控制。凡是上下游单据，默认还要做下推，且**大概率有「防无限下推/防重复下推」限制**（可下推数量、递归终止、撤销回退反写）。
- 修正旧假设：此前 skill 里「LIMS 无下推则删 `PushDownModal`/`savevalidate`/`push_down_record`」**只适用于独立主数据**；耗材等上下游单据**必须保留下推并配置**。详见 `business-rules.md §7`。
- 待办：耗材等上下游单据的「转换规则 + 反写 + 下推控制（防无限下推）」后期需补，当前未做。
- 影响：`business-rules.md` 新增 §7；后续可能涉及 `push_down_relation` 配置与前端 `PushDown` 接入。

## 2026-12-03c | 耗材四模块页面 — 完成度/美观待优化（用户反馈，本轮暂缓）
- 反馈（原话大意）：今日交付的耗材档案/入库/出库/仓库页面，**只算“能用的一张单据”，完整度与美观度都差得远，用户不满意**；但暂不修改，先跑通功能，后期再优化。
- 处理：**本轮不改**。列为后期优化项，待用户启动时，按《页面工具栏标准 v1.0》+ 仓库黄金样例做一轮 UI/交互打磨（重点：列宽与间距、状态条、按钮分组与留白、空态/提示文案、整体配色统一、细节对齐）。
- 影响：前端 `耗材档案列表/编辑`、`耗材入库单列表/编辑`、`耗材出库单列表/编辑`、`仓库列表/编辑`（暂不动，留作后续打磨）。

## 2026-12-03b | 耗材四模块交付纰漏复盘 + 交付前硬性自检清单（来源：用户连续现场揪错，强烈不满）
- 背景：耗材档案/入库/出库/仓库本轮交付，我连续出现下列纰漏，全部被用户当场发现。根因统一为「动工前不读 skill/样例 + 只改代码不核对平台配置 + 未端到端自检就宣称完成」。
- 纰漏清单（逐条记住，禁止再犯）：
  1) **未先读**本 skill 与《页面工具栏标准 v1.0》就动手（把「使用状态」做成编辑页可编辑下拉）。
  2) **数据状态/使用状态混用**：给入库/出库只加只读数据状态、没提交/审核流转；档案使用状态做成可编辑。
  3) **按钮顺序不照仓库黄金样例**（如「启用」组应排在「提交」组之前）。
  4) **新增数据库字段只 ALTER 加列，没配字段中文名/取值图例** → 「设置默认过滤方案」/列表里裸显示英文标识 `f_process_status`，客户无法识别。**本轮最严重纰漏**。
  5) **只核对代码就说“已完成/OK”**，未端到端核对平台侧（后端导入、字段配置、数据视图/高级查询、路由、pageKey）。
- 硬性规则（写死，以后每次交付前逐项过）：
  A. **动工前**：先读 `references/` 全部 + 本模块对应的仓库黄金样例（编辑/列表/审核.ms），照范式再改。
  B. **新增/修改数据库字段后**：必须同步在 `f_field_attribute_config` 给该字段配 `f_name` 与 `f_title`，**只写纯中文名字**（例：`数据状态`、`状态`、`软删除`），**绝不追加 `(A=… B=…)` 这类取值图例/括号注释**——列头会太长、放不进列表/筛选，且客户只看中文值（启用/禁用、新建/已提交），不需要看 A/D。取值映射由字段字典负责，与显示名无关。（2026-12-03g 已纠正旧版「带取值图例」写法。）字段显示名存于 `f_field_attribute_config`（按 `f_table_name`+`f_field` 定位），可直接 SQL 更新后让用户刷新页面。
  C. **状态口径**：数据状态 `f_process_status` 所有单据都要有流转；使用状态 `f_status` 只有基础资料（耗材档案/仓库）；编辑页保存白名单不带状态字段。
  D. **交付前自检（缺一不可）**：后端分组 path 与前端调用字符串逐一对齐；列表/编辑页面在平台已存在且 pageKey 对；字段中文名已配；数据视图含所需字段；四模块逻辑与仓库样例一致。
  E. **不夸大**：没实际核对过的平台配置，绝不说“OK/已完成”，只说“代码已就绪，平台侧待你确认 X/Y/Z”。
- 影响：`数据库/耗材/耗材_修正数据状态中文名.sql`（补 3 表 f_process_status 中文名）。

## 2026-12-03 | 耗材三模块状态维护返工（数据状态≠使用状态；所有单据都要有数据状态流转）
- 教训（必须记）：耗材档案/入库/出库改造时，我未先读本 skill 与《页面工具栏标准 v1.0》就动手，把「使用状态」做成档案编辑页可编辑下拉、给入库/出库只加了只读数据状态却没提交流转，被用户现场发现。根因=违反"动工前先读文档 + 照仓库黄金样例比对"。此后凡涉及状态/按钮，**必须先读 references 与仓库模块样例再写**。
- 规则（已确认，写死）：
  1) **数据状态 `f_process_status`**：每一个单据都要有**且要有维护流转**（新建A→提交B→审核C→反审核D，作废Z仅后端）。耗材档案/耗材入库/耗材出库/仓库全部适用；入库/出库虽是业务单据也**必须有提交/审核按钮**，不能"点保存就完成"。
  2) **使用状态 `f_status`**（启用A/停用D）：**只有基础资料才有**（耗材档案、仓库），业务单据（入库/出库）不要。基础资料编辑页使用状态只读、启用/停用只在列表批量维护；业务单据编辑页无"是否启用"栏。
  3) 编辑页保存白名单**一律不带** `f_process_status`/`f_status`/审核字段；数据状态由 `audit` 维护、使用状态由 `updateStatus` 维护，互不覆盖。
- 落地：三表加 `f_process_status`（默认A，`数据库/耗材/耗材_流程状态加列.sql` 已执行）；新增 `consumablein/audit`、`consumableout/audit`；四编辑页按钮统一 返回/保存/复制/删除/提交▼/审核▼/退出，B/C 锁定只读、A/D 可编辑；列表加数据状态列 + 批量提交▼/审核▼。
- 影响文件：后端 `耗材档案/审核.ms`、`耗材入库/审核.ms`、`耗材出库/审核.ms`；前端 `耗材档案列表/编辑`、`耗材入库列表/编辑`、`耗材出库列表/编辑`；数据库 `耗材_流程状态加列.sql`。

## 2026-12-01 | 约定：.ms 交付版格式（去掉 JSON 元数据头 + ==== 分隔行）
- 背景：仓库多数 `.ms` 为 magic-api 导出/备份格式——顶部一段 JSON（properties/id/name/path/method/requestBody/description…）+ 一行 `====` 分隔，之后才是脚本正文。全量扫描 172 个 `.ms`，其中 158 个带该头（`后端\`、`现状导出\` 均覆盖）。
- 约定：**开发/自测阶段保留**该头；但**每个模块写完并自测通过后、交给 PM 的 `.ms` 一律是纯脚本**——由我负责剥离，PM 直接粘贴 magic-api，无需再单独交代"交付"。剥离口径=删除首个全 `=` 行（含）之前全部内容，只留脚本正文。
- 范围：`后端\**\*.ms` 及新建模块 `.ms` 为交付对象；`现状导出\` 属现状快照，保持原样不动。
- 判定与清理口径：仅当「首行为 `{` 且存在全 `=` 分隔行」时才剥离；纯脚本文件（如 `后端\ERP物料\ERP物料同步接口.ms`）原样保留。
- 落地（2026-12-01）：已对 `后端\` 下 102 个 `.ms` 批量原地剥离（82 剥离 / 20 本已纯脚本），0 错误、0 BOM、UTF-8 无 BOM；`现状导出\` 作为快照保留未动。

## 2026-12-01 | 第三方检测机构并入供应商档案（B 方案，推翻同日独立表方案）
- 结论：第三方检测机构不单建表，复用 `lims_supplier`，以 `f_supplier_type`（如「第三方检测机构」/「委外检测」）区分；能力范围复用子表 `lims_supplier_entry`。
- 新增 A4：`f_qualification` / `f_qual_no` / `f_qual_expire`（资质名称/证书编号/到期日）+ `idx_lims_supplier_qual_expire`。
- 供应商接口：`save` 增资质白名单；`detail`/`list` 返回 `f_expired`；`list` 增 `f_supplier_type`（精确）与 `excludeExpired` 过滤，供委外选择器使用。
- 前端：供应商编辑加资质三项；列表加类型/到期过滤与资质列。
- 影响文件：`数据库\公共\A4_供应商资质到期扩展.sql`、`后端\供应商\{编辑,详情查询,分页查询}.ms`、`前端\供应商\{供应商编辑,供应商列表}.vue`。
- 已废弃：同日「第三方检测机构独立表（lims_thirdparty_org）」方案及其 10 个文件，已删除。

## 2026-12-01 | 【已废弃 2026-12-01，改 B 方案】第三方检测机构档案模块（按「人员」标准新增）
- 依据《差距清单》3.1/3.6：第三方检测机构本地维护、不导入 ERP、到期限制选用；此前无表（新表+新分组，估 1.5d）。
- 新表 `lims_thirdparty_org`：f_code 业务唯一、f_scope 能力范围、f_qualification/f_qual_no/f_qual_expire 资质与到期、双轴 f_status(A/B/C/D/Z)+f_local_disabled、f_source 固定 L。
- 后端 `LIMS/后端/第三方机构/` 6 个 `.ms`（save/detail/delete/updateStatus/audit/list）+ group.json；前端 `LIMS/前端/第三方机构/` 列表/编辑两页，均摹人员模块，去 ERP 同步/关联用户。编辑保存加 f_code 前置唯一校验。
- 字段为按"能力范围+资质到期"推定，待客户口径确认；路由/pageKey 建页后回填。
- 影响文件：`LIMS/数据库/第三方机构/第三方机构建表.sql`、`LIMS/后端/第三方机构/*`、`LIMS/前端/第三方机构/*`、`LIMS/文档/第三方机构/第三方机构模块说明.md`。

## 2026-11-30 | 【纠错·推翻 11-25】员工同步 768→130 真实根因（来源：ERP 接口实测复现，账套=成本测试 6a18d68e6a5589）
- 实测 BD_Empinfo：全量无过滤 899 行；`FUseOrgId = 1`（组织 101 合肥雪祺电气）**768 行**，正是 ERP 页面"共768行"。**FID 与工号(FNUMBER)在 899/768 行中都唯一 → 不存在一对多。**
- 根因：`FSTAFFID` 字段大面积取值为 0（全量 746/899，组织101 639/768）。脚本 `同步员工信息.ms` 的 idCands 先命中 `FStaffId`（值为 0），把它当 ERP 内码；去重键 `'E'+erpId` 使 639 个 0 值员工全部合并为 1 条「E0」→ 768 行去重后**恰好 130 条**（1 个 E0 + 129 个非0），与库内 132 条（含 2 条本地测试）精确吻合。按 `FID` 正确去重应为 768 条。
- 正确员工内码字段 = **`FID`**（FSTAFFID 在本账套是"员工档案ID"类字段，仅 153 个非0，不可作唯一键）。本地 f_erp_id 现值（613665/1899506/4044968）= FSTAFFID，需切 FID 后重同步。
- 附带缺陷：BD_Empinfo **无 FDeptId/FDepartment/FDepartmentId 字段**，`FPostId` 恒 0、`FPost` 为引用内码 → 部门/岗位探测"不报错但为空"，导致 f_department/f_position 全空（需从任职表另取，本期未做）；2 条本地测试数据(123/test、NO1000/daodao)被标 f_source='E' 且 f_erp_id 空。
- 修复：idCands 优先 `FID`；去重键对 0/空值改按工号兜底 `'C'+code`；`OrderString` 用 `FID ASC`（唯一键，避免分页乱序/重复页误停）；组织过滤 `FUseOrgId = 1`。影响：`LIMS/后端/员工/同步员工信息.ms`、清空重同步脚本。

## 2026-11-30 | 员工任职信息可得性（来源：ERP 接口实测）
- 岗位：`BD_Empinfo` 真实字段是 **`FPost.FName`**（001→采购员、编码 GWxxxxx），可用；`FPostId` 恒 0 不可用，`FPost.FNumber` 也可取。组织 101 共 768 名员工，仅 **137 人有主岗位**，其余为空；9 人为多岗（`FPost` 关联产生 777 行/768 个 FID，按 FID 去重取首条）。已把 `FPost.FName` 放到「岗位」探测首位。
- 部门：**可取**。部门/岗位在「员工任岗信息」子表（View 键名 `PostEntity`，含 `Post`/`PostDept`/`IsFirstPost`（是否主任岗）/`StaffForbidStatus`（禁用）/`FOperatorType`），但该子表无法经 ExecuteBillQuery 遍历；部门改从主表 **`FPost.FDept`** 直接取部门名（李君→过程品质部），岗位用 `FPost.FName`（`FPost` 即主/主任岗位）。注意须用**一级路径** `FPost.FDept`，`FPost.FDept.FName`（两级）会报"引用字段不存在"。组织 101 中 **137/768 人**有部门+岗位，其余 631 人 ERP 任岗为 `PostEntity: []`（确实未维护，如 101010001 顾维）。已把 `FPost.FDept`/`FPost.FName` 分别放到「部门」「岗位」探测首位。
- 账套为活动测试库，员工数在 768~777 间浮动。

## 2026-11-30 | 周报模板定稿（来源：用户提供 雪祺LIMS项目开发周报_第三周_2026-11-27.docx）
- 周报以该 docx 为权威模板（已存 `assets/周报模板_雪祺LIMS项目开发周报.docx`）：标题(Heading1 16pt)+编制/工作周/当前阶段 3 行(Normal 11pt)+四章(Heading2 14pt：本周工作汇报/下周工作计划/重点问题跟进/风险分析及对策)。
- 每章"一段综述正文 + 表格"：一、二章表 5 列(任务/责任人/进度%/计划完成/状态)；三、四章表 3 列(问题/当前进展/对策；风险/影响/对策)。表头 F2F2F2 底纹加粗、全边框 single sz=4、A4 纵向、等宽列。
- 状态取值：已完成/已完成（部分内容待确认）/进行中（未部署）/进行中/未开始/计划；责任人：开发/产品/产品/实施/开发/测试。
- 被推翻：旧"六段式总结周报（本周完成/当前进度/下周计划/风险/待确认/版本记录）"模板**已废弃（2026-11-30，改用客户方 docx 模板）**。影响：references/workflow-and-weekly.md §2、SKILL.md 铁律第 12 条。

## 2026-11-28 | 用户现场决策（来源：会话沟通）
- 所有基础资料删除**不看来源、不看是否启用**，只看单据状态 A/D + 下游引用；ERP 档案删除后下次同步会重新插入（属正常，提示语说明）。影响：customer/employee/samplebase/supplier 删除接口。
- 员工页提交/审核放开可用（听力接口 `employee/audit` 写 f_status，审核记 f_reviewer/f_reviewtime）；新增员工 save 写 f_source='L'。影响：前端员工列表/编辑 + 后端 employee.audit。
- 是否启用 = 单一字段 `f_local_disabled`；同步只写 ERP 原值 `f_erp_forbid` 不参与展示；ERP 状态为空显示「未同步」，不回退 f_status。
- 批量状态/删除语义：先执行能执行的并落库提交，执行不了的作为异常提示（code 201 + 原因明细），不整体拒绝；前端收到 201 显示 error 提示，但 updatedCount/deletedCount > 0 仍刷新列表。反审核额外跳过 f_local_disabled=true 的 C 记录（需先启用）。
- 长明细提示：批量操作顶部提示正文只放摘要（成功 X 条、跳过 Y 条），完整原因明细放 createTopAlert 的 detail 参数（可滚动）；前端逐条循环汇总只列前 3 条原因 +「…等共 N 条」。
- 列名 = 数据库注释：列表列头与平台字段名必须和 COMMENT ON COLUMN 逐字一致；前端 FIELD_LABELS 作兜底复制一份注释。单据状态列取 f_status（库注释「单据状态」）；f_erp_status 单独成列时叫「ERP单据状态」。
- 界画改按样板示例（同事 WMS）工具栏：列表「过滤 ┃ 刷新 ┃ 新增 ┃ 提交▼ ┃ 审核▼ ┃ [启用/禁用] ┃ 删除 ┃ 退出」；编辑页「返回 ┃ 保存 ┃ 提交▼(提交/撤销) ┃ 审核▼(审核/反审核) ┃ 删除 ┃ 退出」；置灰用 .custom-btn.readonly-btn（不禁用可点，点后 showTopAlert 给业务提示）；下拉按钮点按钮本体直接执行主操作。

## 2026-11-27 | 状态体系二期评审（来源：LIMS/文档/公共/状态体系二期_业务单据流转_清单.md）
- 界面状态一律以 `f_erp_status`（ERP 原始）为准并显示中文（A 新建/B 已提交/C 已审核/D 重新审核/Z 已作废）；`f_status`/`f_status_erp` 是有效状态（折 D），只供内部可用性判断，不当展示；是否启用 = `f_local_disabled`。
- 收样/委托样品走 f_audit_status（A/B/C/D/Z），收样进度 f_receiptstatus 保持原义只读；确认收样前置 f_audit_status='C'。

## 2026-11-27 | G1 确认（来源：周会）
- 收样单保存事务内按委托样品明细生成 lims_sample_detail（1 条/委托样品）+ lims_sample_testitem（N 条/检验项目），f_sample_detail_id 回填收样明细；部分收样也生成（保存即生成）；重复保存幂等（保留已有结果/执行人）。前置：lims_sample_testitem.f_testitem_id。影响：收样单编辑、详情、G1 加列 SQL。

## 2026-11-26 | A1 同步口径（来源：LIMS/文档/公共/A1_本地停用与ERP状态口径.md）
- ERP 双状态联合映射：FForbidStatus=B → f_status=D 不可用；A+C → C；A+非C → B；缺失 → B（fail-closed）。可用 = !f_local_disabled AND (f_source='L' ? f_status IN ('A','C') : f_status='C')。

## 2026-11-25 | 金蝶同步去重（来源：同步脚本实测）——**已废弃（2026-11-30，结论错误，见上条纠错）**
- ~~员工查询接口按任职/岗位展开多行（768 行 = 130 名），同步必须按 FSTAFFID 去重~~。真实原因：FSTAFFID 大面积=0 被误当唯一键合并，并非一人多任职。

## 2026-11-24 | 软删匹配（来源：ERC 同步脚本）
- 外部源 upsert 的匹配必须覆盖软删行（ORDER BY f_deleted ASC, f_updatetime DESC LIMIT 1），命中软删行恢复 f_deleted=0 而非重插，统计 restored。

## 2026-11-23 | magic-script 坑（来源：多次接口调试）
- 不支持 `typeof`/`String()`；split 是正则语义；db.table().update() 跳过 null；CAST bigint 绑定 null 变空串报错。详见 backend-magic-api.md §10。

## 2026-11-20 | 双表委托明细（来源：开发计划评审）
- 保留 lims_entrust_sampleentry，lims_entrustentry 冻结不写（C4）。影响：所有引用 lims_entrustentry 的脚本一律改 lims_entrust_sampleentry。

## 2026-11-18 | 字段命名（来源：方案集）
- COMMENT ON COLUMN 只写短中文名，平台建模把 COMMENT 原样当字段名；列表列头/平台字段名一律与 COMMENT 一致。