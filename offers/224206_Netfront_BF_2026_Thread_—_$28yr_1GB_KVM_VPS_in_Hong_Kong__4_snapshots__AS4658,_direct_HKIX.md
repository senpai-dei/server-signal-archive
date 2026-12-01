---
id: 224206
title: "Netfront BF 2026 Thread — $28/yr 1GB KVM VPS in Hong Kong | 4 snapshots | AS4658, direct HKIX"
date: "2026-12-01T07:26:37+00:00"
author: "Unknown"
link: "https://lowendtalk.com/discussion/224206/netfront-bf-2026-thread-28-yr-1gb-kvm-vps-in-hong-kong-4-snapshots-as4658-direct-hkix"
---
# Netfront BF 2026 Thread — $28/yr 1GB KVM VPS in Hong Kong | 4 snapshots | AS4658, direct HKIX
**Link:** [Original Thread](https://lowendtalk.com/discussion/224206/netfront-bf-2026-thread-28-yr-1gb-kvm-vps-in-hong-kong-4-snapshots-as4658-direct-hkix)

Hi LET! NetFront has been in Hong Kong since 1995. We own the hardware, the IPs and the AS number (AS4658), and we run our own data centres in Hong Kong. We're not a summer host.

**⚡ Flash sale: $28/yr, same price every renewal** (until 1 Dec 00:00 EST)

* 1 core, 1GB RAM, 20GB SSD, KVM
* 1TB at 300Mbps (both ways), then 10Mbps unmetered; back to 300Mbps on the 1st of each month
* 4 snapshots, roll back any time
* 1 IPv4 + 1 IPv6, all ports open
* CPU contention under 1% (top "st" under 1.0, 99.9% of the time)
* Code: LET2026BFFLASH
* Order: <https://hosting.netfront.net/cart.php?a=add&pid=78&billingcycle=annually&currency=3&promocode=LET2026BFFLASH>

**🔥 All-day deal: 40% off everything, every renewal** (until 13 Dec 00:00 EST)

* Code: LET2026BF40OFF
* Shop: <https://hosting.netfront.net/store/cloud-services-zone-c?currency=3&promocode=LET2026BF40OFF>

**🎁 LET perks**

* Bitcoin lucky draw: buy with either code and post your order number in this thread. 25 winners get 2x their first payment as credit, so 2 more free years on an annual plan. The draw is on 15 Dec at 21:00 EST.
* Free BGP (v4/v6) with any purchase using these codes. Open a ticket to set it up.

**Network**

* Every VPS connects directly to HKIX, with direct peering to Google and Meta
* Unlimited VPN to about 20 destinations worldwide (details in your welcome email)
* Not China-optimized
* Looking glass: <https://lookingglass.netfront.net>

**YABS:** 4k mixed reads and writes at 368 MB/s (90k IOPS), 1m at 15 GB/s. Geekbench: <https://browser.geekbench.com/v4/cpu/19924866>

```
root@ubuntu26-test:~# bash yabs.sh -4
# ## ## ## ## ## ## ## ## ## ## ## ## ## ## ## ## ## #
Yet-Another-Bench-Script
v2026-10-31
https://github.com/masonr/yet-another-bench-script
# ## ## ## ## ## ## ## ## ## ## ## ## ## ## ## ## ## #

Tue Nov 24 07:29:28 UTC 2026

Basic System Information:
---------------------------------
Uptime     : 0 days, 0 hours, 52 minutes
Processor  : Intel Core Processor (Broadwell, no TSX, IBRS)
CPU cores  : 1 @ 2394.454 MHz
AES-NI     : ✔ Enabled
VM-x/AMD-V : ❌ Disabled
RAM        : 956.3 MiB
Swap       : 0.0 KiB
Disk       : 19.3 GiB
Distro     : Ubuntu 26.04.1 LTS
Kernel     : 7.0.0-44-generic
VM Type    : KVM
IPv4/IPv6  : ✔ Online / ✔ Online

IPv6 Network Information:
---------------------------------
ISP        : 2012 Limited
ASN        : AS4658 2012 Limited / Netfront
Host       : 2012 Limited
Location   : Sheung Wan, Central and Western (HCW)
Country    : Hong Kong

fio Disk Speed Tests (Mixed R/W 50/50) (Partition /dev/sda1):
---------------------------------
Block Size | 4k            (IOPS) | 64k           (IOPS)
  ------   | ---            ----  | ----           ----
Read       | 183.99 MB/s  (44.9k) | 2.21 GB/s    (33.7k)
Write      | 184.48 MB/s  (45.0k) | 2.22 GB/s    (33.9k)
Total      | 368.47 MB/s  (89.9k) | 4.44 GB/s    (67.7k)
           |                      |
Block Size | 512k          (IOPS) | 1m            (IOPS)
  ------   | ---            ----  | ----           ----
Read       | 6.33 GB/s    (12.0k) | 7.36 GB/s     (7.0k)
Write      | 6.67 GB/s    (12.7k) | 7.86 GB/s     (7.4k)
Total      | 13.01 GB/s   (24.8k) | 15.23 GB/s   (14.5k)

iperf3 Network Speed Tests (IPv4):
---------------------------------
Provider        | Location (Link)           | Send Speed      | Recv Speed      | Ping
-----           | -----                     | ----            | ----            | ----
Clouvider       | London, UK (10G)          | 224 Mbits/sec   | 273 Mbits/sec   | 185 ms
Eranium         | Amsterdam, NL (100G)      | 218 Mbits/sec   | 264 Mbits/sec   | 184 ms
Uztelecom       | Tashkent, UZ (10G)        | busy            | busy            | 212 ms
Leaseweb        | Singapore, SG (10G)       | 278 Mbits/sec   | 148 Mbits/sec   | 37.8 ms
Clouvider       | Los Angeles, CA, US (10G) | 214 Mbits/sec   | 84.9 Mbits/sec  | 191 ms
Leaseweb        | NYC, NY, US (10G)         | 189 Mbits/sec   | 234 Mbits/sec   | 206 ms
Edgoo           | Sao Paulo, BR (1G)        | busy            | busy            | 303 ms

iperf3 Network Speed Tests (IPv6):
---------------------------------
Provider        | Location (Link)           | Send Speed      | Recv Speed      | Ping
-----           | -----                     | ----            | ----            | ----
Clouvider       | London, UK (10G)          | 278 Mbits/sec   | 268 Mbits/sec   | 183 ms
Eranium         | Amsterdam, NL (100G)      | 222 Mbits/sec   | 258 Mbits/sec   | 183 ms
Uztelecom       | Tashkent, UZ (10G)        | busy            | 255 Mbits/sec   | 235 ms
Leaseweb        | Singapore, SG (10G)       | 291 Mbits/sec   | 294 Mbits/sec   | 32.1 ms
Clouvider       | Los Angeles, CA, US (10G) | 190 Mbits/sec   | 275 Mbits/sec   | 148 ms
Leaseweb        | NYC, NY, US (10G)         | 167 Mbits/sec   | 233 Mbits/sec   | 204 ms
Edgoo           | Sao Paulo, BR (1G)        | busy            | busy            | 297 ms

Geekbench 4 Benchmark Test:
---------------------------------
Test            | Value
                |
Single Core     |
Multi Core      |
Full Test       | https://browser.geekbench.com/v4/cpu/19924866

YABS completed in 9 min 23 sec
```

Questions? Ask here and we'll answer fast.
