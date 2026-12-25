# Kernelsu 2

基于官方 [tiann/KernelSU](https://github.com/tiann/KernelSU)（`main`）构建，重点**重构官方 SELinux 隐藏方案**并**增强软重启流程**。

## 核心改动（对比官方 KernelSU）

### 1. 重构官方 SELinux 隐藏方案（`se_qi` 零改 Live 影子引擎）
- 取代官方 `feature/selinux_hide.c`（ARM64 Linux `6.6 / 6.12 / 6.18` 自动启用，旧版 `5.10–6.1` 及非 ARM64 保持官方原版逻辑以确保全矩阵兼容）。
- **零改 Live 原生透传**：从开机到稳态不修改内核真实 `selinux_state.policy` 与 `policyload`（恒为出厂 `1`）；`/sys/fs/selinux/{status,context,create}` 零 Hook；`/access` 对所有普通 App（`uid >= 10000`）原样透传原生 `live`，根治 `STATUS_LOCK` / `wchan`、`SIDTAB` 增量归零、`seqno != policyload`、AVC 统计异常与解析侧信道。
- **原厂 `u:r:su:s0` + 虚拟文件类型 `vtype`**：Root 进程复用出厂 `u:r:su:s0`（仅在无锁 RCU 影子策略赋权并自动镜像 `ksu` 规则）；文件侧经 `selinux_inode_setsecurity` + `security_context_to_sid_force` 承载 `vtype`，不污染 `live` 类型表。
- **完整裁决与安全硬化**：统一覆盖 `security_compute_av`、`security_compute_av_user`、`security_compute_xperms_decision`（兼容 6.12 5 参与 6.18 6 参 `base_perm`）；ARM64 BTI/PAC 安全 `.text` 跳板（`RET X17` + `cpus_read_lock()`）；关闭 `/sys/fs/selinux/policy` 后自动恢复出厂 `inode->i_size`；`selinux_hide` 运行期拒绝关闭（`-EOPNOTSUPP`）并同步修复管理器 UI 状态回弹。

### 2. 增强软重启套件（纯用户态 `ksud`）
- **`soft_reboot_v2` / `soft_reboot_flow`**：防并发锁、全阶段落盘日志（`/data/adb/ksu/log/soft_reboot.log`）、异常保底拉回屏幕框架、服务快照补拉、`system_server` / `WindowManager` / `SurfaceFlinger` 真就绪核验；旧框架退出超时中止模块初始化并走保底拉起，防止并发污染。
- **`LifeHide`（`lifehide.rs`）**：软重启 `start` 前 `CLONE_VM` 预燃 PID 让新 Zygote 首启即落低位 Clean，附带 `ksud lifehide {diag|run-once|start|stop}` 控制命令。
- **`prop_serial_scrub`**：软重启与 LifeHide 落定后原地 `MAP_SHARED` 原子清零 `/dev/__properties__/` 中 `init.svc.zygote`、`init.svc.surfaceflinger`、`sys.boot_completed`、`dev.bootcomplete` 的 Bionic `prop_info::serial` 写入计数，与冷启保持一致。

## 重要说明（功能剔除声明）

本公开版本**仅包含**上述重构后的 SELinux 零改 Live 隐藏方案与增强软重启套件，**已明确剔除 KGSL 驱动 GPU 槽位隐藏等功能**。

这些检测面基本仅在游戏开挂环境中才会触发，作者暂时不希望向游戏外挂/开挂用户开放本人自创的相关内核隐蔽与防护模块，本仓库**不含任何以下功能代码**：
- `proc_domain_guard` (ID 64) — 跨进程域探测拦截
- `kgsl_slot_hide` (ID 65) — KGSL 驱动 GPU 槽位隐藏
- `anon_maps_hide` (ID 66) — 匿名可执行段 VMA 隐藏
- `zygote_acct_clean` (ID 67 / 69) — Zygote IO 计数与 Scudo DIR 残骸擦除
- `oem_worker` 私有域名不可见以及防硬格机加固规则
