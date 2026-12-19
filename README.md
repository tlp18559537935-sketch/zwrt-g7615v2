# ZWRT 固件自建编译仓 — ZTE ZXHN G7615V2

本仓库只放两个文件即可自动编译 ZWRT 固件（官方推荐做法，不 Fork 源码库）：

```
├── configs/
│   └── g7615v2.config          # 机型与插件配置
├── patches/
│   └── v2-serdes/             # G7615V2 FTTR 测试补丁（#323 / #275 移植）
└── .github/workflows/
    └── build-zwrt.yml          # 自动编译并发布到 Releases 的工作流
```

固件来源：[`fxfall/ZWRT`](https://github.com/fxfall/ZWRT) `next` 分支（ImmortalWrt 25.12 + Linux 7.3 内核）。
**该项目不提供官方预编译固件**，本仓库即你的私人固件工厂。

> 📖 **实机刷机实录（电信版）**：[docs/flash-guide-telecom.md](docs/flash-guide-telecom.md) —— 本机 G7615V2 电信版从 TTL 解锁到 ZWRT 点亮的完整记录，含五步流程实测命令、电信版分区差异、OOM 事故复盘、刷后硬件自检结果与十轮编译排障史。

## G7615V2 FTTR mini-OLT 测试构建（r13 起）

自 r13 起，本仓库在 `fxfall/ZWRT@next` 上游基线之上叠加 `patches/v2-serdes/` 三件套补丁，
作为 [fxfall/ZWRT#323](https://github.com/fxfall/ZWRT/issues/323) 的 G7615V2 真机测试固件（移植自上游已关闭的 [PR #275](https://github.com/fxfall/ZWRT/pull/275)）：

| 补丁 | 内容 |
| --- | --- |
| `01-dts-…patch` | DTS `zx279201` 节点声明 `zte,pon-serdes-profile-v2` |
| `02-kernel-433-…patch` | 内核 433 补丁新增 `zx201_pon_gpon_profile_v2` 15 字 SerDes/CDR 覆盖表（DT 门控，仅本机型生效；内部 hunk 头已同步 +30） |
| `03-fttrd-…patch` | `zte-fttrd` native(1.244G) 分支对 V2 写入 `trdis=0x2`、`delcfg=0x2fab5983` |

FTTR 下行相关组件（`zte-fttrd` / `zte-meshd` / `luci-app-zte-fttr` / `luci-app-zte-mesh`）由上游 `5ad1d65` 起随机型自动装配，配置无需改动。

**注意**：这是叠加了未合入上游补丁的**测试固件**，普通使用与上游原版无差别（V2 覆盖表仅在 `zte-fttrd` 运行 mini-OLT 时生效，且 DT 门控锁本机型）。
若上游后续合并 #275 等价实现，补丁将无法 `git apply` 并使构建**显式失败**——届时删除 `patches/v2-serdes/` 与 workflow 对应步骤即可。

## 固件内容

| 类别 | 内容 |
| --- | --- |
| 平台 | ZTE ZXHN G7615V2（ZX279133，电信 FTTR 主网关，10G XG-PON + MT7916 Wi-Fi 6） |
| 系统默认 | NPU 三层硬件加速、PON 管理与 BOSA 光校准（LuCI 插件）、NPU Smart SQM、MT7916 原生 mt76 驱动、LuCI 中文 Design 主题 |
| 增装插件 | **PassWall 一代**（Xray + Sing-box + Haproxy + SmartDNS + Hysteria2 内核）、**iStore 软件中心**、UPnP 端口映射（IGD/PCP/NAT-PMP）、网络唤醒、动态 DDNS（含 Cloudflare v4 API 子包）、DiskMan 磁盘管理（分区/格式化/SMART） |
| 实用组件 | luci-app-fwupdate（对接本仓库 Releases 在线升级）、initramfs.itb 内存引导镜像 |
| 产物位置 | 仓库右侧 **Releases** 页：`*-initramfs.itb` + `*-squashfs-sysupgrade.bin` + `sha256sums` |

## 首次使用（约 10 分钟 + 编译 45~90 分钟）

1. **新建 GitHub 仓库**：GitHub 首页 → New repository → 取名如 `zwrt-g7615v2`，Public/Private 均可，不勾选任何初始化文件（README 不要让 GitHub 生成）。
2. **上传 3 个文件**（仓库页 Add file → Create new file，直接输入带目录的路径名，GitHub 会自动建目录）：
   - `configs/g7615v2.config`（本目录这份）
   - `.github/workflows/build-zwrt.yml`（注意开头有个点）
   - 本 README（可选）
3. **触发编译**：仓库顶部 **Actions** 标签 → 左侧选 `Build ZWRT Firmware` → 右侧 **Run workflow** → 保持默认（配置文件 `configs/g7615v2.config`）→ 绿色按钮。
4. **等待完成**：点进本次运行可看实时日志。首次约 45~90 分钟；失败会自动以单线程详细模式重试定位。
5. **下载固件**：编译成功后进仓库 **Releases** 页，下载 `immortalwrt-zte-zx279133-zte_g7615v2-squashfs-sysupgrade.bin` 与 `...-initramfs.itb`，校对 `sha256sums`。

> 二次编译（同步上游新提交或改插件）再点一次 Run workflow 即可，ccache 缓存命中后约 15~25 分钟。
> 在 `build-zwrt.yml` 中取消 `schedule` 两行注释可改为每周日自动编译发版。

## 刷机必读（TTL + TFTP 五步流程）

官方文档：https://github.com/fxfall/ZWRT/blob/next/docs/ttl-flash-g7615v2.md

1. 3.3V USB-TTL 仅接 `TX/RX/GND` 三线，115200 8N1；电脑静态 IP `192.168.1.100`，Tftpd64 开 TFTP 并放行防火墙 UDP 69。
2. **第 1 步**打断 U-Boot（bootdelay=1 秒内狂敲回车），`printenv` / `help bootm` / `mtd list` 留档。
3. **第 2 步**不写闪存、不 saveenv，TFTP 引导 `initramfs.itb` 纯内存启动验证。
4. **第 3 步**内存版系统里 `cat /proc/mtd` 核对分区，**完整备份 mtd0~5、mtd8 到电脑**（救砖命根）。
5. **第 4 步**刷 `squashfs-sysupgrade.bin`（`ubidetach -m 7; ubiformat /dev/mtd7 -y; sysupgrade -n /tmp/xxx.bin`）。
6. **第 5 步**重启瞬间打断 U-Boot，按文档 `setenv mtdparts/initrd_high/bootcmd` 并 `saveenv`。

### 分区红线（违反必砖）

- 前 23 MiB（`u-boot`/`others`/`parameter tags`/`wlan`/`usercfg`/`preplugin`）与尾部 `bbt_reserved` **严禁擦写**。
- 本机启用 `133s` 硬件安全启动：**严禁刷写任何第三方 U-Boot**（含一代 G7615 引导）。
- 切勿与一代 `G7615`（ZX279132）或 `F7005MV3` 的分区偏移混用。

### 本机特别提醒（电信版 + FTTR）

- 官方刷机文档按**联通版**（vid=77）编写，本机为**电信版**，G7615V2 适配备注「测试 / 未实机验证」；第 2 步内存引导若 `bootm` 报 RSA/FIT 验签失败，直接断电即无损回原厂——**按五步流程走就不会变砖**。
- **FTTR 下行 mini-OLT 从光口暂未适配**：刷 ZWRT 后 FTTR 子光猫（从单元）将无法工作，设备退化为 10G XG-PON 光猫 + Wi-Fi 6 路由器。若这是家中现役 FTTR 主网关，请评估全网断子单元的影响，或先在闲置设备试刷。
- 光模块校准（BOSA）从本机 flash `parameter tags` / `usercfg` 分区现读，电信/联通版校准数据互不影响。

## 日常升级

- 网页端：LuCI → 系统 → 固件升级（fwupdate 插件），目标仓库填 `<你的用户名>/<仓库名>`，Releases 发新版后一键在线升级。
- 命令行：Releases 下载新 `sysupgrade.bin` 后 LuCI 上传或 `sysupgrade /tmp/xxx.bin`（同版本线升级可保留配置）。
- **kmod 内核模块与当次编译的 vermagic 强绑定**：如需 `apk add` 安装运行期 kmod，请在 Run workflow 时的工作流中加入 `CONFIG_ALL_KMODS=y`（上游提示 Linux 7.3 全量 kmod 打包问题已于 2026-12-16 修复，commit `66c517490b`）。

## 常见问题

- **编译失败**：点进 Actions 运行记录看 `Build firmware` 步骤末尾的详细日志；上游 `next` 分支迭代快（G7615V2 近一周仍在合入修复），隔一两天重跑大概率已修复。
- **PassWall 与 NPU 加速共存**：ZWRT 的 `kmod-npu-tun` 为 Xray/Sing-box 提供零拷贝 XDP 直通，代理流量同样走硬件加速；若遇异常可先在 LuCI 里关闭 NPU SQM 排查。
- **iStore 插件装不上**：iStore 商店插件仓库仅有 x86_64/arm64 通用包，本机 arm64 可用；个别插件依赖缺口属正常（官方说明），缺依赖的插件用 config 或软件源自装。
