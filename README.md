# Huawei-P30-OrangeFox
# OrangeFox Recovery for Huawei P30 (ele)

华为 P30 (ELE-AL00 / ele) 非官方 OrangeFox R12.0。

- 内核 / Vendor：沿用原厂预编译（麒麟 980，4.9）
- 状态：触摸、OTG、电量显示、FBE 解密、分区刷写已调通
- 版本：Unofficial / R12.0

## 刷入
1. 确认已解锁 Bootloader，并备份原厂 recovery_ramdisk、kernel、misc 等分区。
2. Fastboot / 工厂 FB 刷入：
   fastboot flash recovery_ramdisk recovery_ramdisk_fox.img
3. 刷完手动进 Recovery：关机后 音量上 + 电源，避免系统覆盖。

## 已知问题
- 指纹 / 人脸在第三方 Recovery / GSI 环境下不可用
- MTP 视版本可能不稳定，可用 OTG 或 ADB
- 仅适配 P30 (ele)，勿刷其他机型

## 说明
个人移植 / 源码编译，非官方版本，刷机风险自担。
