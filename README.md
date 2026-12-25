OrangeFox Recovery for Huawei P30 (ELE-AL00)
华为 P30 (ELE-AL00) 非官方 OrangeFox R12.0。

- 状态：触摸、OTG、电量显示、FBE 解密、分区刷写已调通
- 版本：Unofficial

## 刷入
1. 确认已解锁 Bootloader，并备份原厂 `recovery_ramdisk`、`kernel`、`misc` 等分区。
2. Fastboot / 工厂 FB 刷入：

```bash
fastboot flash recovery_ramdisk XXX.img
fastboot flash erecovery_ramdisk XXX.img
```

3. 刷完手动进 Recovery：关机后按住 **音量上 + 电源**，避免系统覆盖。

## 已知问题 / 已关闭功能
- MTP 已被关闭：作者测试时传输速度只有约 1MB/s，且 MTP 需要额外修复和适配，所以直接关掉了
- 仅适配 P30 (ELE-AL00)，勿刷其他机型

## 说明
- 文档由 AI 辅助整理
- 个人源码编译，非官方版本，不保证后续更新，刷机风险自担
