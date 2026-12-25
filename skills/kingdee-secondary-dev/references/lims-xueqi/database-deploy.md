# 数据库与部署

> 连接参数与凭据**只从文件读取**，禁止写入脚本、文档、聊天回复。

## 1. 生产库连接（已核实）

- PostgreSQL `192.168.60.246:5432`，库 `zuoirzero`，需先连 VPN（`zuoir-vpn`）。
- 凭据：`LIMS/数据库/config.txt`，第一行是 `数据库：host:port:db:user:password`（带中文前缀和**全角冒号**），不能直接当 pgpass 用；生成临时 pgpass 时要先去掉前缀和 CRLF：`sed -n '1p' config.txt | tr -d '\r' | sed 's/^.*：//' > /tmp/pgpass_lims`。
- psql：`D:\Program Files\PostgreSQL\15\bin\psql.exe`（已确认存在）。
- **Windows 下 `psql -c "…中文…"` 会因 GBK/UTF8 编码报错**（`无效的 "UTF8" 编码字节顺序`）：中文 SQL 一律写成 UTF-8 `.sql` 文件，用 `PGCLIENTENCODING=UTF8 psql -f file.sql` 执行；`-c` 只用于纯 ASCII 的检查语句。
- 加 `-w` 禁止密码交互，避免 pgpass 不对时 psql 挂起等待。

命令行**不内联明文密码**（平台安全策略会拦截）。做法：从 config.txt 取出 pgpass 行写成临时 pgpass 文件，用 `PGPASSFILE` 指向：

```powershell
# 临时 pgpass 内容 = config.txt 中的 host:port:db:user:password 那一行
$env:PGPASSFILE = "<临时目录>\pgpass.conf"

& "D:\Program Files\PostgreSQL\15\bin\psql.exe" -h 192.168.60.246 -p 5432 -U postgres -d zuoirzero `
  -v ON_ERROR_STOP=1 -f "D:\OneDrive\Desktop\雪琪\LIMS\数据库\公共\xxx.sql"

# 只查结果
& "D:\Program Files\PostgreSQL\15\bin\psql.exe" -h 192.168.60.246 -p 5432 -U postgres -d zuoirzero -c "select 1"
```

若 pgpass 权限/格式报错，复制成临时文件再指向它；不要改用 `PGPASSWORD` 明文参数。用完删除临时 pgpass。

## 2. SQL 脚本规范

脚本头部固定说明块：

```sql
-- ============================================================
-- 雪祺 LIMS｜<批次> <用途>
-- 版本：v1.0 ｜ 日期：YYYY-MM-DD
-- 范围：<涉及表>
-- 依据：文档/公共/<对应文档>.md
-- 特性：可重复执行（ADD COLUMN IF NOT EXISTS / CREATE INDEX IF NOT EXISTS）
-- 说明：只加列/索引/回填，不删除、不改类型、不建业务唯一约束
-- ============================================================
```

写法要求：
- 加列 `ALTER TABLE t ADD COLUMN IF NOT EXISTS col type;`；加索引 `CREATE INDEX IF NOT EXISTS ...`；每列补 `COMMENT ON COLUMN`。
- **COMMENT 只写短中文名**（如 `来源`/`ERP内码`/`是否启用`），长口径说明放文档；**平台建模会把 COMMENT 原样当「字段名」**，写长句会导致模型字段名/列设置里出现整段说明。UCOOD 实测（2026-11-27）：修改 COMMENT 后刷新模型，**名称（数据库注释）与标题（页面展示）都会自动跟随**。
- 一次性回填用 `DO $$ BEGIN IF NOT EXISTS (SELECT 1 FROM information_schema.columns WHERE ...) THEN ... UPDATE ... END IF; END $$;`，确保重跑不重复回填。
- 不做破坏性操作（DROP / 改类型 / 物理清空）；确需时单独确认。
- 脚本末尾附核对 SQL 与未匹配清单 SQL。

## 3. 执行前 / 执行后（助手负责）

执行前：
1. 读脚本与前置依赖（缺列、缺分组、缺接口）。
2. 记录受影响表行数与关键分布（至少留基线计数；必要时 `CREATE TABLE bak_xxx AS SELECT * FROM xxx;`）。
3. 确认脚本幂等，预期可重复执行。

执行后必须核对：
```sql
-- 列
SELECT column_name, data_type FROM information_schema.columns
 WHERE table_schema='public' AND table_name='lims_customer' AND column_name IN ('f_source','f_erp_id','f_local_disabled');
-- 索引
SELECT indexname FROM pg_indexes WHERE schemaname='public' AND tablename='lims_customer';
-- 回填分布
SELECT f_status, f_local_disabled, count(*) FROM lims_customer GROUP BY 1,2 ORDER BY 1,2;
```
再执行一次脚本验证幂等（不报错、回填行数不变），按脚本末尾清单人工补数。

## 4. 部署分工（2026-11-26 确认）

| 交付物 | 谁执行 | 做法 |
|---|---|---|
| `.sql` | 助手 | 连生产库执行、核对、留验证结果（用户已授权） |
| `.ms` | 用户 | 在 magic-api 平台粘贴；助手给源码与分组/path 清单 |
| `.vue` | 用户 | 在平台页面编辑器粘贴；助手给源码、pageKey/路由/菜单与自测要点 |

助手不代用户贴平台；不索取数据库账号密码，一律读 `config.txt`。

## 5. 部署顺序

1. **SQL**（按依赖）：`F5_售后委托加列` → `P0_业务单引用与G1加列` → `A1_ERP同步状态与来源列` → `样品自建标记` → `A2_业务单据审核状态`（A2 先于 workflow 接口）。
2. **后端**：先建分组（`group.json`），再贴接口。顺序：委托信息 → 收样单 → 委托样品 → 仓库 → 客户 → 员工 → 供应商 → 检验类别 → 样品档案。
3. **前端**：先基础资料（客户/供应商/员工/样品/类别），再业务页（委托/委托样品/收样单/样品明细）。
4. 新增独立页面（如标签打印）需另挂菜单/路由。
5. 冒烟：委托保存 → 审核 → 收样保存，核对 `lims_sample_detail`、`lims_sample_testitem` 行数与 `receiptentry.f_sample_detail_id` 回填；同一单连续保存两次数字不变（幂等）。

> 当前实际待部署项以 `LIMS/文档/公共/待粘贴清单_2026-11-27.md` 为准；已执行的 A1/A2/A3/P0 等脚本不要再跑。

## 6. 交付时同步更新

- `文档/公共/待粘贴清单_*.md` 或 `粘贴清单.md`：勾选项、文件、覆盖/新增、接口 path。
- `文档/公共/本轮改动明细.md`：数据库/前端/后端三张表，写清"改了什么 / 部署方式 / 前置依赖"。
- `内部_项目资料索引.md`：新增文件登记到对应功能夹。
- 版本号递增并写变更记录（总排期表、口径文档）。

## 7. 数据字典维护（持续规则）

- 字典文件：`LIMS/数据库/LIMS数据库字典_全量_vX.Y.xlsx`，7 个 sheet（00_说明 / 01_表清单 / 02_字段字典 / 03_索引与约束 / 04_表关系 / 05_枚举与取值 / 06_文档覆盖对照）。
- **触发**：任何 DDL（加列、改类型、加索引、新建表）执行后，同批次更新字典；至少更新 02_字段字典、03_索引与约束、01_表清单，并在 00_说明 写版本、生成日期、覆盖范围。
- **当前 v1.0 已过期**：未收录 A1/A2/A3/F5/P0 新增列（如 `lims_employee` 仍只有 18 列，缺 `f_local_disabled/f_source/f_erp_id/f_erp_status/f_erp_forbid/f_sync_time`）。查字段以实库 `information_schema` 或 `.sql` 脚本为准，不要只信字典。
- 重生成工具：`数据库/_工具/生成数据库字典.py`（读 information_schema）。两个前置问题：① 脚本里硬编码了数据库口令，必须先改为读 `数据库/config.txt` 或环境变量；② 本机 python 是 Store 占位、无 psycopg2，需换可用环境，或用 `psql` 导出 + `office-excel` MCP 写回。
- 校验：生成后抽查 02 字段数与 `information_schema.columns` 一致、03 索引数与 `pg_indexes` 一致；字典与实库冲突以实库为准。
- 旧版本保留不覆盖，文件名带版本与日期；每次更新在 00_说明 留痕。
