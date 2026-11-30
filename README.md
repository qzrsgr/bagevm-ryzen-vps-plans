# AMD Ryzen VPS: What BageVM's $2.99–$14.99 Plans Actually Include, Which Tier You Need, and the Limits Buried in the Fine Print (Full Plan Table)

BageVM's cheapest Ryzen listing is **$2.99/month** for 1 vCPU, 1GB RAM and 20GB of storage in Los Angeles, but that tier showed zero stock when the cart page was pulled. The plan most buyers should actually start with is the **$4.99 STARTER**: 1 vCPU, 2GB RAM, 30GB storage and 8TB of transfer on a 2Gbps port, with both IPv4 and IPv6 included.

Below is every plan in the Los Angeles store with its specs and price, how the "Ryzen" label maps to the slice of CPU you actually get, and the four fine-print items (refund window, blocked ports, traffic counting, shared-core fair use) that decide whether these boxes fit your workload.

> **Most readers should buy the Los Angeles STARTER at $4.99/month.** One trading terminal, a single strategy, a small bot, a low-traffic site or a jump box all fit inside 1 vCPU and 2GB. 👉 [Check current BageVM stock and pricing](https://www.bagevm.com/aff.php?aff=71)

## BageVM Ryzen plans and prices

The Los Angeles store currently shows four tiers, all billed monthly in USD:

| Plan | vCPU | RAM | Storage | Price | Order |
| --- | --- | --- | --- | --- | --- |
| TINY | 1 | 1GB | 20GB | **$2.99/mo** (out of stock) | [Check availability](https://www.bagevm.com/aff.php?aff=71) |
| STARTER | 1 | 2GB | 30GB | **$4.99/mo** | [Order STARTER](https://www.bagevm.com/aff.php?aff=71) |
| MEDIUM | 2 | 2GB | 40GB | **$8.99/mo** | [Order MEDIUM](https://www.bagevm.com/aff.php?aff=71) |
| LARGE | 3 | 4GB | 50GB | **$14.99/mo** | [Order LARGE](https://www.bagevm.com/aff.php?aff=71) |

The specs that don't fit in the main table:

| Plan | Port speed | Monthly transfer | IPs | Notes |
| --- | --- | --- | --- | --- |
| TINY | 1Gbps | 4TB | 1 IPv4 + 1 IPv6 | Marked "No refunds"; 0 available |
| STARTER | 2Gbps | 8TB | 1 IPv4 + 1 IPv6 | Outbound port 22 and 25 blocked by default |
| MEDIUM | 2Gbps | 12TB | 1 IPv4 + 1 IPv6 | Same port blocks |
| LARGE | 3Gbps | 20TB | 1 IPv4 + 1 IPv6 | Same port blocks |

Two details worth checking on the order page rather than assuming. The cart header advertises "AMD 7900 / DDR5 / NVMe SSD", while the individual plan lines say only "SSD". If NVMe matters for your database or build workload, confirm it on the plan you pick. A third-party price tracker also lists the same 1GB configuration at **$8.95 per quarter** (about $2.98/month), so quarterly billing appears to exist even though the cart defaults to monthly; the checkout page will show which cycles your chosen tier allows.

The Los Angeles node is one store category. BageVM's catalogue also covers Germany, Hong Kong, Japan, Singapore and the United Kingdom, and pricing differs by location. Hong Kong listings on the same tracker are EPYC rather than Ryzen, which matters if you assumed every plan on the site runs the same silicon.

## How much of that Ryzen core do you actually get?

A Ryzen 9 7900 or 7950X is a 12- or 16-core desktop processor. Its boost clock is the highest a single core reaches under favourable power and thermal conditions, not a number your virtual core holds while it runs a compile or a backtest. BageVM's own plan lines say "shared", and the company's launch post for its Japan nodes used the phrase "fair share" next to the CPU allocation.

That post also spelled out the ceiling: sustained average CPU use is expected to stay **under 80% across any six-hour window**, and deliberately wasting resources is treated as a violation. A benchmark the provider published with the same offer showed 2 cores running at **4,491MHz** on a 4GB plan. That is a real number from a real machine, and it is also roughly 80% of the nameplate boost figure you'll see in marketing for the same chip family.

What this means in practice:

- **Bursty work fits.** Order entry, chart redraws, page rendering, SSH sessions, small scripts that spike and idle. Short bursts are what high-clock desktop silicon is good at.
- **Pinned cores don't.** Rendering, video encoding, CI runners and multi-hour backtests push past the 80% line and compete with every other tenant on the host.
- **"Dedicated" is not on the label.** Some Ryzen hosts sell dedicated cores at three to four times this price. BageVM sells shared ones and says so, which is the honest version of the trade.

If your workload needs a core that is contractually yours for hours at a time, this is the wrong product and no amount of RAM upgrade fixes it. If your workload is interactive, the shared model is fine and the price reflects it.

## Four limits that decide whether these plans work

**The refund window is 24 hours, not 24 days.** BageVM's refund policy allows a request within **24 hours of initial provisioning**, on a support ticket, provided combined inbound and outbound transfer is **under 10GB**, the invoice was actually paid, and the account has no abuse or fraud flags. Refunds carry an estimated fee of **6% + $0.45**. Renewals, upgrades, downgrades, reinstalls, a second purchase of the same product, add-on IPs and promotional orders are excluded outright. The TINY tier carries a separate "No refunds" note on its own listing. Practical consequence: run your install, your benchmark and your latency test in the first hour, because day two is past the line.

**Outbound ports 22 and 25 are blocked by default on the Los Angeles plans.** Port 25 outbound means no direct SMTP, so a contact form or alert email has to go through a relay or an API. Port 22 outbound is the one people miss: SSH from your VPS to a third-party Git host or another server on the standard port will fail. Move to another port or use a tunnel. If either of these is central to your setup, ask support whether the block can be lifted for your account before you pay.

**Transfer is labelled "In & Out".** The plan lines read "8TB Transfer @2000Mbps (In & Out)", and the refund policy counts combined inbound and outbound against its 10GB threshold, which suggests the monthly allowance is also combined rather than egress-only. Most hosts in this bracket count outbound only. Budget accordingly if you plan to pull large datasets or run mirrors.

**No China Mainland optimisation, stated up front.** The cart page lists TATA, GTT and Comcast transit and adds "No China Mainland Optimization Guaranteed". If your users or your broker sit behind mainland Chinese networks, routes will vary by ISP and time of day. Test from your actual location during the refund window rather than trusting a looking-glass ping from a neighbouring city.

👉 [See the current plan list and stock before the refund clock starts](https://www.bagevm.com/aff.php?aff=71)

## Picking a tier by workload

- **One chart layout, one broker terminal, one small bot, or a personal site:** STARTER at $4.99. 2GB holds a desktop-ish Linux install plus one application comfortably. Nothing above it adds value for this.
- **Two or three concurrent sessions, a database beside the app, or a backtest running next to live execution:** MEDIUM at $8.99. The extra vCPU is the point here, not the RAM, which stays at 2GB. If your process set needs both more cores and more memory, skip straight to LARGE; MEDIUM is a core upgrade, not a memory upgrade.
- **Windows, or several isolated instances:** LARGE at $14.99. The general rule across Ryzen hosts is 2+ vCPU and double the memory for a Windows guest, which lands you on the 3 vCPU / 4GB tier. Confirm Windows support and licensing with BageVM first; the plan listings don't advertise a Windows image, and a licence is not included at this price point.
- **Bandwidth-heavy work (mirrors, media, large dataset pulls):** LARGE, for the 20TB allowance and 3Gbps port. The 4TB on TINY will not survive a week of real traffic.

The upgrade path itself isn't documented on the cart page. Elsewhere in this market, in-place resizes that keep the IP and the data are standard (SolidVPS quotes 15 to 30 minutes, QuantVPS does it from its panel without a ticket), so it's a fair question to put to support before you buy small and plan to grow.

## Where BageVM sits against other Ryzen hosts

Prices below are the entry tiers each provider publishes, in the currency they publish them in. Specs differ, so read the RAM and storage columns before the price.

| Provider | Cheapest 2GB-class plan | One limit worth knowing |
| --- | --- | --- |
| **BageVM** | $4.99/mo, 1 vCPU, 2GB, 30GB, 8TB | Shared cores with an 80%/6h fair-use cap; 24-hour refund window; ports 22 and 25 blocked |
| Arct Cloud | $11.99/mo, 1 vCPU, 2GB DDR5, 25GB NVMe, 5TB | Daily backups cost 20% of the monthly price; snapshots $0.04/GB/month and Linux-only; Windows needs 2+ vCPU |
| SolidVPS | $9.95/mo NVMe (2 vCores, 2GB, 30GB), $8.95/mo SSD | IPv4 only, IPv6 "coming soon" with no ETA; 3-day refund, first order only |
| Wasabi Hosting | €6.25/mo, 1 core, 2GB DDR5, 25GB NVMe | Entire Amsterdam table was out of stock, pre-order by ticket only; fair-use policy applies |
| QuantVPS | No public price; configured at checkout | Ryzen 9 9950X fleet, 99.999% SLA, 14-day refund tied to a three-year rate lock |

At $4.99 for 2GB, BageVM undercuts Arct Cloud by more than half and SolidVPS by about five dollars a month. The gap buys you less: shared cores with a written fair-use ceiling instead of dedicated ones, a 24-hour refund instead of 3 or 14 days, and a mail/SSH port policy you have to work around. Whether that trade is good depends entirely on whether your workload is bursty and whether you need port 25.

For mid-range work, the gap narrows. BageVM's LARGE (3 vCPU, 4GB, $14.99) sits well under Wasabi's €40 for 4 cores and 16GB, but Wasabi includes more memory than most people need at that core count, and its stock situation makes the comparison partly theoretical.

## Questions buyers actually ask

**Ryzen or EPYC for a VPS?** Ryzen wins on single-thread speed, which is what interactive software cares about. QuantVPS publishes PassMark single-thread scores of 4,728 for its Ryzen line against 2,554 for its EPYC line, and Arct Cloud only offers Ryzen in its High Performance tier. If your software is a desktop application running on a server (trading terminals, charting, small game servers), Ryzen is the right pick. If you're running many lightweight containers where density matters more than per-core speed, EPYC is cheaper per unit of throughput.

**Is 1 vCPU enough?** For one interactive application, yes. For two applications that both spike, no. The MEDIUM tier exists precisely because 2GB of RAM with 1 vCPU is a common bottleneck: memory runs out before CPU does on modern Linux, but two processes competing for one core produce latency spikes that are harder to diagnose than an out-of-memory kill.

**Do I get IPv6?** Yes. Every plan lists 1 IPv4 plus 1 IPv6, which is not universal in this bracket; SolidVPS still ships IPv4 only on its Ryzen line.

**Can I run Windows?** Nothing on the BageVM plan listings mentions a Windows image or a licence. KVM virtualisation can boot one, but confirm support and licensing with the provider before ordering, and size at 2+ vCPU and 4GB.

**What if I need more IPs or bandwidth?** Not priced on the cart page. Ask before you buy, since add-on IPs are excluded from the refund policy even when the base plan qualifies.

## Before you order

Match the tier to the job, not to the number on the price tag. If you need one interactive session, STARTER at $4.99 is the whole answer and the higher tiers are wasted money. If you need Windows or several isolated instances, LARGE at $14.99 is the floor, and anything smaller will disappoint you in week two. If you need a core that stays yours under sustained load, this isn't the product.

Two things to confirm on the order page or with support before paying: which datacenter your tier actually provisions in (Los Angeles, Germany, Hong Kong, Japan, Singapore and the UK are separate stock pools with different processors), and whether the outbound port blocks on 22 and 25 apply to the plan you chose, since that determines whether your mail and deployment scripts work at all.

👉 [Open the BageVM plan list and confirm stock, location and billing cycle](https://www.bagevm.com/aff.php?aff=71)
