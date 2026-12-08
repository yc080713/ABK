# patches/

本目录存放 ABK 构建流程在内核编译前应用的内核源码补丁。

> **两个极端都要防（均由真机探针实测确认）**：
> - entry **太少/太大** → 单次 `qcom_scm_assign_mem()` 范围超限 → `-EINVAL`（`os error 22`）→ **0006 分块**
> - entry **太多**（碎片化到 8 万级）→ 数万次串行 SMC 拖死整机 → 看门狗复位 → **0005 上限保护 + cond_resched**

## 0006-gunyah-chunk-scm-assign.patch

**用途**：修 `os error 22`（VM 建不起来）—— guest 内存**完全连续**时的必然失败。

**位置**：`drivers/virt/gunyah/gunyah_qcom.c`（模块模式随 `gunyah_qcom.ko`，热加载即可）

**实测（带 0003 探针）**：

```
[835.677] gunyah: mem_share label=525824 n_acl=2 n_mem=1
[835.677] gh_qcom: scm assign FAILED at 0/1 (label=525824, phys=0x94b800000 size=0x17f200000): -22
[864.975] ... n_mem=3 → FAILED at 2/3, size=0x17e600000
[979.962] ... n_mem=5 → FAILED at 4/5, size=0x17de00000
```

三次失败**都落在"最后那条 ~6.1GB 的 entry"**上；而同一窗口拆成 416~1956 条
3~17MB 的 entry 时全部成功 → **单次 SCM 调用的范围有上限**。

**修法**：新增 `qcom_scm_assign_mem_chunked()`，把每个 entry 按
**`max_scm_chunk_mb`（默认 32MB，模块参数可调）** 切成多次 SCM 调用；
`pre_mem_share` 主循环、错误回滚循环、`post_mem_reclaim` 循环全部改用它。

运行时调整：
```sh
adb shell su -c "echo 16 > /sys/module/gunyah_qcom/parameters/max_scm_chunk_mb"
```

## 0001-gunyah-fix-scm-vmid-gki-compat.patch

**用途**：修复骁龙 8 Gen 3 (SM8650) 上 Gunyah 的 SCM VMID 映射问题，使 DroidVM / crosvm
等虚拟化应用能正常创建虚拟机（症状：`No such device (os error 19)`、
`Out of memory (os error 12)`）。

**位置**：`drivers/virt/gunyah/gunyah_qcom.c`

**原理**：

- GKI 的 `gunyah_qcom.c` 在内存 share/reclaim 时把 `QCOM_SCM_VMID_HLOS` 硬编码为源 VMID；
- SM8650 上 Resource Manager 运行在独立 VM，VMID 大于 `QCOM_SCM_MAX_MANAGED_VMID (0x3F)`，
  硬编码 HLOS 会让 SCM assign 被拒绝；
- 补丁新增 `qcom_scm_map_vmid()` 映射助手，并改用 `gh_rm_get_vmid()` 取当前 VM 的真实
  self VMID，同时保留 reclaim 时恢复 HLOS 所有权。

补丁来自 [Yizhou147/Xiaomi14-8Gen3-Gunyah-Fix](https://github.com/Yizhou147/Xiaomi14-8Gen3-Gunyah-Fix)，
上游实现参考 [Andy312432/android_kernel_samsung_sm8650_gunyah](https://github.com/Andy312432/android_kernel_samsung_sm8650_gunyah)，
许可证 GPL-2.0（与本仓库一致）。

**适用版本**：`android14` / `6.1`，例如 `sub_level=138`、`os_patch_level=2025-06`
（对应 `kernel/common` 的 `refs/heads/deprecated/android14-6.1-2025-06`，commit `5929004f86ff`）。
已验证该补丁在上述 ref 上 `git apply --check` 通过（带少量行偏移）。

## 0002-gunyah-vm-mgr-mm-kvcalloc-large-guest.patch

> **状态（2026-12-08 核实）**：Android 公共内核自 2025-06 起已自行合入等价的 `kvcalloc`/`kvfree` 改造，`vm_mgr_mm.c` 里已有 `mapping->pages = kvcalloc(mapping->npages, ...)`。因此本补丁在 2025-06 及之后的内核上**无需应用**，build.yml 的 `apply_gunyah_patch` 会检测到已存在的 `kvcalloc(mapping->npages` 标记并打印“已应用，跳过”，不会失败；只有 2025-01 等老内核仍需要它。

**用途**：解决"单个 VM 超过约 2GB 时报 `Out of memory (os error 12)`"。

**位置**：`drivers/virt/gunyah/vm_mgr_mm.c`

**原理**：大内存 VM 的 pinned-page 指针数组用 `kcalloc`（物理连续）分配，几百 KiB 以上
很容易因高位阶分配失败而返回 `-ENOMEM`；改成 `kvcalloc`（超过页大小自动回落 vmalloc），
释放处相应改为 `kvfree`。

来源是 [Andy312432/android_kernel_samsung_sm8650_gunyah](https://github.com/Andy312432/android_kernel_samsung_sm8650_gunyah)
的 `3d8767092fa186b77dfcbc5fd14b53ae17b04bb2`（"fix: large memory access"）——也就是
"kvcalloc 模块"（kprobe 版）的**源码版**。本仓库版本额外补了一行
`#include <linux/slab.h>`（本分支的 `kvcalloc()`/`kvfree()` 声明在 `linux/slab.h`）。

**关键区别**：`vm_mgr_mm.c` 属于 `CONFIG_GUNYAH=y`，**GKI 里本来就会编译**，
所以这个补丁**不受 `CONFIG_GUNYAH_QCOM_PLATFORM` 影响、也不需要任何配置改动**，
只要 `use_gunyah=true` 就会生效。

已验证在 `refs/heads/deprecated/android14-6.1-2025-01` 与 `-2025-06` 上
`git apply --check` 通过。

**如何启用**：

用专用入口 **Actions → 「内核构建 - SM8650 (8 Gen 3) Gunyah 修复」**
（`.github/workflows/kernel-sm8650-gunyah.yml`）。它的表单与 `kernel-custom` 基本一致
（KernelSU 变体/分支、下载管理器、自定义引用/版本名/构建时间、虚拟化支持、
ZRAM/BBG/DDK/NTsync/网络/KPM/Re-Kernel/SUSFS/一加 8E、ZRAM 完整算法、KPM 密码、
自定义内核选项，共 22 项），区别只有五点：

1. `android_version` / `kernel_version` 固定为 `android14` / `6.1`；
2. `use_gunyah` 固定为 `true`（会同时应用 0001 和 0002 两个补丁），
   另外暴露 `gunyah_builtin_qcom_platform` 控制 0001 是否真正参与编译；
3. 没有「修订版本 `revision`」——`build.yml` 只在 android12 生成 boot.img 时用它，6.1 用不到；
4. 新增 `download_manager`（默认 **关闭**）：上游各 KernelSU 变体的 manager APK 产物经常缺失
   （SukiSU-Ultra 的 `build-manager` 多次跑没有 artifact），下载失败会让整个 run 变红。
   关掉后内核照常编译，manager 需要时自己去上游 Release 下载与内核 commit 匹配的版本安装；
5. 去掉了「自定义 ZRAM 算法」「自定义外部模块」两项（`kernel-custom` 等入口仍然支持）。

关键参数：

| 参数 | 默认值 | 说明 |
|------|--------|------|
| `sub_level` | `138` | 6.1 子版本号，如 `138` / `118`；与补丁基线一致时最稳 |
| `os_patch_level` | `2025-06` | 需与子版本对应（例如 `118` ↔ `2025-01`） |
| `gunyah_builtin_qcom_platform` | `true` | 写入 `CONFIG_GUNYAH_QCOM_PLATFORM=y`。**有风险，见下节**；关掉后 0002 仍然生效 |

> 为什么不放进 `kernel-custom`：该工作流的 `workflow_dispatch` 已经用满 GitHub 的
> 25 个 inputs 上限，再加输入会让整个文件校验失败
> （`you may only define up to 25 inputs for a workflow_dispatch event`）。
> `build.yml` 仍然保留 `use_gunyah` / `gunyah_builtin_qcom_platform` 两个 `workflow_call`
> 输入（`workflow_call` 没有 25 上限），其他工作流也可以直接按需传参。

### ⚠️ `gunyah_builtin_qcom_platform` 的真实风险（实测结论）

GKI 的 `arch/arm64/configs/gki_defconfig` 默认是：

```
CONFIG_GUNYAH=y
# CONFIG_GUNYAH_QCOM_PLATFORM is not set
```

而 Kconfig 里 `GUNYAH_QCOM_PLATFORM` 带 **`select QCOM_SCM`**。对比真机（Redmi K70 Pro /
`manet`、HyperOS 3、6.1.118）的实际情况：

| | 原厂 | 打开 `=y` 之后 |
|---|---|---|
| `GUNYAH_QCOM_PLATFORM` | 未设置（`gunyah_qcom.ko` 由厂商提供，在 vendor_boot ramdisk 里） | `=y` |
| **`QCOM_SCM`** | **未设置**（`qcom_scm.ko` 是厂商模块，被 43 个厂商驱动依赖） | **`=y` 内建** |

也就是说：打开这个开关会把 **SCM（TZ/固件通信）从厂商模块变成 GKI 内建**，
依赖它的那 43 个厂商模块的运行环境随之改变 —— 上游作者记录的"内建后启动早期 panic
（第一屏无限重启）"极可能就是这件事。实测中，带 `=y` 的内核能启动到 init / 挂载 /data，
随后崩溃回退。

**建议**：拿到稳定可启动的内核之前，把 `gunyah_builtin_qcom_platform` **留空不勾**；
此时 0001（VMID）只写进源码不参与编译（无效），而 **0002（kvcalloc）照常生效**。

### 那 VMID 修复怎么落地

真机上 `gunyah_qcom` 是**厂商模块**（从 vendor_boot ramdisk 加载）。我们抓下来的
`gunyah_qcom.ko` 里搜不到任何 `gh_rm_get_vmid` 引用，也就是**厂商版本没有这个修复**。
在本设备上真正能落地的做法是"自编模块替换"（`=m` 构建 + 把打过补丁的
`gunyah_qcom.ko` 在开机后 `rmmod`/`insmod` 换掉厂商那份，该模块引用计数为 0、可卸载），
而不是把驱动顶成内建。详见仓库外的排查记录。

### 0003-gunyah-scm-share-progress-logging.patch

**用途**：让"Gunyah 分享阶段挂死"变成**可见**的（这是目前唯一无法定位的步骤）。

**位置**：`drivers/virt/gunyah/gunyah_qcom.c`（**模块模式下随 `gunyah_qcom.ko` 生效，可热加载，无需刷内核**）

**背景（实测）**：真机日志里 `qcom_scm_gh_rm_pre_mem_share()` 对**每条 mem entry 单独做一次 SMC**
（`qcom_scm_assign_mem()`）。8 GB guest 在 2 MB 大页下 = **4089 条 entry = 4089 次 SMC**；
10 GB ≈ 5100 次。而 crosvm 的日志在 `GH-SHIM: window ... prepared` 之后就断了 ——
正好落在分享阶段，**但内核侧一句日志都没有**，所以无从判断是"慢"还是"挂死"。

**内容**（只加日志，不改行为）：
- 进入 `pre_mem_share` 打印 `label / n_acl / n_mem`
- 每 256 条打印一次进度与耗时
- 失败时打印失败位置、phys/size 与返回值
- `post_mem_reclaim` 同样打印规模与失败明细

### 0004-gunyah-rm-mem-share-error-handling.patch

**用途**：修 **RM parcel 泄漏**的真实 bug（`os error 22` 级联的根源之一）。

**位置**：`drivers/virt/gunyah/rsc_mgr_rpc.c`（内建部分，随 `Image` 生效）

**原代码缺陷**：

```c
ret = gh_rm_mem_append(rm, p->mem_handle, ...);
if (ret) {
        gh_rm_mem_reclaim(rm, p);            /* 返回值被忽略 */
        p->mem_handle = GH_MEM_HANDLE_INVAL; /* 无条件丢弃 handle */
}
```

若这次 reclaim 也被 RM 拒绝（真机实测 **-EINVAL**，即 crosvm 报的
`Failed ... Invalid argument (os error 22)`），handle 就被永久丢弃 ——
RM 侧那条 parcel 再也无法释放，之后**同一段 GPA** 的 share 会被一直拒绝，
直到重启。DroidVM 的 `gunyah_share` 模块日志

```
gunyah_share: mem_share FAILED ret=-22 gpa=0x80600000 size=0x1ff200000 label=525824 handle=0xffffffff
gunyah_share:   parcel label=525824 ... <== OVERLAPS new region
gunyah_share: crosvm is gone but the RM still refuses label=525824 (-22)
```

正是这个状态。

**修法**：
- reclaim 最多重试 3 次（间隔 20ms）
- 只有 reclaim 成功才把 `mem_handle` 置为 `GH_MEM_HANDLE_INVAL`
- reclaim 失败时**保留 handle** 并打印明确错误（label/handle/n_mem）
- share/lend、pre-hook、RPC、reclaim 各失败点补日志

**适用版本**：`android14` / `6.1`。已验证 0001→0002→0003→0004 在
`refs/heads/deprecated/android14-6.1-2025-01` / `-2025-06` 上顺序 `git apply` 通过。

### 0005-gunyah-cap-scm-entry-count.patch

**用途**：把"**整机被拖死 → 看门狗硬复位**"降级为"**VM 启动失败 + 明确日志**"。

**位置**：`drivers/virt/gunyah/gunyah_qcom.c`（模块模式随 `gunyah_qcom.ko`，热加载即可）

**实测数据（带 0003 探针抓到）**：

```
[195.8s] gh_qcom: pre_mem_share label=525824 n_acl=2 n_mem=476     → scm assign done in 1004ms  ✅
[253.9s] gh_qcom: pre_mem_share label=525824 n_acl=2 n_mem=1956    → scm assign done in 2752ms  ✅
[318.2s] gh_qcom: pre_mem_share label=525824 n_acl=2 n_mem=416     → scm assign done in 1348ms  ✅
[365.6s] gh_qcom: pre_mem_share label=525824 n_acl=2 n_mem=82684   → ❌ 卡死在
[372.8s] gh_qcom: scm assign 6656/82684 (label=525824, 7284ms)
[373.4s] gh_qcom: scm assign 7680/82684 (label=525824, 7896ms)
         <系统挂死，看门狗硬复位，pstore 为空>
```

**机制**：`qcom_scm_gh_rm_pre_mem_share()` 对**每条 mem entry 单独做一次 SMC**。
大页质量好时 8 GB guest 只有几百条 entry（1~3 秒完成）；一旦同一开机内反复
启停 VM 导致内存碎片化，entry 会暴涨到 **8 万级** → 按实测 ~1ms/条需要
**60~85 秒串行 SMC**，期间系统被拖死 → 看门狗复位。

**内容**：
- 新增模块参数 **`max_mem_entries`**（默认 `16384`，`/sys/module/gunyah_qcom/parameters/max_mem_entries` 可运行时调整）；
  超过上限直接拒绝本次 share，并打印原因与建议（重启 / 降内存 / 开大页预留池）
- entry > 4096 时打印告警
- 两处 SCM 循环每 256 条 `cond_resched()`

**使用建议**：guest 内存保持 ≤6 GB；**每次启动 VM 前先重启手机**（或避免反复启停）；
打开 DroidVM 的大页预留池（`--prepare-lend-mthp-mode`，配合 `gh-hugepage-reserve` 模块）
可把 entry 数降一个数量级。

### KPM 超级密码（`kpm_password`）

`use_kpm=true` 时，补丁会往内核 `Image` 里写入 KernelPatch 的 **superkey**（supercall 的
唯一凭证，拿到它就能加载任意 `.kpm` 内核模块）。上游实现有个坑：

- `SukiSU_patch/kpm/patch_linux` 这个 wrapper 的源码里把 superkey **写死成默认值 `123`**，
  而且**不解析自己的命令行参数**，所以原来 `./patch -s "<密码>"` 传进去的密码会被直接丢弃
  —— 表单里填了自定义密码，内核里其实还是 `123`；`123` 会明文存在 Image 里、还会打进构建日志。

本仓库的 `build.yml` 已修正为两步：

1. 先用 wrapper 完成 Image 打补丁（拿到 `oImage`）；
2. 再用官方 `kptools --reset-skey` 把超级密码改成你填的值：

   ```bash
   kptools -r -s "<密码>" -i oImage -o oImage.rekey && mv oImage.rekey oImage
   ```

### 这个 kptools 从哪来（另一个坑）

`SukiSU_patch/kpm/kptools` **在 x86_64 的 runner 上跑不了**：它是
`aarch64 + /system/bin/linker64` 的 Android 二进制，直接执行会报
`cannot execute binary file: Exec format error`。

可用的 x86_64 kptools 其实就藏在 `kpm/patch_linux` 里面 —— 它的 `CMakeLists.txt` 用
`xxd -i` 把 `res/kptools-linux`（x86_64 ELF）原样内嵌进了 wrapper。所以本仓库加了
[`.github/scripts/extract-kptools.py`](../.github/scripts/extract-kptools.py)，按 ELF 头
把它抠出来用（和 wrapper 同版本、无需下载或编译）：

```bash
python3 .github/scripts/extract-kptools.py <SukiSU_patch>/kpm/patch_linux <目标路径>
```

抠不出来时（上游改了打包方式）会自动兜底：`git clone` KernelPatch 源码并用
`make -C tools` 现编一个（需要 `zlib1g-dev`）；两条路都失败会直接报错，**不会**悄悄退回默认密码。

其他保护：`::add-mask::` 掩码 + kptools 输出重定向到文件（避免 `reset superkey: a -> b`
把密码打进 Actions 日志）、密码必须 **< 64 字节**（KernelPatch 的 `SUPER_KEY_LEN` 限制，
超长会直接报错终止）。

> - 留空 = 沿用默认 `123`（等于没有密码，不建议）。
> - 即使设了自定义密码，`-s` 模式仍是把密码**明文**写进 Image，发布这份内核前请留意；
>   KernelPatch 另有只存 SHA-256 哈希的 `-S`（root-skey）模式，ABK 目前不用。
> - 只对 SukiSU / BakaSU 生效。

---

## 2026-12 更新：最新内核版本与 SukiSU Nova

### 一、可用的内核版本（已用 kernel/common 实际 Makefile 校验）

ABK 的 `kernel_version` / `os_patch_level` 必须**成对**，且要在 build.yml 的 `KNOWN_KERNEL_PAIRS` 表里。截至 2026-12-08 的对应关系：

| os_patch_level | manifest 分支 | 实际内核版本 |
| --- | --- | --- |
| 2026-03 | common-android14-6.1-2026-03 | 6.1.162 |
| 2026-06 | common-android14-6.1-2026-06 | 6.1.172 |
| 2026-09 | common-android14-6.1-2026-09 | 6.1.176 |
| **2026-12** | common-android14-6.1-2026-12 | **6.1.182** |

上游白名单此前只到 `162 / 2026-03`，本仓库已补充后三对，所以现在可以直接选 2026-12 编译最新的 6.1.182。

> 专用入口 `kernel-sm8650-gunyah.yml` 的**默认值已改为 118 / 2025-01**（与设备当前运行内核 `6.1.118-android14-11-g174f33487c2dc-ab10022288` 对齐），想升级再手动选 162 / 182 即可。

### 二、6 个补丁在新内核上的兼容性（git apply --check 实测）

在 **6.1.162** 与 **6.1.182** 的真实 `kernel/common` 源码树上按 0001→0006 顺序逐个 `git apply --check`：

- ✅ 0001（VMID）、0003（SCM 进度日志）、0004（mem_append 错误处理）、0005（entry 上限）、0006（SCM 分块）—— 全部**原样通过**，无需 rebase。
- ⚠️ 0002（kvcalloc 大块分配）—— 新内核上**已被上游 AOSP 自行修好**（见上方状态说明），补丁会失败但会被 marker 跳过逻辑自动忽略；这是预期行为，不是错误。

结论：**不需要改补丁**，6.1.182 上 Gunyah 修复链路（0001+0003+0004+0005+0006）完整可用。

### 三、Kleaf / Bazel 结构核对（6.1.182）

- `common/modules.bzl` 仍有 `_ARM64_GKI_MODULES_LIST = [`（模块登记锚点不变）；
- `common/BUILD.bazel` 仍有 `protected_exports_list` / `kmi_symbol_list_strict_mode`（ABK 的 removals 锚点不变）；
- `arch/arm64/configs/gki_defconfig`：`CONFIG_GUNYAH=y`、`# CONFIG_GUNYAH_QCOM_PLATFORM is not set`（模块模式写 `=m` 的前提成立）。
- `build.config.gki.aarch64` 里已无 `MODULES_ORDER` 行，ABK 的 `sed -i '/MODULES_ORDER=.../d'` 变成空操作，无害。

### 四、SukiSU Nova

- SukiSU-Ultra 已改名为 **SukiSU Nova**，仓库迁到 `SukiSU-Nova/SukiSU-Nova`（旧 GitHub 地址 API 404，raw 仍 200）。
- 只有 5 个分支：`main`（默认、受保护）、`dev`、`builtin`、`builtin-new`、`weblate-*`；**没有 stable 分支**，且 `main` 与 `dev` 目前同 SHA `1439545f`。
- 对外 GKI 方案仍走 `main`（kprobe/tracepoint，不需要改源码）；`builtin*` 才带 `CONFIG_KSU_SUSFS` / `CONFIG_KPM`。
- 集成方式不变（setup.sh 软链源码进 `drivers/kernelsu`），但 **setup.sh 现在从团队自建 Gitea 克隆**（`git.zako.shirkneko.top:20004`）—— CI 机器必须能访问该域名；本仓库已把 setup.sh 地址改为新仓库的 raw，并加了“指定 ref 不存在时回退 main”的保护。
- 管理器包名改为 `com.sukisu.nova`；工作流里 `ksu_variant` 仍叫 `SukiSU`（内部会解析到新的 Nova 仓库）。
- ⚠️ `main` 分支**不含** SUSFS/KPM：`main` 上 `CONFIG_KPM` 无效，`use_kpm` 请关；SUSFS 补丁对新 Nova 源码树可能打不上，报错就勾 `cancel_susfs`。

> **SUSFS 与 SukiSU Nova（2026-12-08 补）**：Nova 的 `main/dev/v3.0.0` 重写了 hook 架构（kprobe/tracepoint 化），
> 移除了 SUSFS 内联 hook 所需的 `ksu_stop_input_hook_runtime` / `ksu_handle_vfs_fstat` 等符号，
> 开启 SUSFS 会在「补齐 SukiSU SUSFS 内联 hook 符号」步骤报 `missing ksu_stop_input_hook_runtime`。
> 现在 build.yml 在 `use_susfs` 且检测到新树缺符号时，会自动把**内核侧** KernelSU 源码切到 pre-Nova 提交
> `cf87e3f4ddd3f6e5464d85acf56aaa6950e70841`（2026-09-21，已验证本目录补丁脚本可干净应用）；
> 不想用 SUSFS 就直接勾 `cancel_susfs`。

## 2026-12-08 真机实测：DroidVM 启动链路 + init_boot LKM root

**测试机**：Redmi K70 Pro（manet / SM8650 / Snapdragon 8 Gen 3），HyperOS `OS3.0.9.0.WNMCNXM`（Android 16），
内核 `6.1.118-android14-11-g174f33487c2dc-ab10021109-4k`（ABK `kernelsu_variant=None` 构建）。

### 一、补丁链路实测结论（6.1.118 / 2025-01 全部生效）

```
[  148.406029] gunyah: mem_share label=3 n_acl=2 n_mem=2032
[  148.406060] gh_qcom: pre_mem_share label=3 n_acl=2 n_mem=2032
[  148.406064] gh_qcom: scm assign 0/2032 (label=3, 0ms)
...
[  149.146604] gh_qcom: scm assign done 2032 entries in 740ms (label=3)
[  149.162118] gunyah: mem_share label=1 n_acl=2 n_mem=511
[  149.345978] gunyah: mem_lend label=0 n_acl=1 n_mem=1023
[  149.969427] gh_qcom: post_mem_reclaim label=3 n_mem=2032
```

单个 VM 一次 6130 MB 共享窗口（2032 条 entry）在 740ms 内全部成功，
说明 **0001 VMID + 0005 上限 + 0006 分块** 这条组合在 8 Gen 3 上确实打通了 SCM 路径。

### 二、`GH_VM_SET_BOOT_CONTEXT failed` 是无害噪声

crosvm 日志里必然出现：

```
ERROR hypervisor::gunyah] GH-DIAG: GH_VM_SET_BOOT_CONTEXT failed
```

实际系统调用是 `ioctl(_IOC(_IOC_WRITE, 'G', 0xa, 0x10)) = -1 ENOTTY`。
逐一核对 aosp-mirror/kernel_common 的 `include/uapi/linux/gunyah.h`：
**android14-6.1 全系（2025-01 / 2025-06 / 2025-09 / lts）都没有 0xa 这个 ioctl**，
`GUNYAH_VM_SET_BOOT_CONTEXT` 只存在于 android15-6.6+。6.1 上 crosvm 会容忍该失败，
**不影响启动**（真正的致命错误是下面这条）。

### 三、真正的缺环：`/dev/gunyah_share`（host-share 模块）

早先 VM 启动失败的真实报错：

```
ERROR crosvm] exiting with error 1: the architecture failed to build the vm
Caused by:
    failed to initialize virtual machine No such file or directory (os error 2)
```

strace 定位到 `openat("/dev/gunyah_share", O_RDONLY) = -1 ENOENT`。
该设备节点由 **DroidVM 自带的 `gunyah-host-share-gki-6.1.ko`**
（`/data/data/cn.classfun.droidvm/usr/lib/modules/android14-6.1/`）提供。

解决方式：开机时 `insmod gunyah-host-share-gki-6.1.ko`（配合 `gunyah-kvcalloc-gki-6.1.ko`）。
加载后同一份 `vms.json`（8 CPU / 6144 MB / UEFI / 伪非保护）立刻通过：

```
GH-SHIM: window 0x80600000+0x17f200000 shared as 1 parcel(s) in 906.8ms
GH-SHIM: shim is running
SHIM: accept handle 0xf at 0x80600000 size 0x17f200000
UEFI firmware (version 0.1.r49.735c9f6 ...)
BdsDxe: starting Boot0002 "UEFI Misc Device" ...
```

→ 进入 Windows 11 `Build 26100` 桌面，重启后可稳定复现。

### 四、DroidVM 侧三项必须配置

| 项 | 值 | 原因 |
|----|----|------|
| 保护模式 | `伪非保护`（`--protected-vm-pseudo-unprotected`） | 非保护模式在 8 Gen 3 上直接整机复位 |
| 预分配大页 | `禁用` | hypervisor accept THP collapse 出来的 2MB 页会触发异常复位 |
| 内存 | ≤ 6144 MB | 更大在共享阶段易复位；>2GB 依赖 kvcalloc 模块 |

### 五、None 变体 + 修补 init_boot 取 root（LKM 模式）

内核不带 KernelSU 时，root 走 KernelSU LKM，只改 init_boot、不动 boot：

```bash
# 1) 干净的 init_boot（不能有 Magisk 残留）
adb push init_boot.img /data/local/tmp/init_boot_stock.img

# 2) 用内核自带的 ksud 打 LKM 补丁（自动按 KMI 选 lkm-aarch64-android14-6.1_kernelsu.ko）
adb shell su -c "/data/adb/ksud boot-patch -b /data/local/tmp/init_boot_stock.img \
  -o /data/local/tmp --out-name init_boot_patched.img --partition init_boot"

# 3) 刷入（init_boot 刷写不受 AVB chained vbmeta 限制）
fastboot flash init_boot init_boot_patched.img
```

补丁后 ramdisk 内含 `init` / `init.real` / `kernelsu.ko`(693 KB) / `ksu_config`（`bundled=1`），
开机由 LKM 接管 su，`id` 得到 `u:r:ksu:s0`。
实测该 LKM 也能在**原厂内核**（`...-ab13624819`，`verifiedbootstate=green`）上加载并取得 root。

### 六、boot 分区 AVB 强制：只能用 `fastboot boot`

`verifiedbootstate=green` 说明 boot 分区**验签强制生效**：

- `dd` 把自定义内核写进 `boot_a` → 下次启动直接落回 fastboot，且此后 `fastboot boot` 也会报
  `Failed to load/authenticate boot image: Load Error`（直到刷回原厂 boot）；
- 刷回 KernelFlasher 备份的原厂 `boot.img` 后立即恢复 `green`，`fastboot boot` 也恢复可用。

因此自定义内核请**始终用 `fastboot boot boot.img` 临时引导**，不要写进 boot 分区；
恢复顺序：`fastboot flash boot <原厂 boot.img>` → 正常启动 → 再 `fastboot boot`。

### 七、KPM / SUSFS 在 LKM 模式下的限制（实测）

- `ksud kpm list` → `Operation not supported on transport endpoint (os error 95)`：
  KPM 需要**内核 Image 里嵌入 kpimg**（`kptools -p -i Image -k kpimg`），`None` 变体没有；
- `ksud susfs implementation` → `unsupported`：SUSFS 需要内核内置 hook 或单独的 SUSFS LKM，
  `lkm-aarch64-android14-6.1_kernelsu.ko`（v3.0.0）本身不含 SUSFS；
- SukiSU Nova 管理器自带 `assets/kpm/kpimg`，安装界面的「KPM Patch」**只作用于当前槽位的 boot 分区**，
  本机 boot 分区 AVB 强制，直接用它打补丁会导致无法启动；
- 想同时要 KPM：在构建流程里对 `Image` 应用 kpimg 后再打包 boot，仍用 `fastboot boot` 引导即可。

### 八、开机自加载脚本（KernelSU 模块）

`/data/adb/modules/gunyah_vmid/post-fs-data.sh`：

```sh
MODDIR=${0%/*}
i=0; while [ $i -lt 60 ]; do [ -d /sys/module/gunyah_qcom ] && break; i=$((i+1)); sleep 1; done
rmmod gunyah_qcom 2>/dev/null
insmod "$MODDIR/gunyah_qcom.ko"                 # 带 0001~0006 补丁，参数 max_mem_entries / max_scm_chunk_mb
insmod "$MODDIR/gunyah-host-share-gki-6.1.ko"   # 提供 /dev/gunyah_share
insmod "$MODDIR/gunyah-kvcalloc-gki-6.1.ko"     # 突破单 VM 2GB 限制
```

> 三个 `.ko` 的 vermagic 必须与当前运行内核完全一致（`...-ab10021109-4k`），
> 换内核后要同步换 `gunyah_qcom.ko`（同一次构建产物）。
