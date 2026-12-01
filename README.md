# Windows VPS: How Much RAM You Actually Need for RDP, What $3 to $145 a Month Buys on FranTech's KVM Slices, and the Licence Question to Settle First (Full Price Table)

FranTech sells KVM slices starting at $3.00 a month, and its product page describes them as built to run Windows Server as well as Linux. The bottom of the range is where that gets awkward. A 512MB or 1GB slice will not carry a usable Windows desktop, so the practical entry point for Windows is the 4GB slice at $20/month, and the 8GB slice at $38 is the first one that gives you a second CPU core. Nothing in the plan listings mentions a Windows licence, so plan on supplying your own.

Below is the full New York Ryzen KVM list with the per-gigabyte maths, the tier that matches each common Windows workload, the backup charge that never appears in the headline price, and a plain comparison with three providers that sell Windows as a finished product rather than a raw slice.

> **If you want the short answer:** the 8GB slice at $38/month (2 cores, 160GB NVMe, 1Gbps unmetered, 1 IPv4 plus a /48 IPv6 block) is the smallest plan that runs Windows Server alongside IIS and a database without fighting you. One RDP session and a single small app? The 4GB slice at $20 is enough, and the extra $18 buys RAM you won't touch.
> 👉 See the current FranTech KVM plans and prices

## Every current FranTech KVM plan, with prices

These are the New York Ryzen KVM plans as listed in the FranTech cart, in USD, billed monthly.

| Plan | RAM / CPU | NVMe storage | Price | Order |
| --- | --- | --- | --- | --- |
| NY Ryzen KVM 512MB | 512MB / 1 core @ 3.9GHz+ | 10GB | $3.00/mo | [ 512MB slice](https://my.frantech.ca/aff.php?aff=7343) |
| NY Ryzen KVM 1GB | 1GB / 1 core | 20GB | $5.00/mo | [ 1GB slice](https://my.frantech.ca/aff.php?aff=7343) |
| NY Ryzen KVM 2GB | 2GB / 1 core | 40GB | $10.00/mo | [ 2GB slice](https://my.frantech.ca/aff.php?aff=7343) |
| NY Ryzen KVM 4GB | 4GB / 1 core | 80GB | $20.00/mo | [ 4GB slice](https://my.frantech.ca/aff.php?aff=7343) |
| NY Ryzen KVM 8GB | 8GB / 2 cores | 160GB | $38.00/mo | [ 8GB slice](https://my.frantech.ca/aff.php?aff=7343) |
| NY Ryzen KVM 12GB | 12GB / 3 cores | 240GB | $56.00/mo | [ 12GB slice](https://my.frantech.ca/aff.php?aff=7343) |
| NY Ryzen KVM 16GB | 16GB / 4 cores | 320GB | $75.00/mo | [ 16GB slice](https://my.frantech.ca/aff.php?aff=7343) |
| NY Ryzen KVM 20GB | 20GB / 5 cores | 400GB | $95.00/mo | [ 20GB slice](https://my.frantech.ca/aff.php?aff=7343) |
| NY Ryzen KVM 24GB | 24GB / 6 cores | 480GB | $115.00/mo | [ 24GB slice](https://my.frantech.ca/aff.php?aff=7343) |
| NY Ryzen KVM 28GB | 28GB / 7 cores | 560GB | $130.00/mo | [ 28GB slice](https://my.frantech.ca/aff.php?aff=7343) |
| NY Ryzen KVM 32GB | 32GB / 8 cores | 640GB | $145.00/mo | [ 32GB slice](https://my.frantech.ca/aff.php?aff=7343) |

Every plan from 1GB up lists 1 IPv4 plus a /48 IPv6 block, 1000Mbit unmetered bandwidth, DDoS protection available and BGP sessions available. The 512MB listing shows the IPv4/IPv6 pair and unmetered bandwidth but doesn't mention DDoS or BGP, so ask if either matters to you. Monthly billing, no long contract shown.

You will see two price lists. The FranTech homepage advertises a "from $2.00 per month" starting price and shows a 1GB slice with 20GB SSD at $3.50/month, while the New York cart lists 1GB at $5.00 and 512MB at $3.00. The $2.00 headline depends on a yearly term on the smallest slice rather than the monthly rate. The cart is what you actually get charged, and it's the number to budget against.

## The RAM ladder is nearly flat, so don't buy headroom you won't use

FranTech's pricing works out at about $5.00 per GB of RAM through the small tiers: $6.00/GB at 512MB, $5.00/GB from 1GB to 4GB, $4.75/GB at 8GB, $4.69/GB at 16GB, $4.53/GB at 32GB. There's no cliff and no volume discount worth chasing.

That cuts both ways. Doubling from 8GB to 16GB costs $37/month, or $444 a year, for memory that sits idle if your workload doesn't grow into it. Going the other way, the 512MB slice is the worst value on the page per gigabyte, and it's the one plan the cart doesn't even bother labelling "starting from".

Cores are the more useful signal for Windows. Everything up to 4GB gets a single core. The 8GB plan is the first with two, and each additional 4GB of RAM adds a core after that. A Windows Server install with IIS idles comfortably on one core; the moment SQL Server starts doing work alongside it, one core becomes the bottleneck and the extra RAM doesn't save you.

## How much Windows VPS does your workload actually need?

Start with the floor. InterServer, which sells Windows VPS as its main product and runs it on Hyper-V, refuses to sell a one-slice configuration at all, and gives the reason on its own site: Windows needs more base resources than the smallest Linux VPS size, so its entry plan is 1 core with 4GB. That's a competitor setting the minimum for you. Anything under 4GB on FranTech is Linux territory.

- **One RDP session and one desktop application** (a bot, a legacy tool, a Windows-only admin client): 4GB at $20. Accept that you have one core and don't stack a database on top.
- **MetaTrader or similar trading workloads**: InterServer recommends starting at four slices, which is 2 cores and 8GB. On FranTech that means the 8GB plan at $38. Trading platforms are latency-sensitive and memory-hungry in ways a single core handles badly.
- **IIS plus SQL Server plus Plesk on one box**: 8GB minimum, 16GB if the database is doing real work. Budget the 16GB at $75 rather than buying 8GB and upgrading in three months.
- **Three or more people on RDP at the same time**: 16GB at $75. Windows gives each interactive session its own footprint and they add up faster than the RAM graph suggests.

If your only reason for wanting Windows is one build step or one vendor tool that won't run anywhere else, a Windows VPS is an expensive way to solve it. A local VM costs nothing and you skip the licence question entirely.

👉 Open the FranTech store and pick the 8GB slice if you're running more than one Windows service

## What the $20 or $38 doesn't include

### The licence is on you

A KVM slice is an empty virtual machine. FranTech's page describes the slices as intended to run Windows Server, Linux and other systems, which is another way of saying you choose and install the operating system. No Windows licence appears anywhere in the plan listings, and no preinstalled Windows image is advertised. A retail Windows Server licence is a real line item that can exceed a year of the slice itself, so price it before you commit.

This is also where the model earns its keep. You install the exact edition and build you're licensed for, and you can wipe the machine and put Linux or a different Windows version on it whenever you like. IONOS states plainly that a Windows VPS there cannot be switched to Linux later and needs a new order, and its suggested workaround is buying a different product line. A slice you install yourself has no such lock.

### Backups cost extra, and they're priced as a percentage

Backups on the KVM slices are a paid add-on at 10% of the plan's base price, or $0.50/month on the 512MB and 1GB plans. Backups run nightly with seven days retained, you restore them yourself from the Backups & Snapshots tab in the Stallion panel, and every plan includes five free snapshots per location. There's no download option, and the terms put backup responsibility on you.

On the 8GB plan that turns $38 into $41.80. For a Windows box, where a bad patch cycle or a failed in-place upgrade can take out the boot volume, that's the cheapest insurance on the page.

### Support is tickets, on weekdays, and you're the admin

FranTech's slices are unmanaged. Support runs through tickets in the billing portal, and the published hours don't agree with each other across the site's own pages, with one page describing weekday business hours and another claiming round-the-clock staffing. Weekend tickets are said to be answered within a couple of hours. Treat it as weekday, ticket-based help from people who run the platform, not from people who will log into your Windows Server and fix a service that won't start.

That's fine if you've administered Windows before. If you've never opened Server Manager, the first failed update at 2am is yours to solve.

👉 Start with the 4GB slice at $20 if you're only testing whether Windows on a slice works for you

## How it compares with providers that sell Windows as a product

| Provider | Cheapest Windows option | Specs | Price and term |
| --- | --- | --- | --- |
| InterServer | 2 slices (the minimum it sells) | 1 core / 4GB / 80GB SSD / 4TB transfer, Hyper-V, RDP preinstalled | $10/mo, month to month, no free trial, port 25 closed by default |
| OVHcloud | VPS-2 | 4 vCores / 8GB / 75GB NVMe / unlimited traffic / 1Gbps, 99.9% SLA | From $8.50/mo |
| Contabo | Cloud VPS 4 | 4 vCPU / 8GB / 100GB SSD / 200 Mbit/s port, Windows Server Standard preinstalled with 2025, 2022, 2019 or 2016 | €5.50 shown alongside €4.40/mo for the first 24 months |

Those three numbers deserve context. OVHcloud's "from $8.50" is a starting price and its unlimited traffic excludes Asia-Pacific data centres; it also states that Local Zones don't support Windows at all. Contabo displays two figures per plan, and which one continues after month 24 isn't stated on the page, so check the checkout before you assume either. InterServer charges $10 for the same 4GB of RAM that costs $20 on FranTech, and its price rises linearly with slices.

So on pure price per gigabyte of Windows-capable RAM, FranTech is roughly double InterServer and several times OVHcloud or Contabo. What the $38 actually buys is a 1Gbps unmetered port where Contabo's 8GB tier gives you 200 Mbit/s, 160GB of NVMe against 100GB, a /48 IPv6 block, BGP sessions, and a flat monthly price with no 24-month commitment. If your goal is the cheapest working RDP box, one of those three wins and you should buy it. If you want a slice you control end to end, install on your own terms, and reinstall a different OS next month without opening a ticket, FranTech's model is the one that doesn't get in the way.

For a sense of how far the other direction goes, Liquid Web lists a 4GB Windows VPS at $119/month on a two-year plan, paid upfront at $2,856 today, and its own page contradicts itself on whether it ships Windows Server 2022 or 2025. Even the vendors that bundle the licence get the version wrong in their own copy, which is why the version question is worth settling in writing.

## Four things to confirm before you pay

1. **Your licence and the exact version.** Decide whether you're installing Server 2019, 2022 or 2025 before you order, and make sure your licence covers the core count of the slice you pick.
2. **The backup add-on at your tier.** It's 10% of the base price, not a fixed fee, so it grows with the plan.
3. **The cart price, not the homepage price.** The homepage's $3.50 for a 1GB slice and the cart's $5.00 are different products on different terms. The cart is the one that bills you.
4. **Proration.** The FranTech FAQ says services are prorated to the first of the month, so a mid-month order costs less upfront and then settles into a full month on the 1st. Don't read the first invoice as your ongoing rate.

## Which slice to buy

Match the plan to the job and stop there.

You need one Windows program running around the clock and one RDP session to check on it: 4GB at $20.

You're running MetaTrader, or IIS with a database, or two people need to be logged in at once: 8GB at $38, because that's where the second core appears.

You're hosting several sites with SQL Server and handing RDP access to a small team: 16GB at $75. Skipping the 8GB and the upgrade fee is usually cheaper than buying twice.

You want a Windows slice as a lab machine you'll rebuild constantly: 2GB at $10 is enough if you install Server Core and never open a desktop, and it's the cheapest way to find out whether this whole approach suits you.

Anything at 512MB or 1GB, buy for Linux.

👉 Check the current FranTech New York Ryzen prices and pick the slice that matches your workload
