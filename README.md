# ChicagoVPS Cloud Metal: Is It a Real Dedicated Server, What Do the $20, $38 and $78 Plans Include, and What Costs Extra?

ChicagoVPS sells three Cloud Metal plans at **$20, $38 and $78 per month**, and all three share the same traffic allowance: 20 TB on a 1 Gbps port, plus one IPv4 address. The thing worth knowing before you order is that "Metal" is marketing for a KVM virtual machine with CPU cores assigned exclusively to your instance. It is not a physical server, and the company's real bare metal line starts at $59.95.

This piece covers what each tier actually contains, how Cloud Metal differs from the cheaper Cloud VPS line, where new orders physically land, and the charges that only show up in the terms of service.

> **Quick pick.** The 8GB plan at $20/mo (4 dedicated cores, 8 GB RAM, 120 GB SSD) covers most small production workloads: a site with steady traffic, a self-hosted app, a build agent, a VPN gateway. Move to the 16GB at $38 only when memory, not CPU, is what's breaking. 👉 [See the three Cloud Metal configurations and current prices](https://billing.chicagovps.net/aff.php?aff=2638)

## All three Cloud Metal plans

| Plan | CPU | RAM / SSD | Price | Order |
| --- | --- | --- | --- | --- |
| 8GB Cloud Metal Server | 4 dedicated cores | 8 GB / 120 GB SSD | $20/mo | [Order the 8GB Cloud Metal](https://billing.chicagovps.net/aff.php?aff=2638) |
| 16GB Cloud Metal Server | 8 dedicated cores | 16 GB / 250 GB SSD | $38/mo | [Order the 16GB Cloud Metal](https://billing.chicagovps.net/aff.php?aff=2638) |
| 32GB Cloud Metal Server | 8 dedicated cores | 32 GB / 500 GB SSD | $78/mo | [Order the 32GB Cloud Metal](https://billing.chicagovps.net/aff.php?aff=2638) |

Every tier ships with 1 IPv4 address, 20 TB of monthly transfer on a 1 Gbps port, and pure SSD storage on host nodes connected at 10 Gbps. Extra IPv4 addresses can be added at checkout, up to ten beyond the included one, and each request needs a stated reason.

Note the jump between tier one and tier two. For $18 more you double cores and RAM and roughly double disk. Between tier two and tier three you get no additional cores at all, only RAM and SSD. If your workload is CPU-bound, the 32GB plan buys you nothing over the 16GB one.

## What "Metal" actually means here

A Cloud Metal Server is a KVM virtual machine. The "metal" in the name refers to the fact that each of those four or eight cores is reserved for your instance rather than shared with other tenants on the same host. ChicagoVPS describes the line as combining cloud flexibility with the power of dedicated hardware, and their own FAQ separates it from Cloud VPS on exactly that basis: Cloud Metal runs on KVM with dedicated cores, Cloud VPS uses virtual cores.

Two numbers get mixed up in that marketing. The host nodes have 10 Gbps ports. Your instance still has a 1 Gbps port. Nothing in the plan gives you 10 Gbps of outbound capacity.

The practical difference between dedicated and virtual cores shows up under sustained load. On a virtual-core plan, a noisy neighbour on the same host can eat into your CPU time. On a Cloud Metal plan, the four cores are yours, so a compile job, an encoding run or a busy database takes the same time at 3 a.m. as at 3 p.m. If your workload sits idle most of the day, you are paying a premium for a guarantee you never test.

What you give up compared with a genuine dedicated server: no hardware isolation, no ability to pick the CPU model, no access to the physical box. If a host node fails, your instance goes with it until it is restored elsewhere.

👉 [Check current Cloud Metal availability and pricing](https://billing.chicagovps.net/aff.php?aff=2638)

## Cloud Metal vs Cloud VPS: where the extra money goes

ChicagoVPS runs a second, cheaper line of six Cloud VPS plans. Both lines share the same 20 TB allowance and 1 Gbps port, so the comparison comes down to cores and memory.

| Cloud VPS plan | vCPU | RAM / SSD | Price |
| --- | --- | --- | --- |
| 1GB RAM | 1 vCPU | 1 GB / 25 GB | $3.95/mo |
| 2GB RAM | 2 vCPU | 2 GB / 50 GB | $6.95/mo |
| 4GB RAM | 3 vCPU | 4 GB / 100 GB | $13.95/mo |
| 8GB RAM | 4 vCPU | 8 GB / 165 GB | $24.95/mo |
| 12GB RAM | 6 vCPU | 12 GB / 200 GB | $39.00/mo |
| 16GB RAM | 8 vCPU | 16 GB / 330 GB | $45.00/mo |

Put the two lists side by side and the pricing logic becomes clear. The 8GB Cloud VPS costs $24.95 with virtual cores and 165 GB of disk. The 8GB Cloud Metal costs $20 with four dedicated cores and 120 GB. You pay less per month and get a stronger CPU guarantee, but 45 GB less storage. The 16GB comparison is uglier: $45 for the VPS against $38 for Cloud Metal, again with more disk on the VPS side.

The VPS line only wins on price at the bottom. A $3.95 instance for a DNS resolver or a monitoring probe is roughly a fifth of the cheapest Cloud Metal plan, and for that job the core guarantee is irrelevant.

The store also lists occasional limited configurations, such as a 2GB Summer Special at $1.50/mo with 1 vCPU, 20 GB SSD and the same 20 TB. Those come and go, and they are worth a look if your budget is the binding constraint.

## The bill after the bill

This is where Cloud Metal stops looking like a $20 server.

**Nothing is refundable.** The terms state that payments are non-refundable unless a specific service says otherwise. There is no trial period and no money-back window. A monthly plan limits your exposure to one billing cycle, which is the main argument against prepaying a year on a host you have not used.

**Backups cost extra.** The provider keeps internal copies for disaster recovery and says plainly that customers should not rely on them. Paid backup options are daily incremental with 3-day retention, weekly with 2-day retention, or manual snapshots limited to one copy, up to three per month. Restores are capped at five per month. If your data matters, add that cost to the sticker price.

**Running out of traffic stops the server.** When the 20 TB is gone, the instance is suspended automatically until you buy more bandwidth. It does not drop to a slower speed and keep serving. For most sites 20 TB is generous, but a video mirror, a package repository or a backup target can burn through it in a week, and the failure mode is a dead server, not a slow one.

**Support is unmanaged.** The 24/7 coverage applies to network faults, hardware faults and billing. Application troubleshooting, database tuning and software configuration are billed as admin time. Support runs on tickets and chat, in English.

**There is no API and no Terraform provider.** Everything happens in the web portal and control panel: start, stop, restart, reinstall the OS, change the root password, open an out-of-band console. Teams that provision infrastructure from code will find nothing to call.

**cPanel is licensed separately**, from Solo for a single account up to Premier for 100 accounts. The same applies to any control panel you want beyond the built-in one.

**No managed databases, object storage, serverless or autoscaling.** There is also no automatic multi-region failover. If you need zero downtime, you build replication and external load balancing yourself across separate instances.

👉 [Start an order and see the add-on pricing at checkout](https://billing.chicagovps.net/aff.php?aff=2638)

## Where the server actually sits

The brand is called ChicagoVPS. New Cloud VPS and Cloud Metal orders are currently provisioned in the New York region, specifically the BUF1 facility in Buffalo. If latency to Chicago is what you were buying, ask sales before ordering.

The company lists six US sites in total: Buffalo, Chicago (CH1, built with 2N+1 redundancy), Dallas, Los Angeles, Atlanta and Piscataway. All carry at least N+1 power redundancy, armed security, two-factor access control and CCTV, on the company's own network with Tier-1 upstream transit. There are no locations outside the United States, so visitors from Europe or Asia see noticeably higher latency than from the US East and Midwest.

A third-party catalogue lists a 99.9% SLA. The public product pages do not spell out the credit terms, so treat 99.9% as the advertised target rather than a contract you have read.

## Cloud Metal or the $59.95 dedicated server?

ChicagoVPS rents real bare metal through its parent company ColoCrossing. The entry box is an Intel Xeon E3-1240v3 with 16 GB RAM, a 1 TB SSD, four cores and eight threads, 40 TB of traffic on a 1 Gbps port, at **$59.95/mo**. A 32 GB version of the same CPU is $79.95. Further up, a Ryzen 9 3900X with 128 GB DDR4 and 1 TB NVMe runs $129, and 10 Gbps port machines start around $189.95.

The decision line is roughly $40. Below it, Cloud Metal gives you dedicated cores on shared hardware with fast provisioning and no hardware maintenance. Above it, a physical box gives you the whole machine, more disk, more traffic and no hypervisor between you and the CPU. If you need a database that has to survive a host failure with predictable I/O, or you plan to run your own hypervisor, the dedicated line is the honest answer.

Note also that the prohibited-usage list applies across both: no bulk mail or spam, phishing, malware, port scanning, brute-force tooling, DDoS, IP spoofing, IRC bots, Bitcoin mining, warez, or pyramid schemes. Automated fraud screening occasionally holds an order until you open a ticket with identification.

## Who should buy Cloud Metal

Buy it if you are running a workload with steady, predictable demand and you administer your own stack: a low-to-mid traffic website, a self-hosted SaaS instance, a CI runner, a build server, an independent relational database, a log ingestion endpoint, a private proxy, a persistent remote development box. The fixed monthly price with bundled traffic means no surprise egress invoice.

Skip it if you need multi-region replication, compliance tooling, managed support, or infrastructure as code. Skip it too if you want a control panel without paying separately, or if you expect a refund when things go wrong.

## FAQ

**Is a Cloud Metal server a physical server?**
No. It is a KVM virtual machine with dedicated CPU cores on a shared host node.

**Can I install Windows?**
Yes. Windows Server 2012 R2, 2016, 2019 and 2022 are available alongside CentOS 7.9, AlmaLinux 9.2, Rocky Linux 9.2, Oracle Linux 9.2, Debian 11 and 12, Fedora 34, Scientific Linux 7.4, SUSE 15.1, and Ubuntu 20.04 and 22.04.

**What happens after 20 TB of transfer?**
The server is suspended until you purchase additional bandwidth. It is not throttled.

**Are backups included?**
No. Internal copies are for disaster recovery only. Customer backups are a paid add-on.

**Can I get a refund?**
Payments are non-refundable unless a specific service states otherwise.

**Is there an API?**
No public REST API and no Terraform provider. Management goes through the web portal and control panel.

**Monthly or annual billing?**
Both are offered, and the annual term works out cheaper, though the site does not publish the discount percentage.

## Before you order

Match the plan to the constraint you actually have. Memory-limited workload on a budget: 8GB Cloud Metal at $20. CPU-heavy and memory-light: stay on the 8GB and add storage rather than jumping to the 32GB, which adds no cores. Need the whole machine: the $59.95 E3 dedicated server is the next real step up. Need the cheapest thing that stays online: the Cloud VPS line at $3.95.

Two things to confirm at checkout before you pay. First, the provisioning location, since new orders land in Buffalo rather than Chicago. Second, whether the cart applies any promotional code, because ChicagoVPS has run periodic discounts on both lines and the offer pages carry no expiry dates. Test whatever code you have in the cart and trust the number it produces, not a figure quoted on a coupon site.

👉 [Compare the Cloud Metal plans and place an order](https://billing.chicagovps.net/aff.php?aff=2638)
