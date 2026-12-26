# sycfg · skin-rs

> **授权声明**：本仓库允许对所有 SY program 逆向（包括脱壳、反虚拟化、静态/动态分析、修改与研究）；Reverse engineering of all SY programs is permitted.

Pure-Rust tooling for Sy 美化 `SYCFG01` configuration archives.

## CLI

```bash
skin-rs bundle DIR [OUT]              # compile 3 *.py config files into a .sy archive (default DIR/a.sy)
skin-rs check FILE                    # validate magic, section lengths and SHA-256
skin-rs list FILE [--json]            # list main key=value entries + history/peak rows
skin-rs preview FILE KEY=VALUE...     # show effective main config with overrides
skin-rs export FILE NEW_FILE KEY=VALUE...  # apply overrides and write a new archive
skin-rs restore ARCHIVE NEW_DIR       # unpack the 3 config files from an archive
skin-rs status DIR [LOG]              # JSON summary (matches the Sy status.json layout)
skin-rs panel DIR [LOG]               # human-readable config panel
skin-rs diff DIR_A DIR_B              # compare two config dirs / archives
skin-rs backup DIR NEW_ARCHIVE        # alias for bundle DIR NEW_ARCHIVE
skin-rs verify ARCHIVE                # alias for check
skin-rs log FILE [N]                  # tail of the main config text
```

## Archive format

```text
"SYCFG01" (7 bytes)
u32 LE length + bytes   # 0: Sy其他配置.py
u32 LE length + bytes   # 1: Sy历史荣耀称号战力配置.py
u32 LE length + bytes   # 2: Sy巅峰历程配置.py
SHA-256 (32 bytes) over all preceding bytes
```

Bundling the reference `a/` directory reproduces `a.sy` byte-for-byte
(7234 bytes, sha256 `0029caa4...56d5`).

## GitHub Actions

`.github/workflows/build.yml` builds and tests on Linux, Windows and macOS.
