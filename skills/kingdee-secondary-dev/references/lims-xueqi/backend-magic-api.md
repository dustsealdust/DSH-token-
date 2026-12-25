# 后端规范（magic-api `.ms`）

## 0. 统一按「样板示例」规范（2026-11-28 用户要求）

权威样板目录：`D:\OneDrive\Desktop\雪琪\样板示例\后端样板\`（保存(save).ms、删除(delete).ms、状态更改(submit).ms、详情(datail).ms）；前端样板 `样板示例\前端样板\`（采购订单列表/编辑.vue）。

**新代码一律纯脚本体**（无 JSON 元数据头，整文件 Ctrl+A 全贴脚本区）：
- 返回统一 `{ code, msg, data }`；业务失败用 `code: 400/404/500/201`，`msg` 给人看，不抛堆栈。
- `StpUtil.getLoginId()` 空 → 先返 `{ code: 401, msg: '未登录或会话已过期' }`；用户 ID 用 `('' + currentUserId).asLong()`。
- 入参顶层字段（`f_id` 逗号串/数组、`f_status` 目标状态），不包 `Model`；`body` 用 `JSON.parse` 兼容字符串。
- ID 列表解析照样板：去引号/trim/去重；`WHERE f_id IN (#{validIds})`。
- 状态更新照样板「状态更改(submit).ms」：逐条校验流转合法 → 任何一条不合法整体拒绝并返回明细 → 已经是目标状态跳过 → 审核写审核人/时间、转出清空；`f_status` 用 `CAST(#{f_status} AS character(1))`。
- 旧 JSON 头 `.ms` 是历史格式，只贴分隔线以下；改动时统一改为纯脚本体。

## 1. 文件结构（历史格式，供阅读）

旧的 `.ms` 是两段：**JSON 元数据 + 分隔行 + 脚本体**。分隔行固定 32 个等号：

```
{
  "properties" : { },
  "id" : "...",
  "groupId" : "<分组 group.json 的 id>",
  "name" : "审核",
  "path" : "audit",
  "method" : "POST",
  "parameters" : [ ],
  "options" : [ ],
  "requestBody" : "",
  "responseBody" : "{...示例...}",
  "description" : null
}
================================
import log;
import 'cn.dev33.satoken.stp.StpUtil';
...脚本...
```

- `name` = 接口显示名；`path` = URL 末段；`groupId` 指向同目录 `group.json` 的 `id`。
- `group.json` 的 `path` 是分组前缀。URL 规则：`/Zuoir/LIMS/<group.path>/<api.path>`，例如 `仓库/group.json path=warehouse` + `审核.ms path=audit` → `POST /Zuoir/LIMS/warehouse/audit`。
- 新建接口 = 平台 magic-api 里新建分组（贴 group.json 的 name/path）→ 新建接口（填 path/method）→ 粘脚本体。
- 历史坑：部分接口 `path` 写成了 `/delete`（带斜杠），URL 会变 `/delete`，已修正为 `delete`；新接口 path 不要带前导斜杠。
- 有的文件只有脚本体（如`员工/编辑.ms`、`员工/同步员工信息.ms`），那是"整文件贴进脚本区"的形态，粘贴时 Ctrl+A 全贴；带 JSON 头的 `.ms` 只贴 `====` 分隔线以下。
- **同一接口只改原 `.ms` 文件**；只有新增接口才新增 `.ms`；不再生成 `_待贴脚本.txt` 等副本（2026-11-28 用户要求；历史副本归档 `_废弃/` 或删除）。
- **不改平台接口名/显示名**（2026-11-28）：名称沿用现状，避免 URL/菜单/权限混乱；新建接口名称由用户定。
- 交付时只报"改了哪些文件"清单，平台粘贴/建接口由用户处理。

## 2. 返回包裹（前后端都要兼容）

平台网关包裹一层：`{ code: 1, msg: "success", data: { code: 200, message: "...", data: {...} } }`。

脚本内 return 的是**内层业务对象**：
```javascript
return { code: 200, message: '提交成功，共处理 1 条记录', data: { count: 1, f_ids: ['...'] } };
```
- 业务失败用 `code: 201`（不是抛异常），`message` 直接给人看。
- 前端成功判定：`res.data.code === 200 || res.data.code === 1`；错误信息取 `res.data.msg || res.data.message`。
- 详情类接口兼容外层/内层两种结构（参考 `委托信息编辑.vue` 的 `safeResolveDetail`）。

## 3. 入参解析（固定写法，已验证）

平台可能把参数包成 JSON 字符串、`Model` 包裹或 query/form，三种都要兼容：

```javascript
var data = {};
if (body != null) {
    if (body instanceof String) { try { data = JSON.parse(body); } catch (e) { data = {}; } }
    else { data = body; }
}
var payload = data;
if (data.Model != null) {
    var inner = data.Model;
    if (inner instanceof String) { try { inner = JSON.parse(inner); } catch (e) { inner = {}; } }
    if (inner != null) { payload = inner; }
}
var fIds = payload.f_ids;
if (fIds == null) { fIds = data.f_ids; }
if (fIds == null && param != null) { fIds = param.f_ids; }
```

**坑（2026-11-28 踩过）**：magic-script 不支持 `typeof`（`typeof param === 'object'` 报「期待 ')'」）；空 body 兜底固定写 `(param != null) ? param : {}`，不要把 `typeof` 写进任何脚本。**也不支持 `String(...)` 函数**（报「找不到函数String(String)」）——字符串转换一律用 `('' + value)`，大写用 `('' + x).toUpperCase()`。**`split()` 是正则语义**：`split('|')` 会按每个字符拆（'|' 是正则"或"），拼接键值不要用 `|` 分隔；如确需正则特殊字符分隔要转义 `split('\\|')`，否则会出现"员工 2（1）"这类乱码提示。**`db.table().update()` 会跳过 null 字段**（传 null 等于不更新）——要把字段清成 NULL 时必须用原生 `db.update("UPDATE ... SET x = #{x} ...", {x: null})`。

`f_ids` 兼容数组 / JSON 字符串 / 逗号串；只传 `f_id` 按单条；统一转字符串去重（雪花 ID 防精度丢失）。参考 `后端/仓库/审核.ms`。

## 4. 常用 magic-script API（在本项目脚本中已使用）

| 用途 | 写法 |
|---|---|
| 单行查询 | `db.selectOne('SELECT * FROM t WHERE f_id = #{fid} AND f_deleted = 0')` |
| 分页 | `var pageData = db.page(""" select ... """, limit, offset)`（见 `仓库/分页查询.ms`、`供应商/分页查询.ms`） |
| 更新 | `db.table('lims_warehouse').primary('f_id').update(saveData)` |
| 插入 | `db.table('lims_warehouse').insert(saveData)` |
| 事务 | `var tx = db.transaction(); ... tx.commit(); tx.rollback();` |
| 原生更新（新列不在元数据缓存时） | `db.update("""UPDATE ...""")` |
| 时间 | `now()` |
| 雪花主键 | `import cn.hutool.core.util.IdUtil; IdUtil.getSnowflakeNextIdStr()`（字符串版，优先） |
| 登录人 | `import 'cn.dev33.satoken.stp.StpUtil'; StpUtil.getLoginId()` |
| 日志 | `import log; log.info('...{}', body);` |

## 5. 状态流转脚本模板（两种形态，按模块现状选）

**A. 目标状态入参 `{ f_ids, f_status }`**（仓库 `audit`、委托单 `审核.ms`）：

1. 解析入参 + `f_ids` 归一。
2. 目标状态映射：`B` 提交 from `A/D`；`A` 撤销 from `B`；`C` 审核 from `B`；`D` 反审核 from `C`；`Z` 作废 from `A/D`（仅后端）。
3. **第一轮整批预检**（事务内，不改数据）：逐条查 `f_deleted=0`，空状态按 `A`；任一不合法 → `tx.rollback()` + 统一文案：
   `当前状态为 B(已提交)，仅 A(新建)/D(已驳回) 状态可执行「提交」操作（记录：单号）`
4. **第二轮更新**：审核写 `f_reviewer/f_reviewtime`；撤销/反审核清空审核信息；都写 `f_updateuser/f_updatetime`。提交只改状态。`tx.commit()`，返回 `成功 count 条`。

**B. 动作入参 `{ f_ids, action }`**（委托样品 `流转.ms`、收样单 `流转.ms`）：`action = submit|withdraw|audit|unaudit|cancel`，动作表同上，只改 `f_audit_status`，不碰收样进度与业务字段。

注意：
- 新加列可能不在表元数据缓存里，用原生 `db.update("""UPDATE ...""")` 而不是 ORM 更新。
- 列不存在时先查 `information_schema.columns`，缺列返回 201 可执行提示（"请先执行 xx.sql"），不要报 500。

## 6. 常用接口写法

**列表（自定义）**：`分页查询.ms` 支持 `page/pageSize`（或 `size` 别名）、`keyword`、`onlyEnabled/onlyAvailable`，返回 `{ list, total }`；四类主数据（客户/员工/样品/供应商）列表与详情额外返回 `f_status_erp / f_local_disabled / f_available / f_source_text`（已核对：客户、员工、供应商、样品均有实现）。
**保存**：字段白名单逐字段判断"传了才写"；新增生成雪花主键、默认 `f_status='A'`、补 `f_createuser/f_createtime/f_createorgid/f_deleted=0`；未传字段保留原值（金额等）。保存不写 `f_source/f_erp_*/f_sync_time`，也不回写状态（ERP 四类）。
**删除**：软删 `f_deleted=1`；先做下游引用检查（命中即拒绝，提示"当前数据已被下游单据/任务/报告引用，不能删除（记录：编码）"），再校验状态 A/D；ERP 来源（`f_source='E'`）禁止删除，提示改用停用。

**ERP 同步（客户/员工/物料/供应商）**：
- 金蝶 K3Cloud 接口，匹配键 `FCUSTID / FSTAFFID / FMATERIALID / FSUPPLIERID`（内码优先、编码兜底）。
- 必须分别取 `FForbidStatus` 与 `FDocumentStatus` 做联合映射（见 business-rules.md），任一缺失按"未审核 B"（fail-closed），**不允许默认可用**。
- 只写业务字段 + `f_source='E'/f_erp_id/f_erp_status/f_erp_forbid/f_sync_time/f_status`；**永不写 `f_local_disabled`**；本地档案（`f_source='L'`）整行跳过；编码冲突跳过并返回 conflicts 清单；无删除分支；ERP 已引用记录只降 D 不删除。
- 支持预览（不写库，`updateExisting=false` / `dryRun`）与正式同步两种模式，返回统计 + 冲突清单。
- 遗留风险：`后端/ERP物料/ERP物料同步接口.ms` 是旧副本，仍用旧状态逻辑且不识别 `f_local_disabled`；平台若仍注册应停用或按 A1 口径重写。

## 7. SQL / 数据库

见 `references/database-deploy.md`：连接方式、脚本头模板、幂等与核对流程。

- PostgreSQL，库 `zuoirzero`。表名 `lims_` 前缀；列 `f_` 前缀；软删 `f_deleted`。
- DDL 可重复执行：`ADD COLUMN IF NOT EXISTS`、`CREATE INDEX IF NOT EXISTS`、`COMMENT ON COLUMN`；存量回填只在首次建列时做。
- 已有脚本（A1/A2/A3、P0、F1、F5、样品自建标记、编号规范等）**均已执行且验证幂等，不要重复执行**。

## 8. 接口清单速查（按分组前缀）

| 分组 path | 前缀 | 说明 |
|---|---|---|
| customer | `/Zuoir/LIMS/customer` | 客户 save/list/detail/delete/updateStatus/syncKingdee |
| employee | `/Zuoir/LIMS/employee` | 员工 save/list/detail/delete/updateStatus/audit/syncKingdee + userList/userInfo/userMatch/autoBindByPhone（审核=提交撤销审核反审核） |
| samplebase | `/Zuoir/LIMS/samplebase` | 样品档案 save/list/detail/delete/syncErpMaterial/updateStatus |
| supplier | `/Zuoir/LIMS/supplier` | 供应商 同上 |
| testcategory | `/Zuoir/LIMS/testcategory` | 检测类别 save/list/detail/delete/updateStatus |
| testitem | `/Zuoir/LIMS/testitem` | 检验项目 CRUD |
| testbasis / laboratory / testercapability / equipment | 同规则 | 检测依据 / 实验室 / 检测员能力 / 设备（设备仅分组） |
| contract | `/Zuoir/LIMS/contract` | 合同 |
| warehouse | `/Zuoir/LIMS/warehouse` | 仓库 save/list/detail/delete/audit |
| entrust | `/Zuoir/LIMS/entrust` | 委托 save/list/detail/delete/audit/defaultUser |
| sample | `/Zuoir/LIMS/sample` | 委托样品 save/list/detail/delete/audit/workflow/labelData/applyItems |
| sample_receipt | `/Zuoir/LIMS/sample_receipt` | 收样单 save/list/detail/delete/workflow/confirm |
| sample_detail | `/Zuoir/LIMS/sample_detail` | 样品明细 save/list/detail/delete/save_executor |
| workguide | `/Zuoir/LIMS/workguide` | 作业指导书 list/detail/save/delete/upload/download/categories/item* |

页面查询主数据一律走平台通用查询 `POST /Zuoir/AdvancedFilter/ExecuteBillQuery`，不用自写 list。

## 9. 已沉淀的坑（核对过代码/文档）

| 坑 | 表现 | 正确做法 |
|---|---|---|
| `var ret =nul;l;` | 删除接口 500 | 改为 `var ret = 0;`；员工、检验类别、检验项目、合同删除都出现过 |
| 雪花 ID 精度 | 前端 `Number()` 后主键失真 | 全程字符串，不转数字 |
| 返回双层包裹 | 成功/失败误判 | 外层 `code===1/200` 且内层 `data.code===200` |
| 保存传空 `f_status` | 未传时被置空触发非空约束 | 后端仅显式传入有效值才写；新增默认 `A` |
| 缺列直接查询 | 同步/状态接口 500 | 先查 `information_schema.columns`，缺列返回 201 指引 |
| 日期数组 | `[2026,7,15]` 直接 `new Date` 差一月 | 月份 `m-1`；分钟占位符是 `MI` 不是 `mm` |
| 列表 `@search` 不重置页码 | 查询结果空白 | 每次搜索 `page = 1` |
| 可选外键 `CAST(#{v} AS bigint)` | 员工未绑定用户时 `f_userid` 为 NULL，但 magic-script 绑定到 `#{}` 会变成空串 `''`，报「无效的 bigint 输入语法: ""」；只判 `!= null` 无效 | 必须 `v != null && ('' + v).trim() != ''` 再查；实测 `lims_employee.f_userid` 771 条 NULL、仅 1 条有效 |

## 10. 部署（用户手工贴平台）

- 后端：magic-api 对应分组 → 同名接口整段覆盖或新建（标注"新增/覆盖"）。
- 数据库：助手用 `数据库/config.txt` 执行（先说明，执行后核对），详见 database-deploy.md。
- 前端：平台页面编辑器整页替换；新建页需在页面管理建页、配菜单、回填路由常量。
- 交付清单必须包含：粘贴顺序、接口分组/path、页面 route/pageKey、SQL 执行项、菜单/权限、需要撤销或停用的旧接口（如 `ERP物料/ERP物料同步接口.ms` 旧副本、`员工/_废弃/同步员工信息_现状.ms`）。
