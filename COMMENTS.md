# IV 2027 — co-author comments on the sketch (v2: D1 / TA-PLCA)

Sources: Jean's experiment page (12/11/2026), `t1s_dualbus_results.md` (branch `t1s-dualbus`) and the AutoX wiki page (Sections 1.3, 4.3 and 5). Every number in `paper.tex` comes from one of these, or is marked `\todo` / "pending".

## v8 (2026-11-18): slow server with a sized reply cycle
- The v7 \todo is resolved: with R = 553 us (403 us middleware), TA-PLCA is deterministic again, RTT 840.41 / 843.41 us (variation <= 0.14 us, 10 seeds x 30 s), 157 us of slack below 1 ms, BEACON hold 17 % on Z1. Timing-budget paragraph, abstract and conclusions updated. Planner change: no grid anchor and window gate closed between a delivery and its reply cycle (no-op for R = 150 us).

## v7 (2026-11-18): TA-PLCA v2 campaign on the lab server
- Results paragraphs of Section V now use the event-anchor (v2) campaign (10 seeds x 30 s): load sweep with the event planner (fig17 regenerated: variation 0.11-0.12 us at every load, window loss 0/0/8/70 %), heavier buses, clock quality, coordinator time error (v2 tolerates less than +/-5 us, the uniform grid +/-10 us), same switch (550/806 us) and no-gate ablation. fig15/fig16 regenerated from the same runs (numbers unchanged).
- New \todo in the timing budget: with the 403 us middleware the RTT is bounded (910-964 us) but not constant; a plan with R >= 553 us would make it constant (run it, or state as future work).
- Limitations: added the time-error requirement of event anchors.
- Not compiled locally (no LaTeX on the server); compile in Overleaf.

## 1. What changed from v1
- The paper is now a **solution paper about D1**. The proposal is Time-Anchored PLCA (TA-PLCA): the coordinator holds the BEACON until the next gPTP-anchored instant, and the PCP 7 release offsets target the resulting TO positions. D2 (per-flow offsets) is folded into the algorithm. The earlier results become the motivation and the baselines.
- **Hardware numbers are used as model parameters and budget terms, not as validation of the PLCA results.** The AutoX hardware has no dual-T1S or PLCA-coordinator setup, so it cannot confirm the simulated PLCA timing. What it gives us:
  - Real-time gateway on Raspberry Pi 5 (SCHED_FIFO, isolated core): 2.9 µs mean, 4.0 µs P99 → server processing time for the request/response flows (replaces the zero of the earlier campaign).
  - Vehicle middleware notification path: 403 µs P99 over ~349 k samples. 848 µs (gPTP schedule) + 403 µs exceeds 1 ms. This makes the budget argument: the network must leave room for software, and TA-PLCA is how it does.
  - Hardware-timestamped PTP < 50 ns vs software-only sync on the Jetson at 200–500 µs. This supports the gPTP assumption and shows that the "free-running" negative baseline is realistic.
  - SJA1105 with an 802.1Qbv 300 µs PCP 7 window on the vehicle: evidence that the gate configuration we simulate exists on our hardware.
- Two hardware facts are **not** in the paper but matter for planning. The EVB-LAN8670-USB adapters add ~400 µs of baseline latency through USB, so they are useless for µs-level PLCA validation. The wiki also says hardware TAPRIO offload was disabled because it dropped IEEE 1722 frames, so the "SJA1105 runs 802.1Qbv" sentence must be checked against the configuration that actually ran in the vehicle.

## 2. Hypothesis and claims
- The hypothesis sets three testable thresholds: (a) delay variation ≤ the ideal-clock schedule; (b) max RTT + measured processing < 1 ms; (c) bandwidth cost bounded by the anchoring idle time. If (a) fails but the gain over the gPTP schedule is still large, weaken it to "halves the delay variation of the gPTP schedule" rather than dropping it.
- **Feasibility check on followers.** The Microchip LAN865x documentation says that a follower without BEACONs keeps counting TOs up to 255, then starts a 13 ms timer before reverting to CSMA/CD. The 802.3cg comment thread lists a separate 4 µs `invalid_beacon_timer`, which applies to BEACON validation in SYNCING. My reading is that deferring a BEACON by up to T_A ≤ 1 ms is harmless for standard followers. Before we claim "compatible with standard followers", someone must confirm this against the published Clause 148 text, and ideally on a LAN865x on the bench.
- The **response direction** is the hard part of the algorithm. A request A→B and its response B→A each need a coordinator TO on the far segment, so with a single anchor phase per segment one direction may wait a full T_A. Smaller T_A (250 µs) helps but costs idle time. Sweep S1 exists to show this trade-off, and the algorithm must state how both directions are served.
- TA-PLCA still relies on time inside each segment being the coordinator's. This is the same assumption as before, now essential. Say so in the System Model (done) and in the limitations (done).

## 3. Timeline risk
- The paper needs a new campaign: implement TA-PLCA in the PrioPlca code base, then T1/T2/S1–S3/G/H at 10 seeds × 30 s. On the current 8 GB notebook a 30 s run takes ~2 h with 18 in parallel. Rough count: ~4 configurations × 2 loads × 2–3 scenarios × 10 seeds, plus sweeps → several hundred runs, i.e. days of compute. A bigger machine (lab server) is needed.
- IV 2027's paper deadline: an aggregator lists Nov 15, 2026, but I could not confirm it on the official site. If that date is right, this version cannot make it. Please check the call for papers.

## 4. Hardware validation (what would make it stronger)
- **Cheapest convincing step:** two LAN865x (SPI MAC-PHY, no USB) followers plus a coordinator, with the bus tapped by the Vector VN5614 the lab already has. Measure TO offsets relative to the BEACON and the PLCA-phase jitter under the powertrain load, then overlay the ECDF on the simulation. This calibrates the model even without TA-PLCA.
- **TA-PLCA on hardware:** commercial PHYs run PLCA in silicon, so anchoring the BEACON needs either vendor register support for BEACON timing (to check) or a PLCA reconciliation sublayer on an FPGA driving a T1S PHY with PLCA disabled. Only the coordinator needs it, which suits the lab's HW/SW profile but does not fit the IV timeline. List it as future work.

## 5. Consistency items carried over
- Use only 10 × 30 s numbers. fig6/fig7 (2 s runs) were dropped. Fig. 13's EV panel must be the 10 × 30 s version.
- PrioPlca multiTo is out (it crashes). TA-PLCA must not inherit that FSM bug, so check the DS_PENDING path when building the variant.
- All figures must be redrawn at 10 pt sans-serif.
- Authors as agreed (Jean, Jonatan, Guto). The hardware figures come from Emanuely Poncio and Jean (wiki review log), so decide whether Emanuely becomes a co-author or gets an acknowledgment.

## 6. References
- Verified (authors/venue/year): Lo Bello & Steiner (Proc. IEEE 2019); Ashjaei et al. (JSA 2021); Craciunas et al. (RTNS 2016); Zhao, Pop & Craciunas (IEEE Access 2018); Nascimento, Bondorf & Campelo (IEEE TCOM 2023); Min & Park (IEEE Access 2022); Cerruto et al. (VTC2025-Spring, abstract only); P802.1DG contributions by Chen & Zhang (2019) and Gopal (2021); Jochim & Kim CFI (2025).
- Added: the AutoX wiki (internal; replace with a citable report or paper), the 802.3cg r02-33 comment (cite the published Clause 148 instead), and the Microchip LAN8650/1 data sheet.
- Still open: Janker's first name, the J1939 revision, and citable artifacts for zonal-ivn-tsn and PrioPlca.
- I found no prior work that aligns the PLCA cycle with gPTP/TAS. That supports novelty, but it is only a search result, and the 802.3 "PLCA latency reduction" study (Jochim & Kim) may be heading the same way. Watch that study.
