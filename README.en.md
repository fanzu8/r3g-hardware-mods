# Xiaomi R3G USB + Type-C Hardware Mod

[中文](/README.md) | English

A used R3G (CNY 30–40) + one 10k resistor is all it takes to bring this old router back to life.

**USB power mod + Type-C data port.**

> If the current requirement is modest (e.g. under 2A), **simply swapping R296 for 10k (≈ 2.6A) is enough — no extra power module needed**; a separate 5V buck module is only required when you need more current and more stable power.

![R3G front](/images/R3G正面1.png)

![R3G front](/images/R3G正面2.png)

![R3G front](/images/R3G正面3.png)

![R3G back](/images/R3G-背面.jpg)
No changes on the back side.


## What's inside

- Root cause of the cold-boot enumeration failure: the USB current-limit switch U15 has R296 (24k ≈ 1.14A) set too low; swap it for 10k (≈ 2.6A);
- External 5V supply mod, with GPIO12 software control of VBUS;
- Type-C (USB 2.0) data port, D+/D− taken directly from the original USB 3.0 A receptacle;

Detailed build log: [Xiaomi-R3G-USB-typec.en.md](/Xiaomi-R3G-USB-typec.en.md)

## Flashing notes

Full Breed + Padavan flashing guide (no Xiaomi account): [Xiaomi-R3G-flash-breed-padavan.en.md](/Xiaomi-R3G-flash-breed-padavan.en.md)

## Links

- Padavan firmware: <https://opt.cn2qq.com/padavan/> (`MI-R3G_3.4.3.9-099.trx`; version **3.4.3.9-099_24-06-1**)
- Breed bootloader: <https://breed.hackpascal.net/> (`breed-mt7621-xiaomi-r3g.bin`, **Version 1.2 (r1416)**, md5 `e65d388129a6d1ac39abf99329f1978b`)
- Companion project for router transparent proxying, ap-relay: <https://github.com/fanzu8/ap-relay>
