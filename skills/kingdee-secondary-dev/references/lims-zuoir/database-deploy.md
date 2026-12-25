# 数据库执行与部署分工

## 1. 连接信息

- 生产库：PostgreSQL `192.168.60.246:5432`，库 `zuoirzero`（需 VPN：zuoir-vpn）。
- 凭据文件：`d:\OneDrive\Desktop\雪琪\LIMS\数据库\config.txt`，内容为 pgpass 单行格式 `host:port:db:user:password`。
- psql：`D:\Program Files\PostgreSQL\15\bin\psql.exe`。

不要在命令行内联明文密码（平台安全策略会拦截），统一走 `PGPASSFILE`：

```powershell
$env:PGPASSFILE = "d:\OneDrive\Desktop\雪琪\LIMS\数据库\config.txt"
& "D:\Program Files\PostgreSQL\15\bin\psql.exe" -h 192.168.60.246 -p 5432 -U postgres -d zuoirzero `
  -v ON_ERROR_STOP=1 -f "d:\OneDrive\Desktop\雪琪\LIMS\数据库\公共\xxx.sql"

# 只查结果
& "D:\Program Files\PostgreSQL\15\bin\psql.exe" -h 192.168.60.246 -p 5432 -U postgres -d zuoirzero -c "select 1"
```

若 psql 报 pgpass 格式/权限问题，把 `config.txt` 复制为临时 `pgpass.conf` 再指向它，不要改成 `PGPASSWORD` 明文参数。

## 2. SQL 脚本规范

每个脚本头部固定说明块：版本、日期、范围、依据文档、是否幂等、执行顺序、不做什么。

```sql
-- ============================================================
-- 雪祺 LIMS｜<批次> <用途>
-- 版本：v1.0 ｜ 日期：YYYY-MM-DD
-- 范围：<涉及表>
-- 依据：文档\公共\<对应文档>.md
-- 特性：可重复执行（ADD COLUMN IF NOT EXISTS / CREATE INDEX IF NOT EXISTS）
-- 说明：只加列/索引/回填，不删除、不改类型、不建业务唯一约束
-- ============================================================
```

写法要求：

- 加列：`ALTER TABLE t ADD COLUMN IF NOT EXISTS col type;`
- 加索引：`CREATE INDEX IF NOT EXISTS idx_xxx ON t (col);`
- 一次性回填用 `DO $$ BEGIN IF NOT EXISTS (SELECT 1 FROM information_schema.columns WHERE ...) THEN ... UPDATE ... END IF; END $$;`，确保重跑不重复回填。
- 每个新列补 `COMMENT ON COLUMN`。
- 脚本末尾附核对 SQL 与未匹配清单 SQL。
- 不做破坏性操作（DROP / 改类型 / 物理清空）；确需时先单独确认。

## 3. 执行前与执行后

执行前：

1. 读脚本与前置依赖（缺列、缺分组、缺接口）。
2. 记录受影响表行数与关键分布（轻量备份：`CREATE TABLE bak_xxx AS SELECT * FROM xxx;` 或至少留基线计数）。
3. 确认脚本幂等，预期可重复执行。

执行后必须核对：

```sql
-- 列是否存在
SELECT column_name, data_type FROM information_schema.columns
 WHERE table_schema='public' AND table_name='lims_customer' AND column_name IN ('f_source','f_erp_id','f_local_disabled');
-- 索引是否存在
SELECT indexname FROM pg_indexes WHERE schemaname='public' AND tablename='lims_customer';
-- 回填分布
SELECT f_status, f_local_disabled, count(*) FROM lims_customer GROUP BY 1,2 ORDER BY 1,2;
```

再执行一次脚本验证幂等（不报错、回填行数不变），最后按脚本末尾的未匹配清单人工补数。

## 4. 部署分工（2026-11-26 确认）

| 交付物 | 谁执行 | 做法 |
|---|---|---|
| `.sql` | 助手 | 连接生产库执行、核对、留验证结果 |
| `.ms` | 用户 | 用户在 magic-api 平台粘贴，助手只给源码与分组/path 清单 |
| `.vue` | 用户 | 用户在平台页面编辑器粘贴，助手给源码、pageKey/路由/菜单与自测要点 |

助手不代替用户在平台上粘贴；不索取数据库账号密码，一律读 `config.txt`。

## 5. 部署顺序

1. **SQL**（按依赖）：`F5_售后委托加列` → `P0_业务单引用与G1加列` → `A1_ERP同步状态与来源列` → `样品自建标记` → `A2_业务单据审核状态`（A2 先于 workflow 接口）。
2. **后端**：先建分组（`group.json`），再贴接口。顺序：委托信息 → 收样单 → 委托样品 → 仓库 → 客户 → 员工 → 供应商 → 检验类别 → 样品档案。
3. **前端**：先基础资料（客户/供应商/员工/样品/类别），再业务页（委托/委托样品/收样单/样品明细）。
4. 新增独立页面（如标签打印）需另挂菜单/路由。
5. 冒烟：委托保存 → 审核 → 收样保存，核对 `lims_sample_detail`、`lims_sample_testitem` 行数与 `receiptentry.f_sample_detail_id` 回填；同一单连续保存两次数字不变（幂等）。

## 6. 交付时同步更新

- `文档\公共\粘贴清单.md`：勾选项、文件、覆盖/新增、接口 path。
- `文档\公共\本轮改动明细.md`：数据库/前端/后端三张表，写清"改了什么 / 部署方式 / 前置依赖"。
- `内部_项目资料索引.md`：新增文件登记到对应功能夹。
- 版本号递增并写变更记录（总排期表、口径文档）。
