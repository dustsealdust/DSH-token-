# 平台前端 .vue 页面约定

目录：`LIMS\前端\<功能>\`。Vue 3 `<script setup>`，页面由用户在平台页面编辑器粘贴部署。

## 1. 两种页面型

| 维度 | 主数据维护型 | 事务单据型 |
|---|---|---|
| 对象 | 客户、员工、物料、供应商、检测类别 | 委托单、委托样品、收样单、指导书 |
| 编辑形态 | 独立编辑页或弹窗 | 独立编辑页 + 主子表 |
| 状态 | 无状态机或仅启用/禁用 | A/B/C/D/Z + 提交审核 |
| 列表 | 列设置、批量启停用 | 多选批量流转、删除校验 |
| 参考 | `文档\公共\平台列表页写法范式_demo模板拆解.md` | `文档\公共\平台单据页面规范_委外退货模板提炼.md` |

字段 ≤ 10、单表、无审批 → 主数据型；否则单据型。

## 2. 页面标识与路由

- `pageKey`：小写无连字符，如 `customerlimslist`、`customerlimsedit278a3`（平台建页后可能带 5 位后缀）。
- 路由：`/model/<pageKey>`，平台建页后生成，**禁止臆造**。
- 列表页常量：
  - `TAB_EDIT_PATH` = 编辑页真实路由；
  - `EDIT_PAGE_KEY` = 编辑页 pageKey（写入 localStorage 供返回刷新）。
- 编辑页常量：
  - `closeTarget` = 返回列表真实路由；
  - `PAGE_KEY` = 自身 pageKey，**必须等于列表页的 `EDIT_PAGE_KEY`**。
- 路由未回填时给友好提示（如"编辑页尚未在平台创建"），不要静默失败。
- 完整注册信息登记到 `文档\公共\客户供应商维护页面_注册清单.md`（pageKey、路由、菜单、依赖接口）。

## 3. 沙箱页签生命周期（必做）

平台沙箱是独立 Vue app，收不到宿主 `onActivated`，返回列表必须靠事件 + localStorage：

```javascript
// 列表页
onMounted(() => {
  loadTableData()
  const container = document.getElementById('preview-mount')
  if (container) {
    container.addEventListener('__sandbox_activated', () => {
      const close = window.localStorage.getItem(EDIT_PAGE_KEY)
      window.localStorage.removeItem(EDIT_PAGE_KEY)
      if (close === '关闭') loadTableData()
    })
  }
})

// 编辑页：返回列表前打标记
window.localStorage.setItem(PAGE_KEY, '关闭')
await router.push(closeTarget.value)
```

- 编辑页保存成功：新增态换页签（新 id），编辑态停留并重拉详情。
- 退出时若列表页签已开则不重复打开。

## 4. 列表页骨架

```html
<FilterManager ref="filterManagerRef" :page-key="PAGE_KEY" :page="1" :page-size="DEFAULT_PAGE_SIZE"
  @search="onFilterSearch" @update:columns="onColumnConfigChange" />

<a-card size="small" bordered class="table-card">
  <BasicAgGridTable :column-defs="tableColumnDefs" :row-data="tableDataList"
    :pagination="true" :page-size="pageParams.pageSize" :manual-pagination="true"
    :external-total="tableTotal" :loading="tableLoading" :show-no="true" row-key="f_id"
    @page-change="onTablePageChange" @row-dblclick="onRowDoubleClicked" @selection-change="onSelectionChange" />
</a-card>
```

- 工具栏 `buttonList` 数组驱动：`{ title, key, split, menu, icon }`，`menu: null` 明确写出；下拉超过 6 项用 `{ divider: true }` 分组。
- 固定 7 段式分区：常量 / 工具函数 / 响应式状态 / 列定义 / 数据加载 / 编辑动作 / 工具栏事件。
- `@search` 必须把页码重置为 1。
- `tableColumnDefs` 由 `customColumns` computed 推导，无自定义列时返回 `DEFAULT_COLUMN_DEFS` 兜底；不要用 `v-if` 隐藏列。
- 值格式化：`ENUM/DATE/BOOLEAN` 走 `buildValueFormatter`，其它返回 `undefined` 交还表格；分钟占位符是 `MI`，数组月份 `m-1`。
- `ExecuteBillQuery` 页面所有取值走 `getField(row, name)`，兼容 `表名.f_id` 前缀。
- 行 key：合并主子表 / 主数据页用 `f_id`；单据列表模板用 `f_index`，主键另取。

## 5. 编辑页骨架

三种进入模式：无 `id`（新增）、`id=xxx`（编辑）、`copyFrom`/`resultid`（复制/下推）。

- 顶部只读状态条：`数据状态：<彩色标签> [已锁定]`。
- 锁定态字段用纯文本 `<span class="form-readonly">` 渲染，不用 `disabled` 输入框。
- 详情回填用 `FORM_FIELDS` 白名单（含只读字段，用于状态条展示）；保存 payload 另列可写字段白名单，二者不要混用：

```javascript
// 详情回填白名单（只读字段仅用于展示）
const FORM_FIELDS = [
  'f_id', 'f_code', 'f_name', 'f_contact', 'f_phone', 'f_address', 'f_remark',
  'f_source', 'f_erp_id', 'f_erp_status', 'f_erp_forbid', 'f_sync_time',
  'f_status', 'f_status_erp', 'f_local_disabled', 'f_available'
]

// 保存 payload：只提交业务字段，来源/ERP/状态/可用性/审计字段一律不带
const payload = {
  f_id: form.f_id || '', f_code: form.f_code || '', f_name: form.f_name || '',
  f_contact: form.f_contact || '', f_phone: form.f_phone || '',
  f_address: form.f_address || '', f_remark: form.f_remark || ''
}
```

- 平台返回值可能双层包裹：外层 `{ code: 1 }` + 内层 `data.code: 200`。成功判定兼容 `res.code === 1 || 200 || res.success`，主键取 `res.data.f_id || res.data.data.f_id`，全程按字符串处理雪花 ID，禁止 `Number()`。


- 弹窗保存四步：`clearValidate → validate → modalLoading → loadTableData`。
- 删除必须 `Modal.confirm` 二次确认；批量操作未勾选先 `message.warning('请先勾选需要xx的数据')`。
- 主数据页可用 `message`；单据页统一 `createTopAlert`。

## 6. 状态展示规则

- 状态模块母版：`LIMS\前端\公共\limsStatus.母版.js`。平台不支持跨页 import，**整段复制进每个页面**；改母版后同步所有页面同名常量。
- 提供：`STATUS_ENUM / STATUS_ACTIONS / statusText / statusColor / canStatusAction / statusActions / statusActionError / renderStatusTag / isMasterLocked / isDocLocked / canDeleteMaster`。
- 编辑页状态展示直接读后端：`f_status`（有效状态）、`f_status_erp`（ERP 原值）、`f_local_disabled`、`f_available`。前端不得二次推导，也不得提供可编辑控件。
- 启停用只在列表页批量 `updateStatus`。
- 布尔兼容：`v === true || 'true' || '1'`（`isTrueFlag`）。

## 7. 选择器

- 只列可用/启用：客户、供应商、检测类别、检验项目选择器传 `onlyAvailable: true` 或 `onlyEnabled: true`。
- 列表维护页本身不过滤停用，便于查看与重新启用。
- 选择器组件：`MbAgGridSelectTable`；基础资料配置走 `getBaseConfig`，选择器回显依赖详情接口返回的 `*_name / *_code`。

## 8. 禁用做法

- 单据按钮按状态"视觉置灰"（`readonly-btn`），但不 `disable`，点击后仍做状态校验并提示，避免用户不知道为什么点不动。
- 锁定行内的选择器/数字/操作列删除按钮替换为只读文本或隐藏。
