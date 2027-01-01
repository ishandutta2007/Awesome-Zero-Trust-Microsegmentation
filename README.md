# Awesome-Zero-Trust-Microsegmentation

## Top Zero Trust Microsegmentation Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on East-West Policy Enforcement, Agentless Segmentation & Self-Hosted Network Security*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Zero Trust Microsegmentation**. These tools enforce least-privilege network access between workloads—blocking lateral movement and ransomware spread by allowing only the traffic that is explicitly required—rather than relying on perimeter firewalls or flat VLANs.

**Examples** include Illumio, Akamai Guardicore, Zero Networks, ColorTokens, Elisity, Zscaler Microsegmentation, Tigera Calico, Isovalent Cilium, Palo Alto Prisma Cloud, VMware NSX, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **strong open-source presence at the Kubernetes and container layers**. **Tigera Calico** is the most widely deployed open-source Kubernetes network security platform—identity-aware, Kubernetes-native microsegmentation with policy tiers, egress/ingress gateways, and a high-performance eBPF data plane . **Isovalent Cilium** provides identity-based policy enforcement through eBPF, with **Hubble** adding the observability needed to validate and refine policies before enforcement . **Antrea** and **Istio** also appear in microsegmentation tooling lists with free plans . The gap versus SaaS is **agentless legacy/OT coverage and automated policy generation**—Zero Networks deploys in **1 hour** with **no agents**, segments **90%+ of the network within 90 days**, and uses **network-layer MFA** on systems that cannot run agents . Open-source Kubernetes tools require pods and CNI-compatible clusters; they do not protect legacy Windows, OT, or IoT devices.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Illumio](https://www.illumio.com/)**  
  **Forrester Wave Leader and Customer Favorite (Q3 2026)**—Breach Containment Platform provides segmentation and observability across **hybrid cloud, data centers, containers, endpoints, and OT** . **Strengths**: rich mix of **agent-based and agentless** methods; enriches asset and flow records with wide attributes and **automatically creates labels** for policies; UI supports both access control and incident response . **Customer feedback**: repeat customers cite **consistently high technical support quality** regardless of assigned personnel; executive leadership engagement is appreciated . **Critical caveat**: pricing model may result in **higher costs for legacy workloads** . **Best for**: large, heterogeneous environments focused on cyber resilience—accepting that agent-based enforcement does not cover IoT/OT/legacy OS devices .

- **[Zero Networks](https://www.zeronetworks.com/)**  
  **Agentless microsegmentation with network-layer MFA**—**one virtual stateless appliance**, no software on protected assets, **deploys in 1 hour** . **Automated policy creation**: builds rules from **learned network behavior**, with **simulation mode** to validate before enforcement—**90%+ of the network segmented within 90 days** . **Legacy and unmanaged device support**: full protection without agents—covers systems that cannot be patched, updated, or modified; **network-layer MFA** enforced on legacy systems, databases, and hard-to-protect assets . **No network redesign**: works over existing infrastructure using native OS components (IPTables, WFP, ACLs, NFTables) . **Performance**: not inline with traffic—negligible CPU/memory impact . **Customer feedback**: "Micro-segmentation is HARD… Zero Networks does not attempt to reinvent host-based firewalls"—leverages OS features with a single consistent platform . **Critical caveats**: **Linux integration can be fragile** if other products use iptables/nftables on the same host; **identity-based MFA cannot reliably identify end-users on non-Windows platforms**—fallback to browser popup is reliable . **Best for**: organizations wanting agentless segmentation of legacy, OT, and hybrid environments—accepting Linux integration caveats and non-Windows MFA limitations .

- **[Akamai Guardicore Segmentation](https://www.akamai.com/)**  
  **Forrester Wave Leader (Q3 2026)**—granular software-defined microsegmentation and ransomware defense; **east-west internal traffic** protection through segmentation—preventing lateral movement . **Deployment**: agent-based (Linux, Windows, web) and native cloud controls (NSGs/SGs) . **Best for**: organizations needing east-west microsegmentation alongside ZTNA—accepting that it is segmentation-first, not SASE-converged-first .

- **[ColorTokens Xshield](https://www.colortokens.com/)**  
  **Forrester Wave Leader (Q3 2026)**—micro-perimeters for network assets; **agentless Xshield Gatekeeper Appliance** can be deployed as a VM in the data center or standalone hardware on the shop floor for OT networks—serves as **default gateway** for all device communications, protecting IoT, OT, and legacy devices . **Deployment options**: own Xshield agent, existing **EDR agents**, or **multiple agentless modes**; leverages **native cloud controls** (Azure NSG, AWS IAM, GCP IAM) for cloud workloads and serverless . **Critical caveat**: **bug bounty program is not as robust** as others in Forrester evaluation . **Best for**: organizations needing broad deployment flexibility—agent, EDR-agent, or agentless—with native cloud control support .

- **[Elisity](https://www.elisity.com/)**  
  **Forrester Wave Leader (Q3 2026)**—leverages **existing network infrastructure as an enforcement tool** without rearchitecting or replacing hardware . **Strengths**: uses the **entire network as a sensor**; ingests external data for strong asset discovery; supports **extensive range of network hardware vendors**—superior on-premises enforcement for healthcare, OT, and IoT; **bidirectional integrations** with exposure management tools; **simple pricing model** differentiates it . **Critical caveats**: **lack of direct endpoint visibility** lessens threat detection and response compared with agent-based solutions; **cloud-native (Kubernetes) strategy is not as mature** as others; **does not support native cloud controls** of hyperscalers—uses agentless appliances for cloud . **Best for**: healthcare, OT, and IoT environments wanting to leverage existing network hardware—accepting weaker cloud-native and endpoint visibility .

- **[Zscaler Microsegmentation](https://www.zscaler.com/)**  
  **Agentless east-west segmentation for on-premises networks**—acquired **Airgap Networks in 2024**, adding agentless east-west segmentation to its SASE/ZTNA portfolio . **Forrester Wave evaluation**: Zscaler is a SASE/ZTNA vendor; its microsegmentation strategy leverages the Zero Trust Exchange . **Critical caveat**: **does not support native cloud controls** of hyperscalers—uses agentless appliances for cloud deployments . **Best for**: Zscaler customers wanting east-west segmentation integrated with their existing Zero Trust Exchange—accepting that it is an acquisition-based addition, not a native microsegmentation platform .

- **[Palo Alto Prisma Cloud](https://www.paloaltonetworks.com/prisma/cloud)**  
  **Identity-based microsegmentation at container and host levels**—**Layer 4 and Layer 7 distributed firewalls**; segments cloud networks using **workload and application identities instead of dynamic IP addresses** . **Network visibility and anomaly detection**: ingests traffic flow logs from multiple sources . **Cloud-native firewalling**: automatically models traffic flows between microservices and dynamically creates filters—allows valid connections, drops suspicious ones; **DNS security and URL filtering** . **Machine identity**: decouples workload identity from IP addresses—uses tags and metadata to assign logical identity for ID-based microsegmentation . **Best for**: organizations wanting microsegmentation integrated with CNAPP/CSPM—accepting that it is cloud-native focused, not legacy/OT .

- **[VMware NSX](https://www.vmware.com/)**  
  **Hypervisor-embedded distributed firewall (DFW) microsegmentation**—security controls architected directly into the hypervisor for consistent security across data center, cloud, and edge . **Compliance scope reduction**: isolates systems that store, process, or transmit sensitive data—reduces scope for **PCI DSS, HIPAA, GDPR, FedRAMP, SOC, CJIS, DISA, STIG** . **Tooling**: **vmware-nsx-security** MCP skill provides **21 tools** for DFW policies/rules, security groups, VM tags, **Traceflow** packet tracing, and IDPS—MIT licensed . **Version compatibility**: NSX 9.1/VCF 9.1, 9.0/VCF 9.0, 4.x/VCF 5.x, NSX-T 3.2/VCF 4.5—full feature support . **Best for**: VMware-centric organizations wanting microsegmentation at the hypervisor layer—accepting that it protects VM workloads, not containers or IoT .

## Open-Source GitHub Projects

- **[Tigera Calico](https://github.com/projectcalico/calico)**  
  **The most widely deployed open-source Kubernetes network security platform**—identity-aware, Kubernetes-native microsegmentation enforced at scale . **Policy tiers**: platform teams establish **central guardrails** while delegating policy administration to individual tenants—separating platform guardrails from tenant intent, reducing policy sprawl . **Consistent model**: applies one policy model across **VMs and containers**, on-premises, edge, and cloud through a single management plane powered by a **high-performance eBPF data plane** . **Gateways**: egress gateways provide stable egress IPs and auditable outbound traffic; ingress gateways built on **Kubernetes Gateway API** integrate with WAF; **DNS-based controls** prevent access to unauthorized services by name; **Cluster Mesh** connects clusters across sites and regions . **Visibility**: dynamic service and threat graph, in-product dashboards, dynamic packet capture . **Staged Network Policies**: preview traffic impacts and "dry run" security rules before enforcement—ensuring application uptime while locking down the cluster . **Best for**: platform teams running multi-tenant Kubernetes across cloud, on-prem, and edge—accepting that it requires a CNI-compatible cluster and does not protect legacy/OT/IoT .

- **[Isovalent Cilium](https://github.com/cilium/cilium)**  
  **eBPF-based Kubernetes network security and observability**—**identity-based policy enforcement** through Cilium's datapath; **Hubble** adds the deep visibility needed to understand, validate, and trust policies in real clusters . **Why Cilium goes beyond standard Kubernetes Network Policies**: identity forms the basis of enforcement; policies are applied through Cilium's datapath—not iptables; observability with Hubble lets you validate and refine policies before enforcement . **Cilium 1.20**: implements **ClusterNetworkPolicy (KCNP)**—cluster-scoped, tiered (Admin tier takes precedence over namespaced NetworkPolicy, Baseline tier acts as default that namespaced policy can override); selectors accept `matchExpressions` for set-based rules (`In`, `NotIn`, `Exists`) . **Cluster-mesh policy entity**: `fromEntities: cluster-mesh` matches as clusters join or leave the mesh—and aggregates identities into far fewer BPF policy-map entries, so mesh-wide rules are cheaper at scale . **Best for**: Kubernetes teams wanting identity-based microsegmentation with deep observability—accepting that it requires a CNI-compatible cluster and is not a legacy/OT solution .

- **[Antrea](https://github.com/antrea-io/antrea)**  
  **Kubernetes networking and security**—appears in microsegmentation tooling lists with free plans . **Best for**: Kubernetes teams wanting an alternative CNI with network policy enforcement—accepting a smaller ecosystem than Calico or Cilium .

- **[Istio](https://github.com/istio/istio)**  
  **Service mesh with authorization policies**—appears in microsegmentation tooling lists with free plans . **Best for**: teams wanting service-mesh-based microsegmentation—accepting that it is application-layer, not network-layer, and requires sidecar or ambient mesh .

### Additional Strong Open-Source Options

- **Dwarak18/ZT-MicroSeg** — Proof-of-concept Zero Trust microsegmentation engine with **passive device fingerprinting** and behavioral trust scoring—dynamically assigns segments without active probing . **Critical caveats**: **Linux only** for fingerprint agent (raw socket/Scapy); **no active scan or packet interception**—ARP cache reads may be stale; **proof of concept** with honest limitations . **Best for**: researchers exploring behavioral trust scoring—not production deployment .

**Frameworks for building custom systems**: For **multi-tenant Kubernetes microsegmentation with policy tiers**, **Tigera Calico** provides central guardrails, tenant autonomy, eBPF data plane, and staged policies for pre-enforcement validation . For **identity-based Kubernetes policy enforcement with deep observability**, **Isovalent Cilium** provides eBPF datapath enforcement and **Hubble** for validating policies before they break applications . For **agentless legacy/OT/IoT segmentation**, **Zero Networks** deploys in **1 hour**, segments **90%+ in 90 days**, and enforces **network-layer MFA** on systems that cannot run agents—accepting Linux integration caveats . **No open-source project matches Zero Networks' agentless deployment with automated policy generation** or **Illumio's hybrid coverage across data centers, endpoints, containers, and OT**—those are commercial platform capabilities .

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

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
