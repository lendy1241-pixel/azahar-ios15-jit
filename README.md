本仓库给 Azahar 2127.1 的 libretro iOS 核心打补丁：在 TrollStore「Open with JIT」（进程带 CS_DEBUGGED、可 mprotect 出可执行页）时启用 dynarmic CPU JIT，否则自动退回原来的解释器。
构建由 GitHub Actions（macOS）完成，产物为 azahar_libretro.dylib。
Azahar 采用 GPLv3 或更高版本许可，本补丁同样以 GPLv3+ 发布。
