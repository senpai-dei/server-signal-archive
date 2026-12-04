---
id: 224501
title: "Datascale | Seoul, South Korea | AMD EPYC KVM from $4/mo | 2 vCPU / 2 GB / 1 TB for $6/mo | BYO-ASN"
date: "2026-12-04T11:06:49+00:00"
author: "Unknown"
link: "https://lowendtalk.com/discussion/224501/datascale-seoul-south-korea-amd-epyc-kvm-from-4-mo-2-vcpu-2-gb-1-tb-for-6-mo-byo-asn"
---
# Datascale | Seoul, South Korea | AMD EPYC KVM from $4/mo | 2 vCPU / 2 GB / 1 TB for $6/mo | BYO-ASN
**Link:** [Original Thread](https://lowendtalk.com/discussion/224501/datascale-seoul-south-korea-amd-epyc-kvm-from-4-mo-2-vcpu-2-gb-1-tb-for-6-mo-byo-asn)

Hi LET,

We’re Datascale, and we’ve just opened up our Seoul VPS plans to customers outside South Korea. You can now sign up and pay in USD.

**Plans** — KVM, AMD EPYC, monthly billing, recurring price, VAT included

**Nano — $4/mo**  
1 vCPU · 1 GB RAM · 25 GB SSD · 500 GB traffic · 3 Gbps shared uplink · 1 IPv4  
Order: <https://console.datascale.kr/signup>

**Micro — $6/mo**  
2 vCPU · 2 GB RAM · 40 GB SSD · 1 TB traffic · 3 Gbps shared uplink · 1 IPv4  
Order: <https://console.datascale.kr/signup>

Pick your country at sign-up and the console shows USD prices. The public site lists the KRW prices for Korean accounts.

**Good to know**

* Past the traffic allowance you choose: pay $0.01/GiB, or switch overage off and get throttled to 300 kbps until renewal.
* IPv4 only for now. No IPv6 yet.
* Ubuntu, Debian, Rocky, AlmaLinux, CentOS Stream, Fedora, openSUSE, Alpine and Arch, all via cloud-init.
* DDoS protection included.
* BGP: bring your own ASN and prefixes and announce them from the VPS. $75 one-time setup per ASN, no monthly or per-prefix fee. Docs: <https://datascale.kr/docs/bgp-zone>
* API and MCP server for automation: <https://datascale.kr/docs/api>
* No phone or ID verification for accounts outside Korea.

**Network**

* Looking glass (ping / traceroute / mtr): <https://datascale.kr/looking-glass>
* Test IPv4: 165.140.21.9

**YABS (Micro, $6/mo)**

```
YABS v2026-10-31 | Ubuntu 24.04.5 LTS | KVM

fio Disk Speed Tests (Mixed R/W 50/50):
---------------------------------
Block Size | 4k            (IOPS) | 64k           (IOPS)
Read       | 24.63 MB/s    (6.0k) | 92.44 MB/s    (1.4k)
Write      | 24.65 MB/s    (6.0k) | 92.93 MB/s    (1.4k)
Total      | 49.28 MB/s   (12.0k) | 185.38 MB/s   (2.8k)

Block Size | 512k          (IOPS) | 1m            (IOPS)
Read       | 81.06 MB/s     (154) | 79.58 MB/s      (75)
Write      | 85.36 MB/s     (162) | 84.88 MB/s      (80)
Total      | 166.43 MB/s    (316) | 164.46 MB/s    (155)

iperf3 Network Speed Tests (IPv4):
---------------------------------
Provider   | Location         | Send            | Receive         | Ping
Clouvider  | London           | 336 Mbits/sec   | 711 Mbits/sec   | 235 ms
Eranium    | Amsterdam        | 577 Mbits/sec   | 891 Mbits/sec   | 236 ms
Uztelecom  | Tashkent         | 508 Mbits/sec   | 506 Mbits/sec   | 273 ms
Leaseweb   | Singapore        | 666 Mbits/sec   | 1.61 Gbits/sec  | 82.9 ms
Clouvider  | Los Angeles      | 22.8 Mbits/sec  | 1.23 Gbits/sec  | 132 ms
Leaseweb   | New York         | 565 Mbits/sec   | 1.18 Gbits/sec  | 178 ms
Edgoo      | Sao Paulo        | busy            | busy            | 285 ms

Geekbench 6:
---------------------------------
Single Core | 1176
Multi Core  | 2119
```

**Payment**

* International credit/debit cards, charged in USD.

ToS: <https://datascale.kr/terms> · AUP: <https://datascale.kr/aup> · SLA: <https://datascale.kr/sla>

**About Datascale**

We started out in Seoul in 2018 as 0Stones, a sole proprietorship. We became Tefexia Co., Ltd. as we expanded our B2B business internationally. We later acquired a local telecom company and set up private interconnects with several Korean network operators over a route between KINX Gasan and KINX Dogok.

In August 2026, Tefexia founded Deluna Labs Inc., a subsidiary focused on consumer cloud and AI services. Deluna Labs launched Datascale that October.

Questions welcome in the thread
