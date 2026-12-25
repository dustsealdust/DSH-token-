# 后端规范（magic-api `.ms`）

> 权威样板：`D:\OneDrive\Desktop\雪琪\样板示例\后端样板\`（保存(save).ms、删除(delete).ms、详情(datail).ms、状态更改(submit).ms）；前端样板同目录 `\前端样板\`。

## 0. 统一按「样板示例」规范（2026-11-28 用户要求）

**新代码一律纯脚本体**（无 JSON 元数据头，整文件 Ctrl+A 全贴脚本区）：
- 返回统一 `{ code, msg, data }`；业务失败用 `code: 400/404/500/201`，`msg` 给人看，不抛堆栈。
- `StpUtil.getLoginId()` 空 → 先返 `{ code: 401, msg: '未登录或会话已过期' }`；用户 ID 用 `('' + currentUserId).asLong()`。
- 入参顶层字段（`f_id` 逗号串/数组、`f_status` 目标状态），不包 `Model`；`body` 用 `JSON.parse` 兼容字符串。
- ID 列表解析照样板：去引号/trim/去重；`WHERE f_id IN (#{validIds})`。
- **同一接口只改原 `.ms` 文件**；只有新增接口才新增 `.ms`；不建 `_待贴脚本.txt`/副本；**不改平台接口名/显示名**；交付只报"改了哪些文件"清单，平台粘贴/建接口由用户处理。

## 1. 返回包裹（前后端都要兼容）

平台网关包裹一层：`{ code: 1, msg: "success", data: { code: 200, message: "...", data: {...} } }`。脚本内 return 的是**内层业务对象** `{ code, message/msg, data }`。前端成功判定：`res.data.code === 200 || res.data.code === 1`；错误信息取 `res.data.msg || res.data.message`。

## 2. 入参解析（固定写法，已验证）

```javascript
var data = null;
try { data = JSON.parse(body); } catch (e) { data = body; }
if (data == null || data instanceof String) { data = (param != null) ? param : {}; }
// 兼容 Model 包裹
var payload = data;
if (data.Model != null) {
    var inner = data.Model;
    if (inner instanceof String) { try { inner = JSON.parse(inner); } catch (e2) { inner = {}; } }
    if (inner != null) { payload = inner; }
}
var fId = payload.f_id != null ? payload.f_id : data.f_id;
```

**坑（必须背）**：
- magic-script **不支持 `typeof`**（报「期待 ')'」）→ 空 body 兜底固定写 `(param != null) ? param : {}`。
- **不支持 `String(...)` 函数**（报「找不到函数String(String)」）→ 字符串转换一律 `('' + value)`，大写 `('' + x).toUpperCase()`。
- `split()` 是**正则语义**：`split('|')` 会按每字符拆；拼键值不要用 `|`，用对象 map 归组；确需分隔要转义 `split('\\|')`。
- **`db.table().update()` 会跳过 null 字段**（传 null 等于不更新）→ 清 NULL 用原生 `db.update("UPDATE ... SET x = #{x}", {x: null})`。
- 可选外键用 `CAST(#{v} AS bigint)` 时：magic-script 绑定 null 会变空串 `''`，报「无效的 bigint 输入语法」→ 必须 `v != null && ('' + v).trim() != ''` 再查。

## 3. 常用 magic-script API（已在本项目使用）

| 用途 | 写法 |
|---|---|
| 单行查询 | `db.selectOne('SELECT * FROM t WHERE f_id = #{fid} AND f_deleted = 0')` |
| 分页 | `var pageData = db.page(""" ... """, limit, offset)`（返回 `{ list, total }`） |
| 更新 | `db.table('lims_xxx').primary('f_id').update(saveData)` |
| 插入 | `db.table('lims_xxx').insert(saveData)` |
| 事务 | `var tx = db.transaction(); ... tx.commit(); tx.rollback();` |
| 原生更新（新列不在元数据缓存） | `db.update("""UPDATE ...""")` |
| 时间 | `now()` |
| 雪花主键 | `import cn.hutool.core.util.IdUtil; IdUtil.getSnowflakeNextIdStr()`（字符串版，优先） |
| 登录人 | `import 'cn.dev33.satoken.stp.StpUtil'; StpUtil.getLoginId()` |
| 日志 | `import log; log.info('...{}', body);` |

## 4. 状态流转脚本模板

统一结构（照抄 `样板示例/后端样板/状态更改(submit).ms` 与 `LIMS/后端/员工/审核.ms`）：

1. 解析入参 + `f_id` 归一（数组/逗号串/多字段兜底）。
2. 状态映射：`B` 提交 from `A/D`；`A` 撤销 from `B`；`C` 审核 from `B`；`D` 反审核 from `C`；`Z` 作废 from `A/D`（仅后端）。已是目标状态跳过。
3. 逐条校验流转合法：
   - **WMS 样板语义：任一不合法 → 整体拒绝**并返回明细（`code: 400`）。
   - **LIMS 员工语义（2026-11-28）：先执行能执行的并落库提交，执行不了的作为异常提示（code 201 + 原因明细）**——写 LIMS 接口时按后者。
4. 更新：审核写 `f_reviewer/f_reviewtime`；撤销/反审核清空审核信息；都写 `f_updateuser/f_updatetime`；`f_status` 用 `CAST(#{f_status} AS character(1))`。
5. 返回 `{ code: 200, msg: '状态更新成功！共更新 N 条...', data: { updatedCount, alreadyTargetCount, skippedCount, validIds } }`。

动作入参形态（委托样品/收样单 `workflow`）：`{ f_ids, action }`，`action = submit|withdraw|audit|unaudit|cancel`，只改 `f_audit_status`。

## 5. 保存接口模板

- 新增：雪花主键、默认 `f_status='A'`、补 `f_createuser/f_createtime/f_updateuser/f_updatetime/f_deleted=0`；默认 `f_source='L'`（本地新增的基础资料）。
- 编辑：先查存在（`f_deleted=0`），B/C/Z 禁编辑；字段白名单逐字段"传了才写"；**不覆盖** `f_source/f_erp_*/f_sync_time/f_local_disabled`；不写 `f_status`（ERP 四类由同步维护）。
- 主子表（事务）：主表 insert/update + 明细「更新已有行 + 新增新行 + 物理删除被移除行」（已下推行不允许删，见 `样板示例/保存(save).ms`）。
- 纠错能力：`db.selectOne` 用 `#{fId}` 绑定防注入；明细批量查询物料/等基础资料建 Map 缓存，逐行取用。

## 6. 删除接口模板

- 软删 `f_deleted=1`；物理删除仅用于主子表被移除明细行。
- 先做下游引用检查（命中即拒绝，提示"当前数据已被下游单据/任务/报告引用，不能删除（记录：编码）"），再校验状态 A/D（基础资料不看来源、不看是否启用）。
- 批量语义与状态流转一致（先执行后抛异常或整体拒绝按 LIMS/样板决定）。

## 7. ERP 同步脚本要点

- 金蝶 K3Cloud，匹配键 `FCUSTID / FSTAFFID / FMATERIALID / FSUPPLIERID`（内码优先、编码兜底）。
- 分别取 `FForbidStatus` 与 `FDocumentStatus` 联合映射（见 business-rules.md §2），任一缺失按"未审核 B"（fail-closed），**不允许默认可用**。
- 员工查询按任职/岗位展开多行 → **必须按内码去重**。
- 只写业务字段 + `f_source='E'/f_erp_id/f_erp_status/f_erp_forbid/f_sync_time/f_status`；**永不写 `f_local_disabled`**；本地档案整行跳过；编码冲突跳过并出 conflicts；无删除分支；匹配覆盖软删行、命中软删行恢复。
- 支持预览（`dryRun` / `updateExisting=false`）与正式同步，返回统计 + 冲突清单。

## 8. SQL / 数据库

- 库 `zuoirzero`；表 `lims_` 前缀；列 `f_` 前缀；软删 `f_deleted`。
- DDL 可重复执行：`ADD COLUMN IF NOT EXISTS`、`CREATE INDEX IF NOT EXISTS`、`COMMENT ON COLUMN`；**COMMENT 只写短中文名**（平台建模把 COMMENT 原样当字段名）。
- 一次性回填用 `DO $$ BEGIN IF NOT EXISTS (...) THEN ... END IF; END $$;`。
- 已有脚本（A1/A2/A3、P0、F1、F5、样品自建标记、编号规范等）**均已执行且验证幂等，不要重复执行**。
- 连接：psql `D:\Program Files\PostgreSQL\15\bin\psql.exe`，PGPASSFILE 方式，`PGCLIENTENCODING=UTF8 -f` 执行中文 SQL；命令行不内联明文密码。详见 `LIMS` 库内 `数据库/config.txt` 与 `.qoder` 旧 skill 的 database-deploy.md（凭据只从文件读取）。

## 9. 接口清单速查（按分组前缀）

| 分组 path | 前缀 | 接口 |
|---|---|---|
| customer | `/Zuoir/LIMS/customer` | save/list/detail/delete/updateStatus/syncKingdee |
| employee | `/Zuoir/LIMS/employee` | save/list/detail/delete/updateStatus/audit/syncKingdee + userList/userInfo/userMatch/autoBindByPhone |
| samplebase | `/Zuoir/LIMS/samplebase` | 样品档案 save/list/detail/delete/syncErpMaterial/updateStatus |
| supplier | `/Zuoir/LIMS/supplier` | 同上 |
| testcategory | `/Zuoir/LIMS/testcategory` | 检测类别 save/list/detail/delete/updateStatus |
| testitem | `/Zuoir/LIMS/testitem` | 检验项目 CRUD |
| testbasis / laboratory / testercapability / equipment | 同规则 | 检测依据 / 实验室 / 检测员能力 / 设备（设备仅分组） |
| contract | `/Zuoir/LIMS/contract` | 合同 |
| warehouse | `/Zuoir/LIMS/warehouse` | save/list/detail/delete/audit |
| entrust | `/Zuoir/LIMS/entrust` | 委托 save/list/detail/delete/audit/defaultUser |
| sample | `/Zuoir/LIMS/sample` | 委托样品 save/list/detail/delete/audit/workflow/labelData/applyItems |
| sample_receipt | `/Zuoir/LIMS/sample_receipt` | 收样单 save/list/detail/delete/workflow/confirm |
| sample_detail | `/Zuoir/LIMS/sample_detail` | 样品明细 save/list/detail/delete/save_executor |
| workguide | `/Zuoir/LIMS/workguide` | 作业指导书 list/detail/save/delete/upload/download/categories/item* |

页面查询主数据一律走平台通用查询 `POST /Zuoir/AdvancedFilter/ExecuteBillQuery`，不用自写 list。

## 10. 已验证的坑位清单

| 坑 | 表现 | 正确做法 |
|---|---|---|
| `var ret =nul;l;` | 删除接口 500 | 改为 `var ret = 0;`（员工/检验类别/检验项目/合同删除都出现过） |
| 雪花 ID 精度 | 前端 `Number()` 后主键失真 | 全程字符串，不转数字 |
| 返回双层包裹 | 成功/失败误判 | 外层 `code===1/200` 且内层 `data.code===200` |
| 保存传空 `f_status` | 非空约束报错 | 仅显式传入有效值才写；新增默认 `A` |
| 缺列直接查询 | 同步/状态接口 500 | 先查 `information_schema.columns`，缺列返回 201 指引 |
| 日期数组 | `[2026,7,15]` 直接 new Date 差一月 | 月份 `m-1`；分钟占位符 `MI` 不是 `mm` |
| 列表 `@search` 不重置页码 | 查询结果空白 | 每次搜索 `page = 1` |
| 可选外键 CAST bigint | 空串报「无效的 bigint 输入语法」 | 先 `('' + v).trim() != ''` 再查 |
| split('|') 乱码 | 提示出现「员工 2（1）」 | 不用 `|` 拼键，用对象 map 归组 |