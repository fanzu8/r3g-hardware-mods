# 小米 R3G USB + typec 改造记录

中文 | [English](/Xiaomi-R3G-USB-typec.en.md)

![R3G 正面](/images/R3G正面1.png)

![R3G 正面](/images/R3G正面2.png)

![R3G 正面](/images/R3G正面3.png)

![R3G 背面](/images/R3G-背面.jpg)
背面没有任何改动。

> 设备：Xiaomi Mi Router 3G (R3G, MT7621A)、Padavan 3.4.3.9-099_24-06-1
> 模组：ZTE F50 Pro USB USB设备（`19d2:1354`，Unisoc，CDC-NCM / `cdc_ncm`）
> 成本：二手 R3G 约 30–40 元 + 降压模块几块钱 + 一颗 10k 电阻。

## 一句话结论

**根因是 USB 供电开关 U15 的限流太小（R296=24k ≈1.14A），USB设备 冷启动浪涌过不去，整条 USB 总线里连设备都不会出现。**
与协议（RNDIS/NCM）、mdev/hotplug、GPIO 上电时序都无关；热插拔永远成功就是最好的反证。

修复 = **R296 换 10k（≈2.6A）+ 外部 5V 模块经 U15 供 VBUS**。

---

## 故障现象（冷启动失败时）

- `/proc/bus/usb/devices` 里只有 root hub，没有 `19d2` / `1782`
- 没有 `weth0`，`/tmp/USB设备/` 为空
- WAN 接口挂着但拿不到 DHCP，`xhci` IRQ 计数为 0
- 断电重开多次才偶尔成功；**热插拔（开机后再插）100% 成功**

## 根因分析

| 疑点 | 结论 |
|---|---|
| NCM/RNDIS 协议、驱动 | ❌ 排除：失败时总线无设备，驱动根本没机会跑 |
| mdev/hotplug 丢失 | ❌ 排除：无设备就无 hotplug |
| GPIO12 上电时序 | ❌ 排除：日志显示设备在启动第 0 秒枚举，VBUS 随 12V 立即上电 |
| 电源容量/纹波 | ❌ 排除 |
| **U15 限流** | ✅ **真凶**：1.14A 卡住 USB设备 冷启动浪涌 |

---

## 硬件改造

### U15 是什么

USB VBUS 的限流负载开关，SOT-23-6（SOT-26）封装，在 **USB 3.0 口附近、R296 旁边**（R296 = 24k，就是它的限流设定电阻）。
丝印正读摆放时 **1 脚在左上角，逆时针编号，3 脚在左下角**。

引脚（TPS2553 / AP2553 / AP2265x 等同族，引脚兼容）：

| 脚 | 名称 | 说明 |
|---|---|---|
| 1 | IN | 输入 5V |
| 2 | GND | 地（对地 0Ω） |
| 3 | **EN** | **= MT7621 GPIO12** |
| 4 | FAULT | 开漏故障输出 |
| 5 | ILIM | 限流设定（接 R296 到地 ≈24k） |
| 6 | OUT | 输出 → USB VBUS |

> 现场确认方法：对地 0Ω = 2 脚；对地约 24k = 5 脚（即 R296）；开机 ≈5V = 1 脚；与 USB 口 VBUS 相通 = 6 脚；剩下能随 USB 供电变化的 = 3 脚。

### 改造步骤

1. **拆掉 L32**（电感），把板载 5V 与 U15 的 IN 断开，防止模块 5V 倒灌回路由器自己的 5V buck；
2. **12V → 外部 5V 模块 → 5V 送到 L32 的焊盘 → U15 的 1 脚（IN）**；
3. U15 的 6 脚（OUT）保持接 USB VBUS；
4. **R296 由 24k 换成 10k**（限流 ≈2.6A）。

```
12V ──> 5V 模块 ──> L32 原焊盘 ──> U15 1脚(IN)
                                     │
                            U15 (EN=GPIO12)
                                     │
                                6脚(OUT) ──> USB VBUS
```

**关键约束：**

- 拆电感 L32 线剪断，否则模块 5V 会倒灌；
- **不要**让“模块 5V 直连 VBUS”和“U15 输出”同时在 VBUS 上并联（两路争电、U15 可能被反向关断或发热）。

---

## 验证是否正常（SSH）

```sh
# 1. 设备在不在
grep -A3 19d2 /proc/bus/usb/devices
# 期望：Vendor=19d2 ProdID=1354 / Manufacturer=Unisoc / Product=F50 Pro / Driver=cdc_ncm

# 2. 网卡与地址
ip addr show weth0
# 期望：state UP，inet 192.168.0.10/24

# 3. 日志
grep -iE "cdc_ncm|DHCP WAN.*bound|WAN up" /tmp/syslog.log | tail
# 期望：weth0 register → DHCP bound (weth0) → WAN up (weth0)

# 4. 通不通
ping -c 2 192.168.0.1
grep weth0 /proc/net/dev   # rx/tx errors、drop 应为 0
```

判据：**`19d2:1354` + `cdc_ncm` + `weth0` 有 192.168.0.10 + DHCP bound + WAN up + 无错误计数**。

---

## GPIO12 / 软件控制 VBUS

GPIO12 = U15 的 3 脚（EN），3.3V 电平，**不耐 5V**。高 = 给 USB 供电，低 = 断电。

### 可用命令（`mtk_gpio`）

```sh
# 关 VBUS
/sbin/mtk_gpio -d 12 1      # 方向设为输出，必须用数字 1
/sbin/mtk_gpio -w 12 0
/sbin/mtk_gpio -r 12        # 期望：gpio pin 12 = 0

# 开 VBUS
/sbin/mtk_gpio -w 12 1
/sbin/mtk_gpio -r 12        # 期望：gpio pin 12 = 1
```

### 实测坑（重要）

- **`-d 12 out` 不能用**：applet 把 `out` 按 `atoi` 解析成 0，会把 EN 拉低，之后 `-w 12 1` 写不回来（USB设备 直接离线，只能 `-d 12 1` + `-w 12 1` 恢复）。方向参数一律写数字 `1`（out）/`0`（in）。
- **`/sbin/usb5v` 无效**：实测 `usb5v 0 1` 后 pin12 仍为 1、设备仍在，它不碰这颗开关。
- **没有 `/sys/class/gpio`**：不存在“写 sysfs 文件”的办法，只能走 `mtk_gpio`。
- **切 GPIO 会断 WAN**（上行就是 weth0）；SSH/LAN 走 br0 不受影响。

### 断电再上电的恢复时序（实测）

| 时间 | 事件 |
|---|---|
| 0 s | `1782:4d00` 出现 |
| +10 s | `19d2:0621` |
| +24 s | `19d2:1354`（NCM） |
| +33 s | DHCP bound，WAN 恢复 |

→ 测的时候别以为坏了，**要等约 33 秒**。

### 开机脚本延后供电（可选）

Padavan 前端“系统管理 → 脚本 → 在路由器启动后执行”对应脚本：

```sh
/sbin/mtk_gpio -d 12 1
/sbin/mtk_gpio -w 12 0
sleep 5
/sbin/mtk_gpio -w 12 1
```

本质是“开机后模拟一次热插拔”，用来兜底偶发不枚举。**当前方案已稳定，不建议默认加**（会让每次开机多等 30 多秒恢复 WAN）。

---

## 上限与注意事项

| 项目 | 值 / 建议 |
|---|---|
| R296 = 24k | 限流 ≈1.14A（原状，会卡死 USB设备） |
| R296 = 15k | ≈1.82A |
| R296 = 10k | ≈2.6A（**该芯片最低档**） |
| R296 < 10k 或短接 | **钳位到 ≈75mA**（更糟，USB 必然起不来） |
| U15 连续电流 | 设计上限 ≈2.1A（2.6A 只是短路限流值，不是连续能力） |
| VBUS 带载电压 | 应 ≥4.75V，低于 4.6V 说明压降/余量不够 |
| U15 温升 | 2A 时约 0.2~0.4W，温热正常；烫手需换更大电流方案 |
| 12V 适配器 | 原装 12V/1.5A，router + USB设备 峰值可能顶满；USB设备 发射时量 12V 是否掉到 11V 以下，掉压就换 12V/2.5~3A |

**若以后要带更大电流设备（>2.1A）**：别硬扛 U15，改用外置 P-MOSFET（AO3401 之类，Rds(on)≈50mΩ）做高侧开关，GPIO12 经小 NPN 驱动栅极，时序与电流都能兼顾；或者保持模块直连 VBUS、单独控制模块 EN（需先挑起 U15 的 6 脚 OUT，避免并联）。

---

## 加装 Type-C（USB 2.0）数据口

### 一句话结论

D+/D− 从原 USB 3.0 A 座焊盘直接飞线。

### 原 USB 3.0 A 口 D−/D+ 位置（实测）

9 个焊盘在座子两侧、分两排交错，按"从右到左扫过两排"数 1~9：

| 序号 | 标准 USB3.0 A 脚 | 信号 | 实测 |
|---|---|---|---|
| 1 | 5 | SSRX− | 无电压 |
| 2 | 1 | VBUS | 5V |
| 3 | 6 | SSRX+ | — |
| **4** | **2** | **D−** | 数据脚 |
| 5 | 7 | GND_DRAIN | GND |
| **6** | **3** | **D+** | 数据脚 |
| 7 | 8 | SSTX− | — |
| 8 | 4 | GND | GND |
| 9 | 9 | SSTX+ | — |

USB2 那一排只有 4 个焊盘，顺序固定是 `VBUS → D− → D+ → GND`：量到 5V 的是 VBUS，对地 0Ω 的是 GND，中间两颗就是 **D−（挨 VBUS）** 和 **D+（挨 GND）**。

---


## 相关链接

- 老毛子 Padavan 固件：<https://opt.cn2qq.com/padavan/>（`MI-R3G_3.4.3.9-099.trx`；版本 **3.4.3.9-099_24-06-1**）
- Breed 不死引导：<https://breed.hackpascal.net/>（`breed-mt7621-xiaomi-r3g.bin`，**Version 1.2 (r1416)**，md5 `e65d388129a6d1ac39abf99329f1978b`）
- 路由器透明代理配套项目 ap-relay：<https://github.com/fanzu8/ap-relay>
