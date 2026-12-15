# Nikon Expeed 4/5 DSLR Firmware Tools (`tools` branch)

Firmware unpacking, validation, module extraction and repacking tools for Nikon EXPEED 4/5 DSLR update packages.

This repository is the `tools` branch (fork) of [LuoStickmin/Nikon-Expeed-4-and-5-firmware-tool](https://github.com/LuoStickmin/Nikon-Expeed-4-and-5-firmware-tool). It keeps only directly usable tools, key data and concise documentation; research notes, validation history and one-off analysis scripts remain in the original project.

[中文](README.md)

> No firmware images are included. Bring your own lawfully obtained Nikon firmware `.bin` that you are entitled to study.

## Features

- Decrypt and validate legacy-packaged EXPEED 4/5 DSLR firmware (label at `0x00` or `0x20`).
- Parse the module directory, verify module CRC16 and package CRC16, and split modules to disk.
- Rebuild the directory, replace or patch modules and recompute both CRC levels; the output form follows the input (encrypted/plaintext) by default.
- Recompute the packaging-B header digest when the model's K8 key is available.
- Include generic key-recovery tools (`extract_key*.py`); these need a corpus with full padding coverage.

## Requirements

- Python 3 (developed/tested on Python 3.12)
- NumPy
- Pure Python; runs on Windows, Linux and macOS.

```bash
pip install numpy
```

## Quick start

### 1. Decrypt and split modules (recommended)

`decrypt_dslr2.py` detects the label offset automatically and validates the directory, every module CRC and the package CRC before writing anything:

```bash
python decrypt_dslr2.py --key key_all.json --firmware IMAGE.bin --out IMAGE.dec
```

This writes `IMAGE.dec` and `IMAGE.dec.modules/`. If the output or `.modules` directory already exists, pass `--force` to replace it.

### 2. Strict validation mode

Packaging with the label at `0x20`:

```bash
python decrypt_firmware.py --key key_all.json --firmware IMAGE.bin --out IMAGE.dec
```

Packaging with the label at `0x00`:

```bash
python decrypt_dslr.py --key key_all.json --firmware IMAGE.bin --out IMAGE.dec
```

The D750 `_wma_ver01.00.00` directory entry carries the ASCII tag `crc.bin`, which the strict validator rejects; prefer `decrypt_dslr2.py` (see "Known issues and limitations").

### 3. Repack

```bash
# Bit-identical round-trip self-test: no bytes are edited; output must equal input
python repack_firmware.py --key key_all.json --firmware IMAGE.bin \
    --out IMAGE.self.bin --selftest

# Rebuild from the extracted module directory (module sizes may change)
python repack_firmware.py --key key_all.json --firmware IMAGE.bin \
    --modules-dir IMAGE.dec.modules --out IMAGE.repack.bin

# Patch a few bytes in one module
python repack_firmware.py --key key_all.json --firmware IMAGE.bin \
    --patch-module b1010_115a.bin:0x1000:deadbeef --out IMAGE.patched.bin
```

- Output form follows input by default: encrypted in → encrypted out, plaintext in → plaintext out. Use `--encrypt` / `--plaintext` to force it.
- The 32-byte packaging-B header contains a K8 digest. `keys/` contains K8 keys for D850, D5, D500, D3400, D5600 and D7500; pass the directory and the matching key is selected automatically:

```bash
python repack_firmware.py --key key_all.json --firmware IMAGE.bin \
    --k8 keys/ --patch-module b1010_115a.bin:0x1000:deadbeef --out IMAGE.patched.bin
```

Without a matching K8, any repack that changes the body is refused by default (exit 8). `--allow-stale-header` can force a write but leaves the old digest in place. **That does not mean the camera or updater will accept the image.**

### 4. Key recovery (optional)

The repository includes generic key-recovery tools (`extract_key.py`, `extract_key_dslr.py`, `extract_key_mix.py`). They require an encrypted-image corpus with complete padding coverage: all 256 `T3` blocks must be covered by padding sectors. No corpus or firmware sample is included. If coverage is incomplete, the tool reports the missing `T3` block numbers and exits.

```bash
python extract_key.py      --firmware-dir corpus --out key.json   # label at 0x20
python extract_key_dslr.py --firmware-dir corpus --out key.json   # label at 0x00
python extract_key_mix.py  --firmware-dir corpus --out key.json   # mixed packaging
```

`key_all.json` is the precomputed key set with SHA-256 self-checks; the tools refuse to load it if a check fails.

### 5. Plaintext containers

If the input is already a plaintext container, `decrypt_dslr2.py` and `repack_firmware.py` parse and validate it as plaintext first and will not XOR it a second time.

## Supported models and versions

The `sources` / `validated` fields in `key_all.json` record the following 12 models and 22 versions:

| Model | Versions |
| --- | --- |
| D3400 | 0110, 0113 |
| D4S | 0133 |
| D500 | 0101, 0111, 0140 |
| D5300 | 0103 |
| D5500 | 0102 |
| D5600 | 0120 |
| D5 | 0120, 0150 |
| D7200 | 0101, 0104 |
| D7500 | 0112 |
| D750 | 0101, 0102, 0111, 0115 |
| D810 | 0102, 0114 |
| D850 | 0101, 0131 |

K8 keys are available for D3400, D500, D5600, D5, D7500 and D850 (see `keys/`). Models outside this table have not been verified.

## Container format quick reference

- A file consists of an optional header, a 32-byte space label, and the body. The body starts at the space label; all offsets here are body-relative.
- Body layout: `0x000` 32-byte space label; `0x020` BE32 module count (1..64); `0x024` BE32 directory size (`48 + 32 × count`); `0x028` 8 reserved zero bytes; directory entries start at `0x030`; adjacent modules follow; `body[-16:-14]` is the package CRC16; the final 14 bytes are zero.
- Directory entry: 16-byte name + BE32 start + BE32 length (including the trailing 2-byte CRC) + 8-byte tag.
- The last 2 bytes of each module are CRC-16/XMODEM (big-endian) over its payload; the package CRC covers `body[:-16]` (including all module CRCs and the directory).
- Packaging A has the label at `0x00`; packaging B has a 32-byte header first (its first 20 bytes are `SHA1(decrypted_body || K8)`) with the label at `0x20`. The newer `0x260` packaging (Z 5II / Z 50II / Z 6III / ZR) is not supported.

## Known issues and limitations

- **D750 `crc.bin` tag**: the strict validator in `decrypt_firmware.py` requires all-zero tags and rejects the D750. `decrypt_dslr2.py` uses a relaxed validation (still checking the directory and both CRC levels), and `repack_firmware.py` preserves the tag by default.
- **Packaging-B header digest**: when the body changes, `repack_firmware.py` needs a matching K8 to recompute the digest; otherwise it refuses to write (exit 8). `--allow-stale-header` produces an image with a stale (STALE) header digest. Self-consistent CRCs/digests do not mean the camera accepts the image.
- **Existing output**: the decrypt and repack tools require `--force` when the output file/directory already exists (otherwise exit 2).
- **Unverified models**: models in the same EXPEED 4/5 generation but outside the table must not be assumed compatible; the newer Z-series `0x260` packaging is unsupported. Packaging is determined per image, not per generation (D3400, for example, is EXPEED 4 + packaging B).
- **Version warning**: `decrypt_firmware.py` warns when the version digits in the filename do not appear in module names; this is informational, not an error.
- **CRC is not a signature**: the two CRC levels only show internal structural integrity; they are not vendor signatures and do not guarantee that a camera or updater accepts a modified image.
- **Do not flash blindly**: this repository ships no flashable images; a bad image can brick the device.

### Exit codes

- Decrypt tools: `0` success, `2` usage/output already exists, `3` bad key, `4` unsupported packaging/scheme, `5` structure or CRC validation failed (nothing written).
- `repack_firmware.py`: `0` success, `2` usage, `3` bad key, `4` unsupported packaging/scheme, `5` invalid input container, `7` requested edit cannot be applied, `8` self-verification failed or refused to write a stale header digest.

## Repository contents

| File | Purpose |
| --- | --- |
| `decrypt_firmware.py` | Decryption, strict validation and directory parsing (default label `0x20`) |
| `decrypt_dslr.py` | Thin wrapper for label `0x00` |
| `decrypt_dslr2.py` | Auto-detect label, validate and split modules |
| `repack_firmware.py` | Rebuild directory/CRCs, replace or patch modules, optionally re-encrypt |
| `extract_key.py` / `extract_key_dslr.py` / `extract_key_mix.py` | Recover XOR tables from a corpus |
| `key_all.json` | Precomputed T1/T2/T3 key set with `self_check` |
| `keys/` | K8 keys and T1/T2 data |
| `LICENSE` / `LEGAL.md` | GPL-3.0 license and legal notice |

## Credits, license and legal

- `decrypt_firmware.py` and `extract_key.py` come from [WonderLantern/nikon-fw-key-tool](https://github.com/WonderLantern/nikon-fw-key-tool) (GPL-3.0); copyright remains with its authors/contributors. The remaining code is this project's DSLR-specific adaptation and tooling.
- Code is distributed under GPL-3.0; see [LICENSE](LICENSE) for the full text and read [LEGAL.md](LEGAL.md) before use.
- Original project and full research record (key-recovery process, static-analysis probes, validation matrix, changelog): [LuoStickmin/Nikon-Expeed-4-and-5-firmware-tool](https://github.com/LuoStickmin/Nikon-Expeed-4-and-5-firmware-tool).

---

Independent research project, not affiliated with, authorized by or endorsed by Nikon Corporation. Nikon, EXPEED and other marks belong to their respective owners.
