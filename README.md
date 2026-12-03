<div align="start">
  <h1>Kernel Build Action for Lancelot, Merlin & Selene</h1>
  <h3><i>Powered By GitHub Actions</i></h3>
</div>

A workflow to automatically build an Android kernel

## Usage Guide

> [!NOTE]
> You will need a GitHub account.

<details>
  <summary><i>Click to expand</i></summary>

> ### 1.
> ![01](guide/images/01.png)

> ### 2.
> ![02](guide/images/02.png)

> ### 3.
> ![03](guide/images/03.png)

> ### 4.
> ![04](guide/images/04.png)

> ### 5.
> ![05](guide/images/05.png)

> ### 6.
> ![06](guide/images/06.png)

> ### 7.
> ![07](guide/images/07.png)

> ### 8.
> ![08](guide/images/08.png)

> ### 9.
> ![09](guide/images/09.png)

> ### 10.
> ![10](guide/images/10.png)

> ### 11.
> ![11](guide/images/11.png)
> **Note:** Reload this page if the yellow circle does not appear.

> ### 12.
> ![12](guide/images/12.png)

> ### 13.
> ![13](guide/images/13.png)

> ### 14.
> ![14](guide/images/14.png)

</details>

## Options Guide

> [!NOTE]
> Every workflow target reads its own env file: [config-ksun.env](config-ksun.env) for `ksun`/`ksun-old`, [config-xxksu.env](config-xxksu.env) for `xxksu`/`xxksu-old`, [config-finasu.env](config-finasu.env) for `finasu`/`finasu-old` and [config-base.env](config-base.env) for `base`. The `-old` targets load the same file as their A13+ counterpart (`-old` is stripped before the filename is built) and only differ by `TARGET_SUFFIX`/`ANDROID_TAG`.

| Base section options | Optional | Description | Example value |
|---------------------|----------|-------------|----------------|
| KERNEL_SOURCE | <div align="center">❌</div> | Link to kernel repository | `https://github.com/Jbub5/android_kernel_xiaomi_mt6768` |
| KERNEL_SOURCE_BRANCH | <div align="center">❌</div> | Branch name of kernel repository | <div align="center">`kernel-tree`</div> |
| KERNEL_ARCH | <div align="center">❌</div> | The Linux kernel architecture | <div align="center">`arm64`</div> |
| KERNEL_IMAGE_NAME | <div align="center">❌</div> | Format of the kernel image for flashable AnyKernel3 zip | <div align="center">`Image.gz-dtb`</div> |
| KERNEL_CONFIG_BASE | <div align="center">❌</div> | Base defconfig path under `arch/<arch>/configs` | `vendor/mt6768_defconfig` |
| KERNEL_CONFIG_FRAGMENT_DIR | <div align="center">❌</div> | Directory holding the device fragment, from which `$(DEVICE).config` is merged over the base. Leave empty to use the base defconfig alone | <div align="center">`vendor`</div> |

<br>

| Identity section options | Optional | Description | Example value |
|--------------------------|----------|-------------|---------------|
| KERNEL_IDENTITY | <div align="center">✅</div> | Name stamped on the uploaded artifacts: `<identity>-<Device><suffix>-<label>-Image.gz-dtb`, `<identity>-<Device><suffix>-<label>-flashable` (holding `<identity>-<Device><suffix>-<label>.zip`) and `<identity>-boot<suffix>-<label>`. `<label>` is the target label (`Base`, `FinaSU`, `KSUN`, `xxksu`), so every matrix target uploads distinctly named artifacts. Empty keeps the original naming | <div align="center">`NotAlice`</div> |
| KERNEL_LOCALVERSION | <div align="center">✅</div> | Written to `CONFIG_LOCALVERSION`, i.e. the suffix of `uname -r`. The value of the vendor defconfig is replaced, not appended to | <div align="center">`-NotAlice`</div> |
| KERNEL_BUILD_USER | <div align="center">✅</div> | Value of `KBUILD_BUILD_USER` compiled into the kernel (`/proc/version`) | <div align="center">`NotAlice`</div> |
| KERNEL_BUILD_HOST | <div align="center">✅</div> | Value of `KBUILD_BUILD_HOST` compiled into the kernel (`/proc/version`) | <div align="center">`NotAlice-Builder`</div> |

<br>

| KernelSU section options | Optional | Description | Example value |
|--------------------------|----------|-------------|---------------|
| ENABLE_KERNELSU | <div align="center">✅</div> | Enables accounting for the KernelSU options written below | <div align="center">`true`</div> |
| KERNELSU_SETUP_SOURCE | <div align="center">❌</div> | Link to KernelSU setup script | `https://raw.githubusercontent.com/tiann/KernelSU/main/kernel/setup.sh` |
| KERNELSU_TAG | <div align="center">✅</div> | Repository branch or tag of KernelSU | <div align="center">`v1.0.1`</div> |
| ADD_KPROBES_CONFIG | <div align="center">✅</div> | Apply [patches](https://kernelsu.org/guide/how-to-integrate-for-non-gki.html#integrate-with-kprobe) kernel source code to support KernelSU installation via kprobe | <div align="center">`false`</div> |
| KSU_HOOKS_PATCH | <div align="center">✅</div> | Apply [patches](https://kernelsu.org/guide/how-to-integrate-for-non-gki.html#manually-modify-the-kernel-source) kernel source code to support KernelSU | <div align="center">`false`</div> |
| KSU_REVERT | <div align="center">✅</div> | Revert the [commit](https://github.com/tiann/KernelSU/commit/898e9d4f8ca9b2f46b0c6b36b80a872b5b88d899) that removed non-GKI kernel support | <div align="center">`true`</div> |
<!-- | KSU_EXPECTED_SIZE | idk | idk | idk | -->
<!-- | KSU_EXPECTED_HASH | idk | idk | idk | -->
> [!IMPORTANT]
> [KernelSU](https://kernelsu.org/guide/what-is-kernelsu.html) [no longer supports non-GKI kernels](https://github.com/tiann/KernelSU/issues/1705) after version [v1.0.0](https://github.com/tiann/KernelSU/releases/tag/v1.0.0). The last supported version is [v0.9.5](https://github.com/tiann/KernelSU/releases/tag/v0.9.5), please make sure to use the correct tag.

<br>

| FinaSU section options | Optional | Description | Example value |
|------------------------|----------|-------------|---------------|
| KSU_ARTIFACT_LABEL | <div align="center">✅</div> | Root solution name used in the artifact file name | <div align="center">`FinaSU`</div> |
| FINASU_BUILTIN | <div align="center">✅</div> | Build [FinaSU](https://github.com/LyraVoid/FinaSU) as a built-in driver: forces `CONFIG_KSU=y`, `CONFIG_KALLSYMS=y`, `CONFIG_KALLSYMS_ALL=y`, `CONFIG_KPROBES=y`, `CONFIG_EXT4_FS=y`, `CONFIG_FTRACE=y`, `CONFIG_SECURITY=y`, `CONFIG_SECURITY_SELINUX=y`, `CONFIG_AUDIT=y` and `CONFIG_AUDITSYSCALL=y` | <div align="center">`true`</div> |
| FINASU_DROP_BAKASU | <div align="center">✅</div> | Remove the in-tree BakaSU driver (`drivers/bakasu`) that also claims `CONFIG_KSU`, which would otherwise cause a duplicate Kconfig symbol and a second root driver | <div align="center">`true`</div> |
| FINASU_GATE_TREE_KSU_HOOKS | <div align="center">✅</div> | Re-gate only the tree's BakaSU manual-hook call sites (the files that call `ksu_handle_*`) behind `CONFIG_KSU_MANUAL_HOOK`, because FinaSU hooks the syscall layer through the `sys_enter` tracepoint instead | <div align="center">`true`</div> |
| FINASU_4_19_COMPAT | <div align="center">✅</div> | Apply [patches/KERNEL_VFS_COMPAT_4.19.patch](patches/KERNEL_VFS_COMPAT_4.19.patch), [patches/FINASU_SELINUX_419_KERNEL.patch](patches/FINASU_SELINUX_419_KERNEL.patch), [patches/FINASU_4.19_COMPAT.patch](patches/FINASU_4.19_COMPAT.patch), [patches/FINASU_4.19_MODULE_NS.patch](patches/FINASU_4.19_MODULE_NS.patch), [patches/FINASU_4.19_FILE_WRAPPER.patch](patches/FINASU_4.19_FILE_WRAPPER.patch), [patches/FINASU_4.19_SECCOMP.patch](patches/FINASU_4.19_SECCOMP.patch), [patches/FINASU_4.19_MOUNT_HEADER.patch](patches/FINASU_4.19_MOUNT_HEADER.patch), [patches/FINASU_4.19_DYNAMIC_MANAGER.patch](patches/FINASU_4.19_DYNAMIC_MANAGER.patch) and [patches/FINASU_SELINUX_419.patch](patches/FINASU_SELINUX_419.patch) so FinaSU v1.8.0 can be compiled against a 4.19 tree. The version digits use underscores because a dot is property dereferencing in a GitHub Actions expression and is rejected there. **Not validated end to end - see the section below before enabling** | <div align="center">`false`</div> |
> [!IMPORTANT]
> FinaSU only trusts the manager APK whose size and signature match `KSU_EXPECTED_SIZE`/`KSU_EXPECTED_HASH`. Fill both in the config after building your own manager, otherwise the driver keeps its placeholder values and no manager is recognized.
> [!NOTE]
> `CONFIG_HEADERS_INSTALL` is deliberately not enabled - FinaSU only warns and builds with `-DKSU_NO_PREINIT` when the target UAPI headers are missing.

<br>

| APatch section options | Optional | Description | Example value |
|------------------------|----------|-------------|---------------|
| ADD_APATCH_SUPPORT | <div align="center">✅</div> | Add [required configs](https://apatch.dev/install.html#install-requirements) for [APatch](https://apatch.dev/what-is-apatch.html) and accounting for options written below | <div align="center">`false`</div> |
| FIX_APATCH_OPENELA | <div align="center">✅</div> | Apply fix for https://github.com/bmax121/APatch/issues/400 | <div align="center">`false`</div> |

<br>

| Compiler section options | Optional | Description | Example value |
|--------------------------|----------|-------------|---------------|
| USE_CLANG | <div align="center">✅</div> | Enable Clang toolchain usage and accounting for options written below | <div align="center">`true`</div> |
| CLANG_SOURCE | <div align="center">❌</div> | Link to clang archive or repository | `https://github.com/ZyCromerZ/Clang/releases/download/21.0.0git-20250415-release/Clang-21.0.0git-20250415.tar.gz` |
| CLANG_BRANCH | <div align="center">✅</div> | Branch name of clang repository | <div align="center">`main`</div> |
| USE_GCC | <div align="center">✅</div> | Enable GCC toolchain usage and accounting for options written below | <div align="center">`false`</div> |
| USE_GCC_64 | <div align="center">✅</div> | Enable GCC 64-bit | <div align="center">`true`</div> |
| GCC_64_SOURCE | <div align="center">❌</div> | Link to GCC 64-bit archive or repository | `https://snapshots.linaro.org/gnu-toolchain/14.0-2023.06-1/aarch64-linux-gnu/gcc-linaro-14.0.0-2023.06-x86_64_aarch64-linux-gnu.tar.xz` |
| GCC_64_BRANCH | <div align="center">✅</div> | Branch name of GCC 64-bit repository | <div align="center">`main`</div> |
| USE_GCC_32 | <div align="center">✅</div> | Enable GCC 32-bit | <div align="center">`true`</div> |
| GCC_32_SOURCE | <div align="center">❌</div> | Link to GCC 32-bit archive or repository | `https://snapshots.linaro.org/gnu-toolchain/14.0-2023.06-1/arm-linux-gnueabihf/gcc-linaro-14.0.0-2023.06-x86_64_arm-linux-gnueabihf.tar.xz` |
| GCC_32_BRANCH | <div align="center">✅</div> | Branch name of GCC 32-bit repository | <div align="center">`main`</div> |
> [!IMPORTANT]
> You can use only Clang or GCC, but not both at the same time.

<br>

| Anykernel3 section options | Optional | Description | Example value |
|----------------------------|----------|-------------|---------------|
| USE_ANYKERNEL3 | <div align="center">✅</div> | Enable creating flashable AnyKernel3 zip and accounting for options written below | <div align="center">`true`</div> |
| ANYKERNEL3_SOURCE | <div align="center">❌</div> | Link to AnyKernel3 source | `https://github.com/Jbub5/AnyKernel3.git` |
| ANYKERNEL3_BRANCH | <div align="center">✅</div> | Branch name of AnyKernel3 repository | <div align="center">`proton`</div> |
| ANYKERNEL3_KERNEL_STRING | <div align="center">✅</div> | Text shown as `kernel.string` when the zip is flashed. Empty keeps the string shipped by the AnyKernel3 branch | <div align="center">`NotAlice Kernel`</div> |
| ANYKERNEL3_DEVICECHECK | <div align="center">✅</div> | Turn the installer's own device check on and narrow it to the build's device: sets `do.devicecheck=1`, drops every `device.name*` line and adds `device.name1=<select_device>`. Empty keeps the installer shipped by the AnyKernel3 branch (no check at all) | <div align="center">`true`</div> |

<br>

| Build section options | Optional | Description | Example value |
|-----------------------|----------|-------------|---------------|
| EXTRA_CMDS | <div align="center">✅</div> | Additional compiler options | `LLVM=1 LLVM_IAS=1 LD=ld.lld AS=llvm-as AR=llvm-ar NM=llvm-nm OBJCOPY=llvm-objcopy OBJDUMP=llvm-objdump READELF=llvm-readelf STRIP=llvm-strip CROSS_COMPILE=aarch64-linux-gnu- CROSS_COMPILE_ARM32=arm-linux-gnueabi- CROSS_COMPILE_COMPAT=arm-linux-gnueabi- CONFIG_NO_ERROR_ON_MISMATCH=y TARGET_BUILD_VARIANT=user` |
| DISABLE_LTO | <div align="center">✅</div> | [LTO](https://llvm.org/docs/LinkTimeOptimization.html) is used to optimize the kernel but sometimes causes errors | <div align="center">`false`</div> |
| DISABLE_CC_WERROR | <div align="center">✅</div> | Disable CONFIG_CC_WERROR | <div align="center">`false`</div> |
| ENABLE_PYTHON2 | <div align="center">✅</div> | Many old kernels require python2 to build them | <div align="center">`false`</div> |
| ENABLE_CCACHE | <div align="center">✅</div> | Enable [ccache](https://ccache.dev) | <div align="center">`false`</div> |
| BUILD_JOBS | <div align="center">✅</div> | Hard cap on kernel make parallelism (`make -j`, applied to both the Kconfig resolution and the compilation). GitHub-hosted runners have 2-4 vCPUs and a `-j$(nproc)` build of this 4.19 tree OOMs: the linker is killed and `cc1` reports `LLVM ERROR: IO failure on output stream: Broken pipe`. The workflow validates this value (non-numeric or `0` falls back to 2) and clamps it to the runner's CPU count | <div align="center">`2`</div> |
| REMOVE_UNUSED_PACKAGES| <div align="center">✅</div> | Remove unnecessary packages and free up more disk space for builder | <div align="center">`false`</div> |
| NEED_DTBO | <div align="center">✅</div> | Upload DTBO | <div align="center">`false`</div> |
| BUILD_BOOT_IMG | <div align="center">✅</div> | Repack a boot image by replacing the kernel in it with the compiled kernel. The result is uploaded as `<KERNEL_IDENTITY>-boot` / `<KERNEL_IDENTITY>-boot.img` | <div align="center">`false`</div> |
| SOURCE_BOOT_IMAGE | <div align="center">✅</div> | Stock boot image used as repack input: a repository-relative path (`boot-images/selene/boot.img`, see [its README](boot-images/selene/README.md)) or an `http(s)`/`ftp` URL to the exact image for the device and firmware you run | <div align="center">`boot-images/selene/boot.img`</div> |
> [!WARNING]
> The stock boot image must come from the exact device and firmware release. An image from another model, another MIUI build or a ROM port produces a boot image your phone cannot use. Do not point this at an example image from another project.

<br>

| Misc section options | Optional | Description | Example value |
|----------------------|----------|-------------|---------------|
| OLD_ANDROID_SUPPORT | <div align="center">✅</div> | Enable support for MIUI 12.5 and custom ROMs based on Android 11 through 12 | <div align="center">`false`</div> |
| ADD_OVERLAYFS_CONFIG | <div align="center">✅</div> | Automatically put the configs needed for OverlayFS into your defconfig | <div align="center">`false`</div> |
> [!IMPORTANT]
> Enabling OLD_ANDROID_SUPPORT breaks support for Android 13+.

<br>

| Proton specific section options | Optional | Description | Example value |
|----------------------------------|----------|-------------|---------------|
| FIX_WIFI_SPEED | <div align="center">✅</div> | Rollback to old connectivity drivers that have better Wi-Fi speed, but cause spontaneous reboots on some devices | <div align="center">`false`</div> |

## FinaSU v1.8.0 on this 4.19 kernel

The kernel source used here is Linux 4.19. FinaSU v1.8.0 is written against newer
kernels, so `FINASU_4_19_COMPAT` exists to carry the port. It is `false` by
default because the port is **not validated**: CI build attempts have not yet
completed successfully. The SELinux and fsnotify gaps are covered by the
compatibility patches below; one unrelated gap (BTF parsing) remains.

Fifteen patches make up the port, applied in this order:

| Patch | What it changes |
|-------|-----------------|
| [patches/KERNEL_VFS_COMPAT_4.19.patch](patches/KERNEL_VFS_COMPAT_4.19.patch) | Adds `path_umount()` (5.9) and `path_mount()` (5.6) to `fs/namespace.c` / `include/linux/mount.h`. Both wrap routines this tree already has: `path_umount()` reuses the checks of `ksys_umount()` plus `do_umount()`, and `path_mount()` covers only the `MS_PRIVATE \| MS_REC` form the driver uses (`do_change_type()`) and returns `-EINVAL` for anything else |
| [patches/FINASU_SELINUX_419_KERNEL.patch](patches/FINASU_SELINUX_419_KERNEL.patch) | Adds `selinux_policy_load_lock()`/`selinux_policy_load_unlock()` around the 4.19 security server. `security_load_policy()` holds the new mutex for its whole body, including the SID conversion and the old-policy save that happen outside `policy_rwlock`; the FinaSU editor holds it across duplicate → modify → commit. Without it a concurrent policy load and a FinaSU update can lose updates or free policy memory the loader is still reading |
| [patches/FINASU_4.19_COMPAT.patch](patches/FINASU_4.19_COMPAT.patch) | `task_work_add(current, cb, TWA_RESUME)` becomes `task_work_add(current, cb, true)` in `kernel/manager/dynamic_manager.c`, `kernel/manager/pkg_observer.c`, `kernel/policy/allowlist.c` and `kernel/supercall/supercall.c`. 4.19 spells the "run on return to userspace" case as `bool notify`, which is what `TWA_RESUME` means in 5.8+ |
| [patches/FINASU_4.19_MODULE_NS.patch](patches/FINASU_4.19_MODULE_NS.patch) | Defines a guarded no-op `MODULE_IMPORT_NS()` fallback in `kernel/core/init.c` when the kernel does not provide one. Symbol namespaces only exist from Linux 5.4; FinaSU's VFS namespace import has no effect on this built-in 4.19 target |
| [patches/FINASU_4.19_FILE_WRAPPER.patch](patches/FINASU_4.19_FILE_WRAPPER.patch) | Guards `->iopoll()` (Linux 5.1) and `->remap_file_range()` with `REMAP_FILE_DEDUP` (Linux 4.20) in `kernel/infra/file_wrapper.c` behind `LINUX_VERSION_CODE` checks. 4.19 has neither member and dispatches `FICLONE`/`FIDEDUPERANGE` through the older `->clone_file_range()`/`->dedupe_file_range()` callbacks, so the wrapper leaves those operations unset instead of forwarding them |
| [patches/FINASU_4.19_SECCOMP.patch](patches/FINASU_4.19_SECCOMP.patch) | Compiles FinaSU's seccomp cache to no-ops when the kernel does not define `SECCOMP_ARCH_NATIVE_NR`. Linux 4.19 has no per-filter seccomp action cache (`struct action_cache` and the macro are 5.11+, backported to the Android common 5.10 kernels) and its `struct seccomp_filter` has no room for the bitmaps, so the driver cannot mirror the newer layout and the reboot allow-cache optimization is unavailable there |
| [patches/FINASU_4.19_MOUNT_HEADER.patch](patches/FINASU_4.19_MOUNT_HEADER.patch) | Guards the `<uapi/linux/mount.h>` include in `kernel/infra/su_mount_ns.c` behind `LINUX_VERSION_CODE >= 5.0`. `uapi/linux/mount.h` was split out of `uapi/linux/fs.h` in Linux 5.0 and does not exist in 4.19, where `<linux/fs.h>` still provides the `MS_*` flags the file uses (`MS_PRIVATE`, `MS_REC`); no flag is redefined and the mount logic is untouched. The guard is version-based rather than a header probe, so a 4.19 tree that backported `uapi/linux/mount.h` would still skip the include and use the `fs.h` definitions; both headers define the same flags, so the result is identical |
| [patches/FINASU_4.19_DYNAMIC_MANAGER.patch](patches/FINASU_4.19_DYNAMIC_MANAGER.patch) | Adds `#include <linux/sched/task.h>` to `kernel/manager/dynamic_manager.c`, which calls `put_task_struct()`. Linux 4.19 declares that helper in `linux/sched/task.h`; newer kernels reach it transitively through `<linux/sched.h>`. The include and all calls are otherwise unchanged |
| [patches/FINASU_4.19_ALLOWLIST.patch](patches/FINASU_4.19_ALLOWLIST.patch) | Adds the same explicit `<linux/sched/task.h>` include to `kernel/policy/allowlist.c`, which also calls `put_task_struct()` and otherwise fails to compile against 4.19 |
| [patches/FINASU_4.19_APP_PROFILE.patch](patches/FINASU_4.19_APP_PROFILE.patch) | Guards the reset of `current->seccomp.filter_count` in `kernel/policy/app_profile.c` with a Linux 5.9 version check. The field was added to `struct seccomp` in 5.9 and is absent from 4.19, so the reset is omitted only on older kernels |
| [patches/FINASU_4.19_SECCOMP_RELEASE.patch](patches/FINASU_4.19_SECCOMP_RELEASE.patch) | Uses `put_seccomp_filter()` instead of `seccomp_filter_release()` on kernels before 5.9. Linux 4.19 exposes the former API; the latter was introduced in 5.9. In `disable_seccomp()`, FinaSU copies the task before clearing its filter, so the 4.19 helper drops the copied task's filter reference |
| [patches/FINASU_4.19_SULOG.patch](patches/FINASU_4.19_SULOG.patch) | Replaces the unavailable `<linux/minmax.h>` include in `kernel/sulog/event.c` with `<linux/kernel.h>`, which provides the `min()` / `min_t()` macros on Linux 4.19; the event logic is unchanged |
| [patches/FINASU_4.19_SUPERCALL.patch](patches/FINASU_4.19_SUPERCALL.patch) | Adds `<linux/sched/signal.h>` to `kernel/supercall/dispatch.c`. On Linux 4.19 this header exposes `task_pgrp()` and `task_session()`, and includes `linux/sched/task.h` for `tasklist_lock` and `init_task`; newer kernels had supplied these declarations transitively |
| [patches/FINASU_4.19_SYMTAB_SEARCH.patch](patches/FINASU_4.19_SYMTAB_SEARCH.patch) | Defines the pre-5.9 `symtab_search()` compatibility macro in `kernel/feature/selinux_hide.c`, forwarding lookup to the 4.19 `hashtab_search((s)->table, name)` API. Linux 4.19's SELinux `symtab.h` has the pointer-backed `struct symtab` but does not declare `symtab_search()`; the helper was introduced in 5.9 |
| [patches/FINASU_SELINUX_419.patch](patches/FINASU_SELINUX_419.patch) | The SELinux compatibility layer: `struct selinux_policy` is mapped onto the permanent `struct selinux_ss`, policies are committed in place under `policy_rwlock` while the kernel policy-load mutex is held, the `policydb` per-type arrays are grown as `flex_array`s, the pre-5.9 `filename_trans` tuple layout is used, SID lookups go through `sidtab_search_force()`, the fake status page uses the `struct selinux_ss` members, and `pkg_observer.c` implements the 4.19 `handle_event`/`free_mark` fsnotify operations |

One optimisation is lost on 4.19: FinaSU can no longer pre-allow `reboot` in a
process's seccomp filter. A filtered process whose policy denies `reboot` - the
Manager app runs under the zygote filter - may see `reboot` refused by its own
seccomp policy; rebooting from an unfiltered root shell is unaffected. Nothing
else in the driver depends on the seccomp cache.

The E8.8 CI run applied the compatibility patches, including
`FINASU_4.19_APP_PROFILE.patch`, and reached FinaSU compilation. It stopped at
`kernel/sulog/event.c` because Linux 4.19 does not provide
`<linux/minmax.h>`. E8.9 added the targeted include compatibility patch, and
the E8.9 CI run confirmed that `sulog/event.o` compiled. That run then stopped
at `kernel/supercall/dispatch.c`: the file used `tasklist_lock`,
`init_task`, `task_pgrp()` and `task_session()` without including the
4.19 scheduler signal declarations. E8.10 adds
`FINASU_4.19_SUPERCALL.patch` for that missing header. The E8.10 CI run
confirmed that `supercall/dispatch.c` passed compilation and then stopped in
`feature/selinux_hide.c`: Linux 4.19 does not declare `symtab_search()`,
which was introduced in Linux 5.9. E8.11 adds
`FINASU_4.19_SYMTAB_SEARCH.patch`, mapping that lookup to the 4.19
`hashtab_search()` API. The E8.11 CI run then reached the final `vmlinux`
link and failed because `app_profile.c` referenced `seccomp_filter_release`,
which Linux 4.19 does not provide. E8.12 adds
`FINASU_4.19_SECCOMP_RELEASE.patch`, using the 4.19 `put_seccomp_filter()`
API for the copied task. This is a targeted compatibility fix, not a successful
build or runtime validation.

Gap that is **not** solved and will stop a 4.19 build:

| Location | Why it does not compile on 4.19 |
|----------|-------------------------------|
| `kernel/infra/btf_parser.c` | Reads `.BTF` from the kernel image. This tree has the BTF headers but 4.19 has no `CONFIG_DEBUG_INFO_BTF`, so the section it looks for is never emitted |

Also note that FinaSU's `kernel/Kbuild` refuses to build unless
`CONFIG_KALLSYMS_ALL=y`, and its hooks are registered through the `sys_enter`
tracepoint, which only exists when tracing is compiled in. Both are set by
`FINASU_BUILTIN`. SELinux is asserted as well: neither vendor defconfig sets
`CONFIG_SECURITY`/`CONFIG_SECURITY_SELINUX`, but FinaSU compiles its `selinux/`
objects unconditionally.

## Credits

- [xiaoleGun](https://github.com/xiaoleGun) for base
- [dabao1955](https://github.com/dabao1955) for format of README.md
