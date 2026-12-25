---
id: 225432
title: "Epiture | Korea KVM $20/Yr (First 10 $12) | Downstream BGP VPS $4.40/Mo | $300 Giveaway | AS401450"
date: "2026-12-25T08:20:12+00:00"
author: "Unknown"
link: "https://lowendtalk.com/discussion/225432/epiture-korea-kvm-20-yr-first-10-12-downstream-bgp-vps-4-40-mo-300-giveaway-as401450"
---
# Epiture | Korea KVM $20/Yr (First 10 $12) | Downstream BGP VPS $4.40/Mo | $300 Giveaway | AS401450
**Link:** [Original Thread](https://lowendtalk.com/discussion/225432/epiture-korea-kvm-20-yr-first-10-12-downstream-bgp-vps-4-40-mo-300-giveaway-as401450)

![Epiture Christmas offer](https://i.ibb.co/XrsBBvNS/let-christmas-banner-web.jpg)

Hello LowEndTalk! 🇰🇷

**Epiture is back for Christmas with a yearly Korea VPS deal, and a BGP VPS where your downstream customers are welcome too.**

Korea has always been a tough location for budget VPS. Transit here costs several times more than in the US or EU, so most "Korea" VPS either cost a fortune or quietly route your traffic through Japan or Hong Kong. We run our own network, **AS401450**, out of **KINX Dogok** and **NetRealty Gasan** in Seoul, and we keep Korean traffic in Korea.

This is a **limited-time offer**. Both codes work until **December 31, 2026**.

---

![Epiture Christmas prices](https://i.ibb.co/ZpZG4tL1/let-christmas-prices-web.jpg)

🔥 DEAL A: 1 GB KVM VPS, $20 per YEAR
------------------------------------

* 1x vCPU Core (Intel Xeon Platinum 8268)
* 1 GB RAM
* 16 GB NVMe Storage
* 128 GB Monthly Transfer
* 1 Gbps Network Port
* 1 Dedicated IPv4 Address
* Full Root Access + Serial Console
* KVM Virtualization
* Location: South Korea

**$20/Year, and it renews at $20/Year for as long as you keep it.**

⚡ **FIRST 10 ORDERS: $12/Year.** The first 10 orders with the code get the same plan at $12/Year, renewing at $12/Year. From the 11th order the same code gives $20/Year.

**Code: `2026CHRISTMAS-LET-A`**

Available until **December 31, 2026**. One per customer.

---

🌐 DEAL B: 1 GB BGP VPS with DOWNSTREAM BGP, $4.40 per MONTH
-----------------------------------------------------------

Got your own ASN? Want to bring your customers' ASNs along too? This one is for you.

* Everything in Deal A (1 vCPU / 1 GB RAM / 16 GB NVMe / 128 GB Transfer / 1 Gbps / 1 IPv4)
* **IPv4 BGP session with AS401450**
* **Downstream BGP allowed**: announce your own prefixes AND your customers' ASNs
* No prefix limit
* **No BGP setup fee**
* Location: South Korea

**$4.40/Month, or $47.52/Year (10% off)**

**Code: `2026CHRISTMAS-LET-B`**

This BGP offer is only sold during this promotion, until **December 31, 2026**. One per customer.

**Good to know before you order:** the BGP session itself is set up **within 3 business days** (KST). Prefix updates are slower: our upstreams update their filters by hand, so every prefix update, new or changed, takes **about one week** to go live. Please have a valid RPKI ROA or IRR route object ready for every prefix.

---

🎁 $300 CHRISTMAS GIVEAWAY
-------------------------

Three members each win **$100 of Epiture account credit**.

* **How to enter:** comment anything in this thread. Each member gets one entry for the entire giveaway.
* **No purchase, top-up or card payment is required.**
* **Draw:** on **December 31, 2026 (KST)** we draw three winners at random and announce them in this thread.
* **Prize:** each winner gets $100 in Epiture account credit, added to their account at portal.epiture.net. The credit does not expire and has no cash value.
* Alternate accounts and Epiture staff are not eligible.

Giveaway approved by [@jbiloh](https://lowendtalk.com/profile/jbiloh).

---

🛒 How to order
--------------

1. Sign up at <https://portal.epiture.net>
2. Open <https://portal.epiture.net/promo>
3. Enter the code for your deal and claim it. The page shows your price before you pay.
4. Pay, and your VPS is created right away.

---

📡 Network
---------

* **AS401450**, our own network
* Seoul PoPs: **KINX Dogok** and **NetRealty Gasan**
* Local Korean routes, with no detour through Japan or Hong Kong
* DDoS mitigation up to 2.1 Tbps, including partner scrubbing
* Looking Glass (ping / traceroute from our routers): **<https://lg.epiture.net>**

📊 YABS (1 vCPU / 1 GB)
----------------------

```
# ## ## ## ## ## ## ## ## ## ## ## ## ## ## ## ## ## #
#              Yet-Another-Bench-Script              #
#                     v2026-10-31                    #
# https://github.com/masonr/yet-another-bench-script #
# ## ## ## ## ## ## ## ## ## ## ## ## ## ## ## ## ## #

Sat Dec 19 02:45:15 UTC 2026

Basic System Information:
---------------------------------
Uptime     : 0 days, 0 hours, 9 minutes
Processor  : QEMU Virtual CPU version 2.5+
CPU cores  : 1 @ 2893.200 MHz
AES-NI     : ✔ Enabled
VM-x/AMD-V : ❌ Disabled
RAM        : 967.3 MiB
Swap       : 0.0 KiB
Disk       : 31.4 GiB
Distro     : Debian GNU/Linux 13 (trixie)
Kernel     : 6.12.85+deb13-amd64
VM Type    : KVM
IPv4/IPv6  : ✔ Online / ❌ Offline

IPv4 Network Information:
---------------------------------
ISP        : Pluxcon Network USA LLC
ASN        : AS401450 Pluxcon Network USA LLC
Host       : Pluxcon Co. Ltd
Location   : Yongsan-dong, Seoul (11)
Country    : South Korea

fio Disk Speed Tests (Mixed R/W 50/50) (Partition /dev/sda1):
---------------------------------
Block Size | 4k            (IOPS) | 64k           (IOPS)
  ------   | ---            ----  | ----           ---- 
Read       | 12.32 MB/s    (3.0k) | 104.81 MB/s   (1.5k)
Write      | 12.32 MB/s    (3.0k) | 105.36 MB/s   (1.6k)
Total      | 24.65 MB/s    (6.0k) | 210.18 MB/s   (3.2k)
           |                      |                     
Block Size | 512k          (IOPS) | 1m            (IOPS)
  ------   | ---            ----  | ----           ---- 
Read       | 100.07 MB/s    (190) | 98.80 MB/s      (94)
Write      | 105.38 MB/s    (201) | 105.38 MB/s    (100)
Total      | 205.46 MB/s    (391) | 204.18 MB/s    (194)

iperf3 Network Speed Tests (IPv4):
---------------------------------
Provider        | Location (Link)           | Send Speed      | Recv Speed      | Ping           
-----           | -----                     | ----            | ----            | ----           
Clouvider       | London, UK (10G)          | busy            | 624 Mbits/sec   | 235 ms         
Eranium         | Amsterdam, NL (100G)      | busy            | 823 Mbits/sec   | 238 ms         
Uztelecom       | Tashkent, UZ (10G)        | 37.5 Mbits/sec  | 632 Mbits/sec   | 267 ms         
Leaseweb        | Singapore, SG (10G)       | 204 Mbits/sec   | 918 Mbits/sec   | 79.2 ms        
Clouvider       | Los Angeles, CA, US (10G) | 27.8 Mbits/sec  | 913 Mbits/sec   | 128 ms         
Leaseweb        | NYC, NY, US (10G)         | 228 Mbits/sec   | 747 Mbits/sec   | --             
Edgoo           | Sao Paulo, BR (1G)        | busy            | busy            | 282 ms
```

This run was on a test VPS with a 32 GB volume. The deal plans come with 16 GB. The guest reports a generic QEMU CPU model. The host CPU is an **Intel Xeon Platinum 8268** (2.9 GHz).

Every volume includes 3,000 provisioned IOPS, which is what the 4k test shows. Geekbench is left out because it does not run in 1 GB of RAM without swap.

📦 Transfer
----------

128 GB/month is included on both deals. Anything above that is billed at **$0.012/GiB**, about a cent per gigabyte, the same rate as our regular VPS.

💳 Payment
---------

Credit/debit card via **Stripe**. All prices exclude VAT; EU customers pay VAT on top.

📜 Terms
-------

* Terms of Service: <https://epiture.net/legal/terms>
* Acceptable Use Policy: <https://epiture.net/legal/aup>
* **Refunds:** fees are non-refundable except where the law requires it (Terms 5.4). Please check the Looking Glass before you order.
* **Fair use:** do not run processes that monopolize CPU, memory or disk I/O, and no mining without our approval (AUP 2.5).

⚡ Quick answers
---------------

* **Datacenter:** NetRealty Gasan, Seoul, cross-connected to KINX Dogok.
* **CPU:** Intel Xeon Platinum 8268.
* **Network:** our own ASN and our own routers, not a reseller.
* **IPv6:** not available. IPv4 only.
* **rDNS:** not available.
* **OS images:** Ubuntu, Debian, Rocky Linux, AlmaLinux, Arch Linux, Windows Server 2022 and 2025.
* **Access:** root over SSH, interactive serial console, REST API, firewall on by default.
* **PayPal:** not yet, cards only.

🧰 What else we do
-----------------

VPS is the small end of what we run. On the same network we also sell IP transit and colocation in Seoul. Korea Telecom, SK Broadband and LG U+ lines are available as DIA. Ask in the thread or see <https://epiture.net>

---

❓ FAQ
-----

**Does the price go up at renewal?**  
No. Deal A renews at the price you paid ($20 or $12). Deal B renews at $4.40/Month or $47.52/Year.

**How do I know if I got one of the first 10?**  
The promo page shows $12 while the first 10 are available. After that the same code shows $20.

**Do I need my own ASN for Deal B?**  
Yes. Deal B is for people who announce their own space. If you just want a Korea VPS, Deal A is the one.

**How long does BGP setup take?**  
The session is up within 3 business days (KST). Every prefix update, new or changed, takes about one week, because our upstream filters are updated by hand.

**Can I upgrade later?**  
Yes, you can move to a larger plan on our regular pricing at any time.

---

Questions? Drop them right here in the thread and we'll answer. We're in Korea (UTC+9), so if you post during US night, we're probably already awake! 😄

Merry Christmas, LET!  
**Team Epiture**  
<https://epiture.net>
