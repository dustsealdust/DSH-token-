# 前端页面规范（Zuoir 平台 Vue SFC）

> 页面源码逐页粘贴到平台页面编辑器运行。平台注入：`post`（`'api'`）、`BasicAgGridTable` / `MbAgGridSelectTable`（`@zuoir/ui/agGridTable`）、`FilterManager`（`#/components/SearchTemplate`）、`useTabs`（`@vben/hooks`）、`useMessage`（`@zuoir/hooks`）、`useModal`（`@zuoir/ui/modal`）、`PushDownModal`（`#/components/PushDown`）、`ProcessProgress`（`@/components/ProcessProgress`）、`___magic__import__('page-config', '*')`。

## 1. 先判定页面类型

| 类型 | 特征 | 骨架 |
|---|---|---|
| 主数据维护型 | 单表、字段少、无审批流，弹窗或独立编辑页 | `LIMS/前端/仓库/*.vue`；列表范式见 `LIMS/文档/公共/平台列表页写法范式_demo模板拆解.md` |
| 事务单据型 | 主子表、A/B/C/D/Z、提交审核、独立编辑页 | `样板示例/前端样板/采购订单列表.vue` + `采购订单编辑.vue`（权威样板）；LIMS 参考 `委托信息/*.vue`、`收样单/收样单编辑.vue` |

## 2. 工具栏标准（按样板示例 / 同事 WMS）

**列表页**（每个核心按钮后分隔线，退出除外）：
```
过滤 ┃ 刷新 ┃ 新增 ┃ 提交▼(提交/反提交) ┃ 审核▼(审核/反审核) ┃ 删除 ┃ [启用/禁用 - 主数据] ┃ [模块按钮] ┃ 退出
```
**编辑页**：
```
返回 ┃ 保存 ┃ 提交▼(提交/撤销) ┃ 审核▼(审核/反审核) ┃ 删除(红色 danger) ┃ [模块按钮] ┃ 退出
```

规则（2026-11-28 按样板对齐，替代原"真 disabled+tip"）：
- **视觉置灰 `.custom-btn.readonly-btn { color:#bfbfbf }`（不禁用，可点）**，点击后由处理函数 `showTopAlert('warning', ...)` 给业务提示；下拉菜单项同样置灰 `readonly-menu-item`。
- 按钮是否置灰由 `ACTION_ENABLE_STATUS[动作]` 与当前单据状态判断（`isActionEnabled/isBtnReadonly/isSubMenuReadonly` 三个函数照抄样板）。
- 下拉按钮点按钮本体直接执行主操作（`handleToolbarBtnClick` 对 `submit/audit` 调 `handleSubMenuClick(item.menu, item.key)`）。
- 启用/禁用是独立轴，不跟单据状态联动；按"是否已是目标状态"视觉灰显（全已启用→启用灰、全已禁用→禁用灰、混合/未知→都亮）。
- **工具栏按钮一律同一样式**：透明底 + `#515967` 灰字 + hover `#f0f2f5`，不做彩色/实心按钮（2026-12-11 用户指出客户列表「同步金蝶」为绿色，改为与其它按钮一致；员工列表的「同步金蝶」即为标准写法）。
- 删除：只看单据状态 A/D + 引用，不看来源、不看是否启用。
- 长明细提示（2026-11-28 用户要求）：批量操作的顶部提示正文只放摘要（成功 X 条、跳过 Y 条），完整原因明细放 `createTopAlert` 的 `detail` 参数（可滚动详情区）；前端逐条循环汇总只列前 3 条原因 +「…等共 N 条」。

**列名 = 数据库注释（2026-11-28 用户要求）**：列表列头与平台字段名必须和 `COMMENT ON COLUMN` 逐字一致；前端 `FIELD_LABELS` 作兜底复制一份注释。单据状态列取 `f_status`（库注释「单据状态」）；`f_erp_status` 单独成列时叫「ERP单据状态」。

## 3. 列表页固定写法

- `PAGE_KEY`：小写无连字符，来自 `_pc.pageKey`（`const _pc = ___magic__import__('page-config', '*')`）或写死；路由 `/model/<pageKey>` 平台建页后生成，**禁止臆造**。
- 列表页常量：`TAB_EDIT_PATH` = 编辑页真实路由；`EDIT_PAGE_KEY` = 编辑页 pageKey（写 localStorage 供返回刷新）。编辑页常量：`closeTarget` = 返回列表真实路由；`PAGE_KEY` 必须等于列表页的 `EDIT_PAGE_KEY`。
- 列表查询**只有一个入口**：`post('/Zuoir/AdvancedFilter/ExecuteBillQuery', { ...filterCondition, ...pageParams })`，取 `res.data.list / res.data.total`；不自己写 list 接口（主数据模块 `/xxx/list` 是历史遗留，新页面不要再走）。
- 默认过滤：`f_deleted = 0`；`@search` 里 `pageParams.page = 1` 必须重置。
- 行 key：单据列表用 `f_index`，主数据或合并场景用 `f_id`（按页面现有约定）；主键另用 `getRowMainId(row)`。
- 取字段统一走 `getField(row, name)`（兼容 `lims_xxx.f_id` 表前缀）：
```js
const getField = (row, fieldName) => {
  if (!row || typeof row !== 'object') return undefined
  if (row[fieldName] !== undefined) return row[fieldName]
  const key = Object.keys(row).find(k => k.endsWith('.' + fieldName))
  return key ? row[key] : undefined
}
```
- 状态列统一 `createTagRenderer(OPTIONS)` 生成 DOM 标签（内联样式，不依赖 ant-tag 全局样式——沙箱实测不加载）；`f_status` 表头 `headerClass: 'col-header-center'` + `cellStyle` 居中 + `:deep()` 表头居中。
- 日期值格式化：入参可能是数组 `[2026,7,15,9,30,0]`、时间戳或字符串；数组月份 1-based，`new Date(y, m-1, d,...)`；分钟占位符是 `MI` 不是 `mm`。
- 自定义列（FilterManager `@update:columns`）：只渲染 `visible`；状态列按字段名补 renderer / filterValueGetter；用 `columnDefs` 兜底，不要 v-if 控制列显隐。
- 批量状态：先校验勾选、再逐行 `from` 校验，全部通过才发；`post(SUBMIT_API, { f_id: ids.join(','), f_status: to })`；审核类不弹二次确认；删除 `Modal.confirm` 二次确认。
- 删除/状态后端为"先执行后抛异常"语义时：成功但 `code===201` 也要提示"成功 X 条、跳过 Y 条"，`deletedCount/updatedCount > 0` 时刷新列表。

### 3.1 列表页状态列彩色胶囊标准（2026-12-10 定稿）

**默认口径：所有列表页的状态列一律做成彩色胶囊（"都有"），不特立独行；除非用户点名某页不统一。** 颜色/显示格式跨页保持一致。

- 用 DOM 生成胶囊（内联样式，不依赖 ant-tag 全局样式）：`STATUS_TAG_STYLE`（A/B/C/D/Z）+ `STATUS_DOT_COLOR` + `renderFlowStatus(params)`。
- 胶囊样式：`display:inline-flex;align-items:center;justify-content:center;gap:4px;padding:1px 10px;border-radius:10px;font-size:12px;line-height:20px;border:1px solid transparent;white-space:nowrap;` + 6px 圆点；文案取 `DOC_STATUS_TEXT[processStatus(value)]`。
- 颜色：A `color:#595959;background:#fafafa;border-color:#d9d9d9`、B `#0958d9/#e6f4ff/#91caff`、C `#389e0d/#f6ffed/#b7eb8f`、D `#cf1322/#fff1f0/#ffa39e`、Z `#d46b08/#fff7e6/#ffd591`；圆点 `A:#8c8c8c B:#1677ff C:#52c41a D:#ff4d4f Z:#fa8c16`。
- 列定义：`f_status` 列用 `cellRenderer: renderFlowStatus, filterValueGetter: flowStatusFilterValue`（**不要**再用 `valueFormatter`——否则是纯文字，与胶囊不一致）。
- 自定义列 `tableColumnDefs` 重建时，对 `col.field === 'f_status'` 必须补 `def.cellRenderer = renderFlowStatus; def.filterValueGetter = flowStatusFilterValue`。
- **已统一 7 页**：采购订单、采购申请、采购入库、采购退库、耗材入库、耗材出库列表，以及 `供应商/委托第三方列表`（原「单据状态(f_erp_status)」已改为「数据状态(f_status)」胶囊）。

### 3.2 基础资料列表的提交/审核（2026-12-10 起真正可用）

委托第三方/客户/样品/检验类别/检验项目 这些 `f_status` 主数据页，列表 提交/审核 **不再置灰死按钮**，而是按勾选行状态联动：

- 后端统一 `audit` 接口（`/Zuoir/LIMS/<path>/audit`，POST，`{Model:{f_ids,f_status}}`）：`A→B` 提交、`B→A` 撤销、`B→C` 审核、`C→D` 反审核、`D→A/B`；Z 冻结。只写 `f_status`，有 reviewer 列时 C 写、D/A 清空；批量跳过式（全跳过 code 201 + 明细）。
- 前端骨架：`FLOW_TARGET={submit:'B',withdraw:'A',audit:'C',unaudit:'D'}`；`rowFlowStatus(r)` 把空状态按 `A`；`rowsEligible(actionKey)` 取「当前状态允许该动作」的行；`canFlow(actionKey)=rowsEligible().length>0`（**只要有 ≥1 条可执行就亮按钮**，不是整批都能才亮）；`runFlow(actionKey)` 只对 `rowsEligible` 的行发请求，其余行按「编码（当前状态）」在结果里提示跳过（部分成功），不再整体拦截。结果文案**按当前状态分组汇总**（如「审核成功 5 条；另外 1 条已审核无法审核」），相同状态合并、不逐条列编码；只有真正报错才列出具体行。
- 按钮联动（2026-12-11 用户明确）：**混选不锁死**。如勾「5 已提交 + 1 已审核」：点「审核」→ 5 条成功、1 条提示「已审核（跳过）」；「提交」因无 A/D 才置灰。判定以「勾选行中是否存在对应可执行状态」为准，逐条给结果，不再"全有或全无"。
- ⚠️ ERP 来源记录的 `f_status` 会被 ERP 同步覆盖，本地审核对 ERP 记录仅临时有效；本地 `f_source='L'` 记录才稳定。

## 4. 编辑页固定写法

**三种进入模式**：无 `id` → 新增（`resetForm()` + 至少一行空明细）；`id=xxx` → 编辑（`DETAIL_API { f_id }`）；`resultid`/`f_pushid` → 下推暂存（`DETAIL_API { f_pushid }`，标记 `isPushDown`，保存回传 `f_pushid`）。

- `isLocked = ['B','C','Z']`（整页只读）；`isReadonly = ['B','C']`（不可改）。
- 锁定/只读时输入组件**换成 `<span class="form-readonly">` 纯文本**，不用 disabled 输入框；明细行的选择器换 `cell-readonly` 文本、操作列隐藏。
- 按钮矩阵（`ACTION_ENABLE_STATUS`）：保存/删除 A、D；提交 A、D、空；撤销 B；审核 B；反审核 C。置灰但可点，点击给业务提示。
- 状态条/状态标签**不要依赖 ant-tag 全局样式**（沙箱不加载，显示纯文本）：用自定义 `.status-tag` + 内联样式。
- 保存 payload 用**字段白名单平铺**，禁止 `...form`；明细逐字段转换：数字 `Number()`、空串 `null`、`f_seq` 重排、`f_entryid` 编辑时必须回传。
- 详情回填白名单与保存白名单分开：回填可含只读字段（`f_source/f_erp_id/f_status/f_erp_status/f_local_disabled/f_available`），保存只提交业务字段，来源/ERP/状态/审计字段一律不带。
- 雪花 ID 全程按字符串处理，禁止 `Number()`；主键取 `res.data.f_id || res.data.data.f_id` 后 `String()`。
- 成功判定：`res?.data?.code === 200 || res?.data?.code === 1`（网关双层包裹）。
- 弹窗保存四步：`clearValidate → validate → modalLoading → loadTableData`。
- 状态条/状态标签直接读后端返回字段，前端不二次推导；页面不提供可编辑状态控件。

### 4.1 基础资料编辑页状态条标准（2026-12-10 定稿）

基础资料（主数据）编辑页状态条统一为**两栏并列**：`数据状态` + `使用状态`，放在标题右侧 `<div class="title-row">` 内（不单独占一行，省纵向空间）。

- **数据状态**：取有效数据状态 `form.f_status`（后端详情已按来源/禁用折算好，前端不再看 `f_erp_status`）。⚠️ 老坑：旧写法用 `docStatusValue` 优先读 `f_erp_status`（ERP 原始单据状态），金蝶没回传就显示「未同步」，把真正的数据状态漏掉——这是「内容错」的根因。
- **使用状态**：取 `form.f_usestatus`（A 启用 / D 禁用）；ERP 禁用 `f_erp_forbid='B'` 也算禁用。启用=success(绿)、禁用=default(灰)。
- **新建/未保存**（`isNew && !hasBeenSaved`）：数据状态显示「新建」（灰），**不要**显示「未同步 / 已保存」。「未同步」只应出现在"已存在的 ERP 记录且 `f_status` 确实为空"这种少数情况。
- **文案/颜色**：`DATA_STATUS_TEXT` A 文案随模块口径（供应商列表用"新建"、仓库/样品用"已保存"，**列表与编辑必须一致**）；颜色 `default/processing/success/error/warning`。
- **样式**：`.status-bar-sep` 分隔线（`width:1px;height:16px;background:#e8e8e8;margin:0 8px`）；`.status-tag` 圆角胶囊 + 可选圆点；一律自定义类，不依赖 ant-tag。
- **模板骨架（照抄）**：
```vue
<div class="title-row">
  <div class="form-title">{{ formTitle }}</div>
  <div class="status-bar">
    <span class="status-bar-label">数据状态：</span>
    <span class="status-tag" :class="'status-' + ((isNew && !hasBeenSaved) ? 'default' : dataStatusColor(form.f_status))">{{ (isNew && !hasBeenSaved) ? '新建' : dataStatusText(form.f_status) }}</span>
    <span class="status-bar-sep"></span>
    <span class="status-bar-label">使用状态：</span>
    <span class="status-tag" :class="'status-' + usageColor">{{ usageStatusText }}</span>
    <span v-if="masterLocked" class="status-lock-tip">（已锁定，只读）</span>
  </div>
</div>
```
```js
const DATA_STATUS_TEXT = { A: '已保存', B: '已提交', C: '已审核', D: '重新审核', Z: '已作废' }
const DATA_STATUS_COLOR = { A: 'default', B: 'processing', C: 'success', D: 'error', Z: 'warning' }
const dataStatusText = (v) => DATA_STATUS_TEXT[v] || (v ? String(v) : '未同步')
const dataStatusColor = (v) => DATA_STATUS_COLOR[v] || 'default'
const usageStatusText = computed(() => { const off = ('' + (form.f_usestatus == null ? '' : form.f_usestatus)).toUpperCase() === 'D' || String(form.f_erp_forbid || '').toUpperCase() === 'B'; return off ? '禁用' : '启用' })
const usageColor = computed(() => { const off = ('' + (form.f_usestatus == null ? '' : form.f_usestatus)).toUpperCase() === 'D' || String(form.f_erp_forbid || '').toUpperCase() === 'B'; return off ? 'default' : 'success' })
```
- **已统一页面**：供应商、客户、样品档案、仓库、耗材档案、检验类别、员工、检验作业指导书（均为双栏，新建=新建）。员工用内联圆点样式（`getStatusOption`）、使用状态内联着色；作业指导书详情 `SELECT *` 回填 `f_usestatus` 到独立 `useStatus` ref（不改保存）。**唯一例外：检验项目**——检验项目配置页，数据状态只读、**使用状态在本页可编辑维护**（不走列表启用/禁用），无顶部状态条、已同时呈现两状态，属不同编辑模型，不套用状态条。

**页签生命周期（沙箱环境必做）**：
- 列表页监听 `#preview-mount` 的 `__sandbox_activated` → 重新拉数据；`__sandbox_before_close` → 写 `localStorage` 关闭标记。
- 新增页保存成功：置 `STAY_EDIT` 标记 → 关当前页签 → `router.push` 带新 id 的编辑页；`__sandbox_before_close` 读到标记则不回列表。
- 编辑页保存：停留当前页，重新拉详情。
- 新增/编辑页统一 `ORDER_TAB_FLAG/STAY_EDIT` 命名约定照抄样板；退出时 `closeTabByKey(route.fullPath)` 并回列表。

## 5. 基础资料选择器

- 顶栏字段用 `MbAgGridSelectTable`，明细行内用 AG Grid 列 `component: 'select-table'`（见 `采购订单编辑.vue` 的 `agColumns`）。
- 每个配置固定：`baseDataType`（FormId）、`relateSearchField`（显示字段）、`relateBaseField`（主键）、`refProps`（带出字段）、`width/height`、`fieldLabels`（`/Zuoir/FAC/getFAC` 拉中文列头）。
- `getBaseConfig(config)` 统一拼 `FilterString`：按当前组织过滤 `f_org_id`；除仓库外只查 `f_status='C'`；物料补编码/名称/规格/单位中文列头。
- 特殊点：仓库配置 `baseDataType='base_warehouse'` 但字段引用底层表 `base_stock`；仓位走 `locatiocw`，按本行仓库过滤 `base_stock_location.f_id`，换仓库必须清空仓位。
- 选择后写 `f_xxx_id` + `_xxxValue = { value, label }`；label 优先 `f_name`，再 `f_code`。
- 仅列可用/启用：客户/供应商/检测类别/检验项目选择器传 `onlyAvailable: true` 或 `onlyEnabled: true`；维护列表不过滤停用数据。

## 6. 金额联动（事务单据明细）

- deep watch 明细计算派生金额：`不含税单价 = 含税单价 / (1 + 税率)`；`含税金额 = 含税单价 × 数量`；`不含税金额/折扣金额` 同法。
- 用 `_amt_key`（或 `_cost_key`）做计算指纹避免 watch 死循环；加载详情后设置快照避免覆盖后端返回金额。
- **汇总不落主表**：合计全部 `computed` 对明细累加。

## 7. 提示与样式

- 页面级提示统一 `createTopAlert({ type, content, detail, duration, offsetTop: getTabbarOffset() })`，`offsetTop` 取 `.global-tabbar` 底部。
- 删除确认用 `Modal.confirm`；错误详情放 `detail`，不贴堆栈。
- 样式令牌：页面 `#f0f2f5`、工具栏白底 `padding:6px 12px`、按钮 12px/28px 透明底 hover `#f0f2f5`、分隔线 1px×18px `#d9d9d9`、过滤区 `#fafafa`、表格撑满 `flex:1`；一律 `:deep()` 打穿，不写全局样式。

## 8. 反模式

- 自绘搜索条绕过 FilterManager；`@search` 不重置页码。
- 在前端拼单据号；用 disabled 输入框代替只读文本。
- 列表行 key 用主键（合并场景除外）；保存 payload 用 `...form`；明细不回传 `f_entryid`。
- 列显隐用 `v-if`（应从 `customColumns.filter(visible)` 过滤）。
- 页面间 `import` 公共状态模块（平台不支持，复制母版并标注版本号）。