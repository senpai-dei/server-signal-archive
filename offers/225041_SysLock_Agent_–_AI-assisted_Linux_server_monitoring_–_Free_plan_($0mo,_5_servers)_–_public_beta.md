---
id: 225041
title: "SysLock Agent – AI-assisted Linux server monitoring – Free plan ($0/mo, 5 servers) – public beta"
date: "2026-12-16T22:00:50+00:00"
author: "Unknown"
link: "https://lowendtalk.com/discussion/225041/syslock-agent-ai-assisted-linux-server-monitoring-free-plan-0-mo-5-servers-public-beta"
---
# SysLock Agent – AI-assisted Linux server monitoring – Free plan ($0/mo, 5 servers) – public beta
**Link:** [Original Thread](https://lowendtalk.com/discussion/225041/syslock-agent-ai-assisted-linux-server-monitoring-free-plan-0-mo-5-servers-public-beta)

Hi LET,

I'm Levente, co-managing director of SystemLock Kft., a small Hungarian hosting  
company. We built SysLock Agent to look after our own servers, and we'd like more  
people to test it. We run it on 100+ of our own servers, and now we're opening a  
free public beta.

**Please read before signing up**

* This is a beta. Bugs are expected. There has been no independent security review  
  yet. We plan it as the final step before the end of the beta, which we're aiming  
  for between March and August 2027, depending on the feedback we get. Until then  
  we don't recommend it for production servers.
* The agent runs as root. Its connection is outbound only (port 443). Agent  
  updates are signed.
* AI processing is mandatory and external. Event details, masked log excerpts and  
  the output of read-only diagnostics are sent to OpenAI through our proxy, with  
  storage disabled. Secrets are masked on the server before anything is sent. If  
  you can't send log excerpts to an AI provider at all, this tool isn't for you.
* When changes happen:  
  · Installed without --proactive (the console's install command includes it;  
  remove it for read-only mode), the agent makes no changes at all.  
  · 0–5% autonomy: monitoring and alerts only.  
  · 6–50% (default 50%): rule-based actions only: blocking brute-force IPs,  
  starting a stopped service, cleaning up disk space. No AI-driven actions.  
  · 51–90%: the AI may act on its own within strict limits; destructive commands  
  are blocked.  
  · 91–100%: WARNING: this level permits destructive operations without asking  
  you, including recursive deletion, writing to disks and dropping databases,  
  as well as removing packages, changing firewall rules, and changing users,  
  passwords or keys. Only use it on servers with working, tested backups.  
  · Never automatic at any level: reboots, stopping or restarting a running  
  database server, stopping the agent.  
  · AI chat: read-only commands run directly; anything that changes the system  
  shows the exact command and waits for your approval.
* You can cap all of this on the server itself in /etc/syslock/agent-policy, which  
  our backend can't override.

**Sign up free (no card needed): <https://login.syslockagent.com/#register>  
Live demo, no signup: <https://syslockagent.com/demo/>**

**What it does**  
One agent per server, installed with one command (Debian/Ubuntu and RHEL family,  
amd64/arm64). It monitors Apache, NGINX, PHP-FPM, MySQL/MariaDB, PostgreSQL,  
MongoDB, Redis, Docker and Proxmox VE/Ceph/PBS, plus CVEs, updates and hardware.  
When something goes wrong, the AI analyses it and tells you what happened. You can  
also fix problems through the AI chat, from the web console or the Android app,  
without opening SSH.

**Pricing**

* Free plan: $0/month. 5 servers, 3 users, 10,000 AI credits a month (reset on the  
  1st, no rollover). No feature is locked behind payment.  
  Sign up: <https://login.syslockagent.com/#register>
* Optional AI credit packs, one-off payment, not recurring, no subscription:  
  · 10,000 credits: 990 HUF (≈ $2.89, estimate)  
  · 20,000 credits: 1,980 HUF (≈ $5.79, estimate)  
  · 100,000 credits: 9,900 HUF (≈ $28.95, estimate)  
  The USD amounts are estimates based on today's official Hungarian central bank  
  (MNB) exchange rate. If you pay in USD, the exact price is calculated at checkout  
  from that day's rate. Prices are net. 27% Hungarian VAT is added for buyers in  
  Hungary and for EU consumers; EU businesses with a valid VAT ID and buyers outside  
  the EU pay no VAT. Packs are bought in the console after signup (Stripe, payable  
  in HUF, EUR or USD), so there's no separate order link per pack.

**Community-driven**  
We'd like this to be partly community development. Tell us what's missing, what's  
wrong, and what you'd do differently. The roadmap will follow your feedback, and  
we'd rather test thoroughly and fix things properly than rush them.

**Sign up free: <https://login.syslockagent.com/#register>  
Questions are welcome here in the thread.**

Agent source (source-available, FSL-1.1-ALv2, each release becomes Apache 2.0  
after two years): <https://github.com/SystemLock-Kft/syslock-agent>  
Terms: <https://syslockagent.com/en/terms.html>  
Privacy: <https://syslockagent.com/en/privacy.html>
