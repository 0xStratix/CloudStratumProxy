# 0xStratix — Cloud Hashrate Routing & Hashrate Splitting Platform

[![Website](https://img.shields.io/badge/Website-0xstratix.com-2563eb?style=for-the-badge)](https://0xstratix.com)
[![Dashboard](https://img.shields.io/badge/Dashboard-app.0xstratix.com-0ea5e9?style=for-the-badge)](https://app.0xstratix.com)
[![Type](https://img.shields.io/badge/Type-Cloud%20Platform-22c55e?style=for-the-badge)](https://0xstratix.com)

**0xStratix** is a cloud platform for **Hashrate Routing** and **Hashrate Splitting**. It lets miners and hosting operators distribute hashrate across multiple mining pools and accounts in real time, using precise percentage-based proportions.

Everything runs as a managed cloud service. There is no local proxy to install and no infrastructure to maintain — miners connect to 0xStratix endpoints, and the platform handles routing and distribution upstream.

---

## What 0xStratix Does

- **Hashrate Splitting** — split the output of a single worker (or a whole worker group) across several pools and accounts using exact percentage ratios, e.g. 70% / 20% / 10%.
- **Hashrate Routing** — direct hashrate to chosen destinations and re-route it on the fly, without touching firmware or miner configuration.
- **Real-time control** — change destinations and proportions from the dashboard; updates take effect without re-flashing or restarting miners.
- **Multi-pool & Dual Pool strategies** — run several upstream pools in parallel under one connection point.
- **Hotel Fee automation** — let a hosting provider collect a configured share of customer hashrate automatically (see use cases below).
- **Per-worker visibility** — track how hashrate is distributed across destinations from a single account.

---

## Use Cases

| Scenario | Description |
| --- | --- |
| **Hotel Fee** | For mining-hosting providers. A configured percentage of each customer's hashrate is routed to the host's own pool account, so the hosting fee is collected directly in hashrate instead of (or alongside) invoicing. The split is applied automatically and transparently per worker. |
| **Hashrate Diversification** | Spread hashrate across multiple pools to reduce dependence on a single pool's uptime, payout scheme, or fee structure. |
| **Dual Pool / Multi-pool** | Run two or more pools simultaneously from one connection, with each receiving its configured proportion of total hashrate. |
| **Account / Payout Splitting** | Distribute hashrate between several accounts — useful for partnerships, revenue sharing, or separating workloads by destination. |

---

## Why 0xStratix

- **Cloud-native** — no proxy software, no servers, no maintenance window. Connect and configure.
- **Precise proportions** — splitting is defined in exact percentages, not coarse on/off switching.
- **Live reconfiguration** — adjust routing and ratios in real time; no downtime to change a destination.
- **Pool-agnostic** — works with standard mining pools rather than locking you into a single provider.
- **Centralized management** — define and monitor distribution rules for many workers from one dashboard.

---

## Links

- **Website:** https://0xstratix.com
- **Dashboard / App:** https://app.0xstratix.com

---

## How Hashrate Distribution Works

At a high level, 0xStratix acts as an intermediary routing layer between your miners and the upstream mining pools.

1. **Connect.** Miners point to a 0xStratix endpoint over the standard Stratum protocol instead of connecting directly to a single pool. From the miner's perspective, nothing changes — it submits work as usual.

2. **Define rules.** In the dashboard you configure the destinations (pools and accounts) for a worker or worker group, and assign each destination a percentage of the total hashrate.

3. **Route & split.** The platform maintains the upstream connections and distributes the incoming work stream across those destinations according to the configured ratios. Over time, each destination receives its defined proportion of the total hashrate — that is the mechanism behind **Hashrate Splitting**, while choosing and changing those destinations is **Hashrate Routing**.

4. **Adjust live.** Because distribution is handled in the cloud, changing a destination or a percentage takes effect without re-configuring or restarting miners.

The **Hotel Fee** use case is a direct application of this model: the host's account is simply added as one of the destinations with a small configured percentage, so a defined share of each customer's hashrate is routed to the host automatically.

---

> 0xStratix is a cloud service. This repository hosts project documentation only — there is no self-hosted or local deployment.
