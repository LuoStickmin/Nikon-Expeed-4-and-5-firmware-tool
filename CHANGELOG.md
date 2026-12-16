# 更新日志

简短记录仓库层面的变化；细节见对应文档。

> 惯例：`README.md` / `README.en.md` 顶部保留最近 3–5 条摘要，本文件记录完整历史（见 CONTRIBUTING「更新日志惯例」）。

## 2026-11-30

- 收录 [issue #3](https://github.com/LuoStickmin/Nikon-Expeed-4-and-5-firmware-tool/issues/3)：D7500 C 1.12 的真实镜像独立复核——`header[0:20] == SHA1(dec_body ‖ K8)` 为 True（`K8 = DC73A05066D1868C`），负面对照 `SHA1(dec_body)` / `SHA1(enc_body ‖ K8)` 均不匹配，`--selftest` 输出与输入逐字节相同；**未刷机**。该结果关闭 [docs/d7500-external-verification.md](docs/d7500-external-verification.md) §2 “摘要未经真实头部复核”的缺口。
- `VALIDATION_MATRIX.md` 新增“独立复核 / Independent re-runs”与“功能修改回报 / Modification reports”两节；issue #3 按“同一 C1.12 镜像的独立复核”记录，不重复版本行。
- 收录 Discord 手动报告：D3400 的 `K8`（`AF08FBDBB582B587`，`keys/d3400_0113_k8.json`）可用，并已成功修改 LV（Live View）超时时长；报告未附版本/偏移/修改值，维护者未独立复核，仅作单点社区证据。见 [docs/d3400-wrapper-b.md](docs/d3400-wrapper-b.md) §7.1 与 [docs/k8-dslr.md](docs/k8-dslr.md) §4/§6。
- 同步更新 README / README.en 的近期更新、K8 与验证段落，以及 `docs/different_packaging_models.*` 的 K8 状态表与 D7500 备注。

## 2026-11-20

- 新增 [docs/d7500-external-verification.md](docs/d7500-external-verification.md)（[EN](docs/d7500-external-verification.en.md)）：与 [noahengelking/nikon-d7500-firmware-notes](https://github.com/noahengelking/nikon-d7500-firmware-notes) 的逐项对照（D7500 C 1.12：B 包装、3 模块、`dirsize=144`、CRC-16/XMODEM、`SHA1(body‖K8)`）。
- 该外部项目报告同一个 `K8` 通过 D7500 C 1.10/1.11/1.12，并在 [issue #2](https://github.com/LuoStickmin/Nikon-Expeed-4-and-5-firmware-tool/issues/2) 公开值 `DC73A05066D1868C`（index `0x44` / step `0x3B`）；本机用 `keys/t1.hex` 与同一生成器复算一致，已写入 `keys/d7500_0112_k8.json`。摘要未用镜像复核（2026-11-30 的 issue #3 已在真实 C1.12 镜像复核），`--k8` 使用前仍会先验 stock 摘要。
- 核对结果：`key_all.json` 的 `self_check` 三行与其发布值逐字一致（本机重算确认）。
- `VALIDATION_MATRIX.md` 收录 issue #2 的回报：D7500 C 1.10/1.11/1.12、body `0x20`、`self_check` 一致。
- 修订过期表述：`SECURITY.md` 仍写“四个 K8”（D850/D5/D500/D3400）→ 五个（补 D5600）；README.en §4.3 同；`docs/k8-dslr.*` 的“对象 / Targets”补 D5600；A/B 典型机型表与 K8 状态表补 D7500（外部来源，值见 issue #2）。

## 2026-11-16

- 新增 [docs/different_packaging_models.md](docs/different_packaging_models.md)（[EN](docs/different_packaging_models.en.md)）：汇总 packaging A/B/`0x260` 新封包、K8 状态、跨项目证据和工具需求。
- README / README.en 顶部加入该文档的链接和短更新日志。
- 明确“Expeed 4 ≠ A 包”：D3400/D5600 是 Expeed 4 的 B 包；A/B 与加密/明文互相独立。
- 更新 D5600 的 K8 记录为 `6FA0738BE53A7DE7`（与 `docs/k8-dslr.md` 一致）。

## 2026-11-15

- 新增 [docs/k8-dslr.md](docs/k8-dslr.md)（[EN](docs/k8-dslr.en.md)）：恢复 D850 C:1.31、D5 C:1.50、D500 C:1.40、D3400 C:1.13、D5600 C:1.20 的 packaging B `K8`。
- 新增 `k8_solve.c` 与 `keys/`（五个机型的 `K8` JSON、`t1.hex`/`t2.hex`）。
- 方法要点：`0x10000080` 的 8 字节常数跨机型通用，`K8` 可在 65,536 组候选里静态解出，不需要相机。
- README / README.en：包装 B 的 `K8` 不再是未知量；`--k8` 可用于上述五个机型。
- [docs/d3400-wrapper-b.md](docs/d3400-wrapper-b.md)：D3400 的 `K8` 记为 `AF08FBDBB582B587`，原文的“K8 未恢复”已更新。
- `repack_firmware.py --k8` 现在也接受目录：逐个试 `*.json`，用能验证 stock 摘要的那把，并在输出里写明命中的文件；格式损坏或 `self_check` 不符的 key 会被跳过。
- 边界：`K8` 机型专属；同机型跨版本是否共用未验证；只解决头部摘要，不构成刷机可行性结论。

## 2026-11-14

- 记录 D3400 的 packaging B 变体（Expeed 4 也可以是 B），见 [docs/d3400-wrapper-b.md](docs/d3400-wrapper-b.md)。

## 2026-11-05

- 新增重打包工具 `repack_firmware.py`（§5.8）。
