# 前端页面规范（Zuoir 平台 Vue SFC）

> 页面源码不是工程目录，逐页粘贴到平台页面编辑器运行。平台能力全部靠注入：
> `post`（`'api'`）、`BasicAgGridTable` / `MbAgGridSelectTable`（`@zuoir/ui/agGridTable`）、`FilterManager`（`'#/components/SearchTemplate'`）、`useTabs`（`@vben/hooks`）、`useMessage`（`@zuoir/hooks`）、`useModal`（`@zuoir/ui/modal`）、`PushDownModal`（`'#/components/PushDown'`）、`ProcessProgress`（`@/components/ProcessProgress`）、`___magic__import__('page-config', '*')`。

## 1. 先判定页面类型

| 类型 | 特征 | 骨架 |
|---|---|---|
| 主数据维护型 | 单表、字段少、无审批流，弹窗或独立编辑页 | `前端/仓库/仓库列表.vue` + `前端/仓库/仓库编辑.vue` |
| 事务单据型 | 主子表、A/B/C/D/Z、提交审核、独立编辑页 | `前端/委托信息/委托信息列表.vue` + `委托信息编辑.vue`；主子表参照 `前端/收样单/收样单编辑.vue` |

平台参考范式：`LIMS/文档/公共/平台列表页写法范式_demo模板拆解.md` 与 `平台单据页面规范_委外退货模板提炼.md`（同为 WMS 系模板拆解）。

## 2. 工具栏标准（用户口径：抄同事 WMS）

参考：`D:\OneDrive\Desktop\雪琪\wms\采购订单列表.vue`、`采购订单编辑.vue`、`客户列表.vue`、`客户编辑.vue`。

**单据列表**（每个核心按钮后都加竖线，退出除外）：
```
过滤 ┃ 刷新 ┃ 新增 ┃ 提交▼(提交/反提交) ┃ 审核▼(审核/反审核) ┃ 删除 ┃ [模块按钮] ┃ 退出
```
**编辑页**：
```
返回 ┃ 保存 ┃ 提交▼ ┃ 审核▼ ┃ 删除(红色 danger) ┃ [模块按钮] ┃ 退出
```
**主数据列表**（LIMS 现状保留，与同事客户列表同构）：`过滤 ┃ 刷新 ┃ 新增 ┃ 提交▼ ┃ 审核▼ ┃ 删除 ┃ 启用 ┃ 禁用 ┃ [接口按钮] ┃ 退出`（提交▼/审核▼为操作列；员工已放开 2026-11-28）
- **2026-11-28 按样板对齐**：前端样板见 `样板示例/前端样板/采购订单列表.vue`、`采购订单编辑.vue`。按钮顺序照样板：列表 过滤/刷新/新增/提交▼/审核▼/删除/[模块按钮]/退出；编辑 返回/保存/提交▼/审核▼/删除/…/退出。
- 置灰机制（样板式，2026-11-28 替换原 真 disabled+tip）：**视觉置灰 `.custom-btn.readonly-btn { color:#bfbfbf }`（不禁用，可点）**，点击后由处理函数 `showTopAlert('warning', ...)` 给业务提示；下拉菜单项同样置灰 `readonly-menu-item`。按钮是否置灰由 `ACTION_ENABLE_STATUS[动作]` 与当前单据状态判断（`isActionEnabled/isBtnReadonly/isSubMenuReadonly`）。
- 主数据删改：列表删除仅 A/D（文案：新建/重新审核）；编辑页删除 A/D；来源 ERP 档案提示改用停用；`canDeleteMaster` 判定 `f_source='L' && f_status in ('A','D')`。

交互细节（对齐样板 2026-11-28）：
- **列名 = 数据库注释（2026-11-28 用户要求）**：列表列头与平台字段名称必须和 `COMMENT ON COLUMN` 逐字一致；前端 `FIELD_LABELS` 作为兜底复制一份注释（员工：单据状态/是否启用/ERP单据状态/ERP禁用状态/创建人/创建时间/更新人/更新时间/创建组织/审核人/审核时间/登录账号/关联用户/来源/ERP内码/最近同步时间/删除标记）。改注释后平台模型需刷新字段，列方案里手动改过别名的列要按注释改回。
- 单据状态列取 `f_status`（库注释「单据状态」）；`f_erp_status` 单独成列时叫「ERP单据状态」，不再混用。
- 下拉按钮默认 `trigger: hover` 出菜单；**点按钮本体直接执行主操作**（`handleToolbarBtnClick` 里对 `submit/audit` 调 `handleSubMenuClick(item.menu, item.key)`）。
- **长明细提示（2026-11-28 用户要求）**：批量操作几十上百条时，顶部提示正文只放摘要（成功 X 条、跳过 Y 条），完整原因明细放 `createTopAlert` 的 `detail` 参数（平台渲染为可滚动详情区）；前端逐条循环汇总的页面（客户/供应商/样品删除）只列前 3 条原因 +「…等共 N 条」，不要把全部清单塞进正文。
- 启用/禁用是独立轴：不跟单据状态联动；按"是否已是目标状态"视觉灰显（全已启用→启用灰、全已禁用→禁用灰、混合/未知→都亮）。
- 删除：只看单据状态 A/D + 引用，不看来源、不看是否启用。
- 已审核 C：保存/删除置灰（`ACTION_ENABLE_STATUS`）；B/C/Z 整页只读（`isLocked`），字段用 `<span class="form-readonly">` 纯文本或 readonly 输入框。
- 状态流转 `STATUS_ACTION_MAP`：submit A/D/空→B（提交）、unsubmit B→D（反提交）、audit B→C（审核）、unaudit C→D（反审核）——与样板一致；成功提示 + 重新加载当前单据（编辑页 `loadDetail`），失败用 `res.data.msg`。
- **员工单据流（2026-11-28）**：同接口 `POST /Zuoir/LIMS/employee/audit`（`{ f_id: "id1,id2", f_status }`）；列表 `SUBMIT_API` 批量、编辑单条。B/C/Z 编辑页只读。新增员工 save 写 `f_source='L'`；保存后即可提交。
- **注意口径冲突**：`文档/公共/页面工具栏标准_v1.0.md` 写的是「删除→启用/禁用→提交→审核」；同事单据是「提交→审核→删除」。用户已明确"单据抄同事"，落单据页时改文档并统一；主数据页维持 LIMS 标准。
- 下拉第二项：LIMS 语义是「撤销」B→A，不要抄同事的「反提交」B→D 文案。

标准 buttonList 可直接复制 `assets/toolbar-templates.js`。

## 3. 当前各页偏差（待整改清单）

| 页面 | 偏差 |
|---|---|
| 委托信息/委托样品/收样单 列表 | 删除在提交/审核前；分隔线稀疏；点下拉本体无动作；启用/禁用占位置灰 |
| 委托信息/委托样品/收样单 编辑 | 删除在提交/审核前；复制位置按标准可保留但需在核心按钮后 |
| 检验项目列表/样品明细列表 | 缺 提交▼/审核▼（应置灰展示） |
| 检验项目编辑/样品明细编辑 | 缺 删除/提交▼/审核▼；多「列表」按钮（返回已承担） |
| 仓库列表/仓库编辑 | 无 tip 置灰机制；编辑页多「列表」、复制位置乱、分隔线少 |
| 检验作业指导书列表/编辑 | 缺「过滤」；提交/撤销/审核/反审核平铺未合并两下拉；启用/停用平铺；顺序乱 |
| 测试按钮可删 | 客户/供应商/员工列表「选项▼」里的「金蝶同步预览（不写库）」「测试金蝶连接」；样品档案列表同两项 |
| 接口/特定按钮暂不动 | 同步金蝶、同步ERP物料、关联用户、匹配用户、确认收样、检测项目明细、下载文件、文档快速新增、选项-列设置、复制、启用/禁用、样品标签打印（独立页） |

## 4. 列表页固定写法

**页面标识与路由常量**（已核实 `委托信息列表.vue` / `委托信息编辑.vue`）：
- `PAGE_KEY`：小写无连字符（如 `customerlimslist`、`entrustlimsedit06c07`），平台建页后可能带 5 位后缀；来自 `_pc.pageKey` 或写死。
- 路由：`/model/<pageKey>`，平台建页后生成，**禁止臆造**。
- 列表页常量：`TAB_EDIT_PATH` = 编辑页真实路由；`EDIT_PAGE_KEY` = 编辑页 pageKey（写入 localStorage 供返回刷新）。
- 编辑页常量：`closeTarget` = 返回列表真实路由；`PAGE_KEY` = 自身 pageKey，**必须等于列表页的 `EDIT_PAGE_KEY`**。
- 路由未回填时给友好提示（如"编辑页尚未在平台创建"），不要静默失败。

```html
<FilterManager ref="filterManagerRef" :page-key="PAGE_KEY" :page="1" :page-size="pageSize"
  @search="onFilterSearch" @update:columns="onColumnConfigChange" />
<BasicAgGridTable :rowSelection="rowSelectionConfig" :column-defs="tableColumnDefs"
  :row-data="tableDataList" :default-col-def="defaultColDef" :pagination="true"
  :page-size="pageParams.pageSize" :manual-pagination="true" :external-total="tableTotal"
  :loading="tableLoading" :show-no="true" row-key="f_index"
  @page-change="onTablePageChange" @row-dblclick="onRowDoubleClicked" @selection-change="onSelectionChange" />
```

- **列表查询只有一个入口**：`post('/Zuoir/AdvancedFilter/ExecuteBillQuery', { ...filterCondition, ...pageParams })`，取 `res.data.list / res.data.total`；不自己写 list 接口（主数据模块的 `/xxx/list` 是历史遗留，新页面不要再走）。
- 默认过滤：采购类列表会带 `f_deleted = 0` + `OrderString`；LIMS 现有列表多数没带，按模块加。
- `@search` 里 `pageParams.page = 1` 必须重置。
- 行 key：**按页面现有约定**，不要一刀切（已核实混用）：单据列表用 `f_index`（委托/委托样品/收样单/员工/样品档案/样品明细/指导书），主数据或合并场景用 `f_id`（仓库/客户/供应商/检验项目）；编辑页明细表用 `f_id`。主键另用 `getRowMainId(row)`。
- 返回行字段可能带表前缀（`lims_xxx.f_id`），任何取值都走：
```js
const getField = (row, name) => {
  if (!row || typeof row !== 'object') return undefined
  if (row[name] !== undefined) return row[name]
  const key = Object.keys(row).find(k => k.endsWith('.' + name))
  return key ? row[key] : undefined
}
```
- 状态列统一 `createTagRenderer(OPTIONS)` 生成 DOM 标签；`f_status` 表头 `headerClass: 'col-header-center'` + `cellStyle` 居中，配 `:deep()` 表头居中。
- 日期值格式化：入参可能是数组 `[2026,7,15,9,30,0]`、时间戳或字符串；数组月份是 1-based，`new Date(y, m-1, d, ...)`；分钟占位符是 `MI`，`MM` 是月份。
- 自定义列（FilterManager `@update:columns`）：只渲染 `visible`，状态列按字段名补 renderer / filterValueGetter（参照 `仓库列表.vue` 的 `tableColumnDefs`）。
- 删除：`Modal.confirm` 二次确认；只允许 A/D；传 `{ f_id: [ids] }`（客户历史接口传逗号串，新接口统一数组）。
- 批量状态：先校验勾选、再逐行 `from` 校验，全部通过才发；`post(SUBMIT_API, { f_id: ids.join(','), f_status: to })`；审核类不弹二次确认。

## 5. 编辑页固定写法

**三种进入模式**（初始化必须先判定）：
| 入参 | 模式 | 数据 |
|---|---|---|
| 无 `id` | 新增 | `resetForm()` + 至少一行空明细 |
| `id=xxx` | 编辑 | `DETAIL_API { f_id }` |
| `resultid` / `f_pushid` | 下推暂存 | `DETAIL_API { f_pushid }`，标记 `isPushDown`，保存回传 `f_pushid` |

**状态与锁定**：
- `isLocked = ['B','C','Z']`（整页只读）；`isReadonly = ['B','C']`（不可改）。
- 锁定/只读时输入组件**换成 `<span class="form-readonly">` 纯文本**，不用 disabled 输入框；明细行的选择器换 `cell-readonly` 文本、操作列隐藏。
- 按钮矩阵（`ACTION_ENABLE_STATUS`）：保存/删除 A、D；提交 A、D、空；撤销 B；审核 B；反审核 C。置灰但可点，点击给业务提示（或 disabled + 外层点击提示，二选一，页面内统一）。
- 状态条/状态标签**不要依赖 `ant-tag` 全局样式**：沙箱实测不加载（显示为纯文本）。编辑页状态条用自定义 `.status-tag` + `.status-{default|processing|success|error|warning}`（照 WMS 客户编辑），AG Grid renderer 用内联样式；颜色：default/processing/success/error/warning。
- 基础资料「单据状态」取 **`f_erp_status`**（ERP 原始文档状态），**不要取 `f_status` / `f_status_erp`**（有效状态会把禁用折成 D）；「是否启用」= `f_local_disabled` 或 `f_erp_forbid='B'`；二者互不覆盖。
- 顶部状态条：状态标签（颜色/圆点/背景）+ `（已锁定，不可编辑）`。

**保存**：
- payload 用字段白名单平铺，禁止 `...form`（避免把 `_xxxValue`、UI 状态写库）；明细逐字段转换：数字 `Number()`、空串 `null`、`f_seq` 重排、`f_entryid` 编辑时必须回传。
- **详情回填白名单与保存白名单分开**：回填可包含只读字段（`f_source/f_erp_id/f_status/f_status_erp/f_local_disabled/f_available` 等，仅用于状态条展示）；保存只提交业务字段，来源/ERP/状态/可用性/审计字段一律不带。
- 主表金额/单价字段本期前端已移除；后端未传时保留原值。
- 雪花 ID 全程按字符串处理，禁止 `Number()`；主键取 `res.data.f_id || res.data.data.f_id` 后 `String()`。
- 成功判定：`res.data.code === 200` 或 `res.data.code === 1`（网关包裹）。
- 状态条/状态标签直接读后端返回的 `f_status / f_status_erp / f_local_disabled / f_available`，前端不二次推导；页面不提供可编辑状态控件。
- 弹窗保存四步：`clearValidate → validate → modalLoading → loadTableData`。

**页签生命周期（沙箱环境必做）**：
- 列表页监听 `#preview-mount` 的 `__sandbox_activated` → 重新拉数据；`__sandbox_before_close` → 写 `localStorage` 关闭标记。
- 新增页保存成功：置 `STAY_EDIT` 标记 → 关当前页签 → `router.push` 带新 id 的编辑页；`__sandbox_before_close` 里读到标记则不回列表。
- 编辑页保存：停留当前页，重新拉详情。
- 详情接口返回的名称字段（`*_name/*_code`）必须用于回显选择器。

## 6. 基础资料选择器

- 顶栏字段用 `MbAgGridSelectTable`，明细行内用 AG Grid 列 `component: 'select-table'`（见 `采购订单编辑.vue` 的 `agColumns`）。
- 每个配置固定：`baseDataType`（FormId）、`relateSearchField`（显示字段）、`relateBaseField`（主键）、`refProps`（带出字段）、`width/height`、`fieldLabels`（`/Zuoir/FAC/getFAC` 拉中文列头）。
- `getBaseConfig(config)` 统一拼 `FilterString`：按当前组织过滤 `f_org_id`；除仓库外只查 `f_status='C'`；物料补编码/名称/规格/单位中文列头。
- 特殊点：仓库配置 `baseDataType='base_warehouse'` 但字段引用底层表 `base_stock`；仓位走 `locatiocw`，按本行仓库过滤 `base_stock_location.f_id`，换仓库必须清空仓位。
- 选择后写 `f_xxx_id` + `_xxxValue = { value, label }`；label 优先 `f_name`，再 `f_code`。
- 只列可用/启用：客户、供应商、检测类别、检验项目等选择器传 `onlyAvailable: true` 或 `onlyEnabled: true`（后端分页查询已支持）；维护列表本身**不过滤**停用数据，便于查看与重新启用。

## 7. 提示与样式

- 页面级提示统一 `createTopAlert({ type, content, detail, duration, offsetTop: getTabbarOffset() })`，`offsetTop` 取 `.global-tabbar` 底部；业务拦截用中文"为什么不能 + 怎么办"。
- 删除确认用 `Modal.confirm`；错误详情可放 `detail`，不把堆栈贴界面。
- 样式令牌：页面 `#f0f2f5`、工具栏白底 `padding:6px 12px`、按钮 12px/28px 透明底 hover `#f0f2f5`、分隔线 1px×18px `#d9d9d9`、过滤区 `#fafafa`、表格撑满 `flex:1`；一律 `:deep()` 打穿，不写全局样式。

## 8. 反模式

- 自绘搜索条绕过 FilterManager；`@search` 不重置页码。
- 在前端拼单据号；用 disabled 输入框代替只读文本。
- 列表行 key 用主键（合并场景除外）；保存 payload 用 `...form`；明细不回传 `f_entryid`。
- 列显隐用 `v-if`（应从 `customColumns.filter(visible)` 过滤）。
- 页面间 `import` 公共状态模块（平台不支持，复制母版并标注版本）。
