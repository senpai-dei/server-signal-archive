---
id: 224480
title: "Spaceyard by CloudBlast - Disposable Linux & Windows AI Sandboxes for AI Agents + Giveaway"
date: "2026-12-04T17:27:30+00:00"
author: "Unknown"
link: "https://lowendtalk.com/discussion/224480/spaceyard-by-cloudblast-disposable-linux-windows-ai-sandboxes-for-ai-agents-giveaway"
---
# Spaceyard by CloudBlast - Disposable Linux & Windows AI Sandboxes for AI Agents + Giveaway
**Link:** [Original Thread](https://lowendtalk.com/discussion/224480/spaceyard-by-cloudblast-disposable-linux-windows-ai-sandboxes-for-ai-agents-giveaway)

![](https://i.imgur.com/dlv5vRP.png)

Hey LET,

We just launched Spaceyard (<https://spaceyard.dev)>. It's a new product built on top of CloudBlast's servers, using the same account and credit balance you already have with us.

If you haven't heard of "AI sandboxes" before, here's the actual problem it solves.

More people are now using AI agents (Claude Code, Codex, browser agents, custom scripts) to do real tasks: opening browsers, testing apps, scraping, running untrusted code, or using Windows software. Right now if you want an agent to use a computer, you either:

1. Run it on your own PC. It takes over your mouse and keyboard, you can only run one thing at a time, and one bad command can mess up your machine.
2. Spin up a regular VPS. You wait a minute for it to install, set up a desktop and browser yourself, wire up VNC/RDP, and keep paying for it when you forget to destroy it.

Spaceyard is basically disposable cloud computers made for agents (and automation). With one API call or CLI command, it hands you a full Ubuntu 24.04 or Windows Server 2025 desktop VM that's already booted and ready to use in under a second.

Your agent can run shell/PowerShell commands, copy files, take screenshots, click, type and open apps on its own screen, while you watch live in the browser if you want. When it finishes (or goes idle for 15 minutes), the VM stops itself so CPU/RAM billing stops too. If you need a specific setup (Chrome logged in, your dev tools, a Windows app), you configure it once, save a snapshot, and spin up clones of it whenever you need.

![](https://i.imgur.com/iR0PY8f.png)

Why we built it as a hosting provider: the few Silicon Valley startups doing this charge SaaS prices ($20 to $150/mo plans, and most don't even offer Windows). Since we already own AMD EPYC servers in 4 regions, we just bill per minute for what you actually use, with no monthly plan or minimum.

Pricing (billed per minute, EUR with USD equivalent at €1 ≈ $1.10):

Ubuntu 24.04 Desktop (2 vCPU EPYC, 4 GB RAM, 16 GB NVMe, KVM)  
Running: €0.0377/hr (~$0.041/hr) | Stopped (disk only): €0.0017/hr (~$0.0019/hr)  
160 hrs/mo (8h/day, 20 working days): €6.03 (~$6.61)

Windows Server 2025 Desktop (2 vCPU EPYC, 4 GB RAM, 40 GB NVMe, KVM, license included)  
Running: €0.0475/hr (~$0.052/hr) | Stopped (disk only): €0.0043/hr (~$0.0047/hr)  
160 hrs/mo: €7.60 (~$8.33)

Works via REST API, our CLI (`spaceyard login` signs in through your browser), MCP, or directly in the web console.

4 regions, same price everywhere (10 Gbps uplink, outbound NAT):

* Salt Lake City, USA (UT01): 192.166.82.235 / 2a13:9500:3f:d7::0
* Amsterdam, NL (NL01): 89.34.230.32
* Birmingham, UK (UK01): 178.83.122.66
* Hong Kong (HK01): 178.83.121.94 / 2a0e:97c0:181:59::0  
  Looking glass & test files: <https://cloudblast.io/looking-glass>

Already have a CloudBlast account? Click "Continue with CloudBlast" on <https://console.spaceyard.dev> (or open Sandboxes inside <https://console.cloudblast.io)> and it uses your existing balance, no new deposit needed. New accounts are €10 (~$11 USD) first deposit (cards, crypto incl. XMR, Alipay, WeChat Pay).

Giveaway: we're giving €10 (~$11 USD) credit to 3 LET members (works on Spaceyard, CloudBlast VPS or Workers). Just comment below with what you'd use it for (or just say "LAUNCH ME"), winners picked at random in 14 days.

Website: <https://spaceyard.dev>  
Docs & CLI: <https://spaceyard.dev/docs>  
Console: <https://console.spaceyard.dev>  
Discord: <https://discord.gg/7M84Xp8QBr>

Would genuinely like to hear what you think, whether you use AI agents or just want fast disposable Linux/Windows desktops.
