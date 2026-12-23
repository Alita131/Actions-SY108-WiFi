

## Credits

- msm8916的包刷机 
- web在线升级没变化使用flash.zip线刷一下最新固件即可
-
- 想快速进bootloader模式线刷小技巧 重启就是bootloader模式了
- 系统内执行 dd if=/dev/zero of=/dev/mmcblk0p12 bs=4M sync
-
- 强制升级命令
- 把固件immortalwrt-msm89xx-msm8916-openstick-jz02v10-squashfs-sysupgrade.bin 推送到tmp目录
- 终端ssh登录进去执行以下命令强制刷写固件
- 
- cd /tmp
- F=immortalwrt-msm89xx-msm8916-openstick-jz02v10-squashfs-sysupgrade.bin
- B=sysupgrade-openstick-jz02v10/
- tar -xOf "$F" "${B}kernel" | dd of=/dev/mmcblk0p12 bs=4096 conv=fsync
- tar -xOf "$F" "${B}root"   | dd of=/dev/mmcblk0p14 bs=4096 conv=fsync
- sync
- 成功后强制断电上电开机！

- 


- 首次刷机下载仓库 flash.zip解压 注意不执行这一步无法开机
- immortalwrt-msm89xx-msm8916-openstick-jz02v10-squashfs-system.img改名为rootfs.img
- immortalwrt-msm89xx-msm8916-openstick-jz02v10-squashfs-boot.img改名为boot.img
- boot.img和rootfs.img放解压好的flash目录去！
- windows执行flash.bat刷机 linux系统执行./flash.sh刷机  
- 后续直接支持系统内在线升级刷机直接下载 immortalwrt-msm89xx-msm8916-openstick-jz02v10-squashfs-sysupgrade.bin 
- 其他机型按型号下载替换



- [GitHub Actions](https://github.com/features/actions)
- [OpenWrt](https://github.com/openwrt/openwrt)
- [immortalwrt](https://github.com/immortalwrt/immortalwrt)
- [lede](https://github.com/coolsnowwolf/lede)

-

- 使用 [AN758x-Stock2UBI](https://github.com/pbs05/an758x-stock2ubi) 备份原厂闪存并安装 UBI 布局。启动镜像和 Web 恢复界面由 [AN758x U-Boot](https://github.com/pbs05/uboot-an758x) 提供。


## RTL8811CU USB Wi-Fi (this fork)

- Enables the second USB3 controller `usb3@21400000` as **host** for an external
  RTL8811CU / RTL8821CU dongle. The primary USB stays RNDIS gadget for management.
- Adds `kmod-rtw88-8821cu` (+ firmware), `wpad-basic-mbedtls`, `iw`, `wireless-regdb`.
- **Flash only via LuCI sysupgrade (`sysupgrade.bin`).** There is no serial/TFTP
  recovery path on this device - do NOT use recovery.bin or U-Boot images.
- After flashing: keep the USB data cable connected, verify LuCI/SSH still work,
  then plug the Wi-Fi dongle into the USB3 port and check `lsusb` / `iw dev`.
