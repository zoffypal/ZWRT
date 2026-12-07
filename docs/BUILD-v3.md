# SG350H ZWRT v3 — 构建记录

> 用途：Internet/IPTV 双桥 + USB 文件服务器（SMB/NFS），管理走第三条 LAN 线。
> 冻结基线：ZWRT 上游 `812298b49`（v2 的 `55508eb82` 之后 1 提交）。
> 构建完成：2026-12-07 02:55 UTC（第 5 次 make 成功）。**仅本地编译验证，未上真机刷机验证。**

## 1. 冻结版本

| 部分 | 提交 |
|---|---|
| ZWRT（本仓库） | `812298b49` — `zte-pon-tools, zte-core: pre-probe MTD for valid JFFS2 before mounting (#103)` |
| feeds/luci | `960e733f62e13134ecd935bd73a9f36a48be453f` |
| feeds/packages | `3f37537ae8f410bd300852330a0e540d71c70a95` |
| feeds/routing | `bfe1c696846e6c5bf69df97d155f639879cf9729` |
| feeds/telephony | `c58ec5a6703966dcccb53d0919698c8aba3a9ef5` |

v2 基线（`firmware/`，未动）：`55508eb82`，sysupgrade sha256 `57a23d79…b6fcf`。

## 2. 产物（`firmware-v3/`）

| 文件 | 大小（字节） | sha256 |
|---|---|---|
| `immortalwrt-zte-zx279133-star_sg350h-squashfs-sysupgrade.bin` | 22,333,774 | `e9e318aa281d8a826ce04ab2a0917df3a1340a843e7355bb85aaf9f2add2146f` |
| `immortalwrt-zte-zx279133-star_sg350h-initramfs.itb` | 21,048,196 | `f3110d601dd5f3d9d47b0e1153a87385cfb020b3315ffb5323430a388a24f7c9` |
| `immortalwrt-zte-zx279133-star_sg350h-initramfs-factory.bin` | 21,106,688 | `a326775b890362da39506e92e6620713d35a3c878409614d555956983e8d44d7` |

另见 `SHA256SUMS`（三文件哈希）、`MANIFEST.txt`（镜像内 358 个包 + 版本）、
`final.config`（= `firmware-v3/.config`，最终 `.config`）、`build-v3.log`（完整构建日志）、
`83_fix_rootfs_perms`（preinit 钩子副本）。

体积对照 v2：sysupgrade 15,432,012 → 22,333,774（+44.7%），initramfs.itb
14,869,312 → 21,048,196（+41.6%）。增长来自新增包（ksmbd/NFS/udpxy/msd_lite/
xupnpd/tcpdump 等），无异常膨胀。initramfs-factory.bin 须每次手动由 `.itb` 生成，
不是 make 产物（见 §5）。

### 魔数校验（已通过）

- `.itb`：`d0 0d fe ed`（FIT）；内含 kernel-1（gzip，Linux 7.3.7）+ initrd-1
  （XZ 压缩的 newc cpio，解压 47,459,328 字节，与 `rootfs.cpio.gz` 文件清单完全一致，
  2335 条，无差异）。
- `initramfs-factory.bin`：`99 99 99 99` 开头，偏移 480 处 FIT 魔数 `d0 0d fe ed`，
  尾部 4096 字节 dummy rootfs（`hsqs`）。**只有它能写 mtd3；裸 `.itb` 绝不能写 mtd3。**
- `sysupgrade.bin`：合法 POSIX tar，成员 `sysupgrade-star_sg350h/{CONTROL,kernel,root}`。

## 3. 本地补丁（相对冻结提交，全部带进分支 `sg350h-v3`）

### 3.1 可直接提交进 ZWRT 树的改动

| 文件 | 改动 |
|---|---|
| `rules.mk:407` | `TAR_OPTIONS:=--no-same-owner -xf -`（v1/v2 沿用；overlayfs 上 tar 保属主会 EPERM） |
| `rules.mk:314` | 新增 `CP:=cp -fR`（v2 新增；rules.mk 的 `:=` 会覆盖环境变量，环境变量 `CP="cp -fR"` 无效；`cp -p` 在 userns 下 chown 失败） |
| `package/kernel/linux/modules/fs.mk` | **v3 新增**：`kmod-fs-nfs-common-rpcsec` 的 `FILES` 增加 `crypto/krb5/krb5.ko`，`AUTOLOAD` 增加 `krb5`，`KCONFIG` 增加 `CONFIG_CRYPTO_KRB5`。原因见 §6.2 |
| `target/linux/zte/zx279133/base-files/lib/preinit/83_fix_rootfs_perms` | **新增文件**（v2 引入，v3 保留）：preinit 钩子，`80_mount_root` 之后、procd `STATE_UBUS` 之前运行；`chmod 0755 /usr/lib、/usr/libexec` 及其子目录，`0644 /etc/passwd、/etc/group`，`0666 /dev/null、/dev/zero、/dev/full、/dev/ptmx、/dev/random、/dev/urandom、/dev/tty`。修复 v2 的 ubus exit 127（`/usr/lib` 2750 导致 ubus 用户打不开 `libjson-c.so.5`）与 `/dev` 节点 0600 |
| `target/linux/zte/zx279133/base-files/etc/uci-defaults/99-sg350h-iptv-off` | **新增文件**（v3 新增）：首次启动时 `disable` xupnpd。udpxy/msd_lite 自带配置默认关闭（见 §7），xupnpd 的 init 无 enable 开关、不处理会自启，故用 uci-defaults 关掉；用时手动 `/etc/init.d/xupnpd enable && start` |

### 3.2 feeds/luci 的改动（feeds 是独立仓库，不能直接进 ZWRT 树）

以 patch 文件形式放在 `patches/`，构建前在 `./scripts/feeds install` 之后打上：

| patch | 内容 |
|---|---|
| `patches/luci-mk-cp.patch` | `feeds/luci/luci.mk` 4 处 `cp -pR` → `$(CP)`（v2 沿用） |
| `patches/luci-lib-nixio-cp.patch` | **v3 新增**：`feeds/luci/libs/luci-lib-nixio/src/Makefile:83` `cp -pR dist/*` → `cp -fR dist/*`（见 §6.1） |

## 4. 包清单

最终配置见 `final.config`（`configs/sg350h-v3.config`）。新增 =y（相对 v2）：

- 诊断/工具：tcpdump、curl、htop、rsync、ethtool（v2 已有）、ip-full（v2 已有）
- USB/磁盘：kmod-usb3、kmod-usb-xhci-hcd、blockd、kmod-fs-vfat、kmod-nls-cp437、
  kmod-nls-iso8859-1、kmod-nls-utf8、kmod-fs-ext4、e2fsprogs、kmod-fs-exfat、
  exfat-mkfs、exfat-fsck、dosfstools、blkid、lsblk、usbutils、luci-app-diskman
- 文件服务：ksmbd-server、luci-app-ksmbd、kmod-fs-ksmbd、wsdd2、
  nfs-kernel-server-v4、nfs-kernel-server-utils、rpcbind、kmod-fs-nfsd
- IPTV（§7）：udpxy、msd_lite、xupnpd；igmpproxy =m（只产 APK，不进镜像）

v2 已有、保留：luci、dropbear、firewall4、nftables-json（见下）、ca-bundle、block-mount、
kmod-usb-core、ip-bridge、openssh-sftp-server、ppp、ppp-mod-pppoe、luci-proto-ppp，
以及 target 默认的 PON/OMCI/NPU/PHY 包。未删任何 PPP/NPU 依赖。

内核（`target/linux/zte/zx279133/config-7.3`，已验证 =y）：
`CONFIG_BRIDGE`、`CONFIG_BRIDGE_VLAN_FILTERING`、`CONFIG_BRIDGE_IGMP_SNOOPING`、
`CONFIG_VLAN_8021Q`、`CONFIG_USB_XHCI_HCD`、`CONFIG_USB_STORAGE`、`CONFIG_SCSI`。

### 4.1 替代与删减（均已核对当前树，不是硬塞）

| 原名 | 处理 | 原因 |
|---|---|---|
| ksmbd-utils | 删 | 不存在；工具在 ksmbd-server 内 |
| luci-app-mount | 删 → luci-app-diskman | 当前 LuCI feeds 里没有 luci-app-mount |
| exfatprogs | 删 → exfat-mkfs + exfat-fsck | 其 Makefile 只定义这两个包 |
| nftables | 删（用 nftables-json） | 其 Makefile 只定义 nftables-nojson / nftables-json；firewall4 依赖 nftables-json，已 =y |
| kmod-8021q | 删 | 无此包；`CONFIG_VLAN_8021Q=y` 已编进内核 |
| luci-app-nfs | 删 | 硬依赖被禁的 nfs-utils（v3 客户端）；按需求改用 exports 配置说明，不装 UI |
| luci-app-udpxy、luci-app-msd_lite | 未加 | **注意**：这两个包在当前 ImmortalWrt luci feed 里其实存在（`feeds/luci/applications/luci-app-udpxy`、`luci-app-msd_lite`），不是缺失；按构建指令未选，udpxy/msd_lite 用 `/etc/config` + 命令行配置。如需 LuCI 页面，后续构建加 `=y` 即可 |

### 4.2 明确未选（需求禁止）

ksmbd-hotplug（会自共享插盘）、ksmbd-avahi-service、Samba4、nfs-kernel-server（v3）、
nfs-utils、nfs-utils-v4、omcproxy、NTFS-3G 用户态（ntfs-3g 未选）、ZFS、LVM、mdadm/RAID、
btrfs-progs、kmod-fs-btrfs（见 §6.4）。

例外说明：`kmod-fs-ntfs3=y` 存在——它是 luci-app-diskman 的**硬依赖**（`LUCI_DEPENDS`
无条件 `+kmod-fs-ntfs3`），不是可选配置；仅提供内核 NTFS 读支持，不装 ntfs-3g，
不设 NTFS 共享。`usr/lib/lua/luci/model/cbi/diskman/btrfs.lua` 是 diskman 自带的
UI 模板文件（无后端即无功能），镜像内无 btrfs.ko、无 btrfs-progs。

## 5. 构建命令与环境

```sh
cd ~/workspace/sg350h-zwrt
umask 022
export FORCE_UNSAFE_CONFIGURE=1 TMPDIR=$HOME/workspace/tmp
# 首次：./scripts/feeds update -a && ./scripts/feeds install -a
# 然后打 patches/luci-mk-cp.patch 与 patches/luci-lib-nixio-cp.patch（feeds/luci 内）
make defconfig
make -j2 V=s        # 不要外层 fakeroot；构建日志见 firmware-v3/build-v3.log
```

`initramfs-factory.bin` 手动生成（每次重编后必做，否则文件还是旧的）：

```sh
staging_dir/host/bin/python3 target/linux/zte/mkfw/zte-onu-mkfw.py \
  bin/targets/zte/zx279133/immortalwrt-zte-zx279133-star_sg350h-initramfs.itb \
  bin/targets/zte/zx279133/immortalwrt-zte-zx279133-star_sg350h-initramfs-factory.bin \
  --dummy-rootfs --slot-size 0x2000000 -v "ImmortalWrt 25.12-SNAPSHOT" -p "SG350H"
```

构建机注意（VM 换过，apt 缓存已空）：`libzstd-dev` 用
`~/workspace/tmp/libzstd-dev_1.5.5+hatchfix_amd64.deb` 装回；`fakeroot` 用 apt 装
（`staging_dir/host/bin/fakeroot` 存在，但系统 fakeroot 也装了 1.33）。
构建前做权限归一化：工作树 + `build_dir`/`staging_dir` 的 0660 文件 → 0644，
0750/2750/2770 目录 → 0755，全程 `umask 022`。

## 6. 构建过程（5 次 make，3 个故障）

1. **第 1 次**（00:37–00:57 UTC）：编到内核模块（ksmbd/NFS）阶段，按 IPTV 需求
   安全停下（先停 watcher，再 SIGTERM 顶层 make 及其子 make，确认 0 个 make 进程），
   加包后恢复。
2. **第 2 次**（01:41）：`package/feeds/luci/luci-lib-nixio` 失败——
   `src/Makefile:83` 的 `cp -pR dist/*` 在 userns 下保属主失败（`dist/usr` 属主
   root:65534，chown EPERM）。修为 `cp -fR`（`patches/luci-lib-nixio-cp.patch`）。
   v2 没遇到是因为 v2 复用了 v1 已编好的 luci-lib-nixio，没重编。
3. **第 3 次**（02:00）：`package/kernel/linux` 失败——
   `kmod-fs-nfs-common-rpcsec` 打包时 `gen-dependencies` 报缺 `krb5.ko`。
   根因：`rpcsec_gss_krb5.ko` 依赖 `krb5.ko`（`CONFIG_CRYPTO_KRB5`，`crypto/krb5/`），
   但 fs.mk 的包定义只列了 `auth_rpcgss.ko`、`rpcsec_gss_krb5.ko`。修 fs.mk
  （见 §3.1）。v2 没遇到是因为 v2 没选 NFS，根本没编这个包。
4. **第 4 次**（02:30）：`package/install` 的 apk solver 报 Error 99——
   `kernel-7.3.7~06c0b18…` 与两个旧哈希 `~d4262e28…` 的 kmod apk 冲突
   （`kmod-gpio-button-hotplug`、`kmod-mdio-netlink`，01:43 编的旧哈希版）。
   根因：内核 .config 变化导致内核版本哈希变化后，这两个 kmod 的 apk 未重编。
   处理：删掉两个旧 apk 文件后重跑，成功。产物正常（sysupgrade 23,839,054 字节）。
5. **第 5 次**（02:45–02:55）：去掉 btrfs 后重编，**一次成功**，无 Error。
   最终产物见 §2。

## 7. IPTV 接管设计（两种模式同时保留，按需选用）

> 关键约束：**同一时间只能用一种**——同一个 IPTV VLAN 不能又桥接又本机拨号。
> 镜像里两种模式**都不预配、不默认启用**，由用户刷机后按需配置。
> 真实 IPTV VLAN 与拨号信息要从原光猫读取，现在还不知道；镜像里无任何
> PPPoE 接口、账号密码、VLAN 或服务自启绑定。

### 模式 A — 桥接（现有方式）

SG350H 把 PON 的 IPTV 业务 VLAN 桥到 LAN2，下游 QWRT 继续做 IPTV PPPoE 拨号。
SG350H 不拨号、不跑 udpxy/msd_lite。桥接不需要额外包（bridge + VLAN filtering 已有）。

### 模式 B — 本机拨号 + 转单播

SG350H 自己在 IPTV VLAN 上 PPPoE 拨号（ppp/ppp-mod-pppoe/luci-proto-ppp 已内置），
udpxy（默认端口 4022）/ msd_lite（默认端口 7088）从 `pppoe-iptv` 收组播，
经管理 LAN 输出 HTTP 单播；xupnpd 为迁移选项（DLNA 共享单播流）。

- IPTV 接口不抢默认路由、不覆盖家庭 DNS。
- 拨号重连后自动重新绑定/入组（msd_lite 的 `rejoin_time` 与 interface trigger；
  udpxy 靠 `-M` mcsub_renew，配置时按实际设置）。
- HTTP 转单播服务只开放管理 LAN。
- 不占用仍在工作的 192.168.13.2。
- **用 B 模式前先停 QWRT 的 IPTV 会话**，避免同账号双拨。
- 接线保持三线不变以便回退（LAN1 Internet、LAN2 IPTV、LAN3 管理）。

### 各服务默认 init 状态（已核对包内文件）

| 服务 | init | 默认状态 |
|---|---|---|
| udpxy | START=50，procd | **关**：自带 `/etc/config/udpxy` 有 `option disabled '1'`，端口默认 4022 |
| msd_lite | START=99，procd | **关**：自带 `/etc/config/msd_lite` 有 `option enabled '0'`，地址默认 `0.0.0.0:7088`、`[::]:7088`；`enabled=1` 且填了 address 才会启动 |
| xupnpd | START=50，procd | 上游 init **无 enable 开关、默认会自启**（SSDP 默认绑 br-lan）；v3 用 `99-sg350h-iptv-off` 在首次启动时 disable，需用时手动 enable + start |
| igmpproxy | START=99，procd | **不在镜像内**（=m，只产 APK `igmpproxy-0.4-r1.apk`，见 `bin/packages/aarch64_cortex-a53/packages/`）；QWRT 上它只有 UCI 配置、无运行实例，不启用 |

补充：Internet 业务保持纯桥接、不拨号；“只做桥接”的要求仅针对 Internet，
IPTV 允许本机终结 PPPoE。

## 8. 验证结果（构建机本地验证，未上真机）

- [x] 三产物存在、魔数与 sha256 见 §2；sysupgrade 为合法 tar。
- [x] 83_fix_rootfs_perms 钩子在 squashfs 根（`root-zte/lib/preinit/`）与
  initramfs（FIT 内 initrd 解压后）中均存在，1839 字节，0644。
- [x] `99-sg350h-iptv-off` 在两镜像中均存在，702 字节。
- [x] `/usr/lib`、`/usr/libexec` 在两镜像中均为 2755（ubus 用户可读/可执行）；
  `/etc/passwd`、`/etc/group` 均为 0644。
- [x] initrd（XZ 解压后）与 `rootfs.cpio.gz` 文件清单完全一致（2335 条，无差异）；
  udpxy/msd_lite/xupnpd/ksmbd/rpc.nfsd 等二进制与配置均在 initrd 内。
- [x] 镜像内包清单见 MANIFEST.txt（358 包）：ksmbd-server 3.5.6、nfs-kernel-server-v4
  2.8.4、udpxy、msd_lite、xupnpd、wsdd2、luci-app-ksmbd、luci-app-diskman、
  tcpdump/curl/htop/rsync、ppp 2.5.2 等均在列；igmpproxy 只以 APK 形式产出，
  不在镜像内。
- [x] 镜像内无 btrfs.ko、无 btrfs-progs；无 Samba4、无 NFS v3 server、无 nfs-utils、
  无 omcproxy、无 ZFS/LVM/mdadm。
- [x] `firmware/`（v2 基线）未动：三文件 sha256 与 v2 记录一致。

## 9. 升级说明（设备已跑 v2 正式 UBI 系统）

设备已是正式 UBI 系统，**不要盲目重刷 factory transition**。升级路径：

```sh
# 在 failsafe 下传文件并校验
sha256sum /tmp/sysupgrade.bin   # 须等于 e9e318aa281d8a826ce04ab2a0917df3a1340a843e7355bb85aaf9f2add2146f
sysupgrade -T /tmp/sysupgrade.bin  # 先检查兼容性
sysupgrade -n /tmp/sysupgrade.bin  # 确认无误后再升级（-n 不保留配置）
```

只有 `sysupgrade -T` 明确失败、或设备无法进入 failsafe 时，才走 mtd3 + factory
transition 的完整三步（用本次的 `initramfs-factory.bin`，绝不写裸 `.itb`）。

升级后按需求文件做验收：冷启动、ubus/SSH/LuCI、USB 三口 × FAT32/exFAT/ext4、
SMB/NFS 读写哈希校验、四口 tag/速率、PON O5 后原路由 PPPoE 与机顶盒直播、
组播不泄漏到管理 LAN、文件服务与业务并发时的丢包/温度/负载/内存。

## 10. 镜像内不含任何敏感信息

无管理 IP、无 VLAN ID（2/43 只是交换机本地值，未采用）、无 LOID/SN、
无 PPPoE 账号密码、无共享密码。密码与业务 VLAN 均在刷机后由用户在设备页面上填。
