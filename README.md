![Awesome Zero Trust Microsegmentation Banner](assets/banner.svg)

<p align="left">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🛡️ Awesome Zero Trust Microsegmentation

## 🌐 Top Zero Trust Microsegmentation Platforms & Open-Source Tools

**Curated List of Enterprise SaaS Platforms & Open-Source GitHub Projects**  
*Focused on East-West Traffic Security, Lateral Movement Prevention, Agentless Segmentation & eBPF Network Policy*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Zero Trust Microsegmentation**. These tools enforce least-privilege network access between workloads—blocking lateral movement and ransomware spread by allowing only the traffic that is explicitly required—rather than relying on perimeter firewalls or flat VLANs.

**Examples** include Illumio, Akamai Guardicore, Zero Networks, ColorTokens, Elisity, Zscaler Microsegmentation, Tigera Calico, Isovalent Cilium, Palo Alto Prisma Cloud, VMware NSX, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **strong open-source presence at the Kubernetes and container layers**. **Tigera Calico** is the most widely deployed open-source Kubernetes network security platform—identity-aware, Kubernetes-native microsegmentation with policy tiers, egress/ingress gateways, and a high-performance eBPF data plane . **Isovalent Cilium** provides identity-based policy enforcement through eBPF, with **Hubble** adding the observability needed to validate and refine policies before enforcement . **Antrea** and **Istio** also appear in microsegmentation tooling lists with free plans . The gap versus SaaS is **agentless legacy/OT coverage and automated policy generation**—Zero Networks deploys in **1 hour** with **no agents**, segments **90%+ of the network within 90 days**, and uses **network-layer MFA** on systems that cannot run agents . Open-source Kubernetes tools require pods and CNI-compatible clusters; they do not protect legacy Windows, OT, or IoT devices.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## 📑 Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## 📊 Sector Overview & Market Dynamics

The standalone Zero Trust microsegmentation market is estimated at **$16.3 billion to $26.7 billion in 2026** (within a ~$45B+ broader Zero Trust security market), growing at 12%–22% CAGR as enterprises move to contain lateral ransomware movement across hybrid cloud and OT environments. The market is **moderately fragmented**, featuring a concentrated core of large platform vendors (Broadcom/VMware, Palo Alto Networks, Zscaler, Akamai) alongside specialized pure-play innovators (Illumio, Elisity, Zero Networks, ColorTokens) competing across agent-based, agentless, and eBPF enforcement models.

## ☁️ SaaS/Hosted Platforms

| Platform | Description | Pricing | Free Tier Limit | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[VMware NSX](https://www.vmware.com/)** | **Hypervisor-embedded distributed firewall (DFW)**—consistent microsegmentation across data center, cloud, and edge with compliance scope reduction. | Starts at ~$350/core/yr (bundled via VMware Cloud Foundation) | VMware Hands-On Labs (HOL) simulated environment (no production free trial) | $300B+ market cap (Broadcom) |
| **[Palo Alto Prisma Cloud](https://www.paloaltonetworks.com/prisma/cloud)** | **Identity-based microsegmentation**—Layer 4/7 distributed firewalls for containers and hosts using workload identities and CNAPP integration. | Starts at ~$900/yr per 5-credit pack (Prisma Cloud Credits) | 30-day free trial (or 15-day AWS Marketplace PAYG trial) | $120B+ market cap / $8B+ ARR (Palo Alto Networks) |
| **[Zscaler Microsegmentation](https://www.zscaler.com/)** | **Agentless east-west segmentation**—acquired Airgap Networks (2024) to add agentless east-west segmentation to the Zero Trust Exchange. | Starts at ~$18/workload/mo (platform extension) | Sales-led enterprise PoC (no public free trial) | $30B+ market cap / $2.5B+ ARR (Zscaler) |
| **[Akamai Guardicore Segmentation](https://www.akamai.com/)** | **Forrester Wave Leader (Q3 2026)**—granular software-defined microsegmentation and ransomware defense for east-west internal traffic. | Starts at ~$20/workload/mo (annual workload blocks) | Guided PoC evaluation via sales (no self-serve free tier) | $14B+ market cap / $4B+ rev (Akamai) |
| **[Illumio](https://www.illumio.com/)** | **Forrester Wave Leader (Q3 2026)**—Breach Containment Platform across hybrid cloud, data centers, containers, endpoints, and OT with agent-based and agentless enforcement. | Starts at ~$15/workload/mo (annual enterprise subscription) | 14-day to 30-day free trial (Illumio Insights via AWS Marketplace, read-only flow logs) | $2.75B valuation / $100M+ ARR |
| **[Elisity](https://www.elisity.com/)** | **Forrester Wave Leader (Q3 2026)**—agentless identity-based microsegmentation leveraging existing network switches as enforcement points for healthcare, OT, and IoT. | Starts at ~$10/device/mo (annual quote-based) | Guided lab PoC deployment (no self-serve free tier) | $1.3B acquisition valuation (IonQ) |
| **[Zero Networks](https://www.zeronetworks.com/)** | **Agentless microsegmentation with network-layer MFA**—single virtual stateless appliance, deploys in 1 hour, segments 90%+ in 90 days using native OS components. | Starts at ~$12/asset/mo (annual enterprise license) | 30-day guided PoC evaluation (discover service accounts & map lateral movement) | $250M–$500M valuation / ~$18M est. rev |
| **[ColorTokens Xshield](https://www.colortokens.com/)** | **Forrester Wave Leader (Q3 2026)**—micro-perimeters for IT, OT, IoT, and cloud workloads via agent, EDR-agent, or agentless Gatekeeper appliance. | Starts at ~$15/workload/mo (annual quote-based) | Tailored PoC / evaluation agreement via sales (no self-serve free tier) | ~$11M–$31M est. rev |

## 🔓 Open-Source GitHub Projects

- **[Tailscale](https://github.com/tailscale/tailscale)** [![GitHub_Stars](https://img.shields.io/github/stars/tailscale/tailscale?style=social&color=white)](https://github.com/tailscale/tailscale/stargazers)  
  **WireGuard-based Zero Trust mesh VPN and ACL microsegmentation**—creates an identity-aware peer-to-peer overlay network with declarative ACLs, tag-based workload isolation, and Tailscale SSH without opening inbound firewall ports. **Best for**: teams wanting simple, cross-platform Zero Trust network segmentation across laptops, servers, and cloud VMs.

- **[Istio](https://github.com/istio/istio)** [![GitHub_Stars](https://img.shields.io/github/stars/istio/istio?style=social&color=white)](https://github.com/istio/istio/stargazers)  
  **Service mesh with mTLS and L7 authorization policies**—enforces zero-trust service-to-service microsegmentation using SPIFFE identities, mutual TLS, and fine-grained `AuthorizationPolicy` rules via sidecar or Ambient Mesh. **Best for**: teams wanting application-layer (L7) microsegmentation in Kubernetes.

- **[Isovalent Cilium](https://github.com/cilium/cilium)** [![GitHub_Stars](https://img.shields.io/github/stars/cilium/cilium?style=social&color=white)](https://github.com/cilium/cilium/stargazers)  
  **eBPF-based Kubernetes network security and observability**—**identity-based policy enforcement** through Cilium's datapath; **Hubble** adds the deep visibility needed to understand, validate, and trust policies in real clusters. **Cilium 1.20** implements **ClusterNetworkPolicy (KCNP)** with Admin and Baseline tiers and `fromEntities: cluster-mesh` for multi-cluster policy aggregation. **Best for**: Kubernetes teams wanting identity-based microsegmentation with deep eBPF observability.

- **[Nebula](https://github.com/slackhq/nebula)** [![GitHub_Stars](https://img.shields.io/github/stars/slackhq/nebula?style=social&color=white)](https://github.com/slackhq/nebula/stargazers)  
  **Scalable overlay networking tool with Zero Trust host-level firewalling**—originally built at Slack, uses mutual-authentication certificates and encrypted Noise Protocol tunnels with group-based firewall rules to segment hosts across any cloud or on-prem network. **Best for**: organizations wanting a self-hosted, lightweight overlay network with built-in microsegmentation.

- **[Linkerd](https://github.com/linkerd/linkerd2)** [![GitHub_Stars](https://img.shields.io/github/stars/linkerd/linkerd2?style=social&color=white)](https://github.com/linkerd/linkerd2/stargazers)  
  **Ultralight, security-first Kubernetes service mesh**—provides automatic mTLS, identity-based `AuthorizationPolicy`, and server/route-level traffic segmentation with minimal resource overhead. **Best for**: Kubernetes teams seeking simple, low-overhead L7 microsegmentation.

- **[Tigera Calico](https://github.com/projectcalico/calico)** [![GitHub_Stars](https://img.shields.io/github/stars/projectcalico/calico?style=social&color=white)](https://github.com/projectcalico/calico/stargazers)  
  **Widely deployed open-source Kubernetes network security platform**—identity-aware, Kubernetes-native microsegmentation with **policy tiers**, **high-performance eBPF data plane**, egress/ingress gateways, DNS-based controls, and **Staged Network Policies** for dry-run validation before enforcement. **Best for**: platform teams running multi-tenant Kubernetes across cloud, on-prem, and edge.

- **[OpenZiti](https://github.com/openziti/ziti)** [![GitHub_Stars](https://img.shields.io/github/stars/openziti/ziti?style=social&color=white)](https://github.com/openziti/ziti/stargazers)  
  **Programmable Zero Trust overlay network and SDKs**—embeds Zero Trust microsegmentation directly into applications or via tunneler agents, eliminating open listening ports and enforcing identity-based service-level access. **Best for**: developers and architects embedding Zero Trust connectivity directly into apps and private networks.

- **[Antrea](https://github.com/antrea-io/antrea)** [![GitHub_Stars](https://img.shields.io/github/stars/antrea-io/antrea?style=social&color=white)](https://github.com/antrea-io/antrea/stargazers)  
  **Kubernetes CNI and network security powered by Open vSwitch**—provides Kubernetes NetworkPolicy, Antrea-native cluster-wide policies, and L7/egress controls. **Best for**: Kubernetes teams wanting an OVS-based CNI with rich network policy enforcement.

- **[Dwarak18/ZT-MicroSeg](https://github.com/Dwarak18/ZT-MicroSeg)** [![GitHub_Stars](https://img.shields.io/github/stars/Dwarak18/ZT-MicroSeg?style=social&color=white)](https://github.com/Dwarak18/ZT-MicroSeg/stargazers)  
  **Proof-of-concept Zero Trust microsegmentation engine**—features **passive device fingerprinting** and behavioral trust scoring to dynamically assign segments without active probing (Linux-only fingerprint agent). **Best for**: researchers exploring behavioral trust scoring—not production deployment.

**Frameworks for building custom systems**: For **multi-tenant Kubernetes microsegmentation with policy tiers**, **Tigera Calico** provides central guardrails, tenant autonomy, eBPF data plane, and staged policies for pre-enforcement validation . For **identity-based Kubernetes policy enforcement with deep observability**, **Isovalent Cilium** provides eBPF datapath enforcement and **Hubble** for validating policies before they break applications . For **agentless legacy/OT/IoT segmentation**, **Zero Networks** deploys in **1 hour**, segments **90%+ in 90 days**, and enforces **network-layer MFA** on systems that cannot run agents—accepting Linux integration caveats . **No open-source project matches Zero Networks' agentless deployment with automated policy generation** or **Illumio's hybrid coverage across data centers, endpoints, containers, and OT**—those are commercial platform capabilities .

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Agent-based vs. agentless vs. native controls are distinct enforcement models**: **Illumio** and **Akamai Guardicore** offer **agent-based** enforcement—very granular, closest to the workload, but **cannot cover IoT/OT/legacy OS devices** because agents do not run on them . **Zero Networks**, **ColorTokens**, and **Elisity** offer **agentless** enforcement—protects legacy, OT, and IoT, but **lacks direct endpoint visibility** for threat detection . **Prisma Cloud** and **ColorTokens** leverage **native cloud controls** (NSGs, IAM)—most flexible for cloud/serverless, but **Elisity, Zscaler, and Zero Networks do not support native hyperscaler controls** . Choose based on your asset mix, not just feature lists .
- **Zero Networks deploys in 1 hour with no agents**: One virtual stateless appliance—no software on protected assets, no network redesign, uses native OS components (IPTables, WFP, ACLs, NFTables) . **90%+ of the network segmented within 90 days** via automated policy creation from learned behavior, with **simulation mode** before enforcement . **Critical caveats**: **Linux integration can be fragile** if other products use iptables/nftables on the same host; **identity-based MFA cannot reliably identify end-users on non-Windows platforms**—browser popup fallback is reliable .
- **Illumio is a Forrester Wave Leader and Customer Favorite**: Rich mix of agent-based and agentless methods; automatically creates labels for policies; UI supports both access control and incident response . **Critical caveat**: pricing model may result in **higher costs for legacy workloads** . **OT/IoT support is on par but not as strong** as vendors with more direct focus .
- **Elisity leverages existing network hardware**: Uses the **entire network as a sensor**; supports extensive range of network hardware vendors—superior on-premises enforcement for healthcare, OT, and IoT . **Critical caveats**: **lack of direct endpoint visibility** lessens threat detection; **cloud-native (Kubernetes) strategy is not as mature**; **does not support native cloud controls** of hyperscalers .
- **Tigera Calico policy tiers separate guardrails from tenant intent**: Platform teams establish **central guardrails**; tenants get autonomy within those guardrails—reducing policy sprawl in multi-tenant Kubernetes . **Staged Network Policies** let you preview traffic impacts before enforcement—"dry run" security rules to ensure application uptime while locking down .
- **Cilium's ClusterNetworkPolicy (KCNP) is cluster-scoped and tiered**: **Admin tier** takes precedence over namespaced NetworkPolicy; **Baseline tier** acts as a default that namespaced policy can override . **`fromEntities: cluster-mesh`** aggregates identities into far fewer BPF policy-map entries—mesh-wide rules are cheaper at scale .
- **VMware NSX microsegmentation is hypervisor-embedded**: Security controls architected directly into the hypervisor—protects VM workloads, not containers or IoT . **vmware-nsx-security** MCP skill provides **21 tools** for DFW policies, security groups, VM tags, Traceflow, and IDPS—MIT licensed .

---

**Made for security architects, network engineers, and platform teams evaluating Zero Trust microsegmentation infrastructure.**  
Let's make microsegmentation choices more open, enforcement-aware, and honestly scoped.

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Zero-Trust-Microsegmentation&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Zero-Trust-Microsegmentation&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome Zero Trust Microsegmentation**! If you found this curated list helpful, please consider **starring**, **forking**, and **sharing** this repository with your network.

[![Sponsor](https://img.shields.io/badge/Sponsor-%E2%9D%A4-ea4aaa?style=for-the-badge&logo=github)](https://github.com/sponsors/ishandutta2007) — [Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)
