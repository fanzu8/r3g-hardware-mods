# 小米 R3G USB + typec 硬件改造

中文 | [English](/README.en.md)

二手 R3G（30–40 元）+ 一颗 10k 电阻，就能让这台老路由重焕新生。

**改 USB 供电 + typec 数据口。**

> 电流要求不高（例如 2A 以下）时，**只把 R296 换成 10k（约 2.6A）就够了，不需要额外的电源模块**；只有在要求更大电流、供电更稳时，才需要单独加一个 5V 降压模块。

![R3G 正面](/images/R3G正面1.png)

![R3G 正面](/images/R3G正面2.png)

![R3G 正面](/images/R3G正面3.png)

![R3G 背面](/images/R3G-背面.jpg)
背面没有任何改动。


## 内容

- 冷启动不枚举的根因：USB 限流开关 U15 的 R296（24k ≈1.14A）太小，换 10k（≈2.6A）即可；
- 外部 5V 供电改造与 GPIO12 软件控制 VBUS；
- 加装 Type-C（USB 2.0）数据口，D+/D− 直接从原 USB 3.0 A 座引；

详细参考改造记录 [Xiaomi-R3G-USB-typec.md](/Xiaomi-R3G-USB-typec.md)

## 刷机记录

免小米账号刷 Breed + Padavan 的完整记录：[Xiaomi-R3G-flash-breed-padavan.md](/Xiaomi-R3G-flash-breed-padavan.md)

## 相关链接

- 老毛子 Padavan 固件：<https://opt.cn2qq.com/padavan/>（`MI-R3G_3.4.3.9-099.trx`；版本 **3.4.3.9-099_24-06-1**）
- Breed 不死引导：<https://breed.hackpascal.net/>（`breed-mt7621-xiaomi-r3g.bin`，**Version 1.2 (r1416)**，md5 `e65d388129a6d1ac39abf99329f1978b`）
- 路由器透明代理配套项目 ap-relay：<https://github.com/fanzu8/ap-relay>
