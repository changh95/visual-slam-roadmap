# SAM 3.1

> Meta 2026 · [Release notes](https://github.com/facebookresearch/sam3/blob/main/RELEASE_SAM3p1.md) · [Model card](https://huggingface.co/facebook/sam3.1)

**One-line summary** — Not a new paper but a re-engineered video pipeline: **Object Multiplex** packs tracked objects into fixed-capacity buckets and runs each bucket through the tracker jointly instead of one object at a time, giving roughly 7x faster multi-object tracking at 128 objects on a single H100 while VOS quality edges up on 6 of 7 benchmarks.

## Problem

[SAM 3](sam-3.md)'s video path processes each tracked object independently, so runtime scales linearly with the number of objects. That is fine for the handful of objects the paper demonstrated, but an object-level map wants every dynamic instance in the frame segmented and associated, so the tracker becomes the bottleneck exactly when the scene gets crowded. The release states the fix reduces "redundant computation" — work that per-object processing repeats.

## Method & architecture

- **Object Multiplex** — objects are grouped into fixed-capacity buckets and tracked jointly per bucket instead of one per forward pass. The full mechanism is documented as Appendix H of the [SAM 3 paper](https://arxiv.org/abs/2511.16719); there is no separate SAM 3.1 paper, which is why this entry cites release notes rather than a preprint.
- **Inference engineering** — reduced CPU-GPU synchronization in detection-tracker association and related heuristics; stronger `torch.compile` support through improved operation fusion; batched post-processing and a batched vision encoder to raise GPU utilization.
- **Distribution** — checkpoints only on Hugging Face ([`facebook/sam3.1`](https://huggingface.co/facebook/sam3.1)), no Transformers integration; code, installation, and the `sam3.1_video_predictor_example.ipynb` notebook live in the [`facebookresearch/sam3`](https://github.com/facebookresearch/sam3) repository.

## Results

- **Speed** — ~7x faster than the November 2025 SAM 3 release at 128 objects on a single H100 GPU.
- **Video PCS** on the SA-Co/VEval test split — SA-V 30.5 cgF1 / 58.7 pHOTA (SAM 3: 30.3 / 58.0); YT-Temporal-1B 52.9 / 70.7 (50.8 / 69.9, the release's headline +2.1 cgF1); SmartGlasses 36.3 / 64.4 (36.4 / 63.6).
- **Public video suites are mixed** — LVVIS 34.3 vs 36.3 test mAP, BURST 43.3 vs 44.5 test HOTA, YTVIS21 56.6 vs 57.4 val mAP, OVIS 61.5 vs 60.5 val mAP.
- **VOS J&F improves on 6 of 7** — MOSEv1 79.6 (78.4), DAVIS17 92.7 (92.2), LVOSv2 89.2 (88.5), SA-V val 83.8 (83.5), SA-V test 85.1 (84.4), MOSEv2 62.3 (60.3, +2.0); YTVOS19 slips 89.7 to 89.3.
- **Net read** — this release buys throughput, not accuracy. The headline gain is measured in the high-object-count regime; at a handful of objects there is little to gain.

## Why it matters for SLAM

Object-level mapping is a per-frame cost problem: a [ConceptGraphs](conceptgraphs.md)-style pipeline wants every dynamic instance segmented and given a persistent identity each frame, so the tracker's per-object cost sets how crowded a scene can be mapped in real time. SAM 3 made that loop plausible but held near real-time only around five concurrent objects; at 128 objects SAM 3.1 is roughly 7x cheaper, which moves dense dynamic-object masking from "a cluster of GPUs" to "one GPU". The engineering changes matter on embedded budgets for a second reason: reduced CPU-GPU synchronization and batched encoder passes cut launch and sync overhead rather than arithmetic, and that overhead is what usually breaks real-time behaviour on a robot's compute.

The caveats carry over, with one addition. SAM 3.1 still returns concepts, not geometry or pose — it is a perception module feeding a mapping backend, not a localizer; PCS is still defined on short (≤30 s) clips, so long-term re-association stays on the SLAM side; and the speedup is a high-object-count effect, with the release making no claim of proportional gain at low counts. Treat it as an upgrade path for crowded scenes rather than a drop-in accuracy win.

## Related

- [SAM 3](sam-3.md) — the model and paper this release re-engineers
- [SAM 2](sam-2.md) — memory-based video tracker whose attention machinery the video path builds on
- [DETR](detr.md) — the query-based detector paradigm inside the SAM 3 pipeline
- [Grounding DINO](grounding-dino.md) — earlier open-vocabulary text-prompted detection baseline
- [ConceptGraphs](conceptgraphs.md) — object-level mapping that consumes this class of output
