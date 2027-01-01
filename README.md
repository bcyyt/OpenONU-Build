# OpenONU-Build（bcyyt）

[OpenONU/OpenONU](https://github.com/OpenONU/OpenONU) `zte_g7615`（中兴 G7615，ZX279132，Syzygy 双 UBI）的个人固件构建仓。
思路与 [ZWRT-Build](https://github.com/bcyyt/ZWRT-Build) 完全一致：**上游树一行不改**，所有定制放在本仓库，CI 拉取
`bcyyt/OpenONU`（[OpenONU](https://github.com/OpenONU/OpenONU) 的 fork 镜像，main 跟随上游）后按清单注入。

## 为什么再建一个 OpenONU 版

ZWRT 的 nnp 驱动（vendor 微码）在 ZX279132 10G-EPON LLID 0 上有误杀校验（上游 issue fxfall/ZWRT#825），
在 ZX279132 上 hw 开启后出现 TCP 黑洞。上游已于 2026-12-31 修复（#849），
ZWRT 路线重新可用；本仓继续用于验证树内 NPU 栈与 vendored nnp 的差异。OpenONU 走的是**内核树内 zx279133 NPU 补丁栈**
（`kmod-zte-npu` 等），不使用 vendored nnp 微码，理论上绕开 #825 —— 本仓用于验证这一方向。

## 目录结构

| 路径 | 作用 |
|---|---|
| `plugins.conf` | 插件清单（追加进固件），`-名字` 表示禁用 |
| `packages.extra.conf` | 从 GitHub 单仓库拉包目录编入（Lucky、主题系等） |
| `feeds.extra.conf` | 额外整仓 feed（当前为空） |
| `prebuilt/` | 官方源码与 feeds 都没有的预编译包（iptv-auth、virtualhere、natfrp） |
| `files/` | 覆盖层，直接打进 rootfs（LuCI 主题默认、中文化等） |

## 与 ZWRT-Build 的差异

- 上游改为 `bcyyt/OpenONU@main`（Linux 7.4，SUBTARGET 只有 `zx279133`）
- 基础配置合并 `configs/zte.config`（dae/honk、tailscale、wireguard、SQM、PON、Mesh、samba4 等 OpenONU 官方基线）
- 编译机 `ubuntu-24.04`，依赖照抄 OpenONU 官方 CI（clang/LLVM/BTF 工具）
- `plugins.conf` 裁掉 ZWRT 树专有包（zte-oc / zmesh / zwrt-update），见文件头注释
- `luci-app-zwrt-update` 不编：它检查的是 ZWRT-Build 的 Releases，在 OpenONU 上没有意义

## 刷机说明（G7615 V1）

OpenONU 与 ZWRT 的 `zte_g7615` 出自同一镜像模板（`Device/zte-zx279132-onu-syzygy`）：
12 MiB 64-bit FIT kernel + 单卷 `rootfs` UBI + 独立 `rootfs_data` UBI 的 sysupgrade-tar，
`SUPPORTED_DEVICES` 完全一致。**已在跑 ZWRT 的机器可直接 `sysupgrade`，无需任何引导改动**；
前提是机器处于 Syzygy 双 UBI + U-Boot 2025.01 状态（跑 ZWRT 的机器天然满足）。

## 维护

- 触发：Actions `Build Firmware` 手动 / 定时（北京时间 09:07 / 21:07）
- 产物：各机型 Release 与 `sha256sums`；`packages-<device>.txt` 附完整包清单
- 上游 `OpenONU/OpenONU` 更新时在 fork 页面点 `Sync fork`，或直接让 CI 拉 main 最新

> AI生成
