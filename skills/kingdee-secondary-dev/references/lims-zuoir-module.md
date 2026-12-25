---
name: zuoir-lims-module
description: Work on Zuoir LIMS (雪琪 LIMS) — magic-api .ms APIs, platform .vue pages, f_status and ERP sync rules, PostgreSQL DDL, deployment. Use for any LIMS page, API, status or Kingdee sync task.
---

# Zuoir LIMS 开发约定

项目根：`d:\OneDrive\Desktop\雪琪\LIMS`。平台路由前缀 `/Zuoir/LIMS`，生产库 PostgreSQL，ERP 为金蝶 k3cloud。

本 skill 只写"这个项目特有的、猜不出来的"规则。通用 Vue / Java / SQL 知识不要在这里重复。

## 一、先判型，再动手

| 任务 | 判型 | 必读 |
|---|---|---|
| 新建/修改列表页或主数据页 | 主数据维护型 | `references/frontend-platform.md` + `文档\公共\平台列表页写法范式_demo模板拆解.md` |
| 有审核流、主子表、字段锁定 | 事务单据型 | `references/frontend-platform.md` + `文档\公共\平台单据页面规范_委外退货模板提炼.md` |
| 新增/改 magic-api 接口 | 后端脚本 | `references/backend-magic-api.md` |
| 涉及 `f_status` / 启停用 / 提交审核 / 删除 | 状态体系 | `references/status-model.md` |
| 涉及客户/员工/物料/供应商与金蝶同步 | ERP 同步 | `references/erp-sync.md` |
| 加列、建索引、回填、连库执行 | 数据库与部署 | `references/database-deploy.md` |
| 出改动清单、注册清单、自测要点、台账 | 文档交付 | `references/docs-ledger.md` |
| 本次任务产生新口径、新坑、新范式 | 需要沉淀 | `references/evolution-log.md`（先读待观察区，避免把未确认项当规则） |

判型口径：字段 ≤ 10 个、单表、无审批 → 主数据型；有明细行 / 审批 / 锁定 → 事务单据型。

## 二、硬约束（已确认口径，不得擅自变更）

1. `lims_entrust_sampleentry` 必须保留，不得删除；SRM 保留在计划内。
2. 内部委托 = OA 推送，外部委托 = 实验室自建，不自行改口径。
3. A1 改造只涉及客户、员工、物料、供应商四个同步脚本及对应 DDL；不得触碰委托单、收样单、样品明细、指导书相关文件。
4. `f_local_disabled`（本地手工停用）与 `f_status`（ERP 推导 / 本地维护状态）分开存；同步脚本任何分支都不写 `f_local_disabled`。
5. `f_source='L'` 的本地记录整行跳过同步覆盖；ERP 侧禁用/反审核只降级为 D，不删除。
6. `f_source / f_erp_id / f_erp_status / f_erp_forbid / f_sync_time` 在前端只读展示，绝不进入保存白名单。
7. 主数据编辑页的「本地启用状态」「数据状态」「可用性」一律只读，取值直接用后端返回的 `f_status / f_status_erp / f_local_disabled / f_available`，前端不二次推导；启停用只在列表页批量操作（`updateStatus`）。
8. 业务单据主键保存时即生成并锁定，审核/反审核只改状态与冻结名称快照；子表按行 ID 差集同步（新增插入、删除软删、修改原地更新），禁止软删重建。
9. 本期前端不使用任何金额字段；后端对应字段"传了才写"，未传保留历史值，不得清空或写 0；表结构与历史数据不动。
10. 基础资料保存接口必须显式白名单，不得把状态、来源、ERP、可用性等只读字段纳入保存范围。
11. G1 主链断点与售后方向（ERP 取单 vs LIMS 建单写金蝶）未确认前，不得改动相关代码。

## 三、标准工作流

1. **读现状**：先读对应前端页、后端 `.ms`、相关 SQL 与最近改动文档；不要凭印象改。
2. **定层级**：本次是 数据库 / 后端 / 前端 哪几层，列出前置依赖（缺列先 DDL，缺分组先建 group）。
3. **改代码**：只改涉及文件，保持既有分区、命名、注释风格；不做无关重构。
4. **SQL 自测**：DDL 幂等（重复执行不报错、不重复回填），核对列/索引/回填行数；连接方式见 references。
5. **交付分工**：
   - SQL：助手直接连生产库执行（用户已授权）。
   - `.vue` / `.ms`：只交付源码、注册清单（pageKey/路由/分组/接口路径）与自测要点，由用户自行在平台粘贴，助手不代贴。
6. **登记台账**：更新 `文档\公共\粘贴清单.md`、`本轮改动明细.md`、`内部_项目资料索引.md`；功能验收变化再改 `文档\交付物\交付物台账_v1.0.md`。
7. **回复方式**：报文件路径 + 改了什么 + 自测点，不重复粘贴整段代码。

## 四、命名与目录约定

- 后端：`后端\<功能>\<接口名>.ms`，`group.json` 定义分组 `path`；`_现状` 后缀 = 平台原版，不带后缀 = 改造/新增版。
- 前端：`前端\<功能>\<页面>.vue`；平台页面不支持跨页 import，公共状态母版以整段复制方式内嵌。
- 数据库：`数据库\<功能>\<批次>_<用途>.sql`；跨模块放 `数据库\公共\`。
- 文档：`文档\<功能>\` 放实现说明；`文档\公共\` 放排期、清单、口径；`文档\交付物\` 放台账。
- 批次前缀沿用现有：`F1_` 功能点、`F5_` 售后、`P0_` 主链前置、`A1_` ERP 状态、`A2_` 业务单据审核状态。

## 五、接口与页面契约（速查）

- 返回统一 `{ code: 200, message, data }`；业务拒绝用 `code: 201` + 中文原因。
- 列表路径 `list`，详情 `detail`，保存 `save`，删除 `delete`，启停用 `updateStatus`，流转 `workflow`，同步 `syncKingdee`。
- 保存成功必须回传 `f_id`（前端换页签依赖它）。
- 列表页 `row-key="f_id"`；用 `ExecuteBillQuery` 的页面所有取值走 `getField(row, name)` 兼容表名前缀。
- 详情必须回传选择器回显所需的 `*_name / *_code`。

## 六、完成前自检

- [ ] 状态字段没有出现在任何保存 payload / 后端白名单里。
- [ ] 编辑页无状态可编辑控件，只有只读展示。
- [ ] 同步脚本没有写 `f_local_disabled`，没有删除分支，本地来源记录被跳过并计入冲突。
- [ ] DDL 可重复执行；执行后核对列、索引、回填行数。
- [ ] 新增/修改接口已写进粘贴清单（分组、path、method、覆盖还是新增）。
- [ ] 页面 pageKey / 路由常量与目标页一致（列表 `EDIT_PAGE_KEY` = 编辑页 `PAGE_KEY`）。
- [ ] 文档与索引已登记，未擅自修改只读归档（`方案集\`、`现状导出\`、`上传目录\`、`_现状` 后缀文件）。

## 七、持续积累与更新

本 skill 是长期资产，不是一次性文档。每次任务中出现下列任一情况，**当次就更新 skill**，不要留到以后：

| 触发 | 更新位置 |
|---|---|
| 用户确认或推翻一条口径、规则 | `SKILL.md` 第二节硬约束，或对应 reference 的规则段 |
| 踩到平台/magic-api/数据库的坑并已定位 | 对应 reference 的坑位小节 + `references/evolution-log.md` |
| 新增页面型、接口型、DDL 写法范式 | 对应 reference；稳定后再考虑抽成 `assets/` 骨架 |
| 平台侧事实变化（pageKey、路由、分组、列、接口路径） | 对应 reference 与 `文档\公共\客户供应商维护页面_注册清单.md` |
| 同一规则第二次被要求解释或纠正 | 补进硬约束，说明"为什么" |

更新纪律：

1. 先判断归属：属于通用知识的不写；属于本项目猜不出来的才写。
2. 一条只写一处，其他文件引用它，避免同一规则多处漂移。
3. 被推翻的旧结论不删除，标注「已废弃（日期、原因、替代规则）」。
4. 每次改动在 `references/evolution-log.md` 追加一行：日期、来源（哪次任务/哪份文档）、改了什么、影响文件。
5. 结构性调整（增删 reference、改判型口径）同时更新 `SKILL.md` 的判型表与自检清单。

