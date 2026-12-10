# OFCLIP: per-target block selection for a frozen CLIP readout (multimodal face anti-spoofing)

Code and results for the paper "Source-Optimized ..." (IEEE TIFS submission). The method reads each modality (RGB, depth, IR) of a frozen CLIP ViT-B/16 at one transformer block, averages its patch tokens, and feeds the concatenated features to one class-balanced L2-regularized logistic head (2,305 trained parameters). The block of each modality is chosen per held-out dataset by leave-one-source-out (LOSO) validation on the other three MMDG datasets only.

## Layout

- `lsts/` : data loading, metrics and templates used by the scripts.
- `tools/` : scripts behind the paper's tables and figures.
  - `block_exhaustive.py` : exhaustive LOSO search over the 1,728 block configurations (12 folds each).
  - `block_search_permod.py`, `block_protocols.py`, `block_baseline.py` : shared feature, probe and bootstrap helpers.
  - `strict_protocols.py` : Protocol 1, 2 and 2+ results with per-target selection, shared-block and fixed readouts.
  - `p3_strict.py` : Protocol 3 search in each direction (CW to PS, PS to CW).
  - `strict_bootstrap.py` : paired subject-level and two-level bootstrap, Holm correction.
  - `complexity_strict.py` : GFLOPs, parameters and throughput.
  - `paper_figs_strict.py`, `make_figs_strict.py`, `evidence_ours.py` : figure data and figures.
  - `build_tables_strict.py` : LaTeX tables.
  - `backbone_heads.py` : backbone comparison (frozen ImageNet-21k and DINO encoders).
  - `block_search.py`, `block_stats.py`, `paper_figs.py`, `complexity_ours.py` : earlier analysis scripts kept for reference.
- `results/` : outputs used by the paper.
  - `block_exhaustive/` : LOSO fold results for all configurations and the per-target selections.
  - `block_strict/` : Protocol 1, 2 and 2+ results, bootstrap, complexity and figure data.
  - `block_p3_strict/` : Protocol 3 search and results.
- `configs/paths.example.json` : template for the dataset paths. Copy it to `configs/paths.json` and edit it; that file is not tracked.

## Data

The MMDG datasets (CASIA-CeFA, PADISI-Face, CASIA-SURF, WMCA) are not included. Obtain them from their providers under their own licences, and point `configs/paths.json` at them.

## Environment

See `requirements.txt`. The CLIP package is installed from the OpenAI repository, and the backbone study also needs `open_clip`.

## Notes

- The per-target selection is read from the stored LOSO folds in `results/block_exhaustive/loso_all.jsonl`. It does not use the held-out dataset's training or test images.
- Published values in the paper's comparison tables are copied from the cited papers. They are not reproduced here.
- The manuscript source is not part of this repository.

## License

MIT (see `LICENSE`).
