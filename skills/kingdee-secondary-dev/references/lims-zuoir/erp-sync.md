# 金蝶 ERP 同步口径

适用四个脚本，A1 批次范围之外不得扩大：

| 脚本 | 表 | ERP 内码 |
|---|---|---|
| `后端\客户信息\同步金蝶客户.ms` | `lims_customer` | FCUSTID |
| `后端\员工\同步员工信息.ms` | `lims_employee` | FSTAFFID |
| `后端\样品\同步ERP物料.ms` | `lims_sample` | FMATERIALID |
| `后端\供应商\同步供应商.ms` | `lims_supplier` | FSUPPLIERID |

## 1. 必读字段

金蝶标准取值：

- `FDocumentStatus`：A 创建 / B 审核中 / C 已审核 / D 重新审核 / Z 暂存。
- `FForbidStatus`：A 正常 / B 禁用。

**两个字段必须分别请求、分别解析**，不能"取第一个存在的字段"。

联合映射：

| FForbidStatus | FDocumentStatus | 本地 f_status | 可用 |
|---|---|---|---|
| B 禁用 | 任意 | D 停用 | 否 |
| A 正常 | C 已审核 | C 已审核 | 是（且本地未停用） |
| A 正常 | A/B/D/Z | B 待审 | 否 |
| 缺失（列不存在或行为空） | 同左 | B 待审 | 否，输出告警清单 |

任一字段缺失按未审核处理（fail-closed），不允许默认可用。

## 2. 四张表统一补列

| 列 | 类型 | 含义 |
|---|---|---|
| `f_source` | varchar(2) | E=ERP / L=本地；默认 L，首次执行 DDL 存量回填 E |
| `f_erp_id` | varchar(64) | ERP 内码，同步匹配键（字符串存，避免数值跨库绑定） |
| `f_erp_status` | varchar(8) | FDocumentStatus 原值 |
| `f_erp_forbid` | varchar(8) | FForbidStatus 原值 |
| `f_sync_time` | timestamp | 最近同步时间 |
| `f_local_disabled` | boolean | 本地停用，默认 false，同步不覆盖 |

`lims_supplier` 另补 `f_status`。物料已有 `f_doc_status / f_modify_date / f_group_code / f_erp_cls`，保留不改名。

DDL：`数据库\公共\A1_ERP同步状态与来源列.sql`（可重复执行，含存量回填与 COMMENT）。

## 3. 同步写入规则

- 匹配键：ERP 内码优先，编码兜底。
- `f_source='L'` 记录整行跳过，计入 conflicts，原因「本地档案不参与ERP覆盖」。
- 编码冲突（本地新建与 ERP 同编码）：跳过并输出冲突清单，不静默合并。
- 只写业务字段 + `f_source/f_erp_id/f_erp_status/f_erp_forbid/f_sync_time/f_status`。
- **绝不写** `f_local_disabled`；**绝不写**审核人/审核时间。
- 无删除分支。ERP 反审核落 B、禁用落 D；本地停用标记保持不变（停用优先）。
- 已被业务引用的记录，ERP 侧禁用/反审核只降级为 D，不删除。
- 物料脚本的 `updateExisting=false`：只补来源/内码，不改业务字段。
- 同步脚本支持 `testLogin / limit / dryRun`（客户、供应商）用于预演。

## 4. 本地停用入口

- `updateStatus`：只写 `f_local_disabled`，不改 `f_status`。
- 编辑/保存：不回写 `f_status`；新增默认 `f_status='A'`。
- 保存白名单显式排除 `f_source / f_erp_id / f_erp_status / f_erp_forbid / f_sync_time`。

## 5. 遗留风险

`后端\ERP物料\ERP物料同步接口.ms` 是物料同步旧副本，仍是旧状态逻辑且不识别 `f_local_disabled`。若平台仍注册该接口，应停用或按本口径同步修改；不在 A1 自动改动范围。

## 6. 自测要点

1. 本地员工新增 → 默认启用；本地禁用 → 列表「本地停用」，`f_status` 仍 A，`f_local_disabled=true`。
2. ERP 已审核员工 → C；本地禁用 → D；重复同步后仍 D。
3. 本地停用后 ERP 再审核/禁用/反审核，`f_local_disabled` 不变。
4. 本地新建与 ERP 同编码 → conflicts +1，记录不被改写。
5. 物料：ERP 已审核但本地停用 → 不可用。
6. 并发/存量回归：客户 876 / 员工 772 / 物料 104 / 供应商，核对冲突清单与可用性分布。
