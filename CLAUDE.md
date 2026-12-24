# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

This is a **research repository** (not a software product): a verified literature survey plus eight research designs on *runtime autotuning of production LLM inference frameworks* (vLLM V1 and SGLang) and *full-duplex multimodal interactive agent serving* (`sglang-omni` and `vllm-omni`). There is no application to build. The deliverables are prose documents backed by downloaded papers and audit artifacts. No framework code has been modified and no GPU experiments have been run yet.

The survey and eight research designs are written in **Chinese**; match that language when editing them. The `scripts/` tooling and `evidence/*.json` are in English.

## Layout

- `01_顶会论文调研.md` — literature survey: eight major parts corresponding to shadow optimization (Part I), live PD role morphing (Part II), parameterized scheduling (Part III), fixed-layout PD routing/admission (Part IV), EP/KV RDMA coordination (Part V), soft-boundary PD/cache scheduling (Part VI), full-duplex branchable inference state (Part VII, ids 65–77), and full-duplex heterogeneous DAG deadline scheduling (Part VIII, ids 78–88). Part I retains 17 verified venue papers, the detailed Herschel/Autopoiesis/FlashVector v1 readings in §1.4 and related preprints in §1.7. Part II adds 13 papers (ids 21–33). Part III adds 6 verified conference papers (34–39): PIFO, Universal Packet Scheduling, Eiffel, Decima, VTC and Tail-Aware Scheduling. Part IV adds 12 papers (40–51): MAPS (ICML 2026), QUARTZ (Findings of ACL 2026), PPD (ICML 2026; archived arXiv v1), Strata (OSDI 2026), and eight other pinned preprints (including TetriInfer author v1). Part V adds 8 papers (52–59): Lina (USENIX ATC 2023), CASSINI (NSDI 2024) and six pinned author/preprint artifacts, with DualPath (SIGCOMM 2026; archived arXiv v2) as the direct KV-vs-EP isolation baseline. Part VI adds AMPD (ICML 2026, id 60), Vesta (61), Bursts (62), Remote KV Tiers (63) and KVCompass (POMACS 2026, id 64), and reuses the PD/cache literature. Part VII adds 13 papers (ids 65–77): SagaLLM (VLDB 2025 / PVLDB 18(12), id 69), Marconi (MLSys 2025, id 73) and 11 pinned preprints (PACE, Aborted but Not Forgotten, ACRFence, Safe to Resume?, Eidolon, HybridSpec-CUA, Spool, vLLM-Omni Technical Report, Duopra, Realtime-Venus, DuplexGUI). Part VIII adds 11 papers (ids 78–88): Cornserve (ACM CAIS 2026 Demo Track, id 81), ModServe (ACM SoCC 2025, id 83), ElasticMM (NeurIPS 2025 Oral, id 84), XSched (USENIX OSDI 2025 official PDF, id 86), LithOS (ACM SOSP 2025, id 87), Tally (ACM ASPLOS 2025, id 88) and five pinned preprints (OmniCast, VoxServe, M*, RPS-Serve, SLOs-Serve). Across all eight parts, 48 venue/program identities are independently confirmed (including QUARTZ Findings of ACL, Cornserve CAIS 2026 Demo Track, and TaiChi in the SC 2026 program on 2026-11-18); 40 author/preprint or unresolved-publication entries are separate. §2.7–2.8 contain shared artifacts. Each reference separates publication identity from the downloaded version.
- `02_研究方案_MaaS影子实验与持续自优化.md` — main research proposal: production observation, shadow-traffic experiments, fast configuration/policy tuning and slow code/kernel iterations, automatic canary decisions and production-cluster deployment. Covers colocated and disaggregated backends; experiment resources scale with execution-group needs. Appendix A retains audited source references at fixed commits.
- `03_研究构想_MaaS集群PD配比弹性调整.md` — standalone live PD role-morphing design under a fixed execution-group count: source requests continue while target-role admission starts before source drain completes. Dual-role runtime state, resource leases, routing epochs, directional paths, pause/rollback and transition-window SLO delivery are the research objects.
- `04_研究方案_参数化调度器的表达能力与在线优化.md` — third direction: fixed scheduling primitives, explicit persistent state, bounded parameters, constructive coverage and counterexamples, conditional safety/progress proof drafts, versioned updates and online adaptation. Kernel profiles are a secondary extension; no implementation or machine-checked proof is claimed.
- `05_研究方案_PD分离下的SLO感知在途工作量控制.md` — fixed-layout SLO-aware work-in-progress control: release prefill based on near-term downstream capacity and actual KV lifecycle; measure retained KV, blocked admissions, recompute, starvation and net SLO delivery. Holds routing and local scheduler fixed in primary comparisons. One selected research question; implementation and PD evaluation are planned.
- `06_研究方案_PD分离下EP通信与KV传输的RDMA协同.md` — MLA MoE PD disaggregation with cross-node EP on P and D over RoCE on the AMD ROCm stack: measure how DSCP/TC priority isolation protects EP all-to-all against KV transfer, then coordinate the low-priority class's residual capacity with prefill release, KV handoff and TTFT. DualPath already covers interference identification, static VL/TC isolation and DRAM buffering. Implementation and experiments are planned.
- `07_研究方案_软边界PD与三级缓存全局调度.md` — asymmetric soft-boundary PD under a fixed GPU budget: jointly schedule recompute or cache recovery, holder/tier/source state, four L3 load/compute paths and D-side append budgets. Account for HBM/DRAM byte-seconds, queueing externalities and a common closed-loop stability budget. Sustained-load evaluation measures warm-prefill offload and indirect P-queue relief; live role morphing belongs to proposal 03.
- `08_研究方案_部分外部提交下的全双工可分支推理状态.md` — full-duplex multimodal interactive agent runtime (separate problem line from MaaS PD serving 02–07): single-session commit frontiers across heard audio, executed external actions and physical GPU state (Attention KV and hybrid GDN/Mamba recurrent state), epoch fencing, page-level CoW branching, external commit barriers and selective incremental recovery.
- `09_研究方案_反馈边感知的全双工异构推理截止期调度.md` — orthogonal full-duplex multi-stage scheduling line: dynamic feedback-edge DAGs, playback/visual-freshness/action-commit deadlines, measured quantile non-preemptive blocking budgets ($B_{\text{np}}$), reserved logical lanes with bounded borrowing, feedback-aware visual admission, scheduling-layer commit fences and orthogonal coordination with GPU preemption primitives (XSched/LithOS).
- `papers.json` — manifest of record: per-paper id, venue, URLs, `file`, `status`, `bytes`, `sha256`, version notes. 88 entries. Ids 01–17, 21–27, 33–39, 45–46, 49–50, 52–53, 57, 60, 64, 69, 73, 81, 83–84 and 86–88 have verified venue/program identities; 46 is Findings of ACL (not ACL main) and 81 is ACM CAIS 2026 Demo Track (not main conference track). Ids 18–20, 28–32, 40–44, 47–48, 51, 54–56, 58–59, 61–63, 65–68, 70–72, 74–80, 82 and 85 are author/preprint or unresolved-publication entries. TaiChi is an SC 2026 program entry. TokenScale v2 labels itself SoCC 2026 but the official same-author program entry is titled TokenPipe; do not silently merge their titles. HFX v3 replaces the earlier title HyperFlexis. MLCC (arXiv 2402.09589 v2) extends MLTCP (HotNets 2024); keep the titles separate. New arXiv versions are pinned after checking their history. Failed download attempts are printed to stderr by the downloader, not stored.
- `papers/` and `paper-text/` — downloaded PDFs and their PDFKit-extracted text (page-boundary-preserving, `NN_Name.pdf` ↔ `NN_Name.txt`).
- `references.bib` — one BibTeX entry per paper (count must equal `papers.json`).
- `evidence/` — append-only audit JSONs with timestamps, file SHA-256s, and scope notes. `source-audit-2026-11-03.json` is the current combined framework/PD audit of `/Users/zkx/vllm` and `/Users/zkx/sglang` at the user-provided local HEADs; earlier source and PD audits remain unchanged historical records. `framework-parameter-inventory-2026-11-03.json` counts selected current classes; the 2026-10-31 inventory retains its original broader scope; `web-verification.json` records primary-source verification of papers and, under `workload_traces`, the public LLM workload traces (Azure 2023/2024, BurstGPT, Mooncake) cited in the proposal; `self_evolving_serving_related_work` in the same file records the 2026 preprints, the GLM-5.3 model card, and TuxBot's LLM backend; `tuxbot-parameter-audit-*.json` pins the two TuxBot source files archived alongside it. `autopoiesis-close-reading-2026-11-05.json` pins local PDF/text evidence for the Part I §1.4 close reading, including the main-text/Appendix D model mismatch and Figure 7 ratio-versus-reduction mismatch. `herschel-close-reading-2026-11-05.json` pins the 17-page full-paper review, line-block hashes, figures/tables and the profiling/PD-experiment/external-rollout boundaries. `flashvector-close-reading-2026-11-05.json` records the full reread of the nine-page v1, isolated production replay, PR/canary, continuous triggering and Table 4 SLO inconsistency. `pd-elasticity-literature-2026-11-06.json` records 13 new PD papers plus shared references, pinned artifacts and mechanism locations. Its companion `pd-elasticity-sources-2026-11-06/` contains short primary-source identity excerpts; existing evidence remains unchanged. `pd-live-role-morphing-2026-11-17.json` records the fixed-resource proposal-03 redesign, source-drain/target-admission overlap boundary and dual-role lease evaluation. `ep-kv-rdma-coscheduling-2026-11-17.json` records the initial proposal-06 literature search and a focused AMD ROCm path audit at local HEADs SGLang `074aeaf6` and vLLM `60bd6dd2`, a scope distinct from the NVIDIA-path audits; `ep-kv-rdma-fulltext-review-2026-11-17.json` records the full-text reread of papers 52–59 and corrects the initial abstract-level DualPath reading. `soft-pd-cache-scheduling-2026-11-17.json` records the proposal-07 mechanism synthesis, artifact hashes, asymmetric scope and the official AMPD ICML 2026 archival. `soft-pd-cache-scheduling-review-2026-11-17.json` records the added Vesta/Bursts/Remote-KV/KVCompass sources, PPD/DualPath publication updates and the revised R/A/B/C/D resource and stability model. `full-duplex-branchable-state-2026-12-23.json` and `full-duplex-dag-scheduling-2026-12-23.json` record the read-only local audits of `/Users/zkx/sglang` (`0fafbacb`), `/Users/zkx/sglang-omni` (`c75ac3f7`, plus `sglive` `GAPS.md`/`RESULTS.md` on `53b87cf`/`a2e80bb`) and `/Users/zkx/vllm-omni` (`726536fb`) together with initial web verification for proposals 08 and 09; `full-duplex-literature-archive-2026-12-24.json` records the downloaded PDF/text SHA-256 hashes and page counts for papers 65–88. `validation.json` is a local validator report and is git-ignored.

## Commands

The new `evidence/parameterized-scheduler-research-2026-11-13.json` records primary sources and focused mechanism readings for papers 34–39, plus a separate audit of `/Users/kxzhang/vllm` at `3897f95cf17619137536d2a7d325d9c2f39dc38f` and `/Users/kxzhang/sglang` at `4b83f215f498bc0371587bfae4a9470f24e77737`. These differ from the historical `/Users/zkx/` November 3 audit; preserve both scopes. Read fixed blobs for new observations and do not label local HEADs as latest upstream.

`evidence/pd-slo-routing-research-2026-11-15.json` pins the focused Splitwise/Mooncake/Arrow/Libra/TaiChi/FluidPD/Tail-Aware/Llumnix rereads used by proposal 05 and references the fixed AgentX provenance audit in the separate local implementation project. It does not establish novelty, framework support or PD performance. `evidence/pd-routing-literature-2026-11-15.json` records the subsequent 11-paper supplement, source/version boundaries, excluded identity mismatch, and the historical three-candidate discussion. `evidence/pd-wip-focus-2026-11-15.json` records the subsequent selection of one WIP-control question, TetriInfer v1, and pinned SGLang source evidence.

All commands run from the repository root (the extractor writes into `./paper-text/`).

```bash
# Download/repair PDFs listed in papers.json (all, or selected ids); updates the manifest.
python3 scripts/download_papers.py            # all
python3 scripts/download_papers.py 07 12      # specific paper ids

# Range-download a single large PDF when a slow connection times out.
python3 scripts/download_ranges.py URL BYTE_LENGTH papers/NN_Name.pdf

# Rebuild the extractor (prebuilt binary scripts/extract_pdf is checked in), then extract text.
swiftc scripts/extract_pdf.swift -o scripts/extract_pdf
./scripts/extract_pdf papers/*.pdf

# Validate all offline artifacts; writes the git-ignored evidence/validation.json. Exits non-zero on any error.
python3 scripts/validate_research.py
```

`validate_research.py` is the project's test suite. It checks, per paper, PDF header/EOF, that `bytes`/`sha256` match the manifest, parsed page count > 0, page-marker count matches, and text present; globally it checks that every relative Markdown link resolves and that the BibTeX entry count equals the paper count. **Run it only when the user explicitly requests it. For routine edits, inspect diffs and the affected content/links; do not rerun the full validator automatically.**

## Research directions

- Main plan in `02_研究方案_MaaS影子实验与持续自优化.md`: mirror selected production requests into an experiment environment; run fast parameter/policy tuning and slow code/kernel/build iterations; evaluate correctness, workload representativeness and service gains; freeze candidates for real canary traffic and staged production-cluster deployment.
- Fast/slow describe modification and execution cost; shadow/canary/deployment describe validation and publication stages. Both optimization types are tested in the experiment environment before production use. Runtime updates use safe engine boundaries; build changes use deployment adapters.
- Keep experiment resources as a sized pool, not a fixed single GPU/node or a rotating P/D role. A complete candidate must fit its model-parallel and backend dependencies. Track sampling, replay, warmup, experiment interruptions and resource competition.
- Herschel already covers production MaaS profiling, mechanism analysis and idle/revocable PD experiments with expert review and external rollout. FlashVector covers ongoing code/configuration optimization, isolated production replay and shadow canary. Research increments require joint-budget, evidence-quality and automatic-publication results.
- Record human interventions, automatic promotion/rejection, erroneous promotion and recovery costs. Optimizer APIs may come from the target service, an internal replica or an external endpoint; retain confidentiality and full capacity/cost comparisons.
- Live role-morphing direction in `03_研究构想_MaaS集群PD配比弹性调整.md`: keep the execution-group count fixed and overlap source-request service with target-role admission. FluidPD and Evolving Infra already preserve processes/weights/KV, while their described target activation follows source draining. Evaluate dual-role runtime state, resource leases, routing epochs, D-to-P and P-to-D paths, stable mixed states, pause/rollback, target activation latency, capacity-valley area and cumulative SLO delivery.
- Third direction in `04_研究方案_参数化调度器的表达能力与在线优化.md`: define a useful bounded policy class before claiming coverage; match whole event/decision traces, not only ranking. Keep executor invariants and persistent service accounting across parameter epochs. Evaluate representation, hot-path overhead, search cost and cumulative service gains separately. Start with vLLM single-instance dense text; SGLang/TP and a few compatible prefill kernel profiles follow. Do not equate decode with untunable or prefill with graph-free.
- PD work-in-progress direction in `05_研究方案_PD分离下的SLO感知在途工作量控制.md`: fix model, total resources, P/D roles, routing and local scheduler; control prefill release using downstream near-term capacity and real allocation/transfer/release events. Compare tuned fixed request/byte budgets, native admission, P-start binding, and MAPS/TetriInfer-style decode reservation. Source-side retained KV, blocked work, recompute and starvation must explain net SLO benefit beyond relocating waiting. Receiver interference and forecast uncertainty are evaluation factors within this one question.
- EP/KV RDMA direction in `06_研究方案_PD分离下EP通信与KV传输的RDMA协同.md`: treat DualPath-style static priority isolation as the baseline; measure residual coupling on AMD RoCE lossless TCs, then evaluate residual-capacity-aware prefill release and KV/prefetch submission at scheduler time scales. Sub-millisecond software interleaving is a feasibility comparator only. mori EP and Mooncake transport details still need a dedicated source audit.
- Soft-boundary PD direction in `07_研究方案_软边界PD与三级缓存全局调度.md`: treat DualPath loading, PPD/AMPD local prefill, Splitwise mixed pooling and FluidPD role switching as existing mechanisms. Evaluate R/A/B/C/D with holder/tier state, HBM/DRAM byte-seconds, queueing externalities and a common closed-loop session working-set budget. Sustained P-load experiments measure warm-prefill offload and indirect P-queue relief; proposal 03 owns live role morphing.
- Full-duplex branchable inference state in `08_研究方案_部分外部提交下的全双工可分支推理状态.md`: grounded in observed `sglive` state-split/interruption failures and `sglang`/`sglang-omni`/`vllm-omni` abort and checkpoint limits. Models single-session recovery via partial-order commit frontiers, epoch fencing, page-level CoW Attention KV, bounded multi-slot hybrid recurrent checkpoints with selective delta replay and external commit barriers; implementations and Phase 0 audits are planned.
- Full-duplex heterogeneous DAG scheduling in `09_研究方案_反馈边感知的全双工异构推理截止期调度.md`: grounded in observed H200 colocation contention, bimodal step latency, page-navigation stalls, deferred abort behavior and single-topology/observational-only omni schedulers. Evaluates feedback-edge deadline propagation, measured non-preemptive blocking budgets, three logical resource lanes, feedback-aware visual admission, scheduling commit fences and orthogonal coordination with XSched/LithOS; implementations and Phase 0 audits are planned.
- Implementations and GPU experiments remain future work. Audited framework capabilities and immutable evidence retain their recorded dates, commits and scope. Appendix A in the main proposal remains the source-reference index.

## Conventions that matter (evidence discipline)

This project's whole value is provenance rigor. Preserve it:

- **Never invent or alter a number, hash, date, or claim.** Figures come only from the cited artifact. Keep `papers.json` sha256/bytes consistent with the actual files — the download script sets them; don't hand-edit to make validation pass.
- **Separate publication identity from downloaded version.** A paper can be accepted at a venue while the local PDF is an author arXiv version with *different* experimental numbers (e.g. TuxBot). Bind any quoted number to the specific version; never splice numbers across versions.
- **Separate "native capability" from "proposed, unimplemented extension."** In `02_研究方案_MaaS影子实验与持续自优化.md` and the audits, framework parameters are labeled as exposing existing policy, needing a new state-update protocol, or being a new algorithm. Do not describe proposed research interfaces as if the frameworks already support them.
- **Source links are pinned to fixed commits.** vLLM/SGLang references use the commit SHAs recorded in `source-audit-2026-11-03.json`; keep `[V*]`/`[S*]` link targets on those commits unless deliberately re-auditing.
- **Verify before writing; omit what cannot be confirmed.** Every paper, dataset, link, number, or claim added to the documents is fetched from a primary source first and recorded in `evidence/`. Content that cannot be confirmed is left out entirely rather than included with caveats. Do not cite from memory.
- **Document style.** Fold edits into existing sections instead of adding new ones, and write plain declarative statements rather than defensive phrasing.
- When adding a paper: add to `papers.json`, download, extract text, add a `references.bib` entry, cite it in the survey and keep counts/links consistent. Run the full validator only on explicit user request.

## Git

- Remote: `origin` → `https://github.com/zksainx/runtime-inference-autotuning-research.git` (public), branch `main`.
- Identity and the `store` credential helper are set in the **repository-local** config only. Never modify `git config --global`. Credentials live in `~/.git-credentials`; never print, read back, or commit them.
- Run `python3 scripts/validate_research.py` only when explicitly requested by the user, including before commits. Routine changes use focused diff/content checks.

### Commit message convention

Commit messages are written in **English** and follow this format:

```
<type>(<scope>): <summary>

<body>

<trailers>
```

**Header** — required, at most 72 characters.

- `type` — one of:
  - `docs` — content changes to the survey, proposal, or CLAUDE.md
  - `papers` — adding, replacing, or re-extracting papers (`papers/`, `paper-text/`, `papers.json`, `references.bib`)
  - `evidence` — new or updated audit/verification records in `evidence/`
  - `scripts` — changes to tooling in `scripts/`
  - `fix` — corrections of wrong facts, numbers, links, or broken tooling
  - `chore` — repository maintenance (`.gitignore`, layout, config)
- `scope` — optional, the area touched: `survey` (`01_顶会论文调研.md`), `proposal` (`02_研究方案_MaaS影子实验与持续自优化.md`), `claude-md`, `manifest`, `bib`, `traces`, `source-audit`, `validator`, `extractor`, `downloader`. Omit the scope when a change spans several areas.
- `summary` — imperative mood ("add", "update", "remove", not "added"/"adds"), lowercase first word, no trailing period. Paper and framework names keep their own capitalization (vLLM, SGLang, TuxBot).

**Body** — required unless the header says everything. Separate from the header with one blank line and wrap at 72 characters. Explain what changed and why; for factual changes, name the source that supports it (paper section, URL, evidence file). Use `-` bullets for multiple points.

**Trailers** — separated from the body by one blank line. Commits produced with Claude Code end with:

```
Co-Authored-By: Claude Opus 5.5 (1M context) <noreply@anthropic.com>
```

**Granularity** — one logical change per commit. A paper addition, for example, goes in a single `papers` commit containing the PDF, extracted text, and manifest and bib entries; the survey text that cites it goes in a separate `docs(survey)` commit.

**Examples**

```
docs(proposal): define two-layer framework modification scope

- Clarify that non-intrusiveness constrains client-visible behavior,
  not the amount of in-engine change.
- Describe the thin control plane with per-engine adapters and the
  in-engine changes required by class B mechanisms.

Co-Authored-By: Claude Opus 5.5 (1M context) <noreply@anthropic.com>
```

```
evidence(traces): record verification of public LLM workload traces

Fields and collection windows for the Azure 2023/2024, BurstGPT, and
Mooncake traces, confirmed from repository pages, the arXiv abstract,
and the first records of the Mooncake JSONL files.

Co-Authored-By: Claude Opus 5.5 (1M context) <noreply@anthropic.com>
```

```
fix(survey): bind TuxBot speedup figures to arXiv v2
```
