# 验证矩阵 / Validation Matrix

本表记录 **独立第三方** 用 `key_all.json` 验证过的机型与版本。
维护者自己的 22 条回归记录见 README §4.1，不重复列入。

**如何加一行**：按 [验证回报模板](../../issues/new?template=validation-report.yml) 提交 issue，
`self_check` 三行与 README §4.1 一致即可。

| 机型 / Model | 固件版本 / Version | body 偏移 / offset | self_check 一致 / match | 回报者 / Reporter | issue |
| --- | --- | --- | --- | --- | --- |
| D7500 | C:1.12 | `0x20` | ✅ 一致 / match | [noahengelking](https://github.com/noahengelking) | [#2](https://github.com/LuoStickmin/Nikon-Expeed-4-and-5-firmware-tool/issues/2) |
| D7500 | C:1.11 | `0x20` | ✅ 一致 / match | noahengelking | #2 |
| D7500 | C:1.10 | `0x20` | ✅ 一致 / match | noahengelking | #2 |

> D7500 的 `K8` 为 `DC73A05066D1868C`（index `0x44` / step `0x3B`），1.13 重打包验证也通过
> CRC 与摘要（未刷机）。细节见 [docs/d7500-external-verification.md](docs/d7500-external-verification.md)。

### 独立复核 / Independent re-runs

主表按“机型 + 版本”去重；同一镜像的独立重跑、摘要复核等不再新增版本行，列在这里。
The main table is deduplicated by model + version; independent re-runs and digest checks on the
same image are listed here instead of adding duplicate version rows.

| 机型 / Model | 版本 / Version | 复核内容 / Check | 回报者 / Reporter | issue |
| --- | --- | --- | --- | --- |
| D7500 | C:1.12（与 #2 同一镜像 / same image as #2） | 独立跑通 `repack_firmware.py --selftest`（输出逐字节相同、目录/CRC 全过）；`header[0:20] == SHA1(dec_body‖K8)` 为 True（`K8=DC73A05066D1868C`）；负面对照 `SHA1(dec_body)` / `SHA1(enc_body‖K8)` 均不匹配；**未刷机** | [Hiburger](https://github.com/Hiburger) | [#3](https://github.com/LuoStickmin/Nikon-Expeed-4-and-5-firmware-tool/issues/3) |

> issue #3 关闭了 [docs/d7500-external-verification.md](docs/d7500-external-verification.md) §2 的
> “摘要未经本机复核”一项；它不改变 `--selftest` 的边界——容器自洽仍不等于相机接受修改镜像。
> Issue #3 closes the "digest not re-checked" caution in
> [docs/d7500-external-verification.en.md](docs/d7500-external-verification.en.md) §2; it does not
> change the `--selftest` boundary: a self-consistent container still does not prove the camera
> accepts a modified image.

## 功能修改回报 / Modification reports

以下记录是“修改在真实设备上跑通”的社区回报，**不是** `self_check` 验证；维护者未独立复现，
细节也可能不足以复现。
Community reports of modifications working on real hardware; these are **not** `self_check`
validations, have not been independently reproduced here, and may lack enough detail to reproduce.

| 机型 / Model | 修改 / Modification | 依据 / Basis | 回报者 / Reporter | 状态 / Status |
| --- | --- | --- | --- | --- |
| D3400 | Live View 超时时长 / LV timeout | `K8=AF08FBDBB582B587`（`keys/d3400_0113_k8.json`）可用；报告成功修改 LV 超时时长 | Discord 手动报告（匿名；非 issue） | ⚠️ 单点社区报告；未附版本/偏移/修改值，维护者未独立复核 / single community report; version/offset/value not provided; not independently reproduced |

## 不一致记录 / Mismatch records

如果 `self_check` 与 README §4.1 不一致，也请记录在这里——这可能是新的密钥变体。
If `self_check` differs from README §4.1, record it here too — this may be a new key variant.

| 机型 / Model | 固件版本 / Version | body 偏移 / offset | 差异摘要 / Diff summary | 回报者 / Reporter | issue |
| --- | --- | --- | --- | --- | --- |
| _（暂无）/ (none yet)_ | | | | | |

---

# Validation Matrix

This table records models and versions **independently verified by third parties** against `key_all.json`.
The maintainer's own 22 regression records are in README §4.1 and are not repeated here.

**How to add a row**: submit an issue using the
[validation report template](../../issues/new?template=validation-report.yml);
if the three `self_check` lines match README §4.1, it is eligible.

| Model | Firmware version | body offset | self_check match | Reporter | issue |
| --- | --- | --- | --- | --- | --- |
| D7500 | C:1.12 | `0x20` | ✅ match | [noahengelking](https://github.com/noahengelking) | [#2](https://github.com/LuoStickmin/Nikon-Expeed-4-and-5-firmware-tool/issues/2) |
| D7500 | C:1.11 | `0x20` | ✅ match | noahengelking | #2 |
| D7500 | C:1.10 | `0x20` | ✅ match | noahengelking | #2 |

> The D7500 `K8` is `DC73A05066D1868C` (index `0x44` / step `0x3B`); a validation-only 1.13
> repack also passes every CRC and the digest (not flashed). Details in
> [docs/d7500-external-verification.en.md](docs/d7500-external-verification.en.md).

### Independent re-runs

The main table is deduplicated by model + version; independent re-runs and digest checks on the
same image are listed here instead of adding duplicate version rows.

| Model | Version | Check | Reporter | issue |
| --- | --- | --- | --- | --- |
| D7500 | C:1.12 (same image as #2) | Independent `repack_firmware.py --selftest` run (byte-identical output, directory/CRCs pass); `header[0:20] == SHA1(dec_body‖K8)` is True (`K8=DC73A05066D1868C`); negative controls `SHA1(dec_body)` / `SHA1(enc_body‖K8)` do not match; **not flashed** | [Hiburger](https://github.com/Hiburger) | [#3](https://github.com/LuoStickmin/Nikon-Expeed-4-and-5-firmware-tool/issues/3) |

> Issue #3 closes the "digest not re-checked" caution in
> [docs/d7500-external-verification.en.md](docs/d7500-external-verification.en.md) §2; it does not
> change the `--selftest` boundary: a self-consistent container still does not prove the camera
> accepts a modified image.

## Modification reports

Community reports of modifications working on real hardware; these are **not** `self_check`
validations, have not been independently reproduced here, and may lack enough detail to reproduce.

| Model | Modification | Basis | Reporter | Status |
| --- | --- | --- | --- | --- |
| D3400 | Live View timeout (LV timeout) | `K8=AF08FBDBB582B587` (`keys/d3400_0113_k8.json`) works; reported successful LV-timeout modification | Manual Discord report (anonymous; not an issue) | ⚠️ Single community report; version/offset/value not provided; not independently reproduced |

## Mismatch records

If `self_check` differs from README §4.1, please record it here too — this may be a new key variant.

| Model | Firmware version | body offset | Diff summary | Reporter | issue |
| --- | --- | --- | --- | --- | --- |
| _(none yet)_ | | | | | |
