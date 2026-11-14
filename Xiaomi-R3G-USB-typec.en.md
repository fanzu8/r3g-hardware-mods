# Xiaomi R3G USB + Type-C Mod — Build Log

[中文](/Xiaomi-R3G-USB-typec.md) | English

![R3G front](/images/R3G正面1.png)

![R3G front](/images/R3G正面2.png)

![R3G front](/images/R3G正面3.png)

![R3G back](/images/R3G-背面.jpg)
No changes on the back side.

> Device: Xiaomi Mi Router 3G (R3G, MT7621A), Padavan 3.4.3.9-099_24-06-1
> Modem: ZTE F50 Pro USB device (`19d2:1354`, Unisoc, CDC-NCM / `cdc_ncm`)
> Cost: used R3G ~CNY 30–40 + a few yuan buck module + one 10k resistor.

## TL;DR

**The root cause is the USB power switch U15's current limit being set too low (R296 = 24k ≈ 1.14A). The modem's cold-boot inrush cannot get through, so the device never even shows up on the USB bus.**
It has nothing to do with the protocol (RNDIS/NCM), mdev/hotplug, or GPIO power sequencing; the fact that hot-plug always works is the best counter-proof.

Fix = **R296 → 10k (≈ 2.6A) + an external 5V module feeding VBUS through U15**.

---

## Symptoms (when cold boot fails)

- `/proc/bus/usb/devices` shows only the root hub — no `19d2` / `1782`
- No `weth0`; `/tmp/USB设备/` is empty
- The WAN interface is up but never gets DHCP; the `xhci` IRQ count is 0
- Only an occasional success after several power cycles; **hot-plug (plug in after boot) succeeds 100% of the time**

## Root cause analysis

| Suspect | Verdict |
|---|---|
| NCM/RNDIS protocol, driver | ❌ Ruled out: no device on the bus when it fails, so the driver never even runs |
| mdev/hotplug missed events | ❌ Ruled out: no device, no hotplug |
| GPIO12 power sequencing | ❌ Ruled out: the log shows the device enumerating at second 0, with VBUS coming up together with 12V |
| Supply capacity / ripple | ❌ Ruled out |
| **U15 current limit** | ✅ **Culprit**: 1.14A chokes the modem's cold-boot inrush |

---

## Hardware mod

### What U15 is

The USB VBUS current-limit load switch, SOT-23-6 (SOT-26) package, located **near the USB 3.0 port, next to R296** (R296 = 24k is its current-limit setting resistor).
With the silkscreen upright, **pin 1 is top-left, numbered counter-clockwise, pin 3 bottom-left**.

Pins (TPS2553 / AP2553 / AP2265x family, pin-compatible):

| Pin | Name | Description |
|---|---|---|
| 1 | IN | 5V input |
| 2 | GND | Ground (0Ω to ground) |
| 3 | **EN** | **= MT7621 GPIO12** |
| 4 | FAULT | Open-drain fault output |
| 5 | ILIM | Current-limit setting (R296 to ground ≈ 24k) |
| 6 | OUT | Output → USB VBUS |

> Field identification: 0Ω to ground = pin 2; ≈ 24k to ground = pin 5 (that's R296); ≈ 5V after boot = pin 1; continuity to the USB port's VBUS = pin 6; the remaining pin that changes with USB power = pin 3.

### Mod steps

1. **Remove L32** (the inductor) to disconnect the onboard 5V from U15's IN, preventing the module's 5V from backfeeding the router's own 5V buck;
2. **12V → external 5V module → 5V to the L32 pad → U15 pin 1 (IN)**;
3. Keep U15 pin 6 (OUT) connected to USB VBUS;
4. **Change R296 from 24k to 10k** (≈ 2.6A limit).

```
12V ──> 5V module ──> L32 pad (original) ──> U15 pin 1 (IN)
                                              │
                                     U15 (EN=GPIO12)
                                              │
                                    pin 6 (OUT) ──> USB VBUS
```

**Hard constraints:**

- The L32 inductor must be removed/wired out, otherwise the module's 5V will backfeed;
- **Never** parallel "module 5V straight to VBUS" with "U15 output" on VBUS (the two rails fight, and U15 may be reverse-disabled or overheat).

---

## Verifying it works (SSH)

```sh
# 1. Is the device there?
grep -A3 19d2 /proc/bus/usb/devices
# expect: Vendor=19d2 ProdID=1354 / Manufacturer=Unisoc / Product=F50 Pro / Driver=cdc_ncm

# 2. Interface and address
ip addr show weth0
# expect: state UP, inet 192.168.0.10/24

# 3. Log
grep -iE "cdc_ncm|DHCP WAN.*bound|WAN up" /tmp/syslog.log | tail
# expect: weth0 register → DHCP bound (weth0) → WAN up (weth0)

# 4. Connectivity
ping -c 2 192.168.0.1
grep weth0 /proc/net/dev   # rx/tx errors and drops should be 0
```

Criterion: **`19d2:1354` + `cdc_ncm` + `weth0` with 192.168.0.10 + DHCP bound + WAN up + no error counters**.

---

## GPIO12 / software VBUS control

GPIO12 = U15 pin 3 (EN), 3.3V logic, **not 5V tolerant**. High = USB powered, low = off.

### Commands (`mtk_gpio`)

```sh
# VBUS off
/sbin/mtk_gpio -d 12 1      # set direction to output — the numeric 1 is required
/sbin/mtk_gpio -w 12 0
/sbin/mtk_gpio -r 12        # expect: gpio pin 12 = 0

# VBUS on
/sbin/mtk_gpio -w 12 1
/sbin/mtk_gpio -r 12        # expect: gpio pin 12 = 1
```

### Gotchas (important)

- **`-d 12 out` does not work**: the applet parses `out` with `atoi` as 0, which drives EN low, and afterwards `-w 12 1` cannot bring it back (the modem drops off the bus; recover with `-d 12 1` + `-w 12 1`). Always use the numeric direction `1` (out) / `0` (in).
- **`/sbin/usb5v` does nothing**: after `usb5v 0 1` pin 12 still reads 1 and the device stays up; it does not touch this switch.
- **No `/sys/class/gpio`**: there is no sysfs route; `mtk_gpio` is the only way.
- **Toggling GPIO drops WAN** (the uplink is weth0); SSH/LAN over br0 is unaffected.

### Power-cycle recovery timeline (measured)

| Time | Event |
|---|---|
| 0 s | `1782:4d00` appears |
| +10 s | `19d2:0621` |
| +24 s | `19d2:1354` (NCM) |
| +33 s | DHCP bound, WAN back |

→ Don't assume it's broken while testing — **wait about 33 seconds**.

### Optional boot script to delay power-up

In the Padavan Web UI, "Administration → Scripts → Run after router boot" maps to this script:

```sh
/sbin/mtk_gpio -d 12 1
/sbin/mtk_gpio -w 12 0
sleep 5
/sbin/mtk_gpio -w 12 1
```

It basically simulates one hot-plug after boot, as a fallback for occasional enumeration failures. **The current mod is already stable, so this is not recommended by default** (it adds ~30 s to WAN recovery on every boot).

---

## Limits and caveats

| Item | Value / advice |
|---|---|
| R296 = 24k | ≈ 1.14A limit (stock; stalls the modem) |
| R296 = 15k | ≈ 1.82A |
| R296 = 10k | ≈ 2.6A (**lowest setting of this chip**) |
| R296 < 10k or shorted | **clamped to ≈ 75mA** (worse; USB will never come up) |
| U15 continuous current | design max ≈ 2.1A (2.6A is only the short-circuit limit, not continuous capability) |
| VBUS under load | should stay ≥ 4.75V; below 4.6V means too much drop / not enough headroom |
| U15 temperature | ≈ 0.2–0.4W at 2A, warm is normal; if it's hot to the touch, move to a higher-current solution |
| 12V adapter | stock 12V/1.5A; router + modem peaks may saturate it. Measure 12V while the modem is transmitting — if it sags below 11V, upgrade to 12V/2.5–3A |

**If you later need to power a bigger load (> 2.1A)**: don't push U15 — use an external P-MOSFET (AO3401 etc., Rds(on) ≈ 50mΩ) as the high-side switch, driven by GPIO12 through a small NPN; that covers both sequencing and current. Or keep the module wired straight to VBUS and enable/disable the module itself (you must first lift U15 pin 6 / OUT to avoid paralleling).

---

## Adding a Type-C (USB 2.0) data port

### TL;DR

D+/D− are fly-wired directly from the pads of the original USB 3.0 A receptacle.

### D−/D+ pad locations on the original USB 3.0 A port (measured)

The 9 pads sit on both sides of the receptacle, in two staggered rows. Number them 1–9 while scanning both rows from right to left:

| Index | Standard USB 3.0 A pin | Signal | Measured |
|---|---|---|---|
| 1 | 5 | SSRX− | no voltage |
| 2 | 1 | VBUS | 5V |
| 3 | 6 | SSRX+ | — |
| **4** | **2** | **D−** | data pin |
| 5 | 7 | GND_DRAIN | GND |
| **6** | **3** | **D+** | data pin |
| 7 | 8 | SSTX− | — |
| 8 | 4 | GND | GND |
| 9 | 9 | SSTX+ | — |

The USB2 row has only 4 pads, and their order is fixed: `VBUS → D− → D+ → GND`. The one measuring 5V is VBUS; the one reading 0Ω to ground is GND; the two in between are **D− (next to VBUS)** and **D+ (next to GND)**.

---

## Links

- Padavan firmware: <https://opt.cn2qq.com/padavan/> (`MI-R3G_3.4.3.9-099.trx`; version **3.4.3.9-099_24-06-1**)
- Breed bootloader: <https://breed.hackpascal.net/> (`breed-mt7621-xiaomi-r3g.bin`, **Version 1.2 (r1416)**, md5 `e65d388129a6d1ac39abf99329f1978b`)
- Companion project for router transparent proxying, ap-relay: <https://github.com/fanzu8/ap-relay>
