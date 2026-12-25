# Kernelsu 2

基于官方 [tiann/KernelSU](https://github.com/tiann/KernelSU)（`main`）构建，聚焦两项核心增强：**重构官方 SELinux 隐藏方案（`se_qi` 零改 Live 原生透传影子引擎）** 与 **增强软重启全链路套件（`soft_reboot_v2` / `LifeHide` / `prop_serial_scrub`）**。

---

## 内核支持矩阵（哪些内核支持 Live 原生透传）

编译期激活规则（见 `kernel/Kbuild`）：**全部 ARM64 GKI 内核（`5.10–6.18`）均已支持 `se_qi` 零改 Live 原生透传**，按内核版本自动选择最优裁决钩子后端；非 ARM64（如 `x86_64`）或未启用 `CONFIG_KPROBES` 的非 GKI 旧内核自动回退官方原版 `feature/selinux_hide.c`。

| KMI / 平台 | 内核版本 | 架构 | 是否支持 Live 原生透传（`se_qi`） | 实际启用的 SELinux 隐藏与钩子后端 |
| --- | --- | --- | --- | --- |
| `android17-6.18-kg6` | 6.18 | ARM64 | **支持** | `se_qi`（`inline`：BTI/PAC 安全 `.text` 内联跳板） |
| `android17-6.18-kg5` | 6.18 | ARM64 | **支持** | `se_qi`（`inline`：BTI/PAC 安全 `.text` 内联跳板） |
| `android16-6.12` | 6.12 | ARM64 | **支持** | `se_qi`（`inline`：BTI/PAC 安全 `.text` 内联跳板） |
| `android15-6.6` | 6.6 | ARM64 | **支持** | `se_qi`（`inline`：BTI/PAC 安全 `.text` 内联跳板） |
| `android14-6.1` | 6.1 | ARM64 | **支持** | `se_qi`（`kprobe`：标准 `register_kprobe`，零 `.text` 代码段修改） |
| `android14-5.15` | 5.15 | ARM64 | **支持** | `se_qi`（`kprobe`：标准 `register_kprobe`，零 `.text` 代码段修改） |
| `android13-5.15` | 5.15 | ARM64 | **支持** | `se_qi`（`kprobe`：标准 `register_kprobe`，零 `.text` 代码段修改） |
| `android13-5.10` | 5.10 | ARM64 | **支持** | `se_qi`（`kprobe`：标准 `register_kprobe`，零 `.text` 代码段修改） |
| `android12-5.10` | 5.10 | ARM64 | **支持** | `se_qi`（`kprobe`：标准 `register_kprobe`，零 `.text` 代码段修改） |
| `android12-5.10` – `android17-6.18` | 5.10 – 6.18 | x86_64 | 不支持 | 官方原版 `feature/selinux_hide.c` |

> 说明：
> - ARM64 `6.6 / 6.12 / 6.18` 使用已实机验证的 `inline` 模式（ARM64 BTI/PAC 安全 `.text` 跳板 + `RET X17`）。
> - ARM64 `5.10 / 5.15 / 6.1`（开启 `CONFIG_KPROBES`，GKI 默认开启）使用 `kprobe` 常规钩子模式，不写入任何自定义 `.text` 跳板代码段，在 `pre_handler` 中完成影子裁决并直接返回调用点（普通 App `/access` 返回 `0` 原样透传原生 `live`），同时自动兼容 `< 6.4` 的 `struct selinux_state *` 参数签名及 `< 6.1` Clang CFI `.cfi_jt` / ThinLTO `.llvm.*` 符号变体。

---

## 对比官方 KernelSU 新增与重构功能详解

### 一、重构官方 SELinux 隐藏方案（`se_qi` 零改 Live 原生透传）

主要代码：`kernel/feature/se_qi.h`、`kernel/feature/se_qi/{qi_internal.h, qi_patch.c, qi_decision.c, qi_core.c}`，配套接入 `kernel/Kbuild`、`kernel/selinux/{rules.c, selinux.c}`、`kernel/runtime/ksud_integration.c`、`userspace/ksud/src/unload.rs`。

1. **零改 Live 策略与原生透传**
   - 从开机到稳态始终不修改内核真实 `selinux_state.policy`，`/sys/fs/selinux/status` 的 `policyload` 保持出厂初始值 `1`。
   - 对 `/sys/fs/selinux/{status,context,create}` 做到**零 Hook**、无全局互斥锁争抢，根治 `STATUS_LOCK` 与 `/proc/self/task/*/wchan` 阻塞特征暴露。
   - 所有普通应用（`uid >= 10000`）访问 `/sys/fs/selinux/access` 时 100% 原样透传至原生内核 `live` 策略与 AVC，彻底消除 `sidtab_hash_stats` 增量归零、`seqno != policyload`、AVC `cache_stats` 异常以及非法类型 / 跨 MLS 上下文解析侧信道。
2. **复用出厂 `u:r:su:s0` 域与虚拟文件类型 `vtype`**
   - Root 进程及 `init.rc` 阶段脚本（`post-fs-data`、`services`、`boot-completed`）直接复用出厂既有域 `u:r:su:s0`（同步适配 `ksud` 的 `unload.rs` 同时识别 `u:r:ksu:s0` 与 `u:r:su:s0`），不向 `live` 策略注入 `ksu` 新类型。
   - 所有 Root 权限规则仅写入独立的无锁 RCU 影子策略；模块通过 `handle_sepolicy` 下发的 `ksu` 策略规则会自动镜像到影子策略的 `su` 域，确保现有第三方模块的 `sepolicy.rule` 直接可用。
   - 文件侧经 LSM Hook `selinux_inode_setsecurity` 配合 `security_context_to_sid_force` 承载 `u:object_r:ksu_file:s0` 等虚拟文件类型（`vtype`），避免污染真实 `live` 类型表。
3. **全路径裁决与安全硬化（双后端自适应）**
   - ARM64 `6.6+` 采用 BTI/PAC 安全 `.text` 内联跳板（`RET X17` + `cpus_read_lock()`），ARM64 `5.10–6.1` 采用标准 `register_kprobe()` 常规钩子（零 `.text` 代码段修改，自动适配 `< 6.4` 的 `selinux_state` 签名与 `.cfi_jt`/`.llvm.*` 符号），统一接管：
     - `security_compute_av`
     - `security_compute_av_user`（仅对 `uid < 10000` 系统侧鉴权生效，普通 App 透传原生）
     - `security_compute_xperms_decision`（同时兼容 6.12 五参 与 6.18 六参 `base_perm` 签名）
   - 读取并关闭 `/sys/fs/selinux/policy` 后自动恢复出厂 `inode->i_size`，避免策略导出体积异常。
   - 启用 `se_qi` 后，`KSU_FEATURE_SELINUX_HIDE`（ID 4）在运行期强制保持启用，拒绝动态关闭（返回 `-EOPNOTSUPP`），防止破坏零改 Live 稳态。

### 二、增强软重启全链路套件（纯用户态 `ksud`）

主要代码：`userspace/ksud/src/soft_reboot_ext/{mod.rs, soft_reboot_v2.rs, soft_reboot_flow.rs, lifehide.rs, prop_serial_scrub.rs}`，配套接入 `userspace/ksud/src/{main.rs, defs.rs, soft_reboot.rs, init_event.rs, cli.rs}`。

1. **可靠软重启引擎（`soft_reboot_v2` / `soft_reboot_flow`）**
   - **防并发互斥锁**：阻止重复并发触发软重启导致系统框架错乱。
   - **全阶段诊断日志**：完整记录每个控制阶段、耗时与结果到 `/data/adb/ksu/log/soft_reboot.log`，便于排障。
   - **保底拉起机制（`with_restoration`）**：一旦触发 `stop`，无论中间阶段是否异常都会保证拉回系统框架与显示服务，避免卡黑屏。
   - **旧框架退出超时保护**：等待旧框架完全停止时若发生超时，直接中止模块初始化并走保底拉起，防止旧框架尚未退出就重复触发 `post-fs-data` 引发状态污染。
   - **服务快照补拉与真就绪校验**：软重启前记录运行中服务快照，恢复阶段自动补拉漏启服务，并核验 `system_server`、`WindowManager`、`SurfaceFlinger` 与 `bootanim` 的真实就绪状态。
2. **Zygote 生命周期与 PID 守卫（`LifeHide` / `lifehide.rs`）**
   - **软重启前 PID 预燃**：在软重启 `start` 之前（ARM64 下采用极速 `CLONE_VM` 批量耗号，非 ARM64 自动回退标准 `fork`）将 PID 计数器推入安全窗口，使新拉起的 Zygote 首启即落入低位 Clean 区间。
   - **事件驱动后台守护**：在 `services` 与 `boot-completed` 阶段自动拉起基于 `pidfd` + `inotify` 的轻量守护，持续监听 Zygote 异常重启并在必要时自动校正。
   - **新增 `ksud lifehide` 命令行接口**：
     - `ksud lifehide diag`：查看 `pid_max`、Zygote 服务状态、PID 状态、守护锁与 killswitch 状态
     - `ksud lifehide run-once`：立即执行一次单次校正
     - `ksud lifehide start`：手动拉起后台守护进程
     - `ksud lifehide stop`：写入 killswitch 请求停止后台守护进程
3. **Bionic 属性写入计数原位清零（`prop_serial_scrub.rs`）**
   - 软重启 `on_boot_completed` 落定以及 `LifeHide` 完成 Zygote 校正后，等待关键系统属性写入稳定（`dirty` 位归零）。
   - 通过 `MAP_SHARED` 与 4 字节对齐 `AtomicU32` CAS 原位清零 `/dev/__properties__/` 中以下属性的 `prop_info::serial` 写入计数位，使其与冷启动状态完全一致（不改变文件大小与时间戳）：
     - `init.svc.zygote`
     - `init.svc.zygote_secondary`
     - `init.svc.surfaceflinger`
     - `sys.boot_completed`
     - `dev.bootcomplete`

### 三、管理器与构建流水线改进

1. **Manager UI 开关状态真实回弹（`SettingsViewModel.kt`）**
   - 在管理器中切换 `selinux_hide` 开关时，若内核返回非 `0` 且非 `-EAGAIN` 错误（例如 `se_qi` 运行期锁定返回 `-EOPNOTSUPP`），自动重新读取内核真实状态并回弹开关显示，避免出现假成功状态。
2. **GitHub Actions CI 与签名流水线适配（`.github/workflows/`）**
   - 修复 `clang-format.yml` 与 `rustfmt.yml` 在私有仓库下缺少 `contents: read` 权限的问题。
   - 增强 `build-manager.yml`：配置仓库永久签名 Secrets（`KEYSTORE` / `KEY_ALIAS` / `KEYSTORE_PASSWORD` / `KEY_PASSWORD`）后自动签发 Manager APK 并将匹配证书特征写入全 9 个 KMI 内核模块；未配置 Secrets 时自动回退临时证书，保证任意分支/Fork 的 CI 均可一次跑通。

---

## 重要说明（功能剔除声明）

本公开版本**仅包含**上述重构后的 SELinux 零改 Live 隐藏方案、增强软重启套件与对应 UI/CI 修复，**已明确剔除 KGSL 驱动 GPU 槽位隐藏等功能**。

这些检测面基本仅在游戏开挂环境中才会触发，作者暂时不希望向游戏外挂/开挂用户开放本人自创的相关内核隐蔽与防护模块，本仓库**不含任何以下功能代码**：
- `proc_domain_guard` (ID 64) — 跨进程域探测拦截
- `kgsl_slot_hide` (ID 65) — KGSL 驱动 GPU 槽位隐藏
- `anon_maps_hide` (ID 66) — 匿名可执行段 VMA 隐藏
- `zygote_acct_clean` (ID 67 / 69) — Zygote IO 计数与 Scudo DIR 残骸擦除
- `oem_worker` 私有域名不可见以及防硬格机加固规则

---

## 致谢

### 本项目增强参考
- [tiann/KernelSU](https://github.com/tiann/KernelSU)：上游核心项目、内核模块、管理器与构建系统基础。
- [Lun-OS/SELinux_hide_Ind](https://github.com/Lun-OS/SELinux_hide_Ind)

### 上游 KernelSU 原有致谢
- [kernel-assisted-superuser](https://git.zx2c4.com/kernel-assisted-superuser/about/)：KernelSU 的灵感来源。
- [Magisk](https://github.com/topjohnwu/Magisk)：强大的 Android Root 工具箱。
- [genuine](https://github.com/brevent/genuine/)：APK v2 签名验证。
- [Diamorphine](https://github.com/m0nad/Diamorphine)：内核技术参考。

---

## 开源协议

本项目基于 [tiann/KernelSU](https://github.com/tiann/KernelSU) 衍生开发，沿用上游双协议体系：

- 目录 `kernel/` 与 `uapi/` 下所有文件遵循 [GPL-2.0-only](https://www.gnu.org/licenses/old-licenses/gpl-2.0.en.html)（详见 [kernel/LICENSE](kernel/LICENSE)）。
- 除 `kernel/` 与 `uapi/` 外的其余全部代码（含 `userspace/`、`manager/` 等）遵循 [GPL-3.0-or-later](https://www.gnu.org/licenses/gpl-3.0.html)（详见 [LICENSE](LICENSE)）。
