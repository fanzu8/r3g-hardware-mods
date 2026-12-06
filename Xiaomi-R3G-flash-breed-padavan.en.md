# Xiaomi Router R3G: Flash Breed + Padavan (No Xiaomi Account)

[中文](/Xiaomi-R3G-flash-breed-padavan.md) | English

> A complete write-up: flash a brand-new Xiaomi Mi Router 3G (R3G) to Breed + Padavan **without binding a Xiaomi account or using the official "Enable SSH" tool**.
>
> This document is sanitized: it contains no private keys, passwords, MAC/SN or other personal data.
>
> Intended for **your own device**. Flashing is risky — always back up first.

---

## 0. Overview

| Item | Result |
|---|---|
| Router | Xiaomi Mi Router 3G (R3G), MT7621A + 256MB DDR3 + 128MB NAND (ESMT) |
| Final firmware | hiboy Padavan `3.4.3.9-099`, built **2024-05-31** |
| Bootloader | Breed `r1416 [2022-07-24] (git-46ae2a1)`, ver 1.2 |
| Final LAN | `192.168.123.1` (Padavan default subnet) |
| Web login | `admin` / `admin` (default; change it after login) |

Core flow:

```
Stock stable firmware
  └─(web upgrade API)─> Dev firmware 2.25.124
        └─(command injection in set_wifi_ap ssid)─> root shell
              └─(start dropbear + set password)─> SSH
                    └─(mtd write)─> Breed
                          └─(Breed web upload)─> Padavan
```

> Key point: the official guide asks you to log in to a Xiaomi account to download `miwifi_ssh.bin`. Here we instead use **the command injection built into the dev firmware** to get root directly, completely bypassing the account.

---

## 1. Components and versions

| Component | Version / ID | Notes |
|---|---|---|
| Model | Xiaomi Mi Router 3G (R3G) | MT7621A, 256MB DDR3, 128MB NAND (ESMT) |
| Stock stable firmware | `2.28.24` | This version does **not** have the injection used below |
| Dev firmware | `2.25.124` | `miwifi_r3g_firmware_12f97_2.25.124.bin` |
| Dev firmware MD5 | `c1501c245aca04018fd065284d012f97` | Matches the `12f97` in the filename |
| Breed | `r1416 [2022-07-24] (git-46ae2a1)`, ver 1.2 | NAND build, 512KB |
| Breed image MD5 | `606810cdd896da9bd80d7cb288ac0124` | 512KB Bootloader partition image (0xFF padded); the official `.bin` is smaller, use the MD5 from its release page |
| Padavan | hiboy `3.4.3.9-099`, 2024-05-31 | `MI-R3G_3.4.3.9-099.trx` |
| Padavan MD5 | `01cd55fcc8c5cfcd718dd36941ea5295` | 14,969,504 bytes |
| Padavan kernel | `Linux 3.4.113 ... #2 SMP Fri May 31 06:39:22 CST 2024` | Matches the official build of the same batch |

Download URLs:

- Dev firmware (official):
  `http://bigota.miwifi.com/xiaoqiang/rom/r3g/miwifi_r3g_firmware_12f97_2.25.124.bin`
- Latest Padavan:
  `https://opt.cn2qq.com/padavan/MI-R3G_3.4.3.9-099.trx`
- Padavan old-build archive (by month):
  `https://opt.cn2qq.com/旧文件/padavan_<YY-MM-N>/MI-R3G_3.4.3.9-099.trx`
  This write-up used `padavan_24-06-1/` (kernel built 2024-05-31, packaged 2024-06-01 00:29 CST).

---

## 2. Preparation

- A computer and a **USB-to-Ethernet** adapter.
- Connect the cable to the R3G **LAN port** (not the Internet/WAN port).
- No USB drive and no Xiaomi account required.

### Adapter settings

Everything is done with a **manually assigned static IP** (commands differ by OS; only the addresses are listed here):

| Stage | Computer adapter IP | Notes |
|---|---|---|
| Stock / dev firmware | `192.168.31.2/24` | Router is `192.168.31.1`; the dev firmware does not run DHCP |
| Breed | `192.168.1.2/24` | Breed is `192.168.1.1` and does not run DHCP |
| Padavan | Automatic (DHCP) | Router defaults to `192.168.123.1` |

---

## 3. Confirm model and firmware

The router defaults to `192.168.31.1`:

```bash
curl -s http://192.168.31.1/cgi-bin/luci/api/xqsystem/init_info
```

Typical response:

```json
{"romversion":"2.28.24","hardware":"R3G","inited":0,"id":"<SN>", ...}
```

- `hardware` must be `R3G`;
- `id` is the device SN.

> On a brand-new unit `inited:0` and the web UI forces "download the app". Ignore that — the API still works.

---

## 4. Flash dev firmware 2.25.124 (via the web upgrade API, no USB drive)

### 4.1 Download and verify

```bash
mkdir -p ./r3g && cd ./r3g
curl -L -o miwifi_r3g_dev_2.25.124.bin \
  "http://bigota.miwifi.com/xiaoqiang/rom/r3g/miwifi_r3g_firmware_12f97_2.25.124.bin"
md5 miwifi_r3g_dev_2.25.124.bin
# expected: c1501c245aca04018fd065284d012f97
```

The file header should be Xiaomi's firmware magic `HDR1`:

```bash
xxd -l 16 miwifi_r3g_dev_2.25.124.bin
# 00000000: 4844 5231 ...   -> "HDR1"
```

### 4.2 Log in to get a stok (init login)

On a new unit `inited:0`, the "init login" can return a stok directly; the password is the default `admin`:

```python
import hashlib, time, random, urllib.request, urllib.parse

KEY = 'a2ffa5c9be07488bbb04a3a47d3c5f6a'   # firmware constant (public, from reverse engineering)
MAC = '<MAC of the computer adapter>'

nonce = "0_%s_%d_%d" % (MAC, int(time.time()), random.randint(0, 9999))
inner = hashlib.sha1(('admin' + KEY).encode()).hexdigest()
pwd   = hashlib.sha1((nonce + inner).encode()).hexdigest()

q = urllib.parse.urlencode(dict(username='admin', logtype=2,
                                password=pwd, nonce=nonce, init=1))
url = 'http://192.168.31.1/cgi-bin/luci/api/xqsystem/login?' + q
print(urllib.request.urlopen(url, timeout=8).read().decode())
# returns {"code":0,"token":"<stok>","url":".../;stok=<stok>/web/init/guide"}
```

Save the `stok`.

### 4.3 Upload the firmware

The web upgrade endpoint lives under the `/uploadfile` prefix:

```bash
S=<stok>
curl -F "image=@./r3g/miwifi_r3g_dev_2.25.124.bin;type=application/octet-stream" \
  "http://192.168.31.1/uploadfile/cgi-bin/luci/;stok=$S/api/xqsystem/upload_rom"
# expected: {"code":0,"downgrade":true}
```

### 4.4 Trigger the actual flash

Uploading only stages the package; `flash_rom` is what actually writes NAND:

```bash
curl "http://192.168.31.1/cgi-bin/luci/;stok=$S/api/xqsystem/flash_rom?custom=1&recovery=1"
# expected: {"code":0}
```

> `recovery=1` also clears the old configuration (recommended for a downgrade).
>
> The router then erases/writes NAND and reboots, about 1–3 minutes. **Do not cut power.**

### 4.5 Verify

```bash
curl -s http://192.168.31.1/cgi-bin/luci/api/xqsystem/init_info
# romversion should now be 2.25.124
```

> The dev firmware **does not run DHCP**, so set the computer to a static `192.168.31.2/24`.

---

## 5. Initialize the dev firmware (unlock the full API)

Right after flashing, it is `inited:0` and many APIs return 403. Initialize first:

### 5.1 Init login (same as above, get a stok)

```python
# same as 4.2, init=1, default password admin
```

### 5.2 Call set_router_normal

Compute `nonce / oldPwd / newPwd`:

- `KEY = a2ffa5c9be07488bbb04a3a47d3c5f6a`
- `IV  = 64175472480004614961023454661220`
- `nonce = "0_<MAC>_<unix>_<rand>"`
- `inner = SHA1(oldPassword + KEY).hex`
- `oldPwd = SHA1(nonce + inner).hex`
- `newPwd = Base64( AES-128-CBC(key=inner[0:32], iv=IV, plaintext=SHA1(newPassword+KEY).hex) )`

```python
import hashlib, time, random, subprocess, base64, urllib.parse, urllib.request

KEY='a2ffa5c9be07488bbb04a3a47d3c5f6a'
IV ='64175472480004614961023454661220'
STOK='<stok>'
MAC='<MAC of the computer adapter>'

nonce = "0_%s_%d_%d" % (MAC, int(time.time()), random.randint(0,9999))
inner = hashlib.sha1(('admin'+KEY).encode()).hexdigest()
oldPwd = hashlib.sha1((nonce+inner).encode()).hexdigest()
newPwd = base64.b64encode(subprocess.run(
    ['openssl','enc','-aes-128-cbc','-K',inner[:32],'-iv',IV,'-nosalt'],
    input=inner.encode(), capture_output=True).stdout).decode()

ssid = 'Xiaomi_R3G'
data = dict(name=ssid, locale='zh_cn', ssid=ssid, password='12345678',
            encryption='mixed-psk', nonce=nonce, newPwd=newPwd,
            oldPwd=oldPwd, txpwr=0)

url = 'http://192.168.31.1/cgi-bin/luci/;stok=%s/api/misystem/set_router_normal' % STOK
req = urllib.request.Request(url, data=urllib.parse.urlencode(data).encode(), method='POST')
print(urllib.request.urlopen(req, timeout=20).read().decode())
# expected: {"workmode":0,"ip":"192.168.31.1","code":0}
```

After this, `inited` becomes `1` in `init_info` and the full API is available.

---

## 6. Get root via command injection

### 6.1 The vulnerable point

In dev firmware `2.25.124`:

```
GET /cgi-bin/luci/;stok=<stok>/api/xqnetwork/set_wifi_ap
```

The `ssid` parameter is concatenated into a shell command (the actual command is `iwpriv wl0 set SiteSurvey="<ssid>"`, and it also runs once for `wl1`, so the command executes **twice**).

Harmless check: set `ssid` to `$(sleep 6)`; the response time goes from ~4.7s to ~16.8s:

```bash
S=<stok>
B="http://192.168.31.1/cgi-bin/luci/;stok=$S/api/xqnetwork/set_wifi_ap"
curl -s -o /dev/null -w '%{time_total}s\n' -G "$B" \
  --data-urlencode 'ssid=$(sleep 6)' \
  --data 'password=12345678&encryption=WPA2PSK'
```

> Note: stock stable `2.28.24` also exposes `set_wifi_ap`, but it is **already patched** — the same `$(sleep 6)` does not execute. You must do this on dev firmware `2.25.124`.

### 6.2 Start dropbear

```bash
P='$(nvram set ssh_en=1; nvram commit; /etc/init.d/dropbear start)'
curl -s -o /dev/null -G "$B" \
  --data-urlencode "ssid=$P" \
  --data 'password=12345678&encryption=WPA2PSK'
```

Port 22 should now be open:

```bash
nc -z 192.168.31.1 22 && echo open
```

### 6.3 Set the root password

`/root` is read-only squashfs, but `/etc` is a writable ubifs. Edit `/etc/shadow` directly:

```bash
HASH=$(openssl passwd -1 -salt r3g 'your-password')
P="\$(sed -i 's#^root:[^:]*:#root:$HASH:#' /etc/shadow; /etc/init.d/dropbear restart)"
curl -s -o /dev/null -G "$B" \
  --data-urlencode "ssid=$P" \
  --data 'password=12345678&encryption=WPA2PSK'
```

---

## 7. SSH login

The old dropbear only supports legacy algorithms; modern OpenSSH needs them enabled explicitly:

```bash
sshpass -p 'your-password' ssh -T \
  -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null \
  -o KexAlgorithms=+diffie-hellman-group14-sha1,diffie-hellman-group1-sha1 \
  -o HostKeyAlgorithms=+ssh-rsa,ssh-dss \
  -o PreferredAuthentications=password -o PubkeyAuthentication=no \
  root@192.168.31.1 'id'
# uid=0(root) gid=0(root)
```

> You can also skip `sshpass` and use:
> ```bash
> printf '#!/bin/sh\necho "your-password"\n' > /tmp/askpass.sh && chmod +x /tmp/askpass.sh
> SSH_ASKPASS=/tmp/askpass.sh SSH_ASKPASS_REQUIRE=force ssh -T ...
> ```
> `ssh -T` keeps stdout binary-safe, which is what the partition backup below relies on.

---

## 8. Back up the stock partitions (very important)

Dev firmware partition table (`cat /proc/mtd`):

| Partition | Size | Notes |
|---|---|---|
| `mtd0` ALL | 0x07F80000 | Whole NAND (~127MB) |
| `mtd1` Bootloader | 0x80000 | Stock u-boot |
| `mtd2` Config | 0x40000 | |
| `mtd3` Bdata | 0x40000 | MAC/SN etc. |
| `mtd4` Factory | 0x40000 | RF calibration |
| `mtd5/6/7` | 0x40000 | crash / crash_syslog / reserved0 |
| `mtd8..14` | | kernel/rootfs/overlay/ubi etc. |

Back up:

```bash
rsh(){ sshpass -p 'your-password' ssh -T -o StrictHostKeyChecking=no \
  -o UserKnownHostsFile=/dev/null \
  -o KexAlgorithms=+diffie-hellman-group14-sha1,diffie-hellman-group1-sha1 \
  -o HostKeyAlgorithms=+ssh-rsa,ssh-dss \
  -o PreferredAuthentications=password -o PubkeyAuthentication=no \
  root@192.168.31.1 "$@"; }

mkdir -p ./r3g/backup_new
rsh 'dd if=/dev/mtd1 2>/dev/null' > ./r3g/backup_new/Bootloader.bin
rsh 'dd if=/dev/mtd2 2>/dev/null' > ./r3g/backup_new/Config.bin
rsh 'dd if=/dev/mtd3 2>/dev/null' > ./r3g/backup_new/Bdata.bin
rsh 'dd if=/dev/mtd4 2>/dev/null' > ./r3g/backup_new/Factory.bin
rsh 'dd if=/dev/mtd0 2>/dev/null' > ./r3g/backup_new/ALL.bin
```

Expected sizes: Bootloader 524288, other small partitions 262144, ALL 133693440.

> Gotcha: on the dev firmware `wget --post-file` is unsupported and `nc` does not work either; the most reliable way is the binary stdout of `ssh -T`.

---

## 9. Get Breed

Breed is a generic bootloader. Official release page:

```
https://breed.hackpascal.net/breed-mt7621-xiaomi-r3g.bin
```

Some networks cannot reach it directly; use a trusted mirror. Make sure it is the **R3G NAND build**, not the R3 or SPI build.

Verify the file:

```bash
ls -l breed_r3g.bin          # 524288
md5 breed_r3g.bin            # 512KB partition image: 606810cdd896da9bd80d7cb288ac0124
dd if=breed_r3g.bin bs=1 count=64 2>/dev/null | strings | grep -i breed
# Breed MT7621 / Copyright (C) 2022 HackPascal
```

> If you downloaded the official `.bin`, use the MD5 from its release page (this repo's README records `e65d...`); the 512KB partition image has a different MD5 because it is 0xFF-padded.

Check that the file does not carry another device's MAC/config:

```python
import re
d = open('breed_r3g.bin','rb').read()
i = len(d)-1
while i >= 0 and d[i] == 0xFF:
    i -= 1
print('code area ~', i+1, 'bytes, rest 0xFF padding')
print('MAC count:', len(re.findall(rb'[0-9A-Fa-f]{2}(:[0-9A-Fa-f]{2}){5}', d)))
```

---

## 10. Write Breed

```bash
rsh 'cat > /tmp/breed.bin' < breed_r3g.bin
rsh 'md5sum /tmp/breed.bin'          # must match the local file
rsh 'mtd write /tmp/breed.bin Bootloader; echo exit=$?'
rsh 'dd if=/dev/mtd1 2>/dev/null | md5sum'   # read-back must match
```

> In the dev-firmware layout `Bootloader` is `mtd1` (0x0, 512KB).
> After writing, the stock u-boot is replaced and the system can no longer boot — only Breed remains. This is expected.

Reboot:

```bash
rsh 'sync; reboot'
```

---

## 11. Enter Breed

1. Power off the router.
2. **Hold reset**, then apply power.
3. Wait until the LED **starts blinking** (about 5–10s), then release reset.
4. Set the computer adapter to a static `192.168.1.2/24` (Breed does not run DHCP).
5. Open **`http://192.168.1.1`** in a browser or curl; the title should be **"Breed Web 恢复控制台"** (Breed Web Recovery Console).

Breed info from this run:

```
Breed r1416 [2022-07-24] (git-46ae2a1), ver 1.2
CPU: MediaTek MT7621A
DRAM: 256MB DDR3
Flash: ESMT NAND 128MB
Model: 小米路由器 3G
```

> After idling for a while, Breed tries to boot the firmware; if there is none, the web UI exits. To re-enter, hold reset and power on again.

---

## 12. Flash Padavan (Breed web API)

### 12.1 Download and verify

```bash
cd ./r3g
curl -L -o MI-R3G_3.4.3.9-099_24-06-1.trx \
  "https://opt.cn2qq.com/旧文件/padavan_24-06-1/MI-R3G_3.4.3.9-099.trx"
md5 MI-R3G_3.4.3.9-099_24-06-1.trx
# 01cd55fcc8c5cfcd718dd36941ea5295 (matches MD5.txt in the same directory)
```

Confirm the kernel version:

```python
import lzma, struct, re
d = open('MI-R3G_3.4.3.9-099_24-06-1.trx','rb').read()
ksize = struct.unpack('>I', d[12:16])[0]
k = lzma.decompress(d[64:64+ksize], format=lzma.FORMAT_ALONE)
print(re.search(rb'Linux version[^\x00]{0,120}', k).group(0).decode())
# Linux version 3.4.113 ... #2 SMP Fri May 31 06:39:22 CST 2024
```

### 12.2 Upload to Breed

First check the available layouts at `http://192.168.1.1/api/upgrade.json`; one of them is
`xiaomi_r3g_padavan` ("小米 R3G Padavan"), whose field name is `fw`.

Upload (multipart):

```bash
curl -F "submit=Upload" \
     -F "fw_type=generic" \
     -F "flash_layout=xiaomi_r3g_padavan" \
     -F "fw_file=@./r3g/MI-R3G_3.4.3.9-099_24-06-1.trx;type=application/octet-stream" \
     "http://192.168.1.1/upload.html"
```

The response is a confirmation page containing a `magic`, e.g.:

```html
<button onclick="location='/upgrading.html?magic=642544157'">更新</button>
```

Optionally verify the file info:

```bash
curl "http://192.168.1.1/api/upload.json?magic=<magic>"
# {"type":"generic","files":[{"name":"固件","size":"14.28MB",
#   "md5":"01cd55fcc8c5cfcd718dd36941ea5295","fsp":"小米 R3G Padavan"}]}
```

### 12.3 Trigger the write

```bash
curl "http://192.168.1.1/upgrading.html?magic=<magic>"
```

Poll the progress:

```bash
curl "http://192.168.1.1/api/upgrade_state.json?magic=<magic>"
# {"progress":100,"action":"done"}
```

### 12.4 Reboot

Breed's `/reboot.html` page also contains a `magic`:

```bash
# take the magic from /reboot.html, then:
curl -X POST -F "submit=Reboot" -F "magic=<reboot_magic>" \
  "http://192.168.1.1/rebooting.html"
```

> A request without `magic` only returns 302 and does not actually reboot.

---

## 13. Defaults after flashing

- LAN: **`192.168.123.1`** (default subnet of this Padavan build)
- Web: `http://192.168.123.1`, login `admin` / `admin`
- DHCP works; the computer gets `192.168.123.x`
- SSH is off by default; enable it under "System Administration → Services"

> This default subnet differs from the common `192.168.31.1`; connect according to the actual subnet.

---

## 14. Gotchas and notes

1. **The stock stable firmware has no injection**: `2.28.24`'s `set_wifi_ap` does not execute `$()`; you must flash dev firmware `2.25.124` first.
2. **`/locale` and `set_config_iotdev` do not exist**: this firmware lacks them; do not copy PoCs for other models.
3. **The dev firmware does not run DHCP**: set a static IP after flashing, otherwise the computer stays on `169.254.x`.
4. **Flashing dev firmware via the web API takes two steps**: `upload_rom` only uploads; `flash_rom?custom=1` actually writes NAND.
5. **Breed needs `magic` for both upload and reboot**: after `/upload.html`, use the returned `magic` to open `/upgrading.html?magic=...`; same for reboot.
6. **Breed exits the web UI when idle**: with no firmware it tries to boot and the UI disappears; hold reset and power on again.
7. **`/root` is read-only**: putting a key in `/root/.ssh` fails; either change the home in `/etc/passwd` or set a password by editing `/etc/shadow`.
8. **Legacy dropbear algorithms**: SSH needs `KexAlgorithms=+diffie-hellman-group14-sha1` and `HostKeyAlgorithms=+ssh-rsa,ssh-dss`.
9. **Back up first**: at least `Bootloader`, `Factory`, `Bdata`, `Config`; back up `ALL` if you have space.
10. **Stable power**: never cut power while NAND is being erased/written.

---

## 15. File list (example, `./r3g/`)

```
miwifi_r3g_dev_2.25.124.bin              dev firmware (MD5 c1501c...)
breed_r3g.bin                            Breed 512KB (MD5 606810...)
MI-R3G_3.4.3.9-099_24-06-1.trx           Padavan (MD5 01cd55...)
backup_new/
  ALL.bin                                whole NAND (133,693,440 bytes)
  Bootloader.bin                         stock u-boot (524288)
  Config.bin                             262144
  Bdata.bin                              262144
  Factory.bin                            262144
```

---

## Appendix A: Quick reference

```
Login / crypto
  KEY = a2ffa5c9be07488bbb04a3a47d3c5f6a   # firmware constant (public)
  IV  = 64175472480004614961023454661220   # firmware constant (public)
  nonce = "0_<MAC>_<unix>_<0..9999>"
  oldPwd = SHA1(nonce + SHA1(password + KEY).hex).hex
  newPwd = Base64(AES-128-CBC(SHA1(password+KEY).hex[0:32], IV, SHA1(newpassword+KEY).hex))

Dev firmware endpoints
  GET  /cgi-bin/luci/api/xqsystem/login?...&init=1
  POST /api/misystem/set_router_normal
  GET  /api/xqnetwork/set_wifi_ap?ssid=...        # injection point
  GET  /api/xqsystem/upload_rom                   # prefix /uploadfile
  GET  /api/xqsystem/flash_rom?custom=1&recovery=1

Breed endpoints
  POST /upload.html        fields: submit=Upload, fw_type=generic,
                                 flash_layout=xiaomi_r3g_padavan, fw_file=@...
  GET  /upgrading.html?magic=<magic>
  GET  /api/upgrade_state.json?magic=<magic>
  POST /rebooting.html     fields: submit=Reboot, magic=<magic>

Partitions
  dev firmware: Bootloader=mtd1 (0x0, 512KB)
  Padavan:      Bootloader=mtd0 (0x0, 512KB)
```

## Appendix B: Restore stock firmware

To restore the stock firmware later:

- In Breed, choose **"Firmware Update → Programmer Firmware"** and upload the backed-up `ALL.bin` (or the matching full programmer image);
- Or use the stock USB recovery method to flash an official ROM.

> Before restoring, make sure the backup is complete and the model matches.

---

## Risk notice

This document is only for **your own device**. Flashing and writing the bootloader carry a risk of bricking; behavior may differ across hardware revisions and firmware versions. Back up first and proceed at your own risk.
