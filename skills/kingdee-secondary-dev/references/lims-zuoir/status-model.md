# 状态体系

两条正交的轴，不要混用：

1. **数据状态**：业务单据/指导书 `f_status` A/B/C/D/Z；基础资料按来源区分（ERP 推导 C/B/D 或本地 A）。
2. **使用状态**：ERP 主数据用 `f_local_disabled`（boolean）；本地维护类（检测类别）直接用 `f_status` A/D。

## 1. 基础资料（ERP 同步类）

适用：客户 `lims_customer`、员工 `lims_employee`、物料/样品 `lims_sample`、供应商 `lims_supplier`。

| 字段 | 含义 | 谁写 |
|---|---|---|
| `f_status` | ERP 推导状态 C/B/D | 同步脚本 |
| `f_status_erp` | `f_status` 的 ERP 原值（查询时回填） | 查询接口 |
| `f_local_disabled` | 本地手工停用 | 本地 `updateStatus` |
| `f_source` | E=ERP 同步 / L=本地自建 | 同步脚本写 E，新增落列默认 L |
| `f_available` | 最终可用性 | 查询接口计算 |

最终可用性：

```
可用 = (f_local_disabled = false)
       AND ( f_source = 'L' ? f_status IN ('A','C') : f_status = 'C' )
```

查询接口返回时，有效状态 = `f_local_disabled ? 'D' : f_status`（沿用原字段名，前端无需改逻辑）。

ERP 联合映射：

| FForbidStatus | FDocumentStatus | f_status | 可用 |
|---|---|---|---|
| B 禁用 | 任意 | D 停用 | 否 |
| A 正常 | C 已审核 | C 已审核 | 是（且本地未停用） |
| A 正常 | A/B/D/Z | B 待审 | 否 |
| 字段缺失 | 同左 | B 待审（fail-closed） | 否，并输出告警清单 |

编辑页锁定（`isMasterLocked`）：本地停用 → 只读；ERP 已审核可用（`f_source='E'` 且 `f_status='C'`）→ 只读；本地新建未停用 → 可编辑。

删除：仅 `f_source='L'` 且 `f_status IN ('A','D')`；ERP 来源拒绝并提示「ERP 同步档案不可删除，可停用」。

## 2. 本地维护类（检测类别）

- 无 ERP、无 `f_local_disabled`；`f_status` 本身就是启用状态（A=启用 / D=禁用）。
- 编辑页状态只读，启停用走列表 `updateStatus`，直接写 `f_status`。
- 选择器统一 `onlyEnabled: true`；维护列表不过滤。

## 3. 业务单据（委托单 / 委托样品 / 收样单 / 指导书）

流转（03 册口径）：

| 动作 | from | to | 说明 |
|---|---|---|---|
| 提交 submit | A 新建 / D 已驳回 | B 已提交 | |
| 撤销 withdraw | B | A | |
| 审核 audit | B | C 已审核 | |
| 反审核 unaudit | C | D 已驳回 | 委托单由旧 `C→B` 改为 `C→D` |
| 作废 cancel | A / D | Z 已作废 | 仅后端可调，前端无入口 |

按钮矩阵：

| 状态 | 保存 | 删除 | 提交 | 撤销 | 审核 | 反审核 | 字段 |
|---|---|---|---|---|---|---|---|
| A 新建 | ✔ | ✔ | ✔ | ✗ | ✗ | ✗ | 可编辑 |
| B 已提交 | ✗ | ✗ | ✗ | ✔ | ✔ | ✗ | 锁定 |
| C 已审核 | ✗ | ✗ | ✗ | ✗ | ✗ | ✔ | 锁定 |
| D 已驳回 | ✔ | ✔ | ✔ | ✗ | ✗ | ✗ | 可编辑 |
| Z 已作废 | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ | 锁定 |

- `isDocLocked = status in ('B','C')`。
- 删除：下游引用优先（有下游单据/任务/报告即禁止），无引用再看 A/D。ERP 来源主数据禁止物理删除。
- 主键保存时生成并锁定；审核/反审核只改状态与冻结名称快照，子表按行 ID 差集同步。

## 4. 委托样品 / 收样单的双状态

两张表各有收样进度字段，**不能拿来做审核流转**：

| 表 | 收样进度字段 | 审核状态字段 |
|---|---|---|
| `lims_entrust_sample` | `f_receiptstatus`（待收样/部分收样/完成收样） | `f_audit_status`（A/B/C/D/Z） |
| `lims_sample_receipt` | `f_status`（部分收样/完成收样） | `f_audit_status`（A/B/C/D/Z） |

- `f_audit_status` 由 `A2_业务单据审核状态.sql` 新增，默认 A；存量回填：完成收样=C，其余=A（仅首次建列）。
- `workflow` 接口只操作 `f_audit_status`，不碰收样进度。
- 确认收样前置：必须 `f_audit_status='C'`，且进度为待收样/部分收样。
- 页面：状态条读 `f_audit_status`；收样进度单独只读展示；A/D 可编辑、B/C 只读；保存 payload 不含状态字段。

## 5. 文案与颜色

枚举以 `LIMS\前端\公共\limsStatus.母版.js` 为准：

| 模块 | 取值 → 文案 |
|---|---|
| masterErp | 本地停用优先；C 已审核可用；B 待审；D ERP 停用；A 启用；空 未同步 |
| masterLocal | A 启用；D 禁用 |
| entrust | A 新建；B 已提交；C 已审核；D 已驳回；Z 已作废 |
| receipt | 待收样 / 部分收样 / 完成收样 |

D 文案必须显式区分，禁止"停用/禁用"混用漂移。

例外：员工列表按二期决定保留原有文案 A 启用 / B 停用 / C 已审核 / D 禁用，不再套主数据统一文案；改前先确认是否回退。

## 6. 统一错误文案

`当前状态为 X(中文)，仅 Y(中文)/Z(中文) 状态可执行「动作」操作（记录：单号）`

后端整批预检，任一不合法整批中止；前端提示与后端保持一致。
