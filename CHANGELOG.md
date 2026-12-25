# 更新记录

本仓库的技能按「目录即版本」维护：每个 skill 一个目录，README 索引表与目录必须同步。

## v1.3.0 — 2026-12-25

- 新增 `kingdee-secondary-dev`：把原 `kingdee-k3cloud-webapi-dev`、`lims-magic-vue-delivery` 及 LIMS 相关参考合并为统一入口，金蝶 WebAPI 全文收进 `references/kingdee-webapi.md`
- 旧 `kingdee-k3cloud-webapi-dev` 目录已删（v1.2.0 的按物料拆单口径随全文保留）
- README 索引表、使用目录树与技能目录同步

## v1.2.0 — 2026-11-23

- 新增 `game-crash-forensics`：跨游戏通用的崩溃取证流水线（时间线取证 / minidump 解析 / 存档解包 / C#+Harmony 探针 mod / 补丁归属表 / A/B 陷阱 / 「别把 shim 说成修好」），含 Bannerlord 1.5.7 完整战例
- README 索引表与目录同步

## v1.1.1 — 2026-10-17

- `dsh-profile-plugin-install`：补已验证案例与 24h 新鲜度封锁实例（`dsh-context@0.72.0`）
- `dsh-plugin-mount-verify`：补插件单元名映射实例（`dsh-dfy` → `storages/dsh_whale_pet.json`）
- `dsh-home-migration`：补旧副本清理时机

## v1.1.0 — 2026-10-17

- 新增 `dsh-skill-install`：DSH 用户级技能安装与维护（存放位置、frontmatter、分类归谁管、避坑）
- `dsh-home-migration`：补充「迁移会一并带走 skills/storages/sessions」的说明
- README 索引表与目录同步

## v1.0.0 — 2026-10-17

首次整理为可复用技能包，共 6 个 skill：

**DSH 降本 / 排障 / 环境治理（原有 5 个）**

- `dsh-reasoning-cost`：把推理强度固定到 `low`，压掉无谓思考 token
- `dsh-profile-plugin-install`：desktop profile 被 GUI 独占时手工装插件
- `dsh-plugin-mount-verify`：判断插件是否真的挂载（不看 HTTP 状态码）
- `dsh-slow-turn-forensics`：用多帧 zstd 会话日志定量定位慢 turn
- `dsh-home-migration`：`$DSH_HOME` 迁移的正确姿势（C 盘 ENOSPC 场景）

**新增**

- `mod-localization-cn`：Paradox 游戏（EU5 / CK3 / V3 / HOI4 等）Mod 汉化流水线
  —— 覆盖度扫描 → 翻译 → 写入前硬校验 → 追加复核 → 发布封装；
  含 BOM/格式雷区、标记白名单、术语表约定与 Steam 创意工坊发布约定

**文档**

- README 增加技能索引表（技能 / 解决什么 / 触发时机）
- 明确脱敏约定：仓库内路径一律用 `$DSH_HOME`、`<GAME_ROOT>` 等占位符
