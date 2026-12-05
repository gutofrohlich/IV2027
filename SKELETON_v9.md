# IV 2027 paper, v9: narrative skeleton (what each paragraph tells)

Backbone of the story (one sentence): next-generation zonal vehicles run two Ethernet worlds side by side, TSN in the backbone and 10BASE-T1S/PLCA at the edge, each with its own niche; this paper measures what an application that needs data from both worlds pays at their boundary (the wait for the PLCA BEACON and transmit opportunity), and shows that this wait can be aligned with the TSN time base by changing only the PLCA coordinator (TA-PLCA).

Order of the argument (problem, related work, hypothesis, results that test the hypothesis):

## Abstract (5 sentences)
1. Context: zonal networks combine a TSN backbone (HPC and zonal switches, bandwidth) with 10BASE-T1S/PLCA segments (guaranteed TO per node, the role of CAN).
2. However: each was analysed in its own domain; the timing of an application that needs both, where frames wait for a PLCA cycle that does not follow TSN time, was not measured.
3. In this paper (analysis): three-zone model, exchanges between two segments that cross the boundary both ways; the BEACON/TO wait is what TSN scheduling and gPTP do not remove (197-503 us variation, up to 848 us RTT).
4. In this paper (alignment): TA-PLCA, coordinator only; variation < 0.2 us, RTT constant 437/440 us with measured processing.
5. Cost and budget: BEACON hold 7-10 %, no window loss at nominal load, 843 us constant with the 403 us middleware.

## I. Introduction
- P1 Context: zonal architecture, one Ethernet network from the HPC to the sensors.
- P2 Two technologies, two niches (Guto's paragraph 2): TSN = 802.1Q priorities, gPTP, TAS, CBS for the high-bandwidth backbone; PLCA = guaranteed collision-free access per node for sensors/actuators, what CAN provides today. Neither replaces the other; both will coexist. (No cost/weight justification, no "PLCA vs TSN".)
- P3 Problem: inside its domain each works; applications that need data from more than one domain (HPC reading a zone; extraordinary case: zone reading another zone) cross the boundary, where frames wait for a BEACON/TO that TSN does not control.
- P4 Proposal (Guto's paragraph 3): analyse in depth how the two interact; decompose cross-domain exchanges into boundary crossings, measure the most demanding case, show the BEACON/TO wait is the residual constraint; then show it can be aligned (TA-PLCA, coordinator only).
- P5 Contributions (i) analysis, (ii) TA-PLCA, (iii) evaluation and cost, (iv) timing budget with hardware-measured figures.
- P6 Organization.

## II. Related Works
- P1 Overview: work analyses each domain on its own; none measures the boundary.
- P2 TSN side: Lo Bello & Steiner, Ashjaei, Craciunas, Zhao; they assume a frame reaches the link when its gate opens, which does not hold on PLCA.
- P3 PLCA side: Nascimento (TAS over PLCA, unsynchronized cycles), Min & Park (all-node change), Cerruto (zonal T1S assessment).
- P4 Standards: P802.1DG 1 ms reference, Janker (T1S time from the relay), Jochim & Kim CFI (PLCA variability still too large).
- P5 Wrap-up: this paper looks at the boundary, measures it, and aligns it at the coordinator.

## III. System Model (generic car first, experiment after)
- P1 Generic zonal vehicle: HPC (gPTP GM), CSW, Z1..Zn, TSN end points, T1S segments with the coordinator as a switch port. Fig. 1 (new): topology + interactions (a), (b), (c).
- P2 Two domains, two notions of time: gPTP + 802.1Qbv on the backbone; coordinator time and TO order on the segment.
- P3 Cross-domain interactions (Guto's decomposition): (a) HPC to zone 1, (b) HPC to zone 3, (c) zone 1 to zone 3, which contains the crossings of (a) and (b); we measure (c) because it bounds the other two.
- P4 Evaluated instance: three zones, bus A on Z1, bus B on Z3, 6 nodes each.
- P5 Traffic: reference TSN catalog (incl. HPC-to-window commands, PCP 3) + PCP 7 powertrain flows PT01-PT10.
- P6-P7 Measured parameters: RPi 5 gateway 2.9/4.0 us, middleware 403 us, HW PTP < 50 ns vs SW sync 200-500 us.

## IV. Time-Anchored PLCA (unchanged content, new first sentence)
- P1 Why the coordinator: it is the only PLCA element in both domains, so the wait is aligned there; only the coordinator changes.
- P2-P6 Mechanism, event anchors (Fig. 2), timing model, 25 us grid, follower tolerance (LAN865x).
- P7 + Algorithm 1: anchor lists and offsets.
- P8 Uniform grid vs event anchors.
- P9 Implementation.

## V. Experimental Evaluation (subsections follow the hypothesis)
- Opening: two steps, first TSN mechanisms alone, then TA-PLCA.
- A. Setup: tools, seeds, configurations compared.
- B. Cross-domain timing under TSN mechanisms: inside each segment PLCA is bounded (local loops); across the boundary random phases 190-930 us, schedule cuts 2-5x (Fig. 3, new: replaces old Figs. 3-5); with gPTP 848 us, insensitive to Sync/drift, so the residual is the BEACON/TO wait.
- C. Aligning the BEACON with TA-PLCA: variation 0.04-0.12 us (Fig. 4), constant RTT 437/440 us (Fig. 5, replaces the ECDF).
- D. Cost and load: BEACON hold, load sweep (Fig. 6), heavier buses.
- E. Sensitivity and ablations: G, clock quality, processing time, time error, same switch, no gate.
- F. Timing budget: 4 us gateway, 403 us middleware, R = 553 us.
- Closing paragraph: what the results say about the boundary.

## VI. Conclusions
- P1 Recap: analysis of the interaction + TA-PLCA.
- P2 Highlights: the BEACON/TO wait is the constraint; numbers.
- P3-P4 Limitations (split in two sentences).
- P5 Wrap-up tied to the introduction: each technology keeps its place; aligning the BEACON lets cross-domain applications see one time-triggered network.
