# RDMA, RoCE, iWARP, and High-Performance Transport Protocols

## Introduction: Moving Data Without the CPU

Remote Direct Memory Access (RDMA) is the technology that makes high-performance distributed computing possible. Its premise is deceptively simple: let one computer read or write the memory of another computer directly, without involving the remote CPU, without copying data through kernel buffers, and without the latency and overhead of the traditional sockets-and-kernel networking stack. The consequences are profound — sub-microsecond message latency, near-zero CPU overhead for data movement, and the ability to scale collective communication across thousands of accelerators. RDMA is the transport beneath InfiniBand (File 07), beneath the Ethernet AI fabrics (File 06), and beneath modern storage (File 18). This chapter examines RDMA itself, its three Ethernet/IP incarnations (RoCE, iWARP, Soft-RoCE), the programming model, the collective-communication libraries built atop it, and the operational realities of deploying RDMA fabrics.

## RDMA Fundamentals

```mermaid
flowchart LR
  subgraph S["Sender host"]
    AppS["Application (user space)"] -->|"post Work Request (kernel bypass)"| RN1["RDMA NIC"]
    MemS["App memory (registered)"] -.->|"DMA, zero-copy"| RN1
  end
  RN1 ==>|"RDMA Write over fabric"| RN2
  subgraph R["Receiver host"]
    RN2["RDMA NIC"] -.->|"DMA direct to memory"| MemR["App memory (no CPU, no copy)"]
  end
```

*Figure 8.1 — RDMA's three superpowers: kernel bypass (app talks straight to the NIC), zero-copy (NIC DMAs directly to/from registered app memory), and one-sided transfer (the remote CPU is never involved). This yields sub-microsecond latency and near-zero CPU overhead — and is why a congestion drop, which forces retransmission, is so costly (File 17).*

The classic networking stack — application, sockets, TCP/IP, kernel, NIC — imposes three costs that RDMA eliminates. First, **CPU involvement**: every packet traverses the kernel, consuming CPU cycles for protocol processing, interrupt handling, and context switches. Second, **memory copies**: data is copied from application buffers to kernel socket buffers to NIC buffers (and the reverse on receive), consuming memory bandwidth. Third, **latency**: the journey through the kernel stack adds microseconds. For a web server these costs are tolerable; for a 10,000-GPU training job exchanging gradients every few milliseconds, they are fatal.

RDMA eliminates all three through three mechanisms:
- **Kernel bypass**: the application communicates directly with the NIC from user space, via memory-mapped queues, with no system calls on the data path.
- **Zero-copy**: the NIC DMAs data directly between application memory and the wire, with no intermediate copies.
- **One-sided operations**: RDMA Read and RDMA Write transfer data to/from remote memory without the remote CPU participating at all — the remote NIC handles the transfer autonomously.

The RDMA programming interface is the **verbs API**, exposed in Linux via **libibverbs**. The cost RDMA imposes in exchange is **memory registration**: before the NIC can DMA to or from a buffer, that buffer must be registered (pinned in physical memory and given access keys), an operation with non-trivial overhead that well-designed applications amortize through registration caching. The RDMA model originated with InfiniBand and was standardized broadly by the RDMA Consortium; its semantics now span InfiniBand, Ethernet, and emerging optical fabrics.

## RoCE — RDMA over Converged Ethernet

**RoCE** brings InfiniBand's RDMA transport to Ethernet, allowing organizations to run RDMA over their existing Ethernet infrastructure rather than deploying a separate InfiniBand network. It exists in two versions:

- **RoCEv1** encapsulates the InfiniBand transport directly in an Ethernet frame (EtherType 0x8915). It operates only at Layer 2 — within a single broadcast domain / subnet — because it has no IP header and therefore cannot be routed. This limited its usefulness in large fabrics.

- **RoCEv2**, the version used everywhere today, encapsulates the InfiniBand transport inside a **UDP/IP** packet (destination UDP port **4791**). Because it has an IP header, RoCEv2 is **routable** across a Layer 3 Clos fabric, making it suitable for large datacenter networks. A RoCEv2 packet carries the IP and UDP headers, then InfiniBand's **BTH (Base Transport Header)**, then the RDMA payload; the IP header takes over the role of the **GRH (Global Routing Header)** that RoCEv1 and routed InfiniBand use. The InfiniBand transport semantics — Reliable Connection queue pairs, RDMA Read/Write/Atomic, the same verbs API — operate unchanged over the Ethernet physical and IP network layers.

RoCEv2's promise is "InfiniBand RDMA on Ethernet hardware," but it inherits Ethernet's best-effort nature, so it requires the lossless machinery (PFC) and congestion control (DCQCN, HPCC, etc.) of File 06 to perform well. The UDP source port is deliberately varied per flow to provide entropy for the fabric's ECMP load balancing — though, as File 17 discusses, RDMA's tendency to use a single queue pair (and thus a single 5-tuple) for bulk transfers undermines this, creating the "elephant flow" load-imbalance problem.

## iWARP — RDMA over TCP

**iWARP (internet Wide Area RDMA Protocol)** takes a different approach: it layers RDMA semantics on top of **TCP** (via the MPA, DDP, and RDMAP protocol layers). Because it runs over TCP, iWARP inherits TCP's reliability and congestion control, so it does **not** require a lossless fabric (no PFC needed) and works over ordinary routed networks, including the wide-area internet. The trade-off is **higher latency** than RoCE — TCP processing, even when offloaded to the NIC, adds overhead — and a more complex NIC implementation. iWARP found adoption in storage and some enterprise contexts (Chelsio and Intel were notable iWARP NIC vendors; Marvell's FastLinQ supports it), but it lost the AI/HPC fabric battle to RoCEv2 and InfiniBand, which deliver lower latency. iWARP's principal appeal — robustness over lossy, routed networks without special fabric configuration — remains relevant where a lossless fabric is impractical.

## Soft-RoCE and Software RDMA

**Soft-RoCE (rxe)** is a software implementation of RoCE in the Linux kernel that runs over an ordinary Ethernet NIC, without RDMA hardware. It implements the RoCE protocol in software, so it has none of the performance benefits of true RDMA (the CPU does the work, with copies and kernel involvement), but it lets developers write and test RDMA applications, and lets systems interoperate with RDMA peers, without dedicated hardware. Soft-RoCE is invaluable for development, continuous integration, and education, and it provides a fallback path for nodes lacking RDMA NICs.

## The RDMA Programming Model

Programming RDMA directly involves a specific sequence of operations:
1. **Memory registration**: the application registers buffers, pinning them and obtaining a **local key (lkey)** for local access and a **remote key (rkey)** that it shares with peers to authorize their RDMA access to those buffers.
2. **Queue pair creation and connection**: the application creates queue pairs and establishes connections (for RC), exchanging the necessary addressing and key information out of band.
3. **Posting work requests**: the application posts Work Requests (WRs) — RDMA Write, RDMA Read, Send, Receive, Atomic — to the send or receive queue.
4. **Completion polling**: the application polls the Completion Queue to detect when operations finish, avoiding interrupt latency.

Writing directly to verbs is powerful but laborious, so most applications use higher-level abstractions. **libfabric (the OpenFabrics Interfaces, OFI)** is a portable abstraction layer over verbs and other RDMA/networking providers, presenting a consistent API that can target InfiniBand verbs, RoCE, iWARP, shared memory, or vendor-specific transports — insulating applications from the underlying fabric. **UCX (Unified Communication X)** is another widely used abstraction (below).

## MPI and Collective Communication over RDMA

```mermaid
flowchart LR
  G0["GPU0"] -->|"chunk"| G1["GPU1"]
  G1 -->|"chunk"| G2["GPU2"]
  G2 -->|"chunk"| G3["GPU3"]
  G3 -->|"chunk"| G0
```

*Figure 8.2 — Ring AllReduce: each GPU passes a reduced chunk to its neighbor around the ring; after 2(N-1) steps every GPU holds the full reduced result. Bandwidth-optimal for large tensors. In-network reduction (SHARP/NVLS, File 15) instead reduces in the switch, halving the data movement and removing the O(N) ring latency.*

The dominant programming model for HPC and much of AI distributed computing is **MPI (Message Passing Interface)**, implemented by **OpenMPI**, **MVAPICH2**, and others. MPI runs over RDMA through transport layers such as **UCX (Unified Communication X)**, which automatically selects the best available transport — InfiniBand verbs, RoCEv2, shared memory for intra-node, or others — based on the topology, and which is used not only by OpenMPI but by distributed frameworks including Spark and TensorFlow. UCX abstracts the messy details of transport selection and optimization, presenting a clean point-to-point and one-sided communication API.

The operations that matter most for AI and HPC are **collective communications** — operations involving all (or a group of) participants:
- **AllReduce**: every participant contributes a value (e.g., a gradient tensor), the values are combined (typically summed), and every participant receives the result. This is the dominant operation in data-parallel training (gradient synchronization).
- **AllGather**: every participant's data is gathered and distributed to all (used in tensor-parallel and sharded-optimizer schemes).
- **ReduceScatter**: the reduction is computed and the result scattered in pieces to participants — the first half of a ring AllReduce (the AllGather is the second).
- **AllToAll**: every participant sends distinct data to every other (the defining operation of Mixture-of-Experts routing).
- **Broadcast** and **Reduce**: one-to-all and all-to-one.

The efficiency of these collectives depends on the algorithm. **Ring AllReduce** achieves near-optimal bandwidth efficiency (each participant's link carries roughly the minimum necessary data) and is preferred for large messages; **tree** and **recursive-halving/doubling** algorithms achieve lower latency for small messages. The libraries that implement these for accelerators are critical: **NCCL (NVIDIA Collective Communications Library)** is the dominant one for NVIDIA GPUs, implementing ring, tree, and **NVLS (NVLink SHARP)** algorithms and exploiting NVLink, NVSwitch, and InfiniBand SHARP for in-network reduction; **RCCL** is AMD's equivalent for ROCm; **oneCCL** is Intel's. These libraries, and the collective algorithms they embody, are examined in depth in File 15.

## RDMA for Storage: NVMe-oF

RDMA is transformative for storage as well as compute. **NVMe-oF (NVMe over Fabrics)** carries the NVMe storage protocol's submission/completion queue model over a network fabric, and **NVMe/RDMA** maps NVMe queues directly onto RDMA queue pairs, achieving remote-storage latencies that approach local NVMe. The latency comparison is stark: **NVMe/RDMA over RoCEv2** achieves under ~20 µs for a 4 KB read; **NVMe-oF over InfiniBand** can be under ~10 µs; while **NVMe/TCP** (NVMe over ordinary TCP, no RDMA) is around ~100 µs. RDMA's order-of-magnitude latency advantage for remote storage is what makes storage disaggregation — separating compute from storage capacity across a fast fabric — practical without crippling performance. File 18 covers storage networking in full.

## Congestion and the RDMA Loss Catastrophe

The defining operational challenge of RDMA over Ethernet is that **packet loss is catastrophic** for the Reliable Connection transport. When a packet is dropped, the RC transport must retransmit — and in the basic go-back-N scheme, it retransmits from the last acknowledged sequence number, potentially re-sending a large amount of data and destroying throughput. (Modern NICs implement selective retransmission and improved loss recovery, but loss remains far more expensive than for TCP, which was designed around it.) This is why RoCEv2 fabrics must be **lossless**: a single congestion drop can cripple a flow.

Losslessness is achieved with **PFC**, but PFC's pathologies (head-of-line blocking, congestion spreading, deadlock — File 06) mean PFC must be a last resort. The primary defense is **congestion control** that keeps queues short enough that PFC rarely fires: **DCQCN** (ECN-based), **HPCC** (telemetry-based), **Timely/Swift** (delay-based). The interaction of FEC (preventing corruption loss), PFC (preventing congestion loss), and congestion control (preventing PFC from firing) is the delicate co-design that File 02 introduced and File 17 operationalizes.

## RoCEv2 Deployment Best Practices

Deploying a production RoCEv2 fabric well requires attention to numerous details (elaborated in File 17):
- **Traffic isolation**: place RDMA traffic on a dedicated priority/VLAN with PFC enabled for that class only, isolating it from lossy best-effort traffic.
- **ECN marking thresholds**: configure switch WRED/ECN to begin marking at a moderate buffer occupancy (e.g., 20–30%) so DCQCN reacts before buffers fill and PFC triggers.
- **DCQCN parameter tuning**: tune the rate-reduction timer, byte-reset counter, rate-increase parameters, alpha-update frequency, minimum rate, and additive/hyperactive increase to the cluster's scale and message-size distribution.
- **PFC safety**: enable PFC watchdogs to detect and break stuck-PFC conditions, and design topology and routing to be free of cyclic buffer dependencies (deadlock-free).
- **Monitoring**: watch the RDMA NIC counters that reveal fabric health — **out_of_buffer** (backpressure/receiver-not-ready events), **out_of_sequence** (reordering), and **duplicate_requests** (retransmission indicators) — and alert on PFC storms and rising tail latency.

These practices are what separate a RoCEv2 fabric that approaches InfiniBand performance from one that collapses under the synchronized bursts of large-scale training. The difficulty of getting them right at scale is, candidly, one of InfiniBand's enduring advantages — InfiniBand delivers losslessness and low latency with far less tuning — and it is the gap that the Ultra Ethernet Consortium and NVIDIA's Spectrum-X are each trying to close.

## Extended Deep Dive: Memory Registration and Its Costs

The one significant overhead that RDMA imposes — memory registration — deserves elaboration because it shapes how RDMA applications are written and where their performance limits lie. Before a NIC can DMA to or from a buffer, that buffer must be **registered**: the operating system pins the pages (preventing them from being swapped out or migrated, since the NIC will access them by physical address asynchronously), and the NIC's memory-translation tables are populated so it can translate the buffer's virtual addresses and enforce access permissions, producing a local key (lkey) and a remote key (rkey). Registration is not free — pinning pages and programming the NIC's translation tables takes time, and pinned memory cannot be reclaimed by the OS, constraining memory management.

Applications mitigate this in several ways. **Registration caching** keeps frequently used buffers registered rather than registering and deregistering per operation. **Large pre-registered buffer pools** are allocated once and reused. **On-demand paging (ODP)**, supported by modern NICs, relaxes the pinning requirement by letting the NIC handle page faults, trading some performance for flexibility. And **shared/implicit registration** schemes reduce per-buffer overhead. For AI training, where the same gradient and activation buffers are reused every step, registration is amortized to negligibility; for workloads with unpredictable, short-lived buffers (some storage and RPC patterns), registration overhead can be significant, and managing it well is a key RDMA programming skill. The memory-registration model is the price RDMA pays for kernel bypass and zero-copy — the NIC must be told, in advance and with proper permissions, exactly which memory it may touch — and it is one of the main reasons RDMA programming is more demanding than sockets programming.

## Extended Deep Dive: Why a Single Drop Is So Costly for RC Transport

The catastrophic cost of packet loss for the Reliable Connection transport — the reason lossless fabrics matter so intensely — rewards a concrete explanation. The classic InfiniBand/RoCE RC transport uses a **go-back-N** retransmission scheme: packets carry sequence numbers, and the receiver acknowledges them in order. If a packet is dropped, the receiver detects the gap and the sender must retransmit — but in the basic go-back-N scheme, it retransmits **everything from the lost packet onward**, not just the lost packet, because the receiver discarded the out-of-order packets that followed the gap. On a high-bandwidth link with a meaningful round-trip time, a great deal of data may be in flight when the loss is detected, so the retransmission re-sends a large amount of data, and during the recovery the effective throughput collapses. Worse, if losses are caused by congestion, the retransmission adds *more* traffic to an already-congested fabric, potentially causing further loss — a destructive spiral.

This is fundamentally different from TCP, which was designed around loss as the normal congestion signal and recovers gracefully with selective acknowledgment and fast retransmit. RDMA's RC transport was designed for a lossless fabric where loss is exceptional, so its loss recovery is comparatively brutal. Modern RoCE NICs have improved this with selective retransmission (resending only the lost packet) and better loss-recovery algorithms, narrowing the gap, but the fundamental point stands: on an RDMA fabric, a single congestion drop is far more expensive than on a TCP network, which is precisely why the entire edifice of PFC, ECN, and DCQCN (Files 06, 17) exists to prevent loss, and why the next-generation transports (Ultra Ethernet) build in multipathing and out-of-order tolerance to make loss and reordering less catastrophic. The "loss catastrophe" is the single most important operational fact about RDMA fabrics, and it drives the design of everything around them.

## Extended Deep Dive: The Collective Libraries as the Real Interface

In practice, very few AI or HPC applications program RDMA verbs directly; they use **collective-communication libraries** that abstract the fabric, and these libraries are where the real performance engineering happens — so they deserve treatment as the true interface to the RDMA fabric for AI. **NCCL (NVIDIA Collective Communications Library)** is the dominant one for NVIDIA GPUs: it presents simple collective operations (AllReduce, AllGather, AllToAll, etc.) to the framework (PyTorch, TensorFlow), and internally it discovers the topology (NVLink, NVSwitch, PCIe, InfiniBand/RoCE), chooses the optimal algorithm (ring, tree, NVLS, SHARP — File 15), and orchestrates the transfers over the appropriate transport (NVLink within a node, RDMA across nodes, with GPUDirect so the NIC reads/writes GPU memory directly). The framework calls a one-line AllReduce; NCCL turns it into a topology-aware, multi-transport, pipelined, overlap-friendly collective that extracts the fabric's performance.

The equivalents for other ecosystems — **RCCL** (AMD ROCm), **oneCCL** (Intel), and the MPI implementations (OpenMPI, MVAPICH2) over UCX for HPC — play the same role. The significance is that the collective library, not raw verbs, is the interface that determines real-world fabric performance: a fabric is only as good as the library's ability to exploit it, and the deep optimization of NCCL for NVIDIA's topologies (NVLink, NVSwitch, SHARP) is a major part of NVIDIA's competitive moat (Files 07, 15) — a competitor's fabric, however good the hardware, must also match NCCL's mature, topology-aware, relentlessly optimized collective algorithms to deliver equivalent training performance. This is why the open-ecosystem effort spans not just the fabric (Ultra Ethernet) but the collective libraries and their optimization, and why the software — the library that turns RDMA primitives into efficient collectives — is as strategically important as the hardware. For the application, the collective library is the fabric; the RDMA verbs beneath it are an implementation detail that the library manages.

## Extended Deep Dive: RDMA Beyond the Datacenter and the Convergence of Transports

A forward-looking observation is the **convergence and extension of RDMA transports**, which is broadening where RDMA applies and reshaping the transport landscape. Historically, RDMA was confined to the datacenter (InfiniBand or RoCE on a controlled, lossless fabric), because its loss-intolerance (File 08 above) demanded a carefully engineered lossless network. Two developments are changing this. First, the **next-generation transports** (the Ultra Ethernet Transport, File 15) build loss-and-reordering tolerance into the RDMA transport itself — through multipathing, packet spraying, and out-of-order delivery with reassembly — so that RDMA no longer requires a perfectly lossless fabric and can tolerate the conditions of larger, more diverse networks. This relaxes the brittle losslessness requirement that has made RoCE fabrics so demanding to operate (File 17).

Second, RDMA is **extending its reach**: RDMA over longer distances (for distributed training across datacenters, File 12), RDMA in virtualized/multi-tenant clouds (File 20), and the convergence of storage (NVMe-oF) and compute communication onto the same RDMA fabric. The trajectory is toward a more robust, more broadly applicable RDMA — one that retains the kernel-bypass, zero-copy, one-sided performance that makes it valuable, while shedding the fragility (loss intolerance, fabric-tuning burden) that has confined it. If the Ultra Ethernet effort succeeds, RDMA becomes both more performant and more operable, usable across a wider range of networks and conditions, which would extend the reach of high-performance distributed computing well beyond the carefully tuned lossless fabrics of today. The evolution of the RDMA transport — from the loss-intolerant RC of classic InfiniBand/RoCE to the loss-tolerant, multipath, packet-sprayed transport of Ultra Ethernet — is one of the most consequential developments in datacenter networking, because it addresses the single hardest operational problem (the loss catastrophe and the losslessness burden) that has constrained RDMA since its inception.

By the end of 2026 that prediction had come true twice over. The **Ultra Ethernet Transport**, published in June 2025 and extended in version 1.1 in October 2026, is the clean-sheet answer. **MRC (Multipath Reliable Connection)**, published through the Open Compute Project in 2026 by OpenAI, AMD, Broadcom, Intel, Microsoft, and NVIDIA, is the evolutionary one: it keeps the RoCEv2 packet format and a restricted form of the verbs API (writes and writes-with-immediate only) but lets a single queue pair spray packets over hundreds of paths, places out-of-order data directly at its final memory address, and retransmits only what was lost. MRC already runs in OpenAI's largest production clusters (File 15). Both designs abandon the assumption, built into RDMA since its origin, that the network must deliver every packet in order and without loss.

## Conclusion

RDMA is the quiet foundation of high-performance distributed computing: kernel bypass, zero-copy, one-sided memory access, delivering the sub-microsecond latency and near-zero CPU overhead that distributed training and disaggregated storage require. Its three Ethernet incarnations — RoCEv2 (the performance leader, requiring a lossless fabric), iWARP (robust over lossy networks, but slower), and Soft-RoCE (software, for development) — bring RDMA to the ubiquitous Ethernet world, while InfiniBand provides it natively. Above RDMA sit the abstraction layers (libfabric, UCX) and the collective libraries (NCCL, RCCL, oneCCL) that turn raw memory-to-memory transfer into the AllReduce and AllToAll operations that define AI training. And beneath it all lies the unforgiving requirement of losslessness, the delicate multi-layer co-design that makes RDMA over Ethernet work — the subject to which File 17 is devoted. RDMA is where the abstract promise of "the network" meets the concrete reality of moving petabytes of gradients between tens of thousands of GPUs without dropping a packet or wasting a CPU cycle.
