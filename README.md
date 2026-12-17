# f7615uv3b-build

自动/手动编译 ZTE ZXHN F7615UV3b（联通 FTTR 主光猫，ZX279133 + MT7916）的 ZWRT / ImmortalWrt 固件。

- 上游源码：[fxfall/ZWRT](https://github.com/fxfall/ZWRT)（`next` 分支，构建时拉取最新提交并记录完整 SHA）
- 上游镜像 fork：[peterzhang322222/ZWRT](https://github.com/peterzhang322222/ZWRT)
- 目标：`zte/zx279133` / `zte_f7615uv3b`

## 固件内置插件（稳定优先、最小集合）

- 默认：`luci-app-zte-pon`、`luci-app-zte-iptv`（含 `zte-iptv-msd`、`zte-iptv-omcproxy`）、原生 MT7916 Wi-Fi
- 额外：`luci-app-passwall`（仅 Xray 核心，不含 Haproxy/SingBox/Shadowsocks 等）、`luci-app-prism`、`kmod-nft-tproxy`、`kmod-nft-socket`、`luci-app-adblock-fast`、`luci-app-ttyd`

## 触发编译

Actions → **Build ZWRT F7615UV3b** → Run workflow，`ref` 填 `next`（或固定 commit）。

## 产物（Actions Artifacts + Releases）

- `*-zte_f7615uv3b-initramfs.itb`：内存引导镜像（先验收）
- `*-zte_f7615uv3b-squashfs-sysupgrade.bin`：写入 flash 的固件
- `SHA256SUMS.txt`、`BUILD_INFO.txt`、`packages-selected.txt`、`config.buildinfo`

刷机前务必核对 `SHA256SUMS.txt`，并备份原厂 mtd0–5、mtd8。
