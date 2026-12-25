---
name: kingdee-secondary-dev
description: 金蝶/Zuori 二开交付技能（雪琪 LIMS + 永锋 APP 统一入口）。覆盖雪琪 LIMS（实验检测、收样单、样品明细、委托样品、主数据）的 magic-api 脚本、Zuori Vue 页面、PostgreSQL 只读核验与受控写库验收；以及永锋 APP 金蝶 K3Cloud WebAPI（ExecuteBillQuery/Push/Save/Submit/Audit/View）、生产入库/汇报单/扫码记录单、条码账本与余量映射、magic-script 铁律与回读验收。用户提到二开、金蝶接口、送样/收样/样品明细/委托样品/实验检测、magic-api 贴回、Zuori 发布或查库验收时使用。
---

# 金蝶 / Zuori 二开交付技能（雪琪 LIMS + 永锋 APP 统合版）

> 本技能已统合原 `lims-magic-vue-delivery`、`kingdee-k3cloud-webapi-dev`、`zuoir-lims-module`、`xueqi-lims`、`lims-product-owner` 的全部内容，旧技能已废弃；后续二开任务只用本技能。

## 0. 内容地图（先按任务找章节/参考文件）

| 任务类型 | 先读 |
|---|---|
| 雪琪 LIMS 交付流程、踩坑、工作日志 | 本文件第 1~11 节；日志 `雪琪/雪琪/雪琪lims/LIMS/文档/实验检测/工作日志_*.md` 第三节 |
| 永锋 APP 金蝶 WebAPI、字段/报文/报错速查 | `references/kingdee-webapi.md`（原 `kingdee-k3cloud-webapi-dev` 全文） |
| LIMS 状态机/ERP 状态/硬约束/前端平台规范/后端 magic-api/数据库部署 | `references/lims-zuoir/`（原 `zuoir-lims-module` 8 份参考） |
| LIMS 业务规则/项目状态/协作/范式/演进日志 | `references/lims-xueqi/`（原 `xueqi-lims` 7 份参考） |
| LIMS 业务地图/知识库/周报模板/工作流 | `references/lims-product-owner/`（原 `lims-product-owner` 9 份参考） |
| LIMS 技能摘要（目录/硬约束/自检） | `references/lims-zuoir-module.md`、`references/lims-xueqi-skill.md`、`references/lims-product-owner-skill.md` |

## 1. 先定位项目事实（雪琪 LIMS 交付流程）

1. 不要凭对话记忆猜路径，先用 Glob/Grep 定位：
   - `**/后端/实验检测/*.ms`
   - `**/前端/实验检测/*.vue`
   - `**/文档/实验检测/工作日志_*.md`
2. 常见项目根目录是当前工作区下的 `雪琪/雪琪/雪琪lims/LIMS`；若打开了多个工作区或找不到文件，先让用户确认项目根。
3. 动手前读取目标脚本、Vue 相关段落和最新工作日志。工作日志通常记录已发布版本、当前测试单、已执行写库和未完成验收。
4. 本地文件改完不等于平台生效。magic-api 与 Zuori 都必须由有权限的人整份贴回、保存并发布。

## 2. 安全边界

- 默认只读查库。任何 `INSERT/UPDATE/DELETE`、DDL、清理脏数据、恢复数据，都必须得到用户对具体范围和条件的明确确认。
- 受控写库必须使用事务：先 `SELECT ... FOR UPDATE` 锁定候选并核对行数，再执行写操作，用 `RETURNING` 或 rowcount 二次核对，最后 `COMMIT`；异常 `ROLLBACK`。
- 写库后立即只读回读，并把影响范围、行数、提交时间和残留风险写入工作日志。
- 不把数据库密码、Token、Cookie、连接串明文写进本技能、工作日志、分享压缩包或 Git 提交。需要连接信息时，从用户指定的本机受控配置或环境变量读取。
- 雪花 ID 一律按字符串在前端、接口和日志中传递，禁止转成 JavaScript `Number`，避免 19 位 ID 精度丢失。
- 不物理删除业务明细，除非用户明确批准且已确认无审计/附件/上游单据依赖。优先 `f_deleted=1` 逻辑删除。

## 3. 实验检测模块地图

以实际定位到的项目根为准：

- 后端目录：`后端/实验检测/`
- 前端页面：`前端/实验检测/实验检测填报.vue`、`前端/实验检测/实验检测列表.vue`
- 样品分配：`后端/样品明细/分配执行人.ms`（path=`save_executor`，前缀 `/Zuoir/LIMS/sample_detail/`）、`前端/样品明细/样品明细编辑.vue`
- 工作日志：`文档/实验检测/工作日志_YYYYMMDD.md`
- magic-api 分组：`实验检测 / testexecute`
- 接口前缀：`/Zuoir/LIMS/testexecute/`

常用接口：

| path | 脚本/职责 |
|---|---|
| `detail` | 收样单主信息、有效明细、未删除附件 |
| `guideItems` | 指导书检验项目 |
| `addItems` | 按指导书添加项目快照，按有效行的 `f_testitem_id` 去重 |
| `saveResults` | 保存单行或多行检测结果、判定、备注 |
| `clearItemResult` | 清空单行填报数据但保留项目条目 |
| `deleteItem` | 逻辑删除单行项目，有有效附件时拦截 |
| `uploadAttachment` | 上传证明材料 |
| `downloadAttachment` | 下载证明材料 |
| `deleteAttachment` | 逻辑删除附件 |
| `resultView` | 结果汇总 |
| `myList` | 当前登录用户的实验检测任务列表，普通用户只返回 `f_executorid=当前登录ID` 的单据 |

## 4. 当前业务口径（2026-12-24 用户确认）

后续没有新的明确业务变更时，按此执行：

1. `f_evaluate` 判定必填，每个保存行必须是 `合格` 或 `不合格`；`未判定` 只代表尚未完成判定。
2. `f_result_value` 检测结果、`f_result_remark` 结果备注、附件均允许为空，不能把它们设为保存必填。
3. 主单检测状态只按有效明细中的已判定行数统计：
   - 0 行 `合格/不合格`：`待分配`
   - 0 < 已判定数 < 有效总行数：`检测中`
   - 已判定数 = 有效总行数：`已测完`
4. `clearItemResult` 保留明细项目和附件，清空检测结果、结果备注、检测人 ID/姓名、检测时间，并把判定重置为 `未判定`。
5. `deleteItem` 逻辑删除项目条目；若该行存在 `COALESCE(f_deleted,0)=0` 的附件，返回业务错误并要求先删附件。
6. 清空或删除后都要重新统计剩余有效行和已判定行，重算 `lims_sample_receipt.f_test_status`。

注意：`saveResults` 中检测人/检测时间通常用 `COALESCE` 保证首次写入后不被覆盖；因此“清空结果”不能复用普通保存传空值，必须显式把检测人和时间更新为 `NULL`。

### 4.1 多用户分配与任务归属（2026-12-24 确认）

1. 主管在样品明细编辑页用员工档案选 `f_executor`（姓名），再用“登录账号”下拉选 `base_user`，把 `base_user.f_id` 字符串写入 `lims_sample_receipt.f_executorid`；两者都必须填写，委外任务清空。
2. 不要用 `lims_employee.f_userid` 自动映射登录账号，已知存在脏映射；员工档案 `f_id` 与 `base_user.f_id` 严禁混用。
3. `myList` 的当前登录 ID 只从 `StpUtil.getLoginId()` 读取，不信任前端传的用户 ID；普通用户强制 `mine`。
4. 特权角色 `manager`、`developer`、`YHJS20250701000001` 可传 `scope=all` 查看全部；判断时查 `base_role_relation` + `base_role.f_en_code`，并过滤 `COALESCE(f_deleted,0)=0`。
5. `detail/saveResults/clearItemResult/deleteItem/uploadAttachment/downloadAttachment/deleteAttachment` 都要校验收样单归属：特权放行，普通用户必须 `f_executorid=当前登录ID`；未登录或未分配一律拒绝。
6. `save_executor` 当前允许 `待分配/未知/待检测/空/检测中` 保存或改派，`已测完/已出库` 不允许；状态只把未分配翻成 `检测中`，不覆盖更后状态。
7. 用户下拉接口返回账号 `f_id` 时必须转字符串；收样单详情返回 `f_id/f_executorid` 也要转字符串。

## 5. 后端 magic-script 编写规范

### 5.1 入参解析

兼容平台直接传 JSON、`body` 字符串、`param` 以及 Zuori 常见的 `{Model: "{...json...}"}` 包裹：

```js
var data = null;
try { data = JSON.parse(body); } catch (eB) { data = body; }
if (data == null || data instanceof String) {
    if (param != null) { data = param; } else { data = {}; }
}
var p = data;
if (data != null && data.Model != null) {
    var inner = data.Model;
    if (inner instanceof String) {
        try { inner = JSON.parse('' + inner); } catch (eM) { inner = {}; }
    }
    if (inner != null) { p = inner; }
}
if (p == null || p instanceof String) { p = {}; }
```

### 5.2 ID 校验

- 收样单 ID、明细 ID、附件 ID 都要转成 trimmed string。
- 空串、`0`、`null` 直接返回 `{code:201,message:'缺少...'}`。
- 逐字符验证纯数字；不要依赖可能不存在的工具函数。
- SQL 中用 `CAST(#{id} AS bigint)`，参数仍传字符串。

### 5.3 事务与返回

- 多步写操作使用 `var tx = db.transaction();`，成功 `tx.commit()`，业务校验失败或异常 `tx.rollback()`。
- 校验明细归属时必须同时带 `f_id` 和 `f_receipt_id`，防止越单写入。
- 行级写/清理/删除前使用 `SELECT ... FOR UPDATE` 锁定。
- magic-script 不支持 JavaScript `Number()`；PostgreSQL `count(1)`、`sum(...)` 可能是 Long/BigInteger，统一 `Integer.parseInt('' + value)`。
- 所有用户输入通过 `#{param}` 绑定，不要字符串拼接值；只有 SQL 片段和表名可由代码常量拼接。
- 返回业务信封：成功 `{code:200,message:'...',data:{...}}`，可预期失败 `{code:201,message:'明确原因'}`。

### 5.4 状态统计模板

```sql
SELECT count(1) AS total,
       sum(CASE WHEN f_evaluate IN ('合格', '不合格') THEN 1 ELSE 0 END) AS judged
FROM lims_sample_receiptentry
WHERE f_receipt_id = CAST(#{rid} AS bigint)
  AND COALESCE(f_deleted, 0) = 0
```

### 5.5 字段长度

- `varchar(200)` 在 PostgreSQL 中通常是 200 个字符，不是 200 字节；中文按字符计算。
- 超长指导书技术要求当前采用应用层截断到 199 字符加 `…`，不要擅自加长数据库字段；历史上加字段后又回滚过。
- 分段写入同一字段不能解决单行超长，最终绑定值仍会超过字段长度。

## 6. Vue + Ant Design Vue 规范

1. 使用 `<script setup>`、`ref/reactive/computed` 和 `import { post } from 'api'`；不要臆造 request 工具。
2. 平台响应可能是双层信封：外层 `{code:1,msg:'success',data:{code:200,...}}`，以前端 `resolveRes(res)` 解析出的内层 `code/message/data` 为准。
3. 每行保存采用 `dirtyIds` 增量机制：
   - 输入、判定、备注变化时 `markDirty(String(record.f_id))`；
   - 顶部“保存修改（N项）”只提交 dirty 行；
   - 单行“保存”只提交一个元素的 `items` 数组，复用 `saveResults`；
   - 保存成功后清除对应 dirty，并 `loadDetail({ preserveDirty: true })` 保留其他未保存草稿。
4. 清空和删除必须使用 `Modal.confirm` 二次确认；请求中用 `clearingId/deletingId/rowSavingId/saving` 防止并发和重复点击。
5. 前端保存前先校验判定：`f_evaluate` 必须是 `合格` 或 `不合格`，否则定位到项目编码/名称并 warning。后端仍要再校验，不能只靠前端。
6. 删除/清空成功后从 `dirtyIds` 移除该行，再刷新详情。
7. 雪花 ID 在 `row-key`、接口参数和比较时统一 `String(id)`。
8. 修改 Vue 后运行 VS Code/GetDiagnostics；交付前保持 0 个诊断错误。
9. 操作列放多个小按钮时使用 flex 容器、`padding:0 4px`、`white-space:nowrap`，并同步调整列宽和 `scroll.x`。

## 7. 平台部署说明（交给用户执行）

每次改完本地文件，明确告诉用户：

1. magic-api 对应分组 `/Zuoir/LIMS/testexecute` 下，确认或新建对应 POST 接口。
2. `.ms` 文件是纯 magic-script，只贴脚本正文；不要贴数据库导出 JSON、元数据头或分隔线。
3. 保存并发布 magic-api 接口。
4. Vue 文件整份贴到 Zuori 页面表单设计的“代码设计”，保存页面。
5. 浏览器 `Ctrl + F5` 强刷；必要时重新进入带 `id` 参数的页面 URL。
6. 若接口 404，优先检查 path、HTTP 方法、分组 path 和是否发布；若返回业务 code 201，按 message 修数据或脚本。

## 8. 只读查库验收

PowerShell 5 中使用 here-string 把 Python 传给 `python -`，不要用 Linux 的 `&&`、`grep`、`cat`。连接信息从受控环境变量或本机配置读取，示例：

```powershell
@'
# -*- coding: utf-8 -*-
import os, psycopg2
conn = psycopg2.connect(
    host=os.environ["LIMS_PGHOST"],
    port=os.environ.get("LIMS_PGPORT", "5432"),
    user=os.environ["LIMS_PGUSER"],
    password=os.environ["LIMS_PGPASSWORD"],
    dbname=os.environ.get("LIMS_PGDATABASE", "zuoirzero"),
    options="-c default_transaction_read_only=on",
)
cur = conn.cursor()
rid = "RECEIPT_ID"
cur.execute("SELECT f_id, f_serialno, f_samplename, f_test_status, f_updatetime "
            "FROM lims_sample_receipt WHERE f_id=%s", (rid,))
print("MAIN:", cur.fetchone())
cur.execute("""
SELECT count(*) AS total,
       count(*) FILTER (WHERE COALESCE(f_deleted,0)=0) AS active_rows,
       count(*) FILTER (WHERE COALESCE(f_deleted,0)<>0) AS deleted_rows,
       count(*) FILTER (WHERE COALESCE(f_deleted,0)=0 AND f_evaluate IN ('合格','不合格')) AS judged_rows,
       count(*) FILTER (WHERE COALESCE(f_deleted,0)=0 AND f_result_value IS NOT NULL AND btrim(f_result_value)<>'') AS result_rows
FROM lims_sample_receiptentry
WHERE f_receipt_id=%s
""", (rid,))
print("STAT:", cur.fetchone())
cur.close(); conn.close()
'@ | python -
```

若 Python 退出码为 0 且已打印结果，即使外层工具附带 `Post-command script safety inspection incomplete: ParseFailed`，也不要误判为数据库执行失败；以 Python 输出和退出码为准。

验收删除时至少核对：

- 总行数、有效行数、`f_deleted=1` 行数；
- 被删行的 `f_item_no/f_param_name/f_updatetime`；
- 有效附件数和附件的 `f_entry_id`，确认没有孤儿附件；
- 主单 `f_test_status` 是否符合“只按判定统计”的口径。

验收清空时至少核对：

- 明细行仍存在且 `f_deleted=0`；
- `f_result_value/f_result_remark/f_tester_id/f_tester_name/f_test_time` 已为 `NULL` 或空；
- `f_evaluate='未判定'`；
- 附件仍保留；
- 主单状态已重算。

## 9. 工作日志留痕

每个测试或修复闭环后，在最新 `文档/实验检测/工作日志_YYYYMMDD.md` 追加简洁记录：

- 用户操作和时间线；
- 本地改了哪些文件、接口 path、关键口径；
- 是否已贴平台（未贴要明确写“本地完成，待部署”）；
- 只读查询或受控写库的范围、候选行数、影响行数、提交/回滚结果；
- 回读证据和当前遗留问题；
- 下一步由谁操作。

不要在日志中记录明文密码、Cookie、完整连接串或敏感个人信息。

## 10. 常见坑清单

- 本地 `.ms` 已改但平台仍是旧脚本：必须重新贴回并发布。
- 外层响应成功但内层 `code=201`：以前端 `resolveRes` 的内层结果为准。
- 19 位 ID 变成末位 0：前端把雪花 ID 转成了 number。
- 保存空白行也写入检测人/时间：旧版全量提交导致；用 dirty 增量和单行保存，后端仍应限制只更新提交行。
- “可以”保存到了备注：检查页面列和 `record` 字段，`f_result_value` 与 `f_result_remark` 不能混用。
- 只选合格/不合格但主单仍 `待分配`：旧统计可能只看 `f_result_value`；统一改为统计 `f_evaluate`。
- 删除项目产生孤儿附件：删除前检查 `lims_result_attachment.f_entry_id` 和 `f_deleted`。
- 清空后检测人/时间仍在：普通保存的 `COALESCE` 会保留旧值，清空接口要显式置 `NULL`。
- 普通检验员打开填报页被提示“未分配给当前登录账号”：先确认该单 `lims_sample_receipt.f_executorid` 等于其 `base_user.f_id`，并确认其角色不是特权角色；测试单初始 `f_executorid` 可能为 NULL。
- 把 `lims_employee.f_id` 当成登录账号写入：会导致本人和特权账号都查不到任务；`f_executorid` 只能是 `base_user.f_id`。
- PowerShell 不支持 `&&`、`mkdir -p`、`rm -rf`、`grep -r`；使用 PowerShell 原生命令或 Python。

## 11. 收样单 / 样品明细 / 委托样品 踩坑（2026-12-25 更新）

### 11.1 列表状态与主键回填
- 通用查询 `/Zuoir/AdvancedFilter/ExecuteBillQuery` 返回行经常缺 `f_audit_status / f_test_status / f_instock_status / f_id`，列表页不能只依赖它；用 `/Zuoir/LIMS/sample_receipt/list` 或 `detail` 回填，匹配键同时兼容 `f_id` 原串、`String(Number(f_id))` 和单号（`f_serialno`/`f_code`）。
- 行缺审核状态时不要前端直接禁用按钮：放行交后端按库内真实状态校验，避免「提交/审核/删除」永久置灰或审核与反审核同时亮。
- 列表列使用 `valueGetter` 兼容带表名前缀字段（如 `lims_entrust_sample.f_receiptstatus`），空值分别兜底（检测状态 `待分配`、在库状态 `在库`）。

### 11.2 雪花 ID 精度与跨表回写
- 前端 JS `Number()` 会把 19 位雪花 ID 取整（实测 `2136351906272608256 → 2136351906272608300`）。后端写库/回写不能直接信前端传入的关联 ID：先 `SELECT` 校验该 ID 是否存在，不存在则按单号（`f_entrust_sample_no → lims_entrust_sample.f_code`）反查真实 ID，并顺手 `UPDATE` 收样单上的关联 ID。
- 接口返回 bigint（`f_id / f_entrust_sample_id` 等）前统一 `'' + value` 转字符串。
- 收样进度以收样单为准：收样单保存/确认收样/删除后都要回写或重算 `lims_entrust_sample.f_receiptstatus`（无收样单→待收样；有完成收样→完成收样；否则部分收样）；委托样品列表同步按收样单推导，保证与其他表单显示一致。

### 11.3 收样单明细保存
- 保存明细不能只按前端 `f_id` 匹配，雪花精度对不上会把旧明细全部软删（表现为导入检测项目保存正常、一提交全无/只剩一个）。按「明细 ID → `f_testitem_id` → 项目编号 → 项目名称」多通道匹配库内真实行，匹配不到才新增；只软删真正被移除的行。
- 收样单新增/修改时初始化 `f_test_status=待分配`、`f_instock_status=在库`，修改只补空值，不覆盖已流转的 `检测中/已测完`。

### 11.4 `f_ids` 数组与删除
- 前端传数组，magic-script 直接遍历数组元素，不要先拼字符串再解析；兼容 JSON 字符串、逗号串、单主键、Model 包裹。
- 删除成功计数 `okCount/failCount` 等变量必须声明在 `try` 外，否则返回「共 null 条」。
- 删除样品明细不得因「已生成检验任务」拦截；同步软删 `lims_sample_detail`、`lims_sample_testitem`、`lims_result_attachment`、`lims_sample_receipt`、`lims_sample_receiptentry`。

### 11.5 SQL 与页面权限
- PostgreSQL 对 bigint 列做 `LIKE` 会报 `bad SQL grammar`：过滤条件里的非纯数字关键字不要落在 `f_id` 上，重写为该表编号字段（如 `f_code`）。
- 样品明细编辑页 `sample_detail/save_executor` 扩展为审核前可写基础字段（数量、名称、规格、到期、检测类型、备注、描述、未收数量、标签、任务类型、执行人/供应商），审核状态 `C` 时前端只读且后端拒绝保存。
- 审核流转为 `A→提交→B→审核→C`，A 状态直接点审核无效；按用户要求已关闭「审核前不能打印」门槛（打印仍要求检测状态 `已测完`，导出 Word 始终可用）。
- 每个改动的 `.ms`/`.vue` 顶部补「更新 日期 + 内容」标注；改完先 `node --check` / MagicScript 编译，再列清单让用户贴回平台并发布；本地改不算生效。

## 12. 永锋 APP 金蝶二开（摘要，全文见 `references/kingdee-webapi.md`）

- **红线**：只连测试账套（禁用 dbid 不碰）；只用 WebAPI（ExecuteBillQuery/Save/Push 等），绝不直连数据库（只读 SELECT 也不行）；写操作须授权 + 废单方案，测试后按 FID 删净并留痕；不猜字段/RuleId/FormId，先查 `QueryBusinessInfo` 与历史成功单；不写无历史证据的定制字段。
- **工作流**：定范围（FormId/动作/账套/组织）→ 查元数据 → 抄已审核成功单（View/EBQ）→ 选链路（有转换规则走 Push；无规则直接 Save + 手写 `FEntity_Link`）→ 回读验收（FID 查真实分录/数量/批号/仓库/班次/操作员）→ 按 FID 清废单、带版本标记。
- **关键解析**：`SuccessEntitys` 在 `Result.ResponseStatus` 下；成功判据 `IsSuccess` + `SuccessEntitys[0].Id/Number`；报错别截断；Submit/Audit/Delete 第二参必须 JSON 字符串。
- **机制坑**：Push 一条源单分录→一条目标分录，直接 Save 可一单多行但必须完整 Save 参数（缺 `IsEntryBatchFill:'false'` 会被吞成 1 行）+ `FEntity_Link`；落暂存 `IsDraftWhenSaveFail` 后单号是空格必须按 FID 定位；局部更新 `NeedUpDateFields` 不加 `FEntity.` 前缀；新增分录不能带 `FEntryID`；`PRD_INSTOCK` 无 `FQty` 只有 `FMustQty/FRealQty`；挂工作流单不能 Submit、已审核先 UnAudit 再 Delete；magic-script 日期只能用 `new Date().format(...)`。
- **生产入库/汇报单/扫码记录单**：字段、余量公式（`FFINISHQTY - FStockInQuaSelOty - FStockInFailSelQty - FSelScrapInQty - FStockInRemadeSelQty`）、按 FID 建 `remainMap` 累计扣减、箱码账本按 `PRD_INSTOCK.F_PAEZ_APPNOTE` 有效状态求和、`PAEZ_YPGD_SCRK` 插件条码防重整批失败需 EBQ 预检、整批拆单必须在后端 `saveBatch` 内完成（V12 一物料一单口径与验收判据）——细节全在 `references/kingdee-webapi.md`。
- **magic-script 铁律**：不支持自定义函数/闭包/多参函数；保留字 `is/as/in/new/it/await` 别当变量名；不支持 `String + Integer/Boolean`；不写防御式三元；多变量分开声明；字符串 `.length()`、数组 `.size()`；循环内 `var` 先外层声明；body 兼容字符串/对象两形态；写接口默认 `submit:false`、返回带版本标记。

## 13. 雪琪 LIMS 硬约束与口径（摘要，全文见 `references/lims-zuoir/`、`references/lims-xueqi/`、`references/lims-product-owner/`）

- 项目根：`D:\ai\雪琪\雪琪\雪琪lims\LIMS`；平台路由前缀 `/Zuoir/LIMS`；前端 `.vue`、后端 `.ms`（平台粘贴用，非工程构建）；数据库 PostgreSQL `zuoirzero`；ERP 为金蝶 k3cloud。
- 鲜决口径：`lims_entrust_sampleentry` 不得删；内部委托=OA 推送、外部=自建；`f_local_disabled` 与 `f_status` 分开存，同步脚本不写 `f_local_disabled`；`f_source='L'` 本地记录跳过同步覆盖，ERP 禁用/反审核只降级 D 不删除；`f_source/f_erp_id/f_erp_status/f_erp_forbid/f_sync_time` 前端只读、不得进保存白名单；主数据启停用只在列表页 `updateStatus`；业务单据主键保存即生成并锁定，子表按行 ID 差集同步禁止软删重建；金额字段「传了才写」未传保留历史值；保存接口显式白名单；状态/ERP/可用性只读字段不进保存 payload。
- 接口契约：返回 `{code:200,message,data}`，业务拒绝 `code:201`+中文原因；路径 `list/detail/save/delete/updateStatus/workflow/syncKingdee`；保存成功回传 `f_id`；列表 `row-key="f_id"`，`ExecuteBillQuery` 页面取值统一 `getField(row,name)` 兼容前缀；详情回传选择器回显 `*_name/*_code`。
- 命名目录：`后端/<功能>/<接口名>.ms`，`前端/<功能>/<页面>.vue`，`数据库/<功能>/<批次>_<用途>.sql`，`文档/<功能>/`；`_现状` 后缀为平台原版勿改；归档目录（`方案集/`、`现状导出/`、`上传目录/`）只读。
- 交付纪律：改完整文件、不建待贴副本；每次附注册/部署清单（分组+path、route/pageKey、SQL 是否已执行、菜单/权限、撤销旧注册）；`.sql` 助手可执行（先说明影响、核对行数、幂等复跑），`.ms/.vue` 由用户贴平台；改完更新 `内部_项目资料索引.md` + 模块文档 + 本轮改动清单；验证通过的新口径/新坑回写本技能并追加 `evolution-log`；不把账号密码写进文档/技能；不叫用户正在测的数据「旧数据/脏数据」；用户说先看看就只出分析。
- 质量自检：状态字段未进保存白名单；编辑页状态只读；同步脚本无删除分支；DDL 可重复执行；粘贴清单已登记；pageKey/路由常量一致；未改只读归档文件。
