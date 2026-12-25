# 样板示例 逐段注解（新单据改造对照）

> 权威目录：`D:\OneDrive\Desktop\雪琪\样板示例\`。后端样板以「采购订单」为主子单据；前端样板以「采购订单」列表/编辑页。**新单据直接复制对应样板，替换业务字段、表名、路由与接口。**

> ⚠️ **下推不是一律删**：本文件里「LIMS 无下推则跳过/删 `PushDownModal`/`savevalidate`/`push_down_record`」**只适用于独立主数据**。上下游单据（采购→入库→退库、耗材入库/出库、委托→收样→任务→报告等）**必须保留下推并配转换规则/反写/防无限下推**，详见 `business-rules.md §7`。

## 一、后端应抄哪段（样板 → 你的单据）

### 1. `保存(save).ms` —— 主子表新增/编辑
| 段 | 抄什么 | 改什么 |
|---|---|---|
| L1-17 头注释 | 接口名/地址/说明模板 | 改单据名与业务说明 |
| L19-37 登录校验 | `StpUtil.getLoginId()` 空 401 + `asLong()` | 无 |
| L39-45 参数解析 | `JSON.parse(body)` 兼容 | 无 |
| L50-81 主表字段解析 | 三元清洗可空长整型 | 换字段清单 |
| L86-114 基础校验 | 必填/枚举（状态 A/B/C/D/Z）校验 | 换必填字段与状态枚举 |
| L141-273 明细校验+组装 | 批量查物料 Map、逐行校验、金额默认、`entryRows.add` | 换明细字段 |
| L284-323 判断新增/编辑 | 编辑时取旧明细（`oldEntryById`/`oldEntryMap`） | 换表名 |
| L325-349 源单校验 | `savevalidate` 公共校验入口 | **仅采购下推场景**，LIMS 无下推则跳过 |
| L383-482 新增事务 | `tablemaxid` 主键 + insert 主表/子表（反写字段置 0） | 换表名/字段 |
| L488-674 编辑事务 | B/C 禁编辑、明细「更新已有 + 插入新 + 物理删被移除」 | 换表名/字段 |
| L676-751 反写/下推记录 | `push_down_record` | **仅采购下推场景**，LIMS 无则删 |
| L753-771 事务提交/回滚 | `tx.commit()/rollback()` + 返回结构 | 返回 `{ code, msg, data:{ f_id, f_bill_no } }` |

> LIMS 注意：主键用 `IdUtil.getSnowflakeNextIdStr()`（字符串）非 `tablemaxid`；新增基础资料默认 `f_status='A'`、`f_source='L'`；编辑**不覆盖**来源/ERP/状态字段。无下推的 LIMS 单据不需要 `savevalidate`、`push_down_record` 部分。

### 2. `删除(delete).ms` —— 批量删除
| 段 | 抄什么 | 改什么 |
|---|---|---|
| L35-76 ID 解析 | 兼容数组/逗号串、去引号 trim 去重 | 无 |
| L78-105 批量查询 | `f_id IN (#{validIds}) AND f_deleted=0` | 换表名 |
| L107-157 下游引用校验 | 查下游表 `f_source_bill_id` 拦截 | **LIMS 换业务引用表**（委托/收样/任务/报告） |
| L159-239 状态/存在校验 | 已审核/已关闭拦截、逐条原因 | 换状态口径（LIMS：A/D 可删，引用优先；2026-11-28 后基础资料不看来源） |
| L246-349 事务删除 | 先子后主物理删 + 下推记录 + 回写 | **LIMS 改软删 `f_deleted=1`**；无下推则删 6.2/6.5 |

> LIMS 差异：批量语义多为「先执行后抛异常」（code 201），不是整批拒绝；删除一律软删。

### 3. `详情(datail).ms` —— 详情
| 段 | 抄什么 | 改什么 |
|---|---|---|
| L49-393 下推加载分支 | `push_down_resultparam.targetdata` 解析 | **LIMS 无下推则删整个分支** |
| L399-443 主表查询 | 大 SQL LEFT JOIN 基础资料（供应商/组织/部门/员工/币别/结算方式）+ `f_deleted=0` | 换表与 join |
| L445-450 状态翻译 | `statusMap`/`closeMap` | 换状态枚举 |
| L452-479 子表查询 | LEFT JOIN 物料/单位/仓库/仓位 + `ORDER BY f_seq` | 换子表与 join |
| L481-535 汇总 | `f_total_*` 累加 + `f_remain_push_qty` | 去掉无字段 |

> LIMS 注意：详情必须回传所有**选择器回显的 `*_name/*_code`**；主数据模块额外返回 `f_status_erp/f_local_disabled/f_available/f_source_text`；编辑页状态条读这些字段展示，不二次推导。

### 4. `状态更改(submit).ms` —— 批量状态流转
| 段 | 抄什么 | 改什么 |
|---|---|---|
| L19-49 入参/常量 | `f_id` 归一、`f_status` 目标校验 | 无 |
| L51-72 状态枚举 | `STATUS_*` + `statusMap` + actionName | 换单据语义（A 新建/B 已提交/C 已审核/D 重新审核/Z 已作废） |
| L74-178 查询+下游校验 | `Instruction:` 下游引用拦截 | **LIMS 单据可保留/裁剪** |
| L180-310 逐条校验 | `isAllowed` 流转表 + 已是目标状态跳过 + 不合法记录明细 | **LIMS 员工版改为"先执行后抛异常"**（见 `LIMS/后端/员工/审核.ms`） |
| L330-417 批量更新 | 审核写 reviewer/reviewtime、转出清空 | 换表名/字段 |

> LIMS 标准版参照 `LIMS/后端/员工/审核.ms`（差异点：跳过式语义、反审核跳过禁用、`CAST(#{f_status} AS character(1))`）。

## 二、前端应抄哪段（样板 → 你的页面）

### `采购订单列表.vue` —— 事务单据列表页
| 段 | 抄什么 | 改什么 |
|---|---|---|
| L4-28 工具栏 | `buttonList` 数组 + `a-dropdown` + 分隔线 | 按钮集（过滤/刷新/新增/提交▼/审核▼/删除/[模块]/退出） |
| L33-34 过滤区 | `FilterManager` 三回调 | `PAGE_KEY` |
| L38-44 表格 | `BasicAgGridTable` 配置（rowSelection/manual-pagination/external-total） | 列定义、row-key、路由 |
| L220-245 `createTagRenderer` | 状态/类型标签渲染器 | 枚举映射 |
| L330-431 `columnDefs` | 列配置 + 状态列居中 + cellRenderer | 字段清单 |
| L549-570 `loadTableData` | `ExecuteBillQuery` + mergeDefaultFilter | 默认 `f_deleted=0` |
| L628-649 `STATUS_ACTION_MAP` | submit/unsubmit/audit/unaudit | 单据语义 |
| L715-754 删除 | 仅 A/D 状态前置 + Modal.confirm | **LIMS：单页判断 + 后端引用校验；批量语义按 LIMS** |
| L756-808 下推 | PushDownModal + commonPushDown_data | **LIMS 无下推删之** |
| L840-875 沙箱刷新 | `__sandbox_activated` + `route.query.refresh` | localStorage 标记名 |

> LIMS 差异：列表查询走 `ExecuteBillQuery`；行 key 单据用 `f_index`；主数据页不抄下推；删除/状态提示按"先执行后抛异常"的 201 语义处理（成功 X 条 + detail 明细）。

### `采购订单编辑.vue` —— 事务单据编辑页
| 段 | 抄什么 | 改什么 |
|---|---|---|
| L4-36 工具栏 | 返回/保存/提交▼/审核▼/删除/退出 + `readonly-btn`/`danger-btn` | 按钮集（LIMS 单据语义：撤销非反提交） |
| L41-51 状态条 | `.status-tag`+`.status-dot`+锁定提示 | 状态枚举 + 收样进度列（如适用） |
| L53-215 表单栅格 | `a-row/a-col` 3 列 + 整行字段 `ROW_LABEL_WIDTH` | 字段清单 |
| L223-235 明细表 | `BasicAgGridTable mode="editable"` + `agColumns` | 明细字段 |
| L306-317 `getField`/`getSelectLabel` | 表前缀兼容 + 回显 label | 无 |
| L358-375 批号开关工具 | `isEnabledFlag`/`resolveEnabled` | 可选 |
| L403-466 状态机枚举 | `STATUS_OPTIONS`/`STATUS_ACTION_MAP`/`ACTION_ENABLE_STATUS` | 按单据 |
| L550-689 基础资料配置 | `xxxBaseConfig` 6 字段 + `getBaseConfig` 组织过滤 | 表/字段 |
| L971-1025 明细表高度自适应 | `ResizeObserver` 撑满 | 拷贝即用 |
| L1080-1105 明细列 | `requiredTitle` 红星 + 列定义 | 明细字段 |
| L1120-1140 金额联动 | `watch(entryList, deep)` + `_amt_key` 指纹 | 金额公式 |
| L1324-1506 详情回填 | `fillFormFromRow` 白名单回填选择器 `_xxxValue` | 字段清单 |
| L1775-1950 保存 | 白名单 payload + 明细 `entryList.map` + 页签切换（STAY_EDIT） | 字段清单 + 接口地址 |

> LIMS 差异：下推模式（resultid/f_pushid）仅采购类保留；LIMS 编辑页不复制"单据编号自动生成"（如本地维护类无编号）；金额字段本期 LIMS 前端已移除（10 页）；雪花 ID 全字符串。

## 三、新单据改造 6 步速查

1. 复制样板文件 → 改名（`后端/<模块>/<动作>.ms`、`前端/<模块>/<页面>.vue`）。
2. 替换表名：`wms_purchase_order/entry` → `lims_业务单/entry`；字段前缀 `f_` 对齐目标表 COMMENT。
3. 替换接口：`/WMS/purchasermanage/purchaseorder/*` → `/Zuoir/LIMS/<group>/*`；编辑页 `LIST_MODEL/EDIT_MODEL` → 平台实际路由（禁止臆造）。
4. 状态机：按 03 册语义（提交 A/D→B、撤销 B→A、审核 B→C、反审核 C→D、作废 Z 仅后端）。
5. 增删能力：LIMS 无下推删 `PushDownModal`/`savevalidate`/`push_down_record`；主数据页不抄提交审核（员工已放开为例外）。
6. 自测并按"部署清单"交付（分组/path、route/pageKey、SQL、菜单/权限、撤销项）。