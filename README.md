<div align="center">

# Shuraim Shakeel Bhat

**Network Security Engineer at WiJungle**

NGFW & Central Manager · VPN architecture · Linux dataplane

[Portfolio](https://shuraimbhat.com) &nbsp;·&nbsp; [LinkedIn](https://www.linkedin.com/in/shuraim-shakeel-bhat-765076237)

</div>

---

I work on Next-Generation Firewall (NGFW) and Central Manager infrastructure at WiJungle, focusing on network security architecture, VPNs, routing, and Linux kernel packet processing.

Most of my day-to-day work sits between the control plane and the dataplane — designing and validating active-passive HA failover, IPsec and SSL VPN topologies, NAT and routing policies, and multi-WAN setups. Rather than trusting GUI status, I trace packets through Linux Netfilter (nftables), conntrack state tables, and XFRM, with live captures in Wireshark and tshark.

### What I work on

| Area | Focus |
| --- | --- |
| Firewall & dataplane | NGFW, Linux nftables / Netfilter, conntrack, Flowtables, PBR, NAT |
| High availability | Active-passive failover — VRRP, GARP, LACP |
| VPN | IPsec (IKEv2, Linux XFRM, route- and policy-based), SSL VPN |
| IPsec architecture | PPPoE hub-and-spoke, mesh, and point-to-point topologies; overlay/underlay routing for tunnel failover |
| Routing | OSPF, BGP, multi-WAN, NAT/routing policies |
| Diagnostics & automation | Wireshark, tshark, tcpdump, iproute2, Python, REST APIs |

### Recent work

**IPsec system design & architecture**
Designed the IPsec architecture for PPPoE hub-and-spoke, mesh, and point-to-point topologies, including the overlay and underlay routing that handles tunnel failover. Also built overlapping-subnet IPsec setups and automated dynamic PPPoE-to-WAN zone mapping in nftables.

**NGFW HA failover**
Cut active-passive failover convergence from ~30 seconds to 1–3 seconds by fixing asymmetric state bottlenecks and adding deterministic floating-IP GARP announcements.

**SSL VPN validation at scale**
Built automated end-to-end SSL VPN and dual-firewall L7 validation suites running 45,000+ concurrent sessions.

**Firewall configuration migration tool**
A CLI and local web GUI that converts Fortinet, Cisco ASA, Check Point, Juniper SRX, and PAN-OS configurations into WiJungle archives and normalized formats. Written in Rust. *(Private repository)*

<details>
<summary>More from the dataplane</summary>

<br>

- Fixed stateful UDP conntrack policy edge cases
- Packet tracing through nftables, conntrack, and XFRM instead of relying on GUI status
- NAT/routing policy and multi-WAN validation across control plane and dataplane

</details>

### Core stack

**Firewall & dataplane** — NGFW · Linux nftables / Netfilter · conntrack · Flowtables · PBR · NAT · HA (VRRP, GARP, LACP)

**VPN & routing** — IPsec (IKEv2, Linux XFRM, route- & policy-based VPNs) · SSL VPN · OSPF · BGP · Multi-WAN

**Diagnostics & automation** — Wireshark · tshark · tcpdump · iproute2 · Python · REST APIs · Git/GitLab

### Education

B.E. in Computer Science & Engineering — Visvesvaraya Technological University (2026)

---

<div align="center">

Currently working on IPsec architecture, NGFW high availability, and Linux dataplane behaviour.

</div>
