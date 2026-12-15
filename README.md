# Nikon Expeed 4/5 DSLR 固件工具（`tools` 分支）

尼康 EXPEED 4/5 单反固件更新包的解包、校验、切模块与重封装工具。

本仓库是 [LuoStickmin/Nikon-Expeed-4-and-5-firmware-tool](https://github.com/LuoStickmin/Nikon-Expeed-4-and-5-firmware-tool) 的 `tools` 分支（fork），只保留可直接使用的工具、密钥数据与简明说明；研究记录、验证过程和历史脚本保留在原项目。

[English](README.en.md)

> 本仓库不包含任何固件镜像。请自备合法获取、且你有权研究的 Nikon 固件 `.bin`。

## 功能

- 解密并校验 legacy 包装的 EXPEED 4/5 单反固件（标签位于 `0x00` 或 `0x20`）。
- 解出模块目录，校验模块 CRC16 与整包 CRC16，并按模块切分。
- 重建目录、替换或修补模块、重算两级 CRC；输出默认跟随输入形态（加密/明文）。
- 支持包装 B 的头部摘要重算（提供该机型的 K8 密钥时）。
- 附带通用密钥恢复工具（`extract_key*.py`，需要自备覆盖完整的加密镜像语料）。

## 依赖与环境

- Python 3（开发/验证环境：Python 3.12）
- NumPy
- 纯 Python，Windows / Linux / macOS 均可运行。

```bash
pip install numpy
```

## 快速开始

### 1. 解密并切模块（推荐）

`decrypt_dslr2.py` 自动识别标签位置，并在写盘前校验目录、所有模块 CRC 与整包 CRC：

```bash
python decrypt_dslr2.py --key key_all.json --firmware IMAGE.bin --out IMAGE.dec
```

会写出 `IMAGE.dec` 和 `IMAGE.dec.modules/`；`--out` 或 `.modules` 目录已存在时需加 `--force`。

### 2. 严格校验模式

标签在 `0x20` 的包装：

```bash
python decrypt_firmware.py --key key_all.json --firmware IMAGE.bin --out IMAGE.dec
```

标签在 `0x00` 的包装：

```bash
python decrypt_dslr.py --key key_all.json --firmware IMAGE.bin --out IMAGE.dec
```

D750 的 `_wma_ver01.00.00` 目录条目含 ASCII `crc.bin` 标签，严格校验器会拒绝它；请优先使用 `decrypt_dslr2.py`（见“已知问题”）。

### 3. 重新封包

```bash
# 位级往返自检：不改任何字节，产物应与输入逐字节相同
python repack_firmware.py --key key_all.json --firmware IMAGE.bin \
    --out IMAGE.self.bin --selftest

# 从切出的模块目录重建（允许模块大小变化）
python repack_firmware.py --key key_all.json --firmware IMAGE.bin \
    --modules-dir IMAGE.dec.modules --out IMAGE.repack.bin

# 原地修补一个模块
python repack_firmware.py --key key_all.json --firmware IMAGE.bin \
    --patch-module b1010_115a.bin:0x1000:deadbeef --out IMAGE.patched.bin
```

- 输出默认跟随输入：加密进 → 加密出，明文进 → 明文出；可用 `--encrypt` / `--plaintext` 强制指定。
- 包装 B 的 32 字节头部含 K8 摘要。`keys/` 中已有 D850 / D5 / D500 / D3400 / D5600 / D7500 的 K8，传入目录即可自动匹配：

```bash
python repack_firmware.py --key key_all.json --firmware IMAGE.bin \
    --k8 keys/ --patch-module b1010_115a.bin:0x1000:deadbeef --out IMAGE.patched.bin
```

未提供匹配的 K8 时，任何改变 body 的重封包默认会被拒绝（exit 8）；`--allow-stale-header` 可强制写盘，但会保留旧摘要。**这不代表相机或更新器会接受该镜像。**

### 4. 密钥恢复（可选）

仓库带有通用的密钥恢复工具（`extract_key.py`、`extract_key_dslr.py`、`extract_key_mix.py`）。它们需要一份填充覆盖完整的加密镜像语料（256 个 `T3` 块全部被填充扇区覆盖）；仓库不附带语料或任何固件样本。覆盖不足时会报出缺失的 `T3` 块号并退出。

```bash
python extract_key.py      --firmware-dir corpus --out key.json   # 标签在 0x20
python extract_key_dslr.py --firmware-dir corpus --out key.json   # 标签在 0x00
python extract_key_mix.py  --firmware-dir corpus --out key.json   # 两种包装混放
```

`key_all.json` 是已固化并带 SHA-256 自检的密钥集；自检不通过时工具会拒绝加载。

### 5. 明文容器

如果输入本来就是明文容器，`decrypt_dslr2.py` 和 `repack_firmware.py` 会先按明文解析并校验，不会再做第二次 XOR。

## 已收录的机型与版本

`key_all.json` 的 `sources` / `validated` 记录了以下 12 款机型、22 个版本：

| 机型 | 版本 |
| --- | --- |
| D3400 | 0110、0113 |
| D4S | 0133 |
| D500 | 0101、0111、0140 |
| D5300 | 0103 |
| D5500 | 0102 |
| D5600 | 0120 |
| D5 | 0120、0150 |
| D7200 | 0101、0104 |
| D7500 | 0112 |
| D750 | 0101、0102、0111、0115 |
| D810 | 0102、0114 |
| D850 | 0101、0131 |

已收录 K8 的机型：D3400、D500、D5600、D5、D7500、D850（见 `keys/`）。不在表中的机型未经验证。

## 固件容器速查

- 文件由“可选头部 + 32 字节空格标签 + body”组成；body 从空格标签开始，所有偏移均以 body 为基准。
- body 布局：`0x000` 32 字节空格标签；`0x020` BE32 模块数（1..64）；`0x024` BE32 目录长度（`48 + 32 × count`）；`0x028` 8 字节保留字段（零）；`0x030` 起为目录条目；随后是首尾相接的模块；`body[-16:-14]` 为整包 CRC16；最后 14 字节为零。
- 目录条目：16 字节名称 + BE32 start + BE32 length（含末尾 2 字节 CRC）+ 8 字节 tag。
- 每个模块末尾 2 字节是其负载的 CRC-16/XMODEM（大端）；整包 CRC 覆盖 `body[:-16]`（包含所有模块 CRC 与目录）。
- 包装 A：标签在 `0x00`；包装 B：前面有 32 字节头（前 20 字节为 `SHA1(decrypted_body || K8)`），标签在 `0x20`；新的 `0x260` 包装（Z 5II / Z 50II / Z 6III / ZR）不支持。

## 已知问题与限制

- **D750 的 `crc.bin` 标签**：`decrypt_firmware.py` 的严格校验要求 tag 全零，会拒绝 D750；`decrypt_dslr2.py` 使用放宽校验（仍检查目录与两级 CRC），`repack_firmware.py` 默认保留 tag。
- **包装 B 头部摘要**：`repack_firmware.py` 在 body 改动时需要匹配的 K8 才能重算头部摘要；否则默认拒绝写盘（exit 8）。`--allow-stale-header` 会产生头部摘要过期（STALE）的输出。CRC/摘要自洽不等于相机接受。
- **输出已存在**：解密与重封包工具在输出文件/目录已存在时要求 `--force`（否则 exit 2）。
- **未验证机型**：与 EXPEED 4/5 同世代但不在上表的机型不能假定适用；Z 系列新包装（`0x260`）不支持。包装方式由镜像决定，不由世代决定（例如 D3400 是 EXPEED 4 + 包装 B）。
- **版本号警告**：`decrypt_firmware.py` 在文件名中的版本数字未出现在模块名时会提示；这是提示，不是错误。
- **CRC 不是签名**：两级 CRC 只证明结构与完整性自洽；不是厂商签名，也不保证相机或更新器接受修改后的镜像。
- **不要直接刷入**：仓库不提供可刷写镜像；错误固件可能导致设备变砖。

### 退出码

- 解密工具：`0` 成功，`2` 参数错误/输出已存在，`3` 密钥无效，`4` 不支持的包装/方案，`5` 结构或 CRC 校验失败（不写盘）。
- `repack_firmware.py`：`0` 成功，`2` 用法错误，`3` 密钥无效，`4` 包装/方案不支持，`5` 输入容器无效，`7` 补丁或替换无法应用，`8` 自校验失败或拒绝写入过期头部摘要。

## 仓库内容

| 文件 | 作用 |
| --- | --- |
| `decrypt_firmware.py` | 解密、严格校验与目录解析（默认标签 `0x20`） |
| `decrypt_dslr.py` | 标签 `0x00` 的薄封装 |
| `decrypt_dslr2.py` | 自动识别标签、校验并切出模块 |
| `repack_firmware.py` | 重建目录/CRC、替换或修补模块、按需重新加密 |
| `extract_key.py` / `extract_key_dslr.py` / `extract_key_mix.py` | 从语料恢复 XOR 密钥表 |
| `key_all.json` | 已固化、带 `self_check` 的 T1/T2/T3 密钥集 |
| `keys/` | K8 密钥与 T1/T2 数据 |
| `LICENSE` / `LEGAL.md` | GPL-3.0 许可与法律声明 |

## 来源、许可与致谢

- `decrypt_firmware.py` 与 `extract_key.py` 来自 [WonderLantern/nikon-fw-key-tool](https://github.com/WonderLantern/nikon-fw-key-tool)（GPL-3.0），版权归原作者/贡献者。其余代码是本项目在 DSLR 语料上的适配与工具。
- 代码按 GPL-3.0 分发；完整条款见 [LICENSE](LICENSE)，使用前请阅读 [LEGAL.md](LEGAL.md)。
- 原项目与完整研究记录（密钥恢复过程、静态分析探针、验证矩阵、更新历史）：[LuoStickmin/Nikon-Expeed-4-and-5-firmware-tool](https://github.com/LuoStickmin/Nikon-Expeed-4-and-5-firmware-tool)。

---

独立研究项目，与 Nikon Corporation 无关联，未获其授权或背书。Nikon、EXPEED 等商标归其各自权利人所有。
