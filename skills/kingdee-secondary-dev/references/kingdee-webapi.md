---
name: kingdee-k3cloud-webapi-dev
description: 金蝶 K3Cloud（星空）WebAPI 开发与排障指南。覆盖 ExecuteBillQuery、Push、Save（含直接 Save PRD_INSTOCK 多行、按物料拆成多张入库单）、Submit/Audit、View、QueryBusinessInfo 的报文格式与常见坑，生产入库/生产汇报单/扫码记录单的业务字段、直推与记录单链、条码账本与余量映射，Zuori magic-script 编写铁律与回读验收方法。当任务涉及金蝶接口拼接、字段探测、下推/保存失败、同物料多分录、按物料拆单、操作员回写、扫码入库或 magic-script 报错时使用本技能。
agent_created: true
---

# 金蝶 K3Cloud WebAPI 开发（含 Zuori magic-script）

## 红线（动手前确认）
- 只连接测试账套；生产账套或禁用 dbid 不碰。只用 WebAPI（`ExecuteBillQuery`/`Save` 等），**绝不直连数据库**（只读 SELECT 也不行）。
- 写操作须有甲方授权 + 废单方案：写失败/写重复/填错必须按 FID 用 Delete 清理；不删他人单据；测试后按 FID 删净并留痕。
- 本地改脚本不算生效：`.ms` 必须贴回 Zuori 发布；`.vue` 必须贴进表单设计的“代码设计”。
- 不猜字段、RuleId、FormId：先从元数据与历史成功单拿证据。
- 不写无历史证据的定制字段（如 `F_UNW_Entity_vb1`、`F_UNW_Integer_2om`），除非在历史单/源码查到确实由链路自动生成。

## 工作流（按序执行）
1. **定范围**：确认目标 FormId、动作（query/push/save/submit/audit）、账套与组织。
2. **查元数据**：`QueryBusinessInfo` 拿 Entry（Key/TableName/EntryName）与 Field（Key/FieldName/PropertyName/MustInput/LookUpObjectFormId）。
3. **抄成功单**：`ExecuteBillQuery` 找历史已审核单 → `View` 取整单结构 → 从 `FEntity_Link.RuleId` 记下真实下推规则；同时查 `BOS_ConvertRule` 该源→目标是否有规则。
4. **选链路**：
   - 有转换规则 → Push → Save 补齐校正 → Submit/Audit。
   - 无转换规则（如 `PAEZ_YPGD_SCRK → PRD_INSTOCK` 实测报“没有可用的转换规则”）→ **直接 Save 目标单 + 手写 `FEntity_Link`**，原系统同款（`ScanCloudService.PrdInStock` 也是取记录单行后直接 `SCBillSave("PRD_INSTOCK", …)`）。
5. **回读验收**：按 FID 查回真实分录数、数量、批号、仓库、班次、操作员；不符必须带告警，**严禁用前端值拼“成功”消息**。
6. **收尾**：按 FID 删废单；错误前缀/返回带版本标记确认生效；登记切换清单。

## 报文与解析
| 动作 | 报文/要点 |
|---|---|
| 登录 | `AuthService.ValidateUser.common.kdsvc`，`parameters:[dbid,user,pwd,lcid]`（扁平数组）；`LoginResultType==1` 成功；失败可能返回中文文本，先判是否 `{` 开头 |
| 查询 | `DynamicFormService.ExecuteBillQuery.common.kdsvc`，body `{"parameters":["<查询JSON字符串>"]}`；查询 JSON：`FormId/FieldKeys/FilterString/OrderString/TopRowCount/StartRow/Limit/SubSystemId`；返回二维数组 |
| Save | `parameters:[FormId, "<Model JSON字符串>"]`；可带 `NeedUpDateFields`、`IsDeleteEntry`、`IsVerifyBaseDataField`；Model 带 `FID`=更新，不带=新建；**直接 Save 多行必须带完整参数**（见下节） |
| Push | `parameters:[源单FormId, "<JSON字符串>"]`；JSON 含 `Ids`/`EntryIds`/`RuleId`/`IsEnableDefaultRule`/`CustomParams`/`IsDraftWhenSaveFail` |
| Submit/Audit/UnAudit/Delete | `parameters:[FormId, "{\"CreateOrgId\":\"0\",\"Numbers\":\"\",\"Ids\":\"内码\"}"]`（第二参是 JSON 字符串；传数组会报“接口参数data格式错误”） |
| View | 参数 `{"Id":FID,"CreateOrgId":0}`；整单值在 `Result.Result`，能看 EBQ 查不到的 `_Id` 列 |
| QueryBusinessInfo | `parameters:["{\"FormId\":\"PRD_INSTOCK\"}"]`；返回 `Result.NeedReturnData.Entrys[].{Key,TableName,EntryName,Fields[]}` |

**响应解析**：成功/错误看 `Result.ResponseStatus.IsSuccess`、`Errors[0].Message`、`SuccessEntitys[0].Id|Number`——**`SuccessEntitys` 在 `ResponseStatus` 下，不在 `Result` 下**（读错会“Push 成功却报未返回单号”）。别用字符串匹配判成功；报错文本别 `.substring(0,N)`（越界会吞掉真实错误）。

## 字段探测规范
- 写参字段名以元数据 `Field.Key`/成功单为准；二开表写参常用全大写字段名（`F_PAEZ_MATERIAL`/`F_PAEZ_QTY`/`F_PAEZ_LOT`）。
- EBQ 字段写法：标准分录 `FEntity_FEntryID`、基础资料 `FMaterialId.FNumber`；**自定义子表前缀（如 `F_UNW_Entity_vb1.xxx`）可能 EBQ 不认，改查扁平字段 `F_UNW_QTY_F74`**；物理表名不能当 FormId。
- 二开 FormId ≠ 物理表名：`PAEZ_YPGD_BarCode` 体表 `PAEZ_t_Ypgd_Entry100006`；`PAEZ_YPGD_SCRK` 体表 `PAEZ_t_Ypgd_Entry100002`。
- 基础资料写入用其业务键：员工字段用 `FStaffNumber`（不是 FNumber）；必填项先查 `MustInput`。
- `View` 是查已审核单最全的字典（含 `_Id`）；EBQ 查 `F_UNW_Base_qtr.FStaffNumber` 为 null 时改 `View` 看 `F_UNW_Base_qtr_Id`。
- 汇报单分录内码用 `PRD_MORPT` 的 `FEntity_FEntryID`，**不是工单分录内码** `FMOENTRYID`。
- EBQ filter 可直接用 `FDocumentStatus in ('A','B','C')`（实测可用），适合查条码账本/有效单。

## 单据机制与坑（实测）
- **Push 粒度**：一条源单分录 → 一条目标分录；靠 Save 去拆同一源单分录为多行（FEntryID、去 FEntryID、补 FSeq、关校验、自由行 B′ 均实测失败，不要重试）。
- **但直接 Save 目标单可以一单多行**：绕过 Push，直接 Save `PRD_INSTOCK` 并写多条分录（每箱一行、同物料同源单分录也可），带 `FEntity_Link` 指向源单分录即可。是否多行只取决于 Save 参数是否完整，不取决于 Push 规则。
- **同物料多行历史证据**：`PAEZ_YPGD_SCRK → PRD_INSTOCK` 定制链一直存在同物料多行：`SCRK00151591`（2024-12-31，2 行 80/340，记录单 `YF202412310035` 21 行，17 行施伟 + 4 行 FBZRY 空，按“物料+FBZRY”分组）；2023-2024 早期逐箱一行。记录单行不直接生成入库单行，合并/展开发生在记录单→入库单，由插件/SCBillSave 完成。
- **落暂存补字段**：`IsDraftWhenSaveFail:'true'` → 状态 Z、**单号是空格**（必须按 FID 定位）→ Save 补批号/仓库/数量 → 转正式单 → 按 FID 重取正式单号。
- **Save 局部更新**：`IsDeleteEntry:false` + `NeedUpDateFields:[...]`（**不加 `FEntity.` 前缀**，加了静默不生效）+ `Model:{FID,...}`；不要把表头字段塞进补分录的 `NeedUpDateFields`，会触发整单校验（仓库/库存状态必填误报）。表头字段单独一次 Save。
- **新增分录不能带 `FEntryID`**（`FEntryID:0` 会被当“更新内码 0 的行”静默忽略）；更新已有分录才带真实 `FEntryID`。
- **不存在的字段直接报错**：`PRD_INSTOCK` 明细没有 `FQty`，只有 `FMustQty/FRealQty/FBaseRealQty`。
- **`IsVerifyBaseDataField:'true'` 有副作用**：按编码校验物料会报“不存在”（组织分配问题），不要盲开。
- **跳源单直建 PRD_INSTOCK**：不写 `FEntity_Link` 或字段不全时会报“生产订单不存在/车间不一致”；走 `PRD_MORPT` 下推或按工单类型分流（`FBillType.FNumber='SCDD03_SYS'` → 规则 `PRD_MO2INSTOCK`），或按原系统字段结构直接 Save 并带 `FEntity_Link`。
- **挂工作流单据不能 Submit**（否则无法审核/删改）；已审核单不能直接 Delete，先 UnAudit；A 态 Save 即累加汇报单已入库量，UnAudit→Delete 会回退。
- **必填错误看全部 Errors**：第一条“生产汇报类型必填”可能是关账期连带误报，第二条才是真因。
- **日期**：magic-script 只能用 `new Date().format('yyyy-MM-dd')`；`new java.text.SimpleDateFormat(...).format(new java.util.Date())` 会 `target is null`。读回 `F_UNW_Datetime_83g` 是 ISO 串如 `2026-12-18T20:08:00`。

## 按物料拆单 / 整批扫码记录（GetMORPT V12 实测口径）

- **规则归属后端**：用户要求“不同物料分别生成入库单、同物料多箱合并”时，拆单分组必须在 Zuori `.ms` 的 `saveBatch` 内完成；Vue 只负责把整批 `Entries` 一次提交。不要用前端按物料循环 N 次请求冒充后端规则，否则接口直调会绕过规则，且每次请求生成一张扫码记录单。
- **目标形态**：一次混合批次 → 1 张 `PAEZ_YPGD_SCRK`（逐箱 N 行）+ M 张 `PRD_INSTOCK`（M=物料数）；多张入库单表头 `F_PAEZ_SMJLNO` 共享同一记录单号；同一物料的订单/批号/仓库维度可在该物料单内形成多条分录。
- **当前项目实现**：`D:\ai\代码\接口脚本\在用\永锋APP-Zuori-GetMORPT-全功能合并版.ms`，搜 `V12 按物料拆单` / `matListKeys`；版本标记 `[按物料拆单-一物料一单-20261223h]`。前端为 `D:\ai\代码\页面\永锋APP-扫码汇报-全功能合并版-代码设计版.vue` 的 `submitAll()`，必须保持一次 `action:"saveBatch"`。
- **发布生效判据**：`.ms` 贴回 Zuori GetMORPT 并发布、`.vue` 贴入表单代码设计并保存；返回必须带 h 标记。只看到“一物料一单”不能证明后端新版生效——若前端把每个物料拆成单独请求，旧后端也会生成同形单据。
- **架构误判信号**：一次页面“统一提交”后出现多张 `PAEZ_YPGD_SCRK`，且与入库单一一对应、创建时间相差 1–3 秒，优先检查 Zuori 中 Vue 是否仍是旧的 `matGroups` / `for (...) fetch(saveBatch)` 循环版。
- **最小混合回归（2026-12-23 19:00 已通过）**：箱 `202612210002001`（`2001020602` ×1，源 `118178/193130`，YF102）+ `202612010011013`（`3001020811` ×5，源 `120810/219459`，YF103，批号 `202612`）。实测 `SCRK00346604/605`（FID `706197/706198`）为 2 张 C 态入库单、各 1 条分录，共享记录单 `YF202612230010`（FID `349520`，A 态 2 行）；占用变为 `193130=1`、`219459=215`。
- **完整交接经验**：`D:\ai\永锋APP-交接文档\03-SCRKBILL整单提交-攻关经验速查.md` 第十节；当日原始证据和清理记录看 `D:\ai\.workbuddy\memory\2026-12-23.md`。

## 直接 Save PRD_INSTOCK（一单 N 行，每箱一行）
- **完整 Save 参数（照 `SCBillSave`，缺一不可）**：

```json
{
  "Creator": 0, "NeedUpDateFields": [], "NeedReturnFields": [],
  "IsDeleteEntry": false, "SubSystemId": "",
  "IsVerifyBaseDataField": "false", "IsEntryBatchFill": "false",
  "ValidateFlag": "true", "NumberSearch": "true",
  "InterationFlags": "", "IsAutoSubmitAndAudit": false,
  "ValidateRepeatJson": true, "Model": { "FID": 0, "...": "..." }
}
```

  - **缺 `IsEntryBatchFill:'false'` 会被静默吞成 1 行**（实测 2 行只存 1 行；补全后 5 行全存）。
  - 写成功判据：`ResponseStatus.IsSuccess` 且 `SuccessEntitys[0].Id` 为新 FID；随后 Submit→Audit 到 C 态。
- **表头**：`FBillType:{FNumber:'SCRKD01_SYS'}`、`FDate`、`FStockOrgId`、`FPrdOrgId`、`FOwnerTypeId0:'BD_OwnerOrg'`、`FOwnerId0`、`F_UNW_Datetime_83g`（班次，必填）、`F_PAEZ_SMJLNO`（扫码记录单号）。
- **分录**：`FInStockType:'1'`、`FIsNew:false`、`FProductType`、`FMoId`、`FMoEntryId`、`FMoEntrySeq`、`FMOMAINENTRYID`、`FSrcBillType:'PRD_MORPT'`、`FSrcInterId`（汇报单 FID）、`FSrcEntrySeq`、`FSrcBillNo`、`FSrcEntryId`、`FMaterialId`、`FISBACKFLUSH`、`FMustQty/FRealQty/FStockRealQty/FBaseRealQty/FBasePrdRealQty`、`FOwnerTypeId/FOwnerId`、`FKeeperTypeId/FKeeperId`、`FStockId`、`FWorkShopId1`、`FLot`、`FMoBillNo`、`FUnitID/FBaseUnitId/FStockUnitId`、`FStockStatusId:'KCZT01_SYS'`、`FBZRY`、`F_PAEZ_APPNOTE`（箱码）、`FEntity_Link`。
- **FEntity_Link 写法**：

```json
[{ "FEntity_Link_FRuleId": "PRD_MORPT2INSTOCK",
   "FEntity_Link_FSTableName": "T_PRD_MORPTENTRY",
   "FEntity_Link_FSBillId": 汇报单FID,
   "FEntity_Link_FSId": 汇报单分录内码,
   "FEntity_Link_FBasePrdRealQtyOld": qty,
   "FEntity_Link_FBasePrdRealQty": qty }]
```

- **回滚顺序**：`UnAudit` 入库单 → `Delete` 入库单 → `Delete` 扫码记录单 → 汇报单 `FStockInQuaSelOty` 自动回退、箱码账本归零。
- **反例**：2023/2024 老单 `FSrcInterId/FSrcEntryId` 指源单分录而非记录单分录；记录单与入库单的关联看表头 `F_PAEZ_SMJLNO`。

## 扫码记录单 PAEZ_YPGD_SCRK（逐箱一行）
- 表头最小写参：`{FID:0, F_PAEZ_Date, F_PAEZ_OrgId:{FNumber:'YF'}, F_PAEZ_AppItem:{FNumber:'YFSCRK'}, FEntity:[...]}`。
- 分录体表 `PAEZ_t_Ypgd_Entry100002`，字段全大写：`F_PAEZ_MATERIAL`、`F_PAEZ_QTY`、`F_PAEZ_LOT`（空也 `{}` 占位）、`F_PAEZ_INSTOCK`、`F_PAEZ_UNITID`、`F_PAEZ_BARCODE`、`F_PAEZ_SRCBillNo`、`F_PAEZ_SRCBILLID`（汇报单 FID）、`F_PAEZ_SRCEntryID`（汇报单分录内码）、`FBZRY`、`FBCDATE`（班次）、`F_PAEZ_DATETIME`。
- **插件防重语义**：命中已有记录单会报 `条码已存在，生成单据失败！`，**整批 Save 失败（不是部分成功）**。所以提交前必须用 EBQ 预检 `PAEZ_YPGD_SCRK` 是否已存在该条码，并把**全部重复**汇总返回（第 N 箱 + 箱码 + 已有记录单号，code=201 中文提示）；记录单保存失败若含“条码已存在”同样转 201。
- 箱码标签 `PAEZ_YPGD_BarCode` 字段：`F_PAEZ_BarCode`、`F_PAEZ_Material.FNumber`、`F_PAEZ_Qty`、`F_PAEZ_Lot_Text`、`FPHLX`、`F_PAEZ_UnitID.FNumber`、`F_PAEZ_SourceBillNo`、`F_PAEZ_SourceBillId`、`F_PAEZ_SourceEntryId`、`F_PAEZ_OrgId.FNumber`、`F_UNW_Base_qtr`。
- 批号规则 `FPHLX`：1→`yyyy`，2→`yyyyMM`，3→`yyyyMMdd`；`F_PAEZ_Lot_Text` 非空优先。
- 页面配合：显示序号+箱码+单号，提供逐行「删除」按钮（前端 `removeRow` 从 `rows` 中 splice，提交时只送剩余箱）；失败时保留列表不清空。

## 汇报单余量 & 箱码账本
- 汇报单余量 = `FFINISHQTY - FStockInQuaSelOty - FStockInFailSelQty - FSelScrapInQty - FStockInRemadeSelQty`（`PRD_MORPT` 查询字段：`FEntity_FEntryID`、`FEntity_FSEQ`、`FMOID`、`FMOENTRYID`、`FMOENTRYSEQ`、`FMOBILLNO`、`FFINISHQTY`、`FStockInQuaSelOty`、`FSTOCKINFAILSELQTY`、`FSELSCRAPINQTY`、`FSTOCKINREMADESELQTY`、`FProductType`、`FUnitID.FNumber`、`FBaseUnitId.FNumber`、`FStockInOrgId.FNumber`、`FISBACKFLUSH`、`FWorkshipId.FNumber`）。
- 同 MO+分录可有多张汇报单（如余 3 + 余 2）：**按 FID 建 `remainMap[fid]` 逐箱累计扣减**，不要用全局 `canQty`；余量耗尽自动切同 MO 下一张汇报单；同批重复箱码要单独拦截。
- 本次数量 `qtyIn = min(前端 FinishQty, 标签剩余, 汇报单剩余)`；入满封码，下次扫同一码可接着入。
- **箱码账本口径**：`PRD_INSTOCK.F_PAEZ_APPNOTE = 箱码 AND FDocumentStatus in ('A','B','C')` 的 `FRealQty` 合计（EBQ 可查）；取消审核/删除后自动释放。

## 常用表单与字段（生产入库域）
- **PRD_INSTOCK**：表头 `FDate/FPrdOrgId/FStockOrgId/FBillType/FOwnerId0/F_UNW_Datetime_83g`(班次,必填)/`F_PAEZ_SMJLNO`(扫码记录单)/`F_UNW_CheckBox_kyb`；分录 `FEntity_FEntryID/FMaterialId.FNumber/FMustQty/FRealQty/FBaseRealQty/FLot/FStockId/FStockStatusId/FMoBillNo/F_UNW_Assistant_qtr`(组别)/`F_UNW_Integer_tzk`/`F_PAEZ_APPNOTE`(箱码账本)；子表 `F_UNW_Entity_vb1` 扫码组别信息（表 `UNW_t_Cust_Entry100230`：物料/单位/数量/组别/生产入库单分录内码/是否下推计件工资单）——**当前链路不写该子表**。
- **PRD_MORPT**：`FWorkshipId`（金蝶拼写）、`FBillType:{FNumber:'SCHBD01_SYS'}`、分录 `FReportType:{FNumber:'HBLX01_SYS'}`、`FQuaQty/FBaseQuaQty/FFinishQty/FBaseFinishQty`、`FStockInQuaSelOty`；**不要传 FStockId/FStockInOrgId**（经 `FMoId` 自动带出）；无 `FQty/FBaseQty`。
- **PRD_MO**：`FBillType.FNumber`、`FStatus`(4 开工/5 完工)、`FStockInLimitH`、`RepQuaSelQty`、`ReworkQty`；Push 条件 `StockInLimitH > RepQuaSelQty - ReworkQty`；`FStockInOrgId.FNumber`。
- **操作员回写**：`PRD_INSTOCK.F_UNW_Base_qtr={FStaffNumber:工号}`；软解析主路径 `BD_Empinfo` 按 `FName/FStaffNumber` 直查，`SEC_User.FName/FUserAccount → FLinkObject → BD_Empinfo.FPersonID` 兜底；**唯一命中才回写，查不到/多条只告警不拦截入库**（不写死映射、不兜底 demo、账号为空可留空告警）。
- **二开扫码**：`PAEZ_YPGD_BarCode` 箱码（`F_PAEZ_BarCode/Qty/Material/Lot_Text/SourceBillNo/SourceEntryId`、`FHSL` 发货数、`FCKSL` 出库数）；`PAEZ_YPGD_SCRK` 扫码记录单（行=箱码，`F_PAEZ_SRCEntryId` 指向汇报单分录、`FBZRY` 包装人员、`FBCDATE` 班次）；`PAEZ_YPGD_SSCK` 的 `F_PAEZ_AppItem` 只能用 `YFSCRK`；销售出库分录须带 `FEntity_Link` 才冲减通知单已出库量。
- **默认值（测试账套）**：仓库 `YF103`（空则补）、库存状态 `KCZT01_SYS`；生产订单上的 `XY103` 扫码单不认。

## 报错 → 根因
| 报错 | 根因 / 解法 |
|---|---|
| 元数据中标识为 X 的字段不存在 | 字段 Key 错 / 自定义子表前缀 EBQ 不认 → 查 QueryBusinessInfo 或用扁平字段 |
| 解析字段(Key:FQty...)实体不存在此属性 | 写了不存在的字段（PRD_INSTOCK 无 FQty） |
| 字段“日期”是必填项 | 日期空/格式错（magic 日期坑） |
| 请先录入入库组织(FStockInOrgId)（仓库(FStockId)） | 传了 FStockId 没给组织；汇报单正解：不传 FStockId/FStockInOrgId |
| 生产订单不存在/车间不一致 | 跳过源单直接 Save 且未带 `FEntity_Link`/源单字段 |
| 对应项目是必填项 | F_PAEZ_AppItem 没填或值不对（出库用 YFSCRK） |
| 受源单所选单据类型限制，不允许下推目标单 | 规则/单据类型错：SCDD03_SYS 用 PRD_MO2INSTOCK |
| 单据：X到单据Y没有可用的转换规则 | BOS 无对应转换规则（如记录单→入库单）→ 改直接 Save + `FEntity_Link` |
| 生产汇报类型必填 | FReportType 缺；或关账期连带误报，看第二条错误 |
| 下推不成功…参考条件3、4 | 条件3 `StockInLimitH > RepQuaSelQty - ReworkQty` 不满足 |
| 批号为空，请录入批号 | 批次管理物料 Push 未带批号 → IsDraftWhenSaveFail + Save FLot |
| 仓库/库存状态必填 | 汇报单下推后 Save 未同时写 FStockId/FStockStatusId；或把表头字段塞进了补分录的 NeedUpDateFields 触发整单校验 |
| 条码已存在，生成单据失败！ | 扫码记录单插件防重，整批失败 → 提交前 EBQ 预检并汇总全部重复提示，剔除后再提交；重测同箱前先按 FID 删净入库单和记录单 |
| 混合物料一次提交却生成多张扫码记录单 | Zuori 表单仍在运行旧 Vue 按物料循环版，前端发了多次 `saveBatch`；恢复整批 `Entries` 一次请求，并确认后端 V12 已发布 |
| 只看到一物料一单，但不确定后端是否为 V12 | 单物料请求在旧版/新版下同形；看返回 h 标记，或用两物料一次整批请求验证是否仅 1 张记录单且多入库单共享 `F_PAEZ_SMJLNO` |
| 多行 Save 只存了 1 行 | Save 参数缺 `IsEntryBatchFill:'false'` 等完整项，被静默吞行 |
| 执行失败: target is null | magic-script 空对象 / 未 import 类 / `getString` 当属性 / null 变量 |
| 接口参数data格式错误，无法解析为JSON | Submit/Audit/Delete 第二参传数组而非 JSON 字符串 |
| Range [0,300) out of bounds | 对短错误文本 substring，去掉截断 |

## magic-script 铁律（Zuori）
- 不支持自定义函数/闭包：逻辑全内联。**不支持函数多参数**：`function f(a,b,c)` 报 `期待 ')', 获得 ','`。
- 保留字别当变量名：`is/as/in/new/it/await`（如用 `is` 改 `irs`）。
- 不支持 `String + Integer/Boolean`：用 `obj.getString('k')||''`、`obj.getDouble('k')*1`（先 `containsKey`）；不用 `''+` 转 null（会得 `"null"` 传坏内码）。
- 不要 `obj.getString ? ... : obj['k']` 防御式三元 → `target is null`。
- 不支持 `var a='',b=''` 多变量声明：分开写 `var a=''; var b='';`。
- 字符串长度用 `.length()`（不是属性 `.length`）；数组用 `.size()` / `.length`；`var a=[]; a.push()`；`FastJson.parseArray(FastJson.toJSONString(x))` 后再 `.size()/.get()`。
- 循环内 `var` 在循环外为 null（`Double - null` 报错）：外层先声明再赋值。
- body 两形态兼容（调试器字符串 / 手机请求对象）：先 `parseObject(''+rawBody)`，失败再 `parseObject(FastJson.toJSONString(rawBody))`。
- 日期用 `new Date().format('yyyy-MM-dd')` / `'yyyy-MM-dd HH:mm:ss'`。
- 路径 `/yourfriend/app/{功能名}`，接口名禁 `_`；响应两层 `{code:1,data}`（内层业务 `{code:200,...}`）；`logininfo('yourfriend')` 取配置；`execdatas` 只允许 EXEC 禁 SELECT。
- 写接口默认 `submit:false`（只到 A 态），写操作须甲方授权 + 废单方案。
- 返回/日志带版本标记（如 `[扫码记录单链-逐箱一行-1930]`），便于确认贴回生效。

## 不要做（反模式）
- 不猜字段/RuleId/FormId；不把物理表名当 FormId。
- 不把“Push 一条源单分录只能一条目标分录”外推到直接 Save（直接 Save 可一单多行，但要完整参数 + FEntity_Link）。
- 对无转换规则的源单→目标单反复试 Push，不查 `BOS_ConvertRule` 就猜规则。
- 不盲开 `IsVerifyBaseDataField`。
- 不用脚本拼的“成功消息”当验收，必须回读金蝶。
- 不在已审核单上直接 Delete（先 UnAudit）、不在挂工作流单上 Submit。
- 不为绕问题复活被否决的接口（把能力并进被认可的单接口）。
- 不截断错误文本、不用未 import 的 Java 类取日期。

## 只读核验片段（k3cli，工作目录 D:\ai）
```python
python -c "import sys;sys.path.insert(0,'代码/工具脚本');from k3cli import K3;k=K3();k.login();print(k.query('PRD_INSTOCK','FBillNo,FID,FDocumentStatus,FRealQty,F_PAEZ_APPNOTE',\"FCreateDate>='2026-12-18'\",10))"
```

## 验收清单
- [ ] 目标单 `FDocumentStatus` 符合预期（入库单通常 C，扫码记录单通常 A）
- [ ] 扫码记录单行数 = 箱数且无重复条码；整批后端拆单场景只有 1 张记录单
- [ ] 入库单张数符合口径：旧合并版可一单多物料行；V12 为一物料一张 `PRD_INSTOCK`，同物料多箱/多维度按后端规则合并
- [ ] 每张入库单分录数量/批号/仓库/库存状态/箱码 `F_PAEZ_APPNOTE`/班次/操作员回读正确；入库分录数不必机械等于箱数（同物料会合并）
- [ ] V12 多张入库单表头 `F_PAEZ_SMJLNO` 等于同一个扫码记录单号；旧合并版则是入库单号与该字段一一对应
- [ ] `FEntity_Link.RuleId` 或源单字段正确（下推单 `PRD_MORPT2INSTOCK`；直接 Save 按实际 `FSrcInterId/FSrcEntryId` + Link）
- [ ] 汇报单 `FStockInQuaSelOty` 累加正确、箱码账本合计正确；多汇报单按 FID 累计扣减无串单
- [ ] 失败残单按 FID 删净（UnAudit→Delete 入库单→删记录单），回读箱码和占用回退；新版本标记（如 `20261223h`）出现在返回里
