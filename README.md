# GTNHExtLib

Slowmoving external NH deps

Currently bundled:
- `it.unimi.dsi:fastutil` (Apache 2.0)
- `org.joml:joml` (MIT)
- `com.mojang:brigadier` (MIT)
- `com.github.GTNewHorizons:DataFixerUpper-J8` (MIT)
- `org.xerial:sqlite-jdbc` (Apache 2.0)
- `com.github.luben:zstd-jni` (BSD 2-Clause)
- `org.lz4:lz4-java` (Apache 2.0)
- `org.tukaani:xz` (0BSD)
- `com.electronwill.night-config:core/toml/json` (LGPL 3.0)
- `xyz.wagyourtail.jvmdowngrader:jvmdowngrader-java-api` (LGPL 2.1, downgraded-8 + downgraded-17 variants)

## Two distribution variants

- **Slim** primary download: only the dep manifest + DepLoader runtime. DepLoader downloads bundled deps from Maven on first launch. Smaller, requires network.
- **Fat** embeddeds deps. Offline-capable. Natives of sqlite-jdbc and zstd-jni are only kept for Windows, Linux and macOS on x86_64/aarch64.

Installing both side by side is a Forge duplicate-modid error.
