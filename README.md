# Datacenter Networking Technology Knowledge Database

A structured, in-depth knowledge base on datacenter networking, spanning the full interconnect hierarchy — from chip-level die-to-die interconnects (UCIe, HBM), through board-level fabrics (PCIe, CXL), to rack- and pod-scale networks (Ethernet, InfiniBand, RDMA), the optical layer (coherent optics, ROADMs, DCI, submarine, co-packaged optics), the switching silicon and AI fabrics, and the vendor landscape, future roadmaps, and sustainability constraints that bound the whole field.

## Executive Summary

Datacenter networking has been transformed from supporting plumbing into a first-order determinant of performance and economics, driven above all by the rise of AI and HPC workloads whose synchronized, all-to-all, latency-sensitive collective communication demands lossless, ultra-low-latency, ultra-high-bandwidth fabrics. This database treats the entire interconnect hierarchy as a single subject, because in the AI era it has effectively become one: a single training step touches every layer, from HBM-attached GPU memory, across NVLink within a node, across InfiniBand or RoCE between nodes, over optical DCI between regions. Understanding any one layer in isolation is no longer sufficient.

The database is organized as a progression from the inside out and from the physical to the strategic. It begins with the strategic context and the protocol stack, descends to the chip-level interconnects (PCIe, CXL, UCIe), rises through the rack-level fabrics (Ethernet, InfiniBand, RDMA), traverses the optical layer in depth (fundamentals, coherent, switching, DCI, co-packaged optics), examines the switching silicon and the AI fabric architectures that integrate everything, and concludes with the operational disciplines (network OS, lossless-fabric deployment, storage, security, virtualization, telemetry), the transceiver market, the vendor landscape, the future roadmaps, and the power and sustainability constraints.

Throughout, a set of structural tensions recurs: Ethernet versus InfiniBand for AI; electrical versus optical interconnect; merchant silicon versus custom ASIC; and proprietary versus open standards (NVLink versus UALink, InfiniBand versus Ethernet, integrated optical systems versus disaggregated open line systems). These tensions are the competitive and strategic expression of the underlying technology trajectories, and tracing them is one of the database's organizing themes. Several of them have partly resolved since this database was first written — Ethernet passed InfiniBand in AI back-end networks and began moving into the scale-up domain, co-packaged optics reached volume production, and 1.6 Terabit Ethernet was ratified — and the resolutions are more interesting than either camp predicted, because winning the protocol argument turned out not to be the same as winning the market. The update sections at the end of this README summarize what moved and when.

The intended audience spans engineers, architects, product and strategy professionals, and technically inclined investors who need a coherent, in-depth, cross-referenced reference on datacenter networking technology — one that connects the physics of a modulator to the economics of a hyperscaler's fabric, and the architecture of a switch ASIC to the strategy of the companies that build it.

## Table of Contents

1. **[Overview and Strategic Context](01_overview_and_strategic_context.md)** — What datacenter networking encompasses, the AI inflection, the scale of hyperscale networks, the interconnect hierarchy, standards bodies, market size, and the key technology tensions.
2. **[OSI Model and Datacenter Protocol Stack](02_osi_model_and_datacenter_protocol_stack.md)** — The protocol stack layer by layer, with datacenter-specific implementations, and how the layers co-design into a lossless AI fabric; overlays (VXLAN, GENEVE).
3. **[PCIe Deep Dive](03_pcie_deep_dive.md)** ⭐ — PCIe architecture, generations 1–7 and the PCIe 8.0 draft, the three-layer protocol stack, power management, datacenter roles and bottlenecks, and the ecosystem.
4. **[CXL Deep Dive](04_cxl_deep_dive.md)** ⭐ — Compute Express Link: origins, the three sub-protocols, device types, memory pooling and switching, fabric/peer-to-peer (3.0/3.1), the 4.0 generation, deployment status, the competitive landscape, and the software stack.
5. **[UCIe and Die-to-Die Interconnects](05_ucie_and_die_to_die_interconnects.md)** ⭐ — Chiplets and the need for die-to-die interconnect, UCIe, the proprietary fabrics (EMIB, Foveros, Infinity Fabric, NVLink-C2C, CoWoS, SoIC), and HBM.
6. **[Ethernet Fundamentals and Datacenter](06_ethernet_fundamentals_and_datacenter.md)** ⭐ — Ethernet history, the full speed-standard family (100G–1.6T), the physical layer, datacenter topologies, and congestion management (PFC, DCQCN, HPCC, Swift, Ultra Ethernet).
7. **[InfiniBand Deep Dive](07_infiniband_deep_dive.md)** ⭐ — InfiniBand history and the Mellanox acquisition, generations, architecture, the NVIDIA AI fabric products, and the InfiniBand-versus-Ethernet comparison.
8. **[RDMA and RoCE](08_rdma_and_roce.md)** — RDMA fundamentals, RoCE/iWARP/Soft-RoCE, the programming model, MPI and collectives, NVMe-oF, and RoCEv2 deployment.
9. **[Optical Networking Fundamentals](09_optical_networking_fundamentals.md)** ⭐ — The physics of light in fiber, fiber types, amplifiers, modulators, receivers, and WDM.
10. **[Coherent Optical and Transceiver Ecosystem](10_coherent_optical_and_transceiver_ecosystem.md)** ⭐ — Coherent DSP, modulation formats, FEC, form factors and MSAs, ZR/ZR+, DSP vendors, and open optical networking.
11. **[Optical Switching and ROADM](11_optical_switching_and_roadm.md)** — ROADM, WSS, OXC, OCS, silicon-photonic switches, and vendors.
12. **[DCI, Metro, Long-Haul, and Submarine](12_datacenter_interconnect_and_subsea.md)** — The DCI reach continuum, OTN, FlexE, metro/long-haul DWDM, and submarine cable systems.
13. **[Co-Packaged Optics and LPO](13_co_packaged_optics_and_lpo.md)** ⭐ — The bandwidth-power crisis, LPO, CPO architectures and optical engines, the laser challenge, products, what has actually shipped, and the liquid-cooled pluggable alternative (XPO).
14. **[Network Switching ASICs](14_network_switching_asics.md)** ⭐ — Switch-ASIC architecture (fabric, traffic management, pipeline, TCAM, SerDes) and the vendor portfolios.
15. **[AI Networking and HPC Fabric](15_ai_networking_and_hpc_fabric.md)** ⭐ — Training communication patterns, scale-up vs. scale-out, the NVIDIA/AMD/Intel/Google/AWS/Meta architectures, collective algorithms, and multi-plane fabrics with MRC.
16. **[Network OS, SDN, and Programmability](16_network_os_sdn_and_programmability.md)** — Traditional and open NOSes, SDN, intent-based networking, P4, gNMI/OpenConfig, and verification.
17. **[Lossless RoCEv2 Fabric Deployment](17_roce_and_lossless_fabric_deployment.md)** — The operational craft of designing and tuning lossless AI fabrics (PFC, ECN, DCQCN, ECMP), and InfiniBand operations.
18. **[Storage Networking](18_storage_networking.md)** — Fibre Channel, iSCSI, NVMe-oF, distributed storage, storage for AI training and inference, and composable disaggregated infrastructure.
19. **[Network Security and Zero Trust](19_network_security_and_zero_trust.md)** — Zero trust, micro-segmentation, DDoS, MACsec/IPsec, post-quantum cryptography, DPU security offload, BGP security, and supply-chain security.
20. **[Network Virtualization and Overlay](20_network_virtualization_and_overlay.md)** — VXLAN/EVPN, GENEVE, SRv6/MPLS, NSX, eBPF/XDP, and Kubernetes CNI.
21. **[400G/800G/1.6T Transceiver Market](21_400g_800g_1pt6t_transceiver_market.md)** — Market sizing and growth, the transceiver market by speed generation through 3.2T/448G, the supplier landscape, and the technology trends.
22. **[Network Telemetry and Observability](22_network_telemetry_and_observability.md)** — INT, streaming telemetry, sFlow/IPFIX, BMP, AIOps, and eBPF observability.
23. **[Vendor Landscape and Competitive Analysis](23_vendor_landscape_and_competitive_analysis.md)** ⭐ — Deep profiles of Cisco, Arista, Juniper (now HPE Networking), NVIDIA, Broadcom, Marvell, Ciena, Nokia (including the acquired Infinera), Lumentum, and Coherent, with market-share summaries and the 2025–2026 consolidation waves.
24. **[Future Roadmaps and Emerging Technologies](24_future_roadmaps_and_emerging_technologies.md)** ⭐ — What has already landed as of December 2026, electrical scaling to 400G per lane, next-gen coherent, switch-ASIC roadmaps, the 100K-GPU challenge, UALink and scale-up Ethernet (ESUN/SUE), scale-across, photonic computing, quantum, 6G, and memory-semantic networking.
25. **[Sustainability, Power, and Cooling](25_sustainability_power_and_cooling.md)** — Networking's power share, AI escalation, CPO/LPO savings, liquid cooling, 800 VDC power delivery and the 1 MW rack, carbon, and efficiency metrics.
26. **[Glossary](26_glossary.md)** — Cross-referenced acronyms and terms.
27. **[Chinese Simplified Translation (简体中文翻译)](27_chinese_simplified_translation.md)** — A complete Simplified Chinese translation of the entire database in one file. Section 27.*N* translates File *N* (27.0 is this README), and each section links back to its authoritative English source.
28. **Executive Overview (PDF): [English](28_executive_overview_en.pdf) · [Chinese (中文高管速览)](28_executive_overview_zh.pdf)** — A 66-page illustrated briefing, with 13 technical drawings, that condenses all 26 chapters for fast learning: key conclusions and numbers, one topic per page, vendor and market analysis, a 2027 watch list, questions for decision-makers, a self-test, and a glossary. Page numbers match across the two editions.

(⭐ denotes a primary, maximum-depth chapter.)

## How to Navigate

**For newcomers**, a recommended reading order:
1. Start with **File 01** (strategic context) and **File 02** (the protocol stack) for the conceptual map.
2. Read **File 09** (optical fundamentals) for the physics background that much of the rest assumes.
3. Read **File 06** (Ethernet) and **File 07** (InfiniBand) for the two great rack-level fabric families, then **File 08** (RDMA) for the transport beneath them.
4. Read **File 15** (AI networking) as the synthesis that ties the fabrics together for the AI use case.
5. Branch into the areas of interest: chip-level (Files 03–05), optical depth (Files 10–13), silicon (File 14), operations (Files 16–22), and strategy/future (Files 23–25).

**For depth on a specific technology**, go directly to its chapter; each is cross-referenced to related chapters.

**For the competitive and strategic picture**, read Files 01, 15, 23, and 24 together.

## Methodology and Status

This database synthesizes publicly available technical knowledge on datacenter networking as of its last update, organized into a coherent, cross-referenced reference. It emphasizes technical depth and roadmap detail, and it favors full prose with tables and worked explanations over bullet outlines. Specific figures (speeds, dates, market shares, product details) reflect the state of the field as of the last update and the published roadmaps current at that time; readers should verify rapidly changing specifics (particularly product roadmaps and market shares) against primary sources.

**Last updated:** 2026-12-30

### What Changed in the December 2026 Update

This update did three things: it merged the August 2026 refresh, which had been written but never merged into the main branch; it brought the content forward to the end of 2026; and it corrected factual errors found in a full read-through of all 26 chapters.

**What is new since August:**

| Item | August status | December 2026 status |
|---|---|---|
| 1.6T Ethernet | IEEE 802.3dj in draft | **Approved 9 December 2026** as IEEE Std 802.3dj-2026; over one million 1.6T switch ports shipped in Q3; 400G/lane work begun as P802.3dv (Files 06, 21, 24) |
| Ultra Ethernet | Specification 1.0 | **Specification 1.1, October 2026**: in-network collectives, programmable congestion management, scale-up headers (Files 06, 24) |
| AI transport | RoCEv2, Spectrum-X, or UET | A fourth option, **MRC**, from OpenAI, Microsoft, and their suppliers, with multi-plane fabrics that reach 100,000+ GPUs in two switch tiers (Files 08, 15, 17) |
| UALink | Native switch silicon expected late 2026 | **Not shipped**; Marvell dropped its native UALink switch in December. AMD's Helios runs UALink over Ethernet (Files 15, 24) |
| Scale-up Ethernet | Workstream launched | **ESUN 1.0 published March 2026**; first volume switch shipments in Q3 (Files 06, 24) |
| Co-packaged optics | Described as shipping from Broadcom and NVIDIA | **Corrected**: NVIDIA is in volume production; Broadcom's Davisson was still sampling. The XPO liquid-cooled pluggable emerged as a rival (File 13) |
| Accelerators | Vera Rubin and Helios announced | **Both shipping**; Google split its TPU into 8t and 8i with different topologies; AWS Trainium added (Files 11, 15) |
| Lasers and optics M&A | InP supply constraint | NVIDIA invested $4B in Lumentum and Coherent; **Marvell agreed to buy Lumentum (~$115B)** (Files 21, 23) |
| NVIDIA networking | ~$31B in fiscal 2026 | **Over $21B in one quarter** (ended October 2026) (Files 01, 23) |
| Transceiver market | +60–65% forecast for 2026 | LightCounting raised its Ethernet transceiver forecast to **+120%** (File 21) |
| Coherent pluggables | 800G-ZR+ | **OIF 1600ZR published September 2026** (File 10) |
| Post-quantum | Emerging requirement | **CNSA 2.0 procurement rule takes effect 1 January 2027** (File 19) |

**Corrections to errors in earlier editions** (the most significant ones):

- **Energy per bit of optics (Files 13, 25):** pluggable and co-packaged links were understated by a factor of about three. The chapters now use NVIDIA's published figures for a 1.6T port: about 30 W pluggable (~19 pJ/bit) against about 9 W co-packaged (~5.6 pJ/bit).
- **What those optics figures include (Files 13, 24), corrected 30 December:** the 30 W is entirely inside the pluggable module (DSP about 20 W, lasers about 10 W). An earlier version said it included the switch-side SerDes. Source: [NVIDIA on co-packaged optics](https://developer.nvidia.com/blog/scaling-ai-factories-with-co-packaged-optics-for-better-power-efficiency/).
- **Metro and long-haul latency (Files 01, 12), corrected 30 December:** campus and metro links take 5–400 µs one way, not "tens of microseconds"; light needs about 5 µs per kilometer of fiber, so 80 km alone takes 400 µs.
- **Switch buffer sizes (File 14), corrected 30 December:** high-bandwidth switch chips were said to have under 50 MB of buffer, which was true only of older generations. Tomahawk 5 has 165 MB ([Arista](https://arista.com/assets/data/pdf/Whitepapers/7060X6-Series-AI-Networking-at-800G-White-Paper.pdf)), and deep-buffer Jericho2 has 8 GB, not hundreds of MB ([Broadcom](https://docs.broadcom.com/doc/88690-PB100)).
- **PCIe (File 03):** FLITs are 256 bytes, not 242. The PCIe 8.0 draft dates were wrong.
- **Switch silicon (File 14):** wrong capacities for Tomahawk 4, Trident 4, Teralynx, and Cisco Q100/Q200; Cisco's G100 and G200 are switch chips, not coherent DSPs.
- **AI systems (Files 07, 15):** the DGX H100 has eight 400G compute NICs, not four; Meta's Research SuperCluster used InfiniBand, not RoCE; TPU v4 link bandwidth was understated fourfold.
- **RDMA and RoCE (Files 08, 17):** DCQCN timers are microseconds, not milliseconds; RoCEv2 carries no GRH; ReduceScatter is the first half of a ring AllReduce, not the second.
- **Ethernet and optics (Files 06, 09, 10, 23):** 100GBASE-LR4 uses the LAN-WDM grid; 400ZR's 80–120 km reach is over an amplified span; the Acacia and Marvell DSP names were mixed up; the reach of 800G on one wavelength was overstated (now about 1,000 km, not 2,000–3,000 km).
- **CXL (File 04):** NVIDIA's H100 is not a CXL device; Samsung's and SK hynix's module names were swapped.
- **Acquisitions (Files 21, 23, 24):** Lumentum, not Coherent, bought NeoPhotonics; Microsoft, not Corning, bought Lumenisity.

**Principal sources for this update:** [IEEE 802.3dj approval](https://mediasat.info/en/2026/12/11/ieee-approves-1-6-tbs-ethernet-standard/) · [IEEE 400 Gb/s per lane](https://www.ieee802.org/3/400GPL/) · [Ultra Ethernet 1.1](https://www.vlsi.kr/en/ultra-ethernet-1-1-scale-up-ufh-inc-en/) · [OCP ESUN 1.0](https://www.opencompute.org/news/the-ocp-esun-10-specification-has-been-released/) · [UALink 2.0](https://www.theregister.com/on-prem/2026/04/07/ualink-delivers-20-spec-before-v-10-silicon-ships/5228485) · [OpenAI on MRC](https://openai.com/index/mrc-supercomputer-networking/) · [NVIDIA Q3 FY2027 release](https://www.sec.gov/Archives/edgar/data/1045810/000104581026000088/q3fy27pr.htm) and [earnings call](https://www.fool.com/earnings/call-transcripts/2026/11/18/nvidia-nvda-q3-2027-earnings-call-transcript/) · [AMD Q3 2026 remarks](https://newsroom.amd.com/documents/2026/11/84f4476b-f064-4f0f-957c-fe484853e178.pdf) · [Broadcom FY2026 results](https://www.sec.gov/Archives/edgar/data/0001730168/000173016826000089/avgo-11012026x8kxex99.htm) · [Marvell Q3 FY2027 call](https://stockanalysis.com/stocks/mrvl/transcripts/740045-q3-2027/) · [Marvell–Lumentum announcement](https://investor.marvell.com/news-events/press-releases/detail/1040/marvell-and-lumentum-to-combine-creating-a-category-leader-in-ai-connectivity) · [Cisco Q1 FY2027 slides](https://s21.q4cdn.com/812015656/files/doc_earnings/2027/q1/presentation/Q1-27-Earnings-Slides.pdf) · [Arista Q3 2026 release](https://www.sec.gov/Archives/edgar/data/0001596532/000159653226000252/ex991q326-earningsrelease.htm) · [Ciena FY2026 results](https://investor.ciena.com/news/news-details/2026/Ciena-Reports-Fiscal-Fourth-Quarter-2026-and-Year-End-Financial-Results/default.aspx) · [IDC Ethernet switch tracker, Q3 2026](https://www.idc.com/resource-center/blog/ethernet-switch-market-surges-51-4-to-22-3b-in-3q26-as-ai-infrastructure-demand-drives-record-datacenter-spending/) · [Dell'Oro Q3 2026, as reported](https://www.kad8.com/network/ai-ethernet-switch-rankings-nvidia-and-celestica-tie-for-first/) · [LightCounting, September 2026](https://www.lightwaveonline.com/home/news/55410716/ethernet-optical-transceiver-set-to-grow-120-in-2026) · [CPO shipment status and power](https://thecapitalatlas.substack.com/p/twenty-one-watts-saved-one-engine) · [XPO MSA](https://www.arista.com/en/company/news/press-release/23697-pr-20260311) · [OIF 1600ZR](https://www.oiforum.com/oif-releases-critical-1600zr-coherent-interface-ia-doubling-capacity-per-wavelength-for-data-center-interconnects/) · [Google TPU 8](https://blog.google/innovation-and-ai/infrastructure-and-cloud/google-cloud/eighth-generation-tpu-agentic-era/) · [Kyber delay report](https://www.cnbc.com/2026/07/06/nvidia-kyber-rack-system-delays-manufacturing-taiwan-rubin-chips-.html) · [HBM shares, Q3 2026](https://www.koreatimes.co.kr/business/tech-science/20261213/gap-between-sk-samsung-in-hbm-market-share-narrows-to-single-digits) · [FCC submarine cable order](https://docs.fcc.gov/public/attachments/DOC-422585A1.pdf)

Some items rest on secondary reporting because the primary document was unavailable or paywalled, notably the analyst figures from Dell'Oro, LightCounting, and Counterpoint, the UEC 1.1 details, and the reported Kyber delay. Company revenue figures come from the companies' own filings and releases, except Broadcom's full-year AI revenue, which comes from a summary of its earnings call.

### What Changed in the August 2026 Update

The August refresh turned many projections into confirmed facts and added several topics. Items later superseded are covered in the December section above.

- **Confirmed or closed:** UEC 1.0 (June 2025); UALink 200G 1.0 (April 2025); PCIe 7.0 (June 2025); CXL 4.0 (November 2025); 102.4T switch silicon; HBM4 mass production; Ethernet passing InfiniBand in AI back-end networks (2025); HPE–Juniper (July 2025); Nokia–Infinera (February 2025).
- **Topics added:** scale-up Ethernet (Files 06, 24); scale-across fabrics (Files 12, 14, 24); post-quantum cryptography (File 19); 800 VDC power and the 1 MW rack (File 25); 448G signaling and 3.2T optics (Files 21, 24); Vera Rubin, Helios, and Ironwood (Files 07, 14, 15); transceiver market sizing (Files 01, 21); the 2026 subsea buildout (File 12).

**Future additions under consideration:** an expanded standalone index, deeper worked examples and case studies, and periodic refresh of the roadmap and market-share data as the field evolves.
