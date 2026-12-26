华为 P30（ELE-AL00）OrangeFox 小狐狸 Recovery

2026年12月27日 
个人兴趣作品，后续不保证更新
本作品由AI辅助或直接生成
以下文章或介绍由AI生成
华为原厂无法解密，仅能解密AOSP或其他类原生系统

这是为华为 P30（ELE-AL00，麒麟 980，EMUI 9.1 底包，Bootloader 已解锁）自行编译的 OrangeFox R12.0 Recovery：能解密 AOSP/GSI 系统的数据分区，能在图形界面里直接格式化数据、刷写任意分区镜像。

功能

以下功能均在 ELE-AL00 真机上测试通过：

- 触摸、屏幕、电池电量显示正常，设备名显示为 ELE-AL00 (ele)
- 解密 AOSP/GSI 系统的 /data（FBE 加密），可以读写内部存储
- 图形界面里一键“格式化 Data / 恢复出厂设置”，几秒完成
- 图形界面里直接刷写镜像到任意分区，包括 system、vendor、odm、product、cust 和所有底层小分区，刷写列表不再是空的
- 支持 USB OTG，可以直接从 U 盘刷机、做备份
- 可以放进 E Recovery 分区，音量上键进入，与 Magisk 共存

安装

前提：Bootloader 已解锁，底包为 EMUI 9.1（内核 4.9）。镜像约 21MB，两个目标分区都是 32MB，放得下。

1. 先备份原有的 recovery_ramdisk 和 erecovery_ramdisk，备份文件务必保存好。
2. 用你习惯的刷机工具，把镜像刷入 recovery_ramdisk。
3. 再把同一个镜像刷入 erecovery_ramdisk。
4. 不要动 erecovery_kernel、erecovery_vbmeta、erecovery_vendor。
5. 刷入后按住音量上键开机，确认进入小狐狸。

两个分区都刷成小狐狸的原因：Magisk 会接管 recovery_ramdisk，只刷这一个，root 之后就进不了小狐狸了。放进 erecovery_ramdisk 后，音量上键始终能进。

进入方法与使用说明

- 进入小狐狸： 按住音量上键开机，进入的是 E Recovery 分区里的小狐狸。
- 刷入系统镜像： 把 system.img 等镜像放进 U 盘，在小狐狸里选“刷写镜像”，选好分区即可。稀疏格式（sparse）镜像也能直接刷。
- 恢复出厂设置： 直接用小狐狸的“格式化 Data”，几秒完成，之后重启，让系统自己重建数据。
- 解密提示： 刚格式化完、还没有进过一次系统时，小狐狸提示解密失败是正常的，进系统走完开机向导后就会恢复。
- 自动清除启动标记： 小狐狸每次启动都会清除 rrecord 和 misc 里的“进入恢复模式”标记，所以手机不会被锁在恢复模式里。

已知限制和风险提示

- 不支持解密华为 EMUI 自带系统的数据分区，只适配 AOSP/GSI 系统。
- 不支持 MTP，传文件请用 USB OTG 或 ADB。
- 整机备份功能尚未充分测试，重要数据请用其他方式再备份一份。
- 把小狐狸刷进 erecovery_ramdisk 会替换华为原版 E Recovery。不想丢掉原版的话，请先备份。
- 刷机有风险，请先备份重要分区。作者不对刷机造成的任何后果负责。

技术说明

这一版解决了几个 P30 独有的难点，记录在这里，给其他麒麟 980 机型的朋友参考：

- 格式化 Data 后第一次挂载卡死。 原因是新版 make_f2fs（Android 12）格式化出的 f2fs，4.9 内核第一次挂载时在 build_free_nids 里空转。改用华为自带的 f2fs-tools 1.10.0（mkfs.f2fs -O encrypt -O quota -O verity）后，挂载基本秒完成。
- 解密。 需要拉起华为 TEE 服务（teecd、libteec、keymaster 3.0、gatekeeper），再配合 Android 12 的 keystore2 和 vold；4.9 内核没有 FS_IOC_ADD_ENCRYPTION_KEY，需要先由 init 的 mount_all 建立 fscrypt 密钥环。
- 一直被送进 E Recovery。 华为引导程序用 rrecord 分区最前面的 boot-erecovery 标记决定是否进 E Recovery，原版 E Recovery 重启前会清掉它，小狐狸在启动时也做这一步。
- 刷写镜像。 原版代码会拒绝往“文件系统类”分区刷镜像，这里改为：只要分区允许刷写就先卸载、再按原始分区写入。

鸣谢

基于 OrangeFox Recovery Project（fox_12.1 分支）编译。
