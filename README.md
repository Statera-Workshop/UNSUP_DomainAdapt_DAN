# UNSUP_DomainAdapt_DAN

<!-- registry:begin (Physical AI Model Taxonomy & Registry v1.3, 13.5) -->
| Registry field | Value |
| --- | --- |
| Primary function | `perception.observed_attribute` |
| Learning paradigm (method) | supervised (source) + unsupervised (target) |
| weights_origin | workshop (trained here) |
| evidence_level | smoke |
| S verdict | **pass**, seed repeats 4/4 pass (see table below) |
| Training / inference / checkpoint / functional validation | S check only / not_tested / not published / not_tested |
<!-- registry:end -->

Part of the *Physical AI* model library of **Statera-Workshop** (PAI-SG Phase 3).

| | |
| --- | --- |
| Check level | **S - first-pass check**: the model runs and converges on a small benchmark under a short fixed budget. Not a performance claim; the detailed verification follows later. |
| What was run | trained here (short fixed budget) |
| Data | Crop36 -> Crop36-C |
| Verdict | **pass** - converged, target accuracy above the source-only model |
| Metric | target test accuracy = **0.1605** (reference: chance / trivial baseline = 0.029) |
| Training loss, first 10 % → last 10 % | 0.9795 → 0.07824 |
| Compute | 0.01 GPU-h on one RTX 4090, seed 777 |
| Seed repeats (778-781) | 4/4 pass |

![training loss](results/curve.png)

## Notes

DAN (Long et al. 2015): CE + 1.0 multi-kernel MMD (5 Gaussian kernels around the median distance) on the bottleneck features; source 26716 labelled, target 26716 unlabelled corrupted, test 6699; 3000 steps, source-only reference with the same budget; seed 777

## Method and Workshop deviations

See the docstring at the top of `code/uda_b.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/uda_b.py --model dan
python - <<'EOF'
import json; print(json.load(open("runs/uab_dan/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
