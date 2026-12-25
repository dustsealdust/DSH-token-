# 积累日志

每次更新 skill 追加一行，最新在上。不要删除历史行；结论被推翻时在「改了什么」里写「已废弃 + 原因 + 替代规则」。

| 日期 | 来源 | 改了什么 | 影响文件 |
|---|---|---|---|
| 2026-11-28 | 同步 768 vs 列表 132 谜底 | 金蝶员工查询**按任职/岗位把同一员工展开成多行返回**：768 行对应 130 个不重复员工（ERP 内码均唯一）。旧逻辑逐行处理，前 130 行「新增」，其余 638 行匹配到刚插入的同一个人算「更新」——所以新增 130 + 更新 638 = 768，列表只有 132（130 + demo/test）。修复：同步按 ERP 内码去重（`seenEmp` 内存按内码合并，`dupTotal` 统计合并行），完成提示改为「金蝶员工 N 名（金蝶返回 X 行，同一员工多行合并 Y 行）」。以后看同步数=真实人数，不再用原始行数 | `同步员工信息.ms` |
| 2026-11-28 | 用户反馈提示太长 | 批量反审核 295 条失败原因全塞正文导致提示铺满整屏。改为**正文只放摘要**（`反审核未全部完成：成功 X 条，跳过 Y 条`），完整明细走 `createTopAlert` 的 `detail` 参数（可滚动详情区）；客户/供应商/样品列表的前端循环汇总改为只列前 3 条原因 +「…等共 N 条」。写入 frontend-conventions | `员工列表.vue`、`客户列表.vue`、`供应商列表.vue`、`样品档案列表.vue`、`frontend-conventions.md` |
| 2026-11-28 | 同步重复行问题扩围 | 员工同步的「重复插行」根因在客户/供应商/样品同步脚本中同样存在（匹配都带 `AND f_deleted = 0`）。三个脚本统一修复：匹配不限删除状态（`ORDER BY f_deleted ASC, f_updatetime DESC LIMIT 1`，优先在册行）、命中软删行则恢复（f_deleted=0）并统计 `restored`、返回文案带「恢复 N 条」。软删本身是设计（用户要求），问题是同步匹配看不见软删行 → 每次同步重插。以后凡「从外部数据源 upsert」的脚本，匹配必须覆盖软删行，命中软删行恢复而非插入 | `客户信息/同步金蝶客户.ms`、`供应商/同步供应商.ms`、`样品/同步ERP物料.ms` |
| 2026-11-28 | 同步计数与列表对不上 | 现象：同步报 768、列表只显示 132。根因：旧同步匹配过滤 `f_deleted=0`，被本地删除的 ERP 员工匹配不到 → 每次同步插入重复行，囤出 903 条（640 条软删无在册副本 + 131 条重复副本）。处理：① 同步脚本改为**不限删除状态匹配**，命中软删行则恢复（`f_deleted=0`）+ 统计「恢复 N 条」；② 一次性恢复脚本 `数据库/员工/员工_恢复软删.sql`（恢复同工号无在册副本的 640 条，重复的 131 条保持隐藏，可重复执行），已执行：在册 772 / 工号 772 无重复。判定新版是否生效：完成提示必须带「恢复」字样 | `同步员工信息.ms`、`数据库/员工/员工_恢复软删.sql` |
| 2026-11-28 | 清空关联用户不生效（二次修复） | 上一版把 `f_userid: uidLong` 放进 `db.table().update()` 后仍清不掉，根因：**magic-script 的 `db.table().update()` 跳过 null 字段**（null=不更新）。修复：编辑分支改用原生 `db.update("UPDATE lims_employee SET ... f_userid = #{uidLong} ...")`，显式写入 NULL；绑定变量全部顶层声明。坑位记入 `backend-magic-api.md` §3 | `编辑.ms`、`backend-magic-api.md` |
| 2026-11-28 | 用户：清空关联用户保存不生效 | 原 F1 规则"f_userid 空值不写"导致页面清空关联用户后保存仍保留旧绑定。改为**按传入值覆盖写入**：编辑时 `saveData.f_userid = uidLong`（空传即 null 清空）；新增时非空才写。前端 payload 一直传 `f_userid: form.f_userid || ''`，无需改 | `编辑.ms` |
| 2026-11-28 | 用户纠正：不是跳过而是"先执行后抛异常" | 批量删除/状态流转语义修正：**能执行的先执行并落库提交，执行不了的作为异常提示（code 201 + 原因明细）**，而不是静默跳过/不提示。员工 `删除.ms`/`审核.ms`：不再"有不能执行的就不删"，改为先执行可用子集、提交后若有跳过明细返回 201（全部不能执行也 201）；前端列表 `code!==200` 显示 error（含"成功 X 条"文案），`deletedCount/updatedCount>0` 仍刷新列表；客户/供应商/样品列表逐条循环汇总后，有跳过即 error 提示。编辑页删除/状态变更收到 201 显示 error | `删除.ms`、`审核.ms`、`员工列表.vue`、`员工编辑.vue`、`客户列表.vue`、`供应商列表.vue`、`样品档案列表.vue`、`business-rules.md` |
| 2026-11-28 | 用户定：删除改跳过式 | 批量删除不再"一条不删"整体拒绝：能删的删，删不了的留下并说明原因（与状态流转跳过语义一致）。员工 `删除.ms` 改为服务端跳过式（逐条判定：被委托单引用/状态非 A/D → 记入 skippedDetails，其余事务软删，返回 deletedCount/skippedDetails）；列表页删除去掉前端整批预检，0 条时按 warning；编辑页按 deletedCount 判断是否跳回。客户/供应商/样品列表的逐条删除循环改为失败不中断、最后汇总成功/跳过 | `删除.ms`、`员工列表.vue`、`员工编辑.vue`、`客户列表.vue`、`供应商列表.vue`、`样品档案列表.vue`、`business-rules.md` |
| 2026-11-28 | 删除提示乱码 + 显示工号 | 提示出现"员工 2（1）/员工 O（N）"乱码，根因：**magic-script `split()` 是正则语义**，`'123\|test'.split('\|')` 按每个字符拆开（'\|'=正则或）。修复：不再用 `\|` 拼键，改对象 map 归组；提示改为「员工工号 NO1000（daodao）已被委托单 WT..、WT.. 引用」，工号在前便于识别。坑位记入 `backend-magic-api.md` §3 | `删除.ms`、`backend-magic-api.md` |
| 2026-11-28 | 用户反馈删除提示看不懂 | 员工删除的委托引用提示原来只列委托单号（"【WT..】已关联委托单"），看不出是哪个员工被引用。改为按员工归组：`员工 姓名（工号） 已被委托单 单号1、单号2 引用`，并注明"本次未删除任何数据"。以后所有引用类提示统一用「实体+标识 → 引用单据+单号」对照格式 | `删除.ms` |
| 2026-11-28 | 用户定：列名与数据库注释一致 | 列表列头/平台字段名称必须与 `COMMENT ON COLUMN` 逐字一致。前端 FIELD_LABELS 按 24 列注释全量对齐（补 ERP单据状态/更新人/更新时间/创建组织/审核人/审核时间/删除标记，修正 修改人→更新人）；默认列与自动插入列的「单据状态」改绑 `f_status`（库注释「单据状态」），`f_erp_status` 单独成列叫「ERP单据状态」；编辑页状态条取 `f_status`。平台模型需刷新字段、列方案手动别名要改回注释名 | `员工列表.vue`、`员工编辑.vue`、`frontend-conventions.md` |
| 2026-11-28 | 用户定启用/禁用按钮灰显规则 | 启用/禁用独立轴不跟单据状态联动，但按「是否已是目标状态」视觉灰显：勾选行全部已启用 → 启用灰显；全部已禁用 → 禁用灰显；混合或字段未知 → 两个都亮。列表 isActionEnabled 对 enable/disable 单独判断（getDisabledFlag），不登记 ACTION_ENABLE_STATUS | `员工列表.vue` |
| 2026-11-28 | 用户定：启用轴与删除/操作解耦 | ① **启用/禁用按钮不受单据状态限制**（原 ACTION_ENABLE_STATUS 把 enable/disable 限定 A/D 导致灰显，已移除）；② **禁用不影响删除**（中途加的"禁用不可删"已按用户更正撤销）——删除只看单据状态 A/D + 引用，来源、是否启用均不看 | `员工列表.vue`、`员工编辑.vue`、`删除.ms`、`客户删除.ms` |
| 2026-11-28 | 用户定启用状态单轴 | 「本地停用 + ERP 禁用」两轴合并为**单一字段 `f_local_disabled`**（启用/禁用）：同步员工信息.ms 改为写 f_local_disabled（FForbidStatus=B→true、A→false；单据状态 f_status 直接取 FDocumentStatus 原值，不再折 D）；分页查询不再把本地停用折成 f_status=D；列表/编辑页「是否启用」只读 f_local_disabled，取消"本地停用"说法；审核反审核的禁用校验只看 f_local_disabled。ERP 员工也可本地改启用状态（下次同步会以 ERP 为准覆盖，用户接受"很少变动"）。注：列表「是否启用」列要显示，需在平台员工列表模型里加入 f_local_disabled 字段 | `同步员工信息.ms`、`分页查询.ms`、`审核.ms`、`员工列表.vue`、`员工编辑.vue`、`business-rules.md` |
| 2026-11-28 | 用户扩围：删除口径覆盖所有基础资料 | 「员工删除不看来源」扩为**所有基础资料统一**：员工/客户/供应商/样品档案的删除一律只看单据状态（A新建/D重新审核）+ 下游单据引用，去掉来源限制（原"仅本地来源可删"整体作废）。后端改 3 个删除脚本（客户删除/供应商删除/样品删除），前端统一 `canDeleteMaster`（母版 + 6 页 + 4 页副本）并清理相关文案；检验类别等本就无来源限制 | `客户删除.ms`、`供应商/删除.ms`、`样品/删除.ms`、`limsStatus.母版.js`、客户/供应商/样品/委托/收样/检验类别 页面、`business-rules.md` |
| 2026-11-28 | magic-script 运行期坑 | 反审核报「校验记录失败：找不到函数String(String)」——magic-script 无 `String()` 函数，`String(record.f_erp_forbid || '').toUpperCase()` 改 `('' + record.f_erp_forbid).toUpperCase()`。坑位记入 `backend-magic-api.md` §3（与 `typeof` 同类） | `审核.ms`、`backend-magic-api.md` |
| 2026-11-28 | 用户定删除口径 | 员工删除**不再限制来源**（原"仅本地来源 f_source='L' 可删"作废），只看单据状态（A新建/D重新审核）+ 其他单据引用（委托单引用检查）。后端 `删除.ms` 去掉来源分支；列表/编辑页 `canDeleteMaster` 改为只看状态；提示文案去掉"本地来源"。客户/供应商/样品维持原来源口径不变 | `删除.ms`、`员工列表.vue`、`员工编辑.vue`、`business-rules.md` |
| 2026-11-28 | 用户定批量状态语义 + 反审核禁用规则 | 批量状态操作改为**跳过式**（与 WMS 样板"整体拒绝"不同）：只处理状态符合条件的记录，其余跳过不变。用例：全选 20 行反审核 → 仅 C 已审核反审核成 D，A/B/D 不动。**反审核额外跳过禁用记录**（f_local_disabled 或 f_erp_forbid='B'，需先启用）。后端返回 updatedCount/skippedDetails，前端 0 条更新按 warning 提示。另修两处：① 审核.ms 状态机补 B→D（漏抄样板，导致反提交被整批拒）；② 列表页补 onRowDoubleClicked（双击行打开编辑页）；③ 列表页 PAGE_KEY 改 `_pc.pageKey` 并补 `_pc` 导入（之前写死 pageKey 导致列方案/初始搜索异常、列表空） | `审核.ms`、`员工列表.vue`、`员工编辑.vue`、`business-rules.md` |
| 2026-11-28 | 用户要求按样板改造 | 新增权威样板目录 `D:\OneDrive\Desktop\雪琪\样板示例\`（前端样板 采购订单列表/编辑.vue，后端样板 保存/删除/状态更改/详情 .ms），员工模块整体对齐：① 后端统一**纯脚本体 .ms（无 JSON 元数据头）**，11 个员工脚本全部去掉头部；返回统一 `{code,msg,data}`；入参统一顶层字段（`f_id` 逗号串/数组、`f_status` 目标状态），不包 Model；`StpUtil` 空登录返回 401；用户ID `asLong()`；删除/审核逐条校验整体拒绝。② 前端抄样板：列表按钮顺序 过滤/刷新/新增/提交▼/审核▼/删除/启用/禁用/…/退出，编辑 返回/保存/提交▼/审核▼/删除/…/退出；**视觉置灰 readonly-btn 可点、点后给业务提示**（替换原 真 disabled+tip）；关键接口常量 `SUBMIT_API=/Zuoir/LIMS/employee/audit`、`DELETE_API`、`UPDATE_STATUS_API`。③ 删除修文案为 新建/重新审核；列表编辑路由修正 `limsemployeeeditac9a2` | `后端/员工/*.ms`、`员工列表.vue`、`员工编辑.vue`、`frontend-conventions.md`、`backend-magic-api.md` |
| 2026-11-28 | 运行期踩坑修复 | ① 空 body 时 `JSON.parse(body)` 得 null，`data.f_id` 报 `target is null` → 删除/编辑/审核/修改状态 补 `(param != null) ? param : {}` 兜底。② 请求体仍按 Model 包裹 / 空请求体时返回 400 → 删除/编辑/审核/修改状态 补 `Model` 包裹 + `param` 三层取参，400 时回显 `body/param`。③ **magic-script 不支持 `typeof`**：`typeof param === 'object'` 报「期待 ')'」→ 全部改回 `(param != null) ? param : {}`。坑位已记入 `backend-magic-api.md` §3 | `删除/编辑/审核/修改状态.ms`、`backend-magic-api.md` |
| 2026-11-28 | 用户纠正：文件纪律 | 停止为已有接口建 `_待贴脚本.txt` 副本（删除 编辑/详情查询/审核 三份副本）；4 个新增接口脚本统一改为 `.ms` 纯脚本体（按手机号自动绑定/userList/userInfo/userMatch）；前端只 `.vue`、后端只 `.ms`；不擅自改平台接口名/显示名（撤销此前"改 userMatch/userInfo 显示名、下线 batchBind"的建议）；交付只报改动文件清单，粘贴/建接口由用户处理。写入 SKILL 铁律 13 | `SKILL.md`、`backend-magic-api.md`、`collaboration.md`、`后端/员工/*`、`内部_项目资料索引.md`、`待粘贴清单`、`project-status.md` |
| 2026-11-28 | 用户要求放开员工提交审核 | 「主数据提交/审核始终置灰」废弃（用户：我自己会建员工，需要提交审核）：新增 `employee/audit`（提交 A/D→B、撤销 B→A、审核 B→C、反审核 C→D；审核写 f_reviewer/f_reviewtime，撤销/反审核清空；事务两轮预检），列表/编辑页接线放开；B/C/Z 编辑页只读；save 新增写 `f_source='L'`（修复本地新建员工来源为空、无法删除）；edit 页保存后 `hasSavedId` 即可提交 | `后端/员工/审核.ms`、`编辑.ms`、员工列表、员工编辑、`business-rules.md`、`frontend-conventions.md`、`待粘贴清单` |
| 2026-11-27 | 用户纠正：接口不重复新增 | 员工后端定为一接口一文件：保存两版（A1 `f_local_disabled` + F1 `f_userid`）合并进 `编辑.ms`，详情两版合并进 `详情查询.ms`，6 个重复/历史文件移入 `_废弃/`；后续只有新增接口才新增脚本文件（本轮新增 4 个待贴脚本：autoBindByPhone/userList/userInfo/userMatch），改已有接口一律改原 `.ms` | `后端/员工/*`、`backend-magic-api.md`、`内部_项目资料索引.md`、`待粘贴清单_2026-11-27.md` |
| 2026-11-27 | 用户要求 | 「测试后再交付」写入硬约束：后端/SQL 先复现再修再验证，空值/边界必跑；本地无 magic-script 运行时须说明边界并约定页面回归 | `SKILL.md`、`collaboration.md` |
| 2026-11-27 | 软删 + token 清理 | 员工删除由 `db.table().delete()` 改软删 `f_deleted=1`，事务回滚实测 UPDATE 1/回滚恢复 0；员工列表补默认过滤 `lims_employee.f_deleted=0`，详情 SQL 加 `f_deleted=0`；20 个 `.ms`（后端 10 + 现状导出 10）的 bearer JWT headers 统一改为 `[ ]`，JSON 头 20/20 校验通过 | `后端/员工/删除.ms`、员工列表、详情查询、20 个 `.ms`、`business-rules.md`、`collaboration.md` |
| 2026-11-27 | 员工接口全面审计 | 已修：详情空 f_id/uidBind、autoBind 空 id、batchBind 空 empId、分页查询 f_phone 未声明/pageSize 别名、修改状态空 fid；合并 save 两版（A1 f_local_disabled + F1 f_userid）。待确认：同步脚本待部署 | `后端/员工/*`、`business-rules.md` |
| 2026-11-27 | 员工详情空外键实测 | 实库 `lims_employee.f_userid` 为 bigint：771 条 NULL、1 条有效（889469322198520133）；`CAST('' AS bigint)` 复现原报错；非空 ID 查 `base_user` 正常。根因：bigint NULL 经 magic-script 绑定变空串，`!= null` 挡不住；修复为先判 `('' + uidBind).trim() != ''`。已测试再交付 | `backend-magic-api.md`、`后端/员工/详情查询_待贴脚本.txt` |
| 2026-11-27 | 员工详情报错 | 员工未绑定用户时 `f_userid=''`，详情查询只判 `!= null`，`CAST('' AS bigint)` 报「无效的 bigint 输入语法」。修复：先 `('' + uidBind).trim() != ''` 再查；已记入必查坑位 | `backend-magic-api.md`、`后端/员工/详情查询_待贴脚本.txt` |
| 2026-11-27 | 实库核对员工同步 | 772 条员工全为 ERP 来源，`f_erp_status/f_erp_forbid` 全 NULL（新版同步脚本未部署），`f_local_disabled` 453 false/319 true。修复：ERP 行 `f_erp_status` 为空显示「未同步」，不回退 `f_status`（否则本地停用 D 会显示成「重新审核」）；是否启用列需把 `f_local_disabled` 加入列表模型才能取数 | `business-rules.md`、`project-status.md`、员工列表、员工编辑 |
| 2026-11-27 | 用户纠正：两轴不能混 | `f_status` 是有效状态（禁用折成 D），不能当单据状态；单据状态改读 `f_erp_status`（A新建/B已提交/C已审核/D重新审核/Z已作废）；是否启用 = `f_local_disabled` 或 `f_erp_forbid='B'`。员工列表/编辑已改 | `business-rules.md`、`frontend-conventions.md`、员工列表、员工编辑 |
| 2026-11-27 | 单据状态文案核对 | **已废弃（同日被上一条取代）**：曾定 新建/待审核/已审核/已停用/已作废；用户明确要 新建/已提交/已审核/重新审核/已作废，且单据状态与是否启用分开 | `business-rules.md`、员工列表、员工编辑 |
| 2026-11-27 | 平台字段名实测 + A4 执行 | 改 `lims_employee.f_source` 注释后，平台名称与标题均自动跟随；随即执行 A4，四张表 30 列注释收口为短名（含 f_status=状态、f_local_disabled=本地停用），回读核对通过 | `database-deploy.md`、`数据库/公共/A4_字段显示名规范.sql` |
| 2026-11-27 | 实库连接实测 | `config.txt` 第一行带中文前缀+全角冒号，需剥离后做 pgpass；Windows 下 `psql -c` 传中文报 GBK/UTF8 编码错，改 UTF-8 `.sql` + `PGCLIENTENCODING=UTF8 -f`；已把 `lims_employee.f_source` 注释改为「来源」作为平台同步验证样本 | `database-deploy.md` |
| 2026-11-27 | 平台字段名过长 | 平台建模把 DB `COMMENT ON COLUMN` 原样当字段名；A1 长注释导致字段名整句。规则：COMMENT 只写短中文名；新增 A4 脚本统一四表短名，平台侧仍需在字段属性配置里改/重新同步 | `database-deploy.md`、`数据库/公共/A4_字段显示名规范.sql` |
| 2026-11-27 | 用户要求 | 数据字典改为持续维护：DDL 执行后同批更新字典；当前 v1.0 过期（缺 A1/A2/A3/F5/P0 列）；重生成前先整改脚本硬编码口令与 python 依赖 | `database-deploy.md` |
| 2026-11-27 | 数据库字典核对 | 字典 v1.0 的 `lims_employee` 只有 18 列，未收录 A1 六列（`f_local_disabled/f_source/f_erp_id/f_erp_status/f_erp_forbid/f_sync_time`）；`f_status_erp` 是接口计算字段、非物理列。结论：不是数据库缺列，是字典过期 + 列表模型未暴露字段；字典需重生成（脚本硬编码口令需先整改） | `project-status.md` |
| 2026-11-27 | 员工编辑状态条实测 | 沙箱不加载 `ant-tag` 全局样式（标签显示为纯文本）；改为自定义 `.status-tag/.status-*` + 列表内联样式。单据状态条取 `f_status_erp || f_status`（A新建/B待审/C已审核/D ERP停用），不再显示「启用」；「是否启用」独立 | `frontend-conventions.md`、员工编辑、员工列表 |
| 2026-11-27 | 员工编辑页术语定稿 | 核对同事 WMS：她用「单据状态」+「是否启用」+列表「状态」，无「数据状态/使用状态」。定稿：界面按同事叫法；内部文档继续用数据状态/使用状态描述两条轴；数据状态只取 `f_status`，不被本地停用覆盖 | `business-rules.md`、员工编辑页、员工列表 |
| 2026-11-27 | 员工列表样板验证 | 用户确认「主数据列表 v1.1」可用：分隔线=刷新后/新增后/启用组后/审核组后/选项前；列表删除不标红；下拉点本体执行主操作；置灰用真 disabled + tip + 外层点击兜底；删除「金蝶同步预览/测试金蝶连接」两个测试项 | `assets/toolbar-templates.js`、`frontend-conventions.md` |
| 2026-11-27 | 吸收旧 skill `.trae/skills/zuoir-lims-module` | 核对代码后吸收：pageKey/EDIT_PAGE_KEY/closeTarget 约定、FORM_FIELDS 与保存白名单分离、雪花 ID 全字符串、onlyAvailable/onlyEnabled、magic-script API 表（db.page/db.table/IdUtil/Model 包裹）、workflow action 形态、员工文案例外、SQL 执行分工与 PGPASSFILE 方式、坑位清单 | `frontend-conventions.md`、`backend-magic-api.md`、`business-rules.md`、`database-deploy.md`、`collaboration.md` |
| 2026-11-27 | 建立 skill | 初始化 SKILL.md + references（项目状态、业务口径、前端、后端、协作）+ assets/按钮模板；建 `database-deploy.md` | 全部 |

## 一、吸收旧 skill 时的核对记录（2026-11-27）

逐条验证过才吸收，验证方式为读代码/文档：

| 旧结论 | 验证结果 | 处理 |
|---|---|---|
| psql 路径 `D:\Program Files\PostgreSQL\15\bin\psql.exe`、PGPASSFILE 方式 | 路径存在；`数据库/config.txt` 含 pgpass 行 | 吸收到 `database-deploy.md` |
| SQL 由助手执行、`.ms`/`.vue` 由用户贴 | 《待粘贴清单》写明"数据库脚本由助手执行，无需你再跑 SQL" | 吸收，补"执行前说明、执行后核对、凭据不落盘" |
| `db.page` / `db.table().primary().update` / `IdUtil` | `仓库/分页查询.ms`、`仓库/编辑.ms`、`供应商/修改状态.ms` 等实际使用 | 吸收到 `backend-magic-api.md` §4 |
| `data.Model` 包裹兼容 | `供应商/修改状态.ms`、`员工/修改状态.ms` 有实现 | 吸收到 §3 |
| workflow 用 `{f_ids, action}` | `委托样品/流转.ms`、`收样单/流转.ms` 第 89 行起 | 吸收，注明另有一种 `{f_ids, f_status}`（仓库/委托单） |
| 四类主数据返回 `f_status_erp/f_available/f_source_text` | 客户/员工/供应商/样品的分页与详情均有实现 | 吸收到 `business-rules.md` §2 |
| `onlyAvailable / onlyEnabled` | 供应商、检验类别分页查询有实现 | 吸收到 `frontend-conventions.md` §6 |
| 员工文案保持 A启用/B停用/C已审核/D禁用 | 《待粘贴清单》注意事项第 3 条 | 吸收为文案例外 |
| pageKey/EDIT_PAGE_KEY/closeTarget | `委托信息列表.vue` L211/L507、`委托信息编辑.vue` L424/L733 | 吸收到 `frontend-conventions.md` §4 |
| 列表 `row-key` 一律 `f_id` | **不成立**：仓库/客户/供应商/检验项目用 `f_id`，委托/委托样品/收样单/员工/样品档案/样品明细/指导书/检测类别用 `f_index` | 修正为"按页面现有约定，单据列表 f_index、主数据/合并 f_id" |
| "回复只报路径，不重复贴整段代码" | 与当前工作方式冲突：用户要把完整代码粘到平台外部工具 | **不吸收**；维持"交付完整文件内容" |
| "G1 与售后方向未确认前不得改动相关代码" | 已过时：G1 已定义并排入 P0（总排期 v1.3），售后 C2 仍挂起 | 修正为"G1 按 P0 排期推进，售后 C2 未确认前不动 F5" |
| "A1 只改四个同步脚本，不得触碰委托/收样等" | 批次约束，A1 代码已完成待部署 | 不写入长期硬约束，保留在项目状态 |
| 2026-11-26 前"SQL 连接方式/部署顺序" | 与《待粘贴清单 2026-11-27》《总排期表 v1.3》一致 | 吸收并按最新文档更新顺序 |

## 二、待观察（未确认，勿当规则执行）

| 事项 | 现状 | 升级条件 |
|---|---|---|
| 员工列表状态文案 | 二期回退为 A 启用 / B 停用 / C 已审核 / D 禁用，与主数据统一文案不一致 | 用户再次确认后，统一到 `limsStatus.母版.js` 或写死为例外 |
| `ERP物料同步接口.ms` 旧副本 | 仍是旧状态逻辑，不识别 `f_local_disabled` | 平台侧停用或按 A1 口径重写后，从待观察移除 |
| 平台是否支持自定义公共模块（状态母版 import） | 当前用"母版整段复制进页面" | 平台确认支持后，改为单份 import 并更新 `frontend-conventions.md` |
| 前端选择器提交 ID | 客户未答复，仍传名称 | 客户确认后补入 `business-rules.md` 与页面改造清单 |
| 工具栏三种置灰机制 | 真 disabled+外层点击提示 / 真 disabled 无提示 / 视觉置灰可点并存 | 改到某页时按该页既有机制统一；单据页目标为同事口径（视觉置灰+点击提示），落地后登记 |

## 三、更新纪律

1. 先判断归属：通用知识不写；本项目特有的、猜不出来的才写。
2. 一条规则只写一处，其他文件引用它，避免多处漂移。
3. 被推翻的旧结论不删除，标注「已废弃（日期、原因、替代规则）」。
4. 每次任务产生新口径/新坑/新范式，当次更新对应 reference，并在此追加一行：日期、来源、改了什么、影响文件。
5. 结构性调整（增删 reference、改判型口径）同时更新 `SKILL.md` 的资源清单与自检项。
