# RMSearch Wiki

Welcome to the RMSearch wiki!

The RMSearch wiki is the place to coordinate project planning, track delivery
status, and surface the most useful technical documentation in one spot. Use
this space to keep everyone aligned on where we are, where we're going, and how
the software fits together.

## Quick Links
- [Project Roadmap](roadmap.md) — milestone timelines, owner assignments, major risks.
- [Current Status Dashboard](status.md) — week-to-week progress, blockers, and next actions.
- [Software Guide](software-guide.md) — architecture walk-throughs, key commands, and reference docs.
- [Meeting Notes](../notes) — raw notes that feed the wiki updates.

## How to Use This Wiki
1. Update the roadmap page whenever a milestone shifts or completes.
2. Refresh the status dashboard during stand-ups or at the end of the week.
3. Expand the software guide when you add new components, scripts, or tips.

## Page Templates
- Roadmap items should include: objective, owner, target date, status, and links
  to detailed specs or experiments.
- Status entries should highlight: summary, accomplishments, planned work, and
  blockers/escalations.
- Software entries should provide: purpose, when to run it, and pointers to code.

Keeping these pages up-to-date ensures new contributors can ramp quickly and
existing collaborators always know what to tackle next.


# Project Roadmap

This page condenses the planning work captured in `ROADMAP.md` into an at-a-glance
view. Update both documents together so that the detailed checklist and the
high-level summary stay in sync.

## Active Milestones

| Milestone | Target | Owner(s) | Status | Key Next Steps |
| --- | --- | --- | --- | --- |
| Experiment iteration (Training → Eval → Dataset) | 9 Sep 2025 | kenta, mingkwan | 🟡 In Progress | Finish evaluation comparisons, expand datasets, re-run cycles for stable reward models |
| Graph-aware evaluation & scalability study | 9 Sep 2025 | kenta | 🔴 At Risk | Complete tag graph dataset, measure scalability of graph RMS vs. baseline |
| Github code polish (Data parallel, graph search, method variants) | 9 Sep 2025 | team | 🟡 In Progress | Finalise data-parallel improvements, integrate graph search path, document training variants |
| Paper writing (experimental setup, results, eval) | 9 Sep 2025 | team | 🟡 In Progress | Fill in methodology/results sections, document evaluation findings |
| Minimal experiment for paper (SmollM corpus) | 30 Sep 2025 | team | 🟡 In Progress | Validate accuracy gains on training/eval datasets, iterate on LLM-generated queries |

Legend: 🟢 On Track · 🟡 In Progress/Needs Updates · 🔴 At Risk · ⚪ Not Started

## Supporting Initiatives
- **GPU parallelism via DeepSpeed** — extend trainer to accumulate batches and run multi-GPU training.
- **Dataset expansion** — collect additional corpora and diversify synthetic queries for robust reward modelling.
- **Advanced DPO techniques** — investigate batch DPO/score-based methods (coordinate with kentarrito).
- **Tag graph search training** — align training pipeline with graph navigation objectives.

## How to Update
1. Adjust milestone rows when timelines or owners change.
2. Mirror detailed checkbox progress in `ROADMAP.md`.
3. Link to experiment dashboards, pull requests, or notebook runs for traceability.

## Reference
- Full checklist: [`ROADMAP.md`](../ROADMAP.md)
- Status snapshots: [`status.md`](status.md)
- Software pointers: [`software-guide.md`](software-guide.md)

# Current Status Dashboard

Last updated: 2025-11-01

Use this page for quick stand-up style updates. Keep entries short and link to
supporting docs or issues where possible.

## Highlights
- Initial reward-model training run is complete and tagged as the current baseline.
- Baseline evaluation (nDCG@10) and tag graph generation are in place for follow-up analyses.
- Paper introduction draft is complete, enabling focus on experimental sections.

## In Progress
- Comparing RMSearch vs. embedding baseline across evaluation datasets (`ROADMAP.md` §9 Sep 2025).
- Building scalability benchmarks for graph vs. non-graph reward models.
- Implementing DeepSpeed-powered data parallelism in the training loop.
- Drafting experimental setup, results, and evaluation sections for the paper.

## Blockers & Risks
- Need more diverse training and evaluation datasets to stabilise accuracy gains.
- Graph scalability work waits on completion of tagged graph dataset.
- Advanced DPO/batch score techniques require coordination time with kentarrito.

## Upcoming (Next Checkpoint)
- Validate accuracy improvements on the smollm-corpus vs. arguana benchmark.
- Integrate graph search path into the public code release and document usage.
- Expand documentation in [`software-guide.md`](software-guide.md) as new components land.

## Update Cadence
1. Add a dated section for each major checkpoint (weekly by default).
2. Move completed items to "Highlights" with clear links.
3. Flag blockers early and @-mention owners in GitHub issues or the roadmap.



# Software Guide

This guide orients contributors to the RMSearch codebase. It complements the
tutorial content in `README.md` and the detailed scripts inside the package.

## Repository Layout
- `rmsearch/` — Python package containing the search runtime, training loop,
  evaluation tooling, and utilities.
- `rmsearch/train/` — scripts and helpers for dataset preparation, query
  generation, DPO batch sampling, and LoRA experiments.
- `rmsearch/utils/` — shared utilities, including `vllm_serve_generate.py` for
  hosted inference workflows.
- `rmsearch/evaluation/` — metrics, baselines, and evaluation pipelines.
- `rmsearch/graph/` — graph-based search components (tag graph generation,
  traversal, and analysis).
- `demo/` & `examples/` — runnable notebooks and scripts that showcase end-to-end
  usage patterns.
- `tests/` — automated tests (expand alongside new features).
- `notes/` & `paper_writing/` — research notes and draft content that feed into
  wiki updates.

## Key Entry Points
- `rmsearch/rmsearch.py` — CLI/driver for running search experiments.
- `rmsearch/rmtrain.py` — orchestrates reward-model training runs.
- `rmsearch/train/process_data.py` — dataset ingestion and preprocessing.
- `rmsearch/train/make_query_and_less_relevant_keys_recs.py` — generates query
  datasets paired with less-relevant candidates for DPO training.
- `rmsearch/utils/vllm_serve_generate.py` — wraps vLLM servers to produce LLM
  completions for query or reward-model generation.

## Development Workflow
1. **Setup**  
   ```bash
   pip install -e .
   pip install -r requirements.txt  # when dependency sync is needed
   ```
2. **Run experiments**  
   - Training: `python -m rmsearch.rmtrain --config <path>`
   - Search eval: `python -m rmsearch.rmsearch --config <path>`
3. **Generate data**  
   - Preprocess corpus: `python -m rmsearch.train.process_data ...`
   - Create DPO batches: `python -m rmsearch.train.sample_dpo_batch ...`
4. **Evaluate**  
   - Metrics live in `rmsearch/evaluation`; see scripts for nDCG@10 and graph
     comparisons.

## Testing & Quality
- Run targeted tests from the `tests/` directory as you touch modules.
- Document new scripts/flags inline and reflect them here under the relevant
  entry points.
- Surface regression suites or reproducible notebooks by linking them from the
  [`status.md`](status.md) page.

## Additional References
- Package-specific overview: [`rmsearch/README.md`](../rmsearch/README.md)
- Training walkthroughs: `rmsearch/train/README*.md`
- Project roadmap: [`roadmap.md`](roadmap.md)
- Active status updates: [`status.md`](status.md)

