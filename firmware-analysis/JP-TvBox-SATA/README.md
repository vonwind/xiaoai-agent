# JP-TVBox / 荐片 RK3566 SATA 适配研究

更新时间：2026-12-03

## 结论摘要

- 荐片 TVBox 与 Ophub 的 JP-TVBox 条目有直接对应关系：Ophub issue #1867 标题就是“希望支持 荐片TVBOX”，2023-11-16 创建；维护者回复已添加 jp-tvbox。
- Ophub 设备数据库将 JP-TvBox 标注为 RK3566、8GB LPDDR4、32GB eMMC、SATA、千兆网，DTB 名称为 `rk3566-jp-tvbox.dtb`。
- Armbian 官方板卡页当前存在 `JP-TVbox-3566`，可下载滚动版镜像；板级配置明确指定 `rockchip/rk3566-jp-tvbox.dtb`。
- 不能据此认定 Android 11 只替换 DTB 就能工作。历史讨论证明 SATA 是否可用还受内核配置影响，且部分机器涉及 SATA 供电硬件改动。

## 已确认的 DTS 关键点

来源：`unifreq/linux-6.1.y` 的
`arch/arm64/boot/dts/rockchip/rk3566-jp-tvbox.dts`
（commit `11a98f6d6275556bcf2e9176c078edb45a41828d`）。

关键节点/设置：

- `&sata2 { status = "okay"; };`：启用 RK3566 SATA2 控制器。
- `&combphy1` 与 `&combphy2` 被启用；combphy1 还关联 `vcc5v0_usb_otg` 供电。
- 定义了 12V 输入、5V 系统电源、USB OTG 5V 固定 regulator。
- DTS 同时配置 HDMI、GMAC1 千兆网、Wi-Fi/BT、eMMC、USB、PMIC、VFD 等。移植时不能整份覆盖 Android 原 DTS，否则有破坏原厂外设的风险。
- Armbian 板级配置把 U-Boot 启动目标设置为 `scsi` 优先、`mmc0` 次之；这是 Armbian 启动链配置，不代表 Android vold 已支持 SATA 磁盘挂载。

## 历史实测线索（Ophub issue #1867）

讨论中有以下关键反馈：

1. 仅添加 JP-TVBox 配置、但 SATA 仍不能用的早期镜像，后来通过更新到 Flippy 6.1.61 内核解决。
2. Ophub 随后表示更新了内核配置、重新打包；用户回复“经测试，可以了”。
3. 2023-11-18 有更新版 DTB；2023-11-19 对“加过限流芯片”的板子提供另一个 DTB：`rk3566-jp-tvbox-2.dtb`。
4. 2024-04 的讨论还提到部分硬件改动：增加若干电容、增加 SY6280AAC 限流芯片并调整旁边 0 欧电阻。此内容是社区经验，不能直接当作所有硬件版本的施工指导；必须先核对 PCB 版本、器件位置和电路。
5. 因此，SATA 问题可能是 DTB + 内核驱动/配置 + 板级供电共同作用，不应预设为单一 DTB 问题。

## Android 11 补丁的正确路线

目标是保留原厂 Android 11 的显示、遥控、Wi-Fi/BT、音频等功能，只移植 SATA 所需改动。

1. 获取并备份原厂 Android 11 完整固件；提取 boot/vendor_boot（若有）、kernel、DTB/DTBO、vendor ramdisk、fstab。
2. 确认原厂内核版本和配置，检查 SATA/AHCI、Rockchip SATA PHY/combphy 相关驱动是否编入或可加载。
3. 对照原厂 DTS 与 JP-TVBox DTS，优先只移植 SATA2、combphy、regulator、pinctrl/GPIO、供电依赖；不能整份替换 DTB。
4. 检查 Android fstab/vold 对新块设备的处理；内核识别磁盘不等于 Android 自动挂载。
5. 先制作可回滚的 boot/DTB 测试包，保留原始分区镜像和校验值；在确认刷写布局、备份和恢复路径前，不写入 eMMC。
6. 只有当日志显示 SATA PHY/控制器正常但硬盘上电失败，才进一步检查硬件供电；不要仅凭网上改板说明直接焊接。

## 主要来源

- Ophub 荐片 TVBOX 支持讨论：https://github.com/ophub/amlogic-s9xxx-armbian/issues/1867
- Ophub JP-TVBox 设备数据库：https://github.com/ophub/amlogic-s9xxx-armbian/blob/main/build-armbian/armbian-files/common-files/etc/model_database.conf
- Ophub 贡献记录：https://github.com/ophub/amlogic-s9xxx-armbian/blob/main/CONTRIBUTORS.md
- Armbian JP-TVbox-3566 板卡页：https://armbian.com/boards/jp-tvbox-3566
- Armbian 板级配置：https://github.com/armbian/build/blob/main/config/boards/jp-tvbox-3566.tvb
- JP-TVBox DTS：https://github.com/unifreq/linux-6.1.y/blob/11a98f6d6275556bcf2e9176c078edb45a41828d/arch/arm64/boot/dts/rockchip/rk3566-jp-tvbox.dts

## 当前缺口

- 尚未取得用户这台机器的 Android 11 固件及其原厂 DTB/DTBO。
- 尚未确认用户主板 PCB 版本、SATA 供电元件是否与社区改板版本相同。
- 尚未编译或测试 Android 11 补丁；本目录是研究记录，不是可刷入补丁。
