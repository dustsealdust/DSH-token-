# magic-api 后端脚本约定

目录：`LIMS\后端\<功能>\`。每个功能夹一个分组，脚本文件为 `.ms`。

## 1. 文件结构

`.ms` = 元数据 JSON + 一行 `================================` + magic-script 脚本体：

```json
{
  "id": "<32位十六进制>",
  "groupId": "<所属分组 group.json 的 id>",
  "name": "修改状态",
  "path": "updateStatus",
  "method": "POST",
  "description": "客户批量启用/禁用（只写 f_local_disabled）",
  "parameters": [], "options": [], "headers": [], "paths": [],
  "requestBodyDefinition": null, "responseBodyDefinition": null
}
================================
// 脚本体
```

## 2. 分组与路由

`group.json` 关键字段：`name`（中文分组名）、`type: "api"`、`parentId`（上级分组 id）、`path`（路由前缀）。

最终路由 = `/Zuoir/LIMS/{group.path}/{script.path}`，例如 `customer` + `updateStatus` → `/Zuoir/LIMS/customer/updateStatus`。

现有前缀：supplier / contract / employee / entrust / sample / samplebase / sample_detail / sample_receipt / testitem / testcategory / workguide / customer / laboratory / testbasis / testercapability / equipment / warehouse。

新建分组必须先贴 `group.json`，否则脚本无处可放。整包导入见 `后端\_导入母包\README.md`。

## 3. 入参解析（固定写法）

平台可能把参数包成 JSON 字符串、`Model` 包裹、query/form，三种都要兼容：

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
var f_ids = payload.f_ids;
if (f_ids == null) { f_ids = data.f_ids; }
if (f_ids == null && param != null) { f_ids = param.f_ids; }
```

`f_ids` 需兼容数组 / JSON 字符串 / 逗号分隔字符串，并统一转字符串（雪花 ID 防精度丢失）：

```javascript
if (f_ids instanceof String) {
    var s = ('' + f_ids).trim();
    if (s.startsWith('[')) { var p = null; try { p = JSON.parse(s); } catch (e) { p = null; } f_ids = (p == null) ? [] : p; }
    else { f_ids = s.split(','); }
}
```

## 4. 返回约定

```javascript
// 成功
return { code: 200, message: '保存成功', data: { f_id: f_id } };
// 业务拒绝（参数缺失、状态不允许、缺列）
return { code: 201, message: '当前状态为 B(已提交)，仅 A/D 状态可执行「提交」操作（记录：WT001）' };
```

平台外层还会套一层 `{ code: 1, msg, data: { code, message, data } }`，前端成功判定要兼容外层 `code === 1` / `200` 与内层 `data.code === 200`。

## 5. 常用 API

| 用途 | 写法 |
|---|---|
| 单行查询 | `db.selectOne('SELECT * FROM t WHERE f_id = #{fid} AND f_deleted = 0')` |
| 分页 | `db.page(""" select * from t where f_deleted=0 ?{f_code, and f_code like concat('%',#{f_code},'%')} order by f_updatetime desc """, limit, offset)` |
| 保存 | `db.table('t').primary('f_id').save(obj)` |
| 更新 | `db.table('t').primary('f_id').update(obj)` |
| 事务 | `var tx = db.transaction(); ... tx.commit(); tx.rollback();` |
| 时间 | `now()` |
| 雪花主键 | `import cn.hutool.core.util.IdUtil; IdUtil.getSnowflakeNextIdStr()` |
| 登录人 | `import 'cn.dev33.satoken.stp.StpUtil'; StpUtil.getLoginId()` |
| 日志 | `import log; log.info('...{}', body);` |

## 6. 保存接口

- 白名单显式列出业务字段，禁止 `...data` 平铺。
- 只读字段一律不写：`f_source / f_erp_id / f_erp_status / f_erp_forbid / f_sync_time / f_local_disabled / f_available / f_status_erp`。
- 新增记录：显式生成 `f_id`，默认 `f_status='A'`，`f_source` 交给列默认值 `'L'`，补 `f_createuser/f_createtime/f_updateuser/f_updatetime/f_createorgid/f_deleted=0`。
- 可选字段（本期金额类）"传了才写"：`if (data.f_unitprice != null) { saveData.f_unitprice = data.f_unitprice; }`，未传保留历史值。
- 保存成功回传 `f_id`。

## 7. 缺列降级

DDL 未执行时不要直接 500，先探测列是否存在并返回明确指令：

```javascript
var hasCol = db.selectOne("SELECT 1 FROM information_schema.columns WHERE table_schema='public' AND table_name='lims_customer' AND column_name='f_local_disabled'") != null;
if (hasCol == false) {
    return { code: 201, message: '表 lims_customer 缺少 f_local_disabled 列，请先执行 数据库/公共/A1_ERP同步状态与来源列.sql' };
}
```

## 8. 状态流转接口（workflow）

参考 `后端\委托样品\流转.ms`、`后端\收样单\流转.ms`：

- 入参 `{ f_ids: [...], action: 'submit|withdraw|audit|unaudit|cancel' }`。
- 动作表：submit A/D→B、withdraw B→A、audit B→C、unaudit C→D、cancel A/D→Z（Z 仅后端可调，前端无入口）。
- **两阶段**：第一轮整批预检（不写库），任一行不合法立即回滚并返回统一文案；第二轮在同一事务内逐行写。
- 只改 `f_audit_status`（业务单据）或 `f_status`（委托单）+ `f_updateuser/f_updatetime`，不碰收样进度、业务字段。
- 文案模板：`当前状态为 X(中文)，仅 Y(中文)/Z(中文) 状态可执行「动作」操作（记录：单号）`。

## 9. 幂等

- 收样保存生成 `lims_sample_detail` / `lims_sample_testitem` 必须幂等，重复保存不重建（G1）。
- 审核生成/同步子表按业务键（如 `f_sampleid`）差量处理，保留行 ID 与下游引用。
