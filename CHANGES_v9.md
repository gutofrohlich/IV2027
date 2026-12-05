# v16 (2026-12-01): reviewer-risk items 1, 3, 6, 7, 10: the two mentions of an unstated hypothesis reworded; Sec. V-E adds how G and R are sized (worst-case blocking + sync error, worst-case processing; beyond them a frame takes a later cycle); limitations add the planner capacity (future work, solver) and hardware feasibility (only the coordinator must hold its BEACON until a gPTP instant, e.g. FPGA; followers standard); no-grid zone written as 30 us before the planned arrival, as in gen_t1s_taplca.py (GUARD_EVT = 30). To fit 6 pages: Figs. 3-6 0.1-0.15 in shorter (same data).

# v15 (2026-12-01): reviewer-risk pass (items 4, 5, 8): BEACON and empty-TO constants tied to the 20 and 32 bit times of Clause 148; on hardware the residual variation would follow the sync error (< 50 ns, Sec. III); Related Works contrasts TA-PLCA with FlexRay's fixed slots (no citation, to stay at 6 pages; iso17458 entry left in the bib, unused). To fit: 'which cross the boundary in both directions' removed from abstract and conclusions, small trims (Min and Park, heavier-buses sentence, last sentence).

# v14 (2026-12-01): SAE J1939-71 reference pinned to the Dec. 2003 revision (TSC1 and ETC1 at 10 ms, EEC1 engine-speed dependent).

# v13 (2026-12-01): Cerruto et al. sentence written from the full text (single 8-node segment, traffic to the zonal controller, multiple PLCA IDs); follower-tolerance sentence now cites Clause 148 (leave cycle at curID = 255, plca_status_timer 130 090 bit times) plus the LAN865x CSMA/CD fallback; Janker full name.

# v12 (2026-12-01): Sec. IV states that a planned frame is never delivered early (unlike standard PLCA, where silent nodes shorten the cycle); small trims to stay at 6 pages.

# IV 2027 paper, v11 (2026-11-30): Guto's meeting points
- Title: "Switched TSN Backbone Meets PLCA Multidrop: Cross-Domain Timing and BEACON Alignment in Zonal Vehicles". 10BASE-T1S is an IEEE 802.3 PHY and TSN (802.1) also runs over it, so the contrast is the switched full-duplex backbone vs the PLCA multidrop segment. Same wording in the abstract, intro, Fig. 1 labels and conclusion; new intro sentence: TSN mechanisms also apply on a T1S segment (TAS over PLCA, Nascimento) but act through PLCA.
- Intro P2: why multidrop (one pair shared by several nodes: fewer cables, connectors, switch ports) and why PLCA (collision-free access bounded by one cycle).
- Intro P4 and Sec. IV: TA-PLCA keeps PLCA's determinism (followers standard, one TO per node per cycle in ID order); it only chooses when each cycle starts.
- Sec. V-B and V-C: why a round trip is not twice a one-way latency (different flows; each leg waits for the BEACON/TO of a different, unaligned segment; with TA-PLCA, request leg + server wait for the reply cycle R + response leg).
- To keep 6 pages: AI declaration draft moved to a LaTeX comment (short red \todo stays), bib TODO notes moved to an ignored `todonote` field, Figs. 3-5 slightly shorter, discussion and conclusion highlights shortened.

# IV 2027 paper, v10 (2026-11-30): Fig. 1 redrawn (labels inside boxes, interaction paths in the margins); rest as v9

# v9 (2026-11-30): changes from v8

What did not change: experiments, configurations, algorithm, and every number (all from the 10 seeds x 30 s campaigns of v8, GitHub hartmannjonatan/zonal-ivn-tsn, branch t1s-dualbus, f74f81c). Compiled locally with pdflatex + bibtex: 6 pages, no warnings.

## Narrative (meeting with Guto)
- The paper is now an analysis of how TSN and 10BASE-T1S/PLCA interact when an application needs data from both domains; TA-PLCA is how the constraint found by the analysis (the wait for the BEACON/TO) is aligned with the TSN time base. No "PLCA vs TSN", no "what went wrong". Paragraph-by-paragraph plan: SKELETON_v9.md.
- New title (v8 title kept as a comment): "Where TSN Meets 10BASE-T1S: Cross-Domain Timing and BEACON Alignment in Zonal In-Vehicle Networks".
- Header comments (Problem, Context, Hypothesis, Validation) rewritten to the new story.
- Abstract: 5 sentences (the long last sentence of v8 split in two).
- Introduction: P2 = what each technology is for; P3 = the boundary problem; P4 = the proposal (analysis + alignment); contributions reworded, same numbers.
- Related Works: grouped in TSN / PLCA / standards paragraphs; wrap-up points at the boundary.
- System Model: starts from a generic zonal car (new Fig. 1) and the three cross-domain interactions (HPC-Z1, HPC-Z3, Z1-Z3), then the evaluated instance. Lab jargon removed ("original catalog", "port formerly used by the window node"). EV scenario removed (it had no TA-PLCA counterpart).
- TA-PLCA section: new first sentence (why the coordinator); rest unchanged.
- Evaluation: subsections A-F (setup; TSN mechanisms alone; TA-PLCA; cost and load; sensitivity; budget); long sentences split. One new sentence uses existing data from the same campaigns: local loops stay within 493 us without TA-PLCA and 213 us with synchronized releases (dualbus_final_30s.csv).
- Conclusions: limitations split in two sentences; last sentence tied to the coexistence story.

## Figures (all redrawn at final size, 8 pt sans-serif everywhere, from the summary CSVs; script figsrc/plot_paper_figures.py)
| v9 | replaces (v8) | content |
|---|---|---|
| Fig. 1 fig1_zonal_topology | dual_t1s_scenario_10pt | generic zonal car, TSN and PLCA domains, interactions (a), (b), (c) |
| Fig. 2 fig2_taplca_anchors | taplca_rounds | same schematic, 8 pt, G marker no longer overlaps the arrows |
| Fig. 3 fig3_cross_domain_baselines (wide) | fig8, fig11, fig12, fig13 | latency range + mean of the cross-domain flows, random / schedule ideal / gPTP / free-running, nominal and stress |
| Fig. 4 fig4_taplca_variation | fig15 | same data (variation, log) |
| Fig. 5 fig5_taplca_latency | fig16 (ECDF) | latency range + mean incl. TA-PLCA; drawn from the CSV, so no raw vectors are needed |
| Fig. 6 fig6_taplca_load | fig17 | same data |

Dropped: fig8 (3 seeds x 2 s, contradicted the 10 x 30 s methodology), the EV panel and the gPTP-sensitivity bars of fig13 (the < 3 us sentence stays in the text, the data are in dualbus_final_30s.csv).
The ECDF (old fig16) needs the raw .vec files, which are only on VECTOR (~/zonal-ivn-tsn/simulations/results/t1s/taplca); scripts/run/plot_taplca.py regenerates it there if it is wanted back.

## Removed from the text but kept as LaTeX comments
- "the SJA1105 TSN switch of the vehicle runs an 802.1Qbv schedule with a 300 us PCP 7 window": the AutoX report says TAPRIO offload was disabled; check before putting it back.
- The Clause 148 \todo became a comment: the sentence now says that the 255-TO / 13 ms behaviour is the LAN865x's, which is what the citation supports.
- The Cerruto \todo became a comment (only the abstract was verified).

## Still open (\todo or bib notes)
- Funding (Linha VI/MOVER?) and the AI-use declaration (red \todo in Acknowledgments).
- Jonatan's e-mail (hartman or hartmann).
- Bib notes that print in the references: Janker's first name, SAE J1939-71 revision, the AutoX report (citable version), the PrioPlca artifact.
- Check the Cerruto full text (backbone or single segment) and Clause 148 timers.
- Hardware measurements (RPi 5 gateway, PTP, middleware) were made by Jean, not Emanuely; check whether she is really an author of the AutoX report cited in references.bib (autox_wiki), otherwise fix the author list. SJA1105 sentence stays out.
