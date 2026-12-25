---
id: 225393
title: "Gatewaysentry DDoS Mitigation via XDP & GCORE!"
date: "2026-12-22T21:55:16+00:00"
author: "Unknown"
link: "https://lowendtalk.com/discussion/225393/gatewaysentry-ddos-mitigation-via-xdp-gcore"
---
# Gatewaysentry DDoS Mitigation via XDP & GCORE!
**Link:** [Original Thread](https://lowendtalk.com/discussion/225393/gatewaysentry-ddos-mitigation-via-xdp-gcore)

Hey LET,

Our DDoS mitigation just got a big upgrade: we've added **Gcore as a 200+ Tbps volumetric buffer** on our Apex tier. Floods get absorbed upstream, and whatever's left gets filtered packet by packet in XDP.

### What you get

* **2.1 Tbps stateful mitigation** with Gcore Volumetric (Null routed after 2.1Tbps (Basic CORE Network only, Null routes do not apply to Apex))
* **200+ Tbps volumetric buffer** with Gcore Volumetric (Apex)
* **Tunnels up to 100 Gbps:** GRE, FOU, IPT, and IPT + Proxy Protocol
* **All attack vectors covered** by our XDP mitigation
* **Port-based rules**, for example, allowing or blocking devices by TCP OS fingerprint
* **Adaptive learning that's actually adaptive:** protocol-aware and reads packet payloads, not just traffic rates

---

### Pricing: pay as you go

You pay for the traffic you use and the IPs you protect.

#### Core: up to 2.1 Tbps

Our standard XDP model.

* **$3.50**/TB + **$4.39**/IP

#### Apex: up to 200+ Tbps via Gcore Volumetric

Our enterprise XDP model, with Gcore's volumetric layer in front.

* **$10**/TB + **$4.39**/IP
* BYOIP / BYOASN available on Apex: **contact us for pricing**

Bulk bandwidth pricing/Enterprise pricing starts at a minimum of 1Gbps Unmetered.

Trials are applicable ONLY to verifiable businesses.

Once you have used us, you can truly see the difference in quality and care this product has!
---------------------------------------------------------------------------------------------

### Get started

* **Sign up:** [control.gatewaysentry.com](https://control.gatewaysentry.com/)
* **BYOIP / BYOASN pricing:** open a ticket once you're signed up
* **Questions?** Ask right here in the thread.
