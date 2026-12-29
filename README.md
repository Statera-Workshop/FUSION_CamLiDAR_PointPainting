# FUSION_CamLiDAR_PointPainting

<!-- registry:begin (Physical AI Model Taxonomy & Registry v2.1, 13.5) -->
| Registry field | Value |
| --- | --- |
| Primary function | `perception.detection` |
| Learning paradigm (method) | supervised |
| weights_origin | workshop (trained here) |
| evidence_level | smoke |
| S verdict | **pass**, seed repeats 2/2 pass (see table below) |
| Training / inference / checkpoint / functional validation | S check only / not_tested / not published / not_tested |
<!-- registry:end -->

Part of the *Physical AI* model library of **Statera-Workshop** (PAI-SG Phase 4).

| | |
| --- | --- |
| Check level | **S - first-pass check**: the model runs and converges on a small benchmark under a short fixed budget. Not a performance claim; the detailed verification follows later. |
| What was run | trained here (short fixed budget) |
| Data | KITTI object images + LiDAR scans |
| Verdict | **pass** - converged, above the wrong-frame reference |
| Metric | val mAP (3 classes, centre distance < 1 m) = **0.7907** (reference: chance / trivial baseline = 0.0003) |
| Training loss, first 10 % → last 10 % | 2.38913 → 0.88578 |
| Compute | 0.11 GPU-h on one RTX 4090, seed 777 |
| Seed repeats (778-781) | 2/2 pass |

![training loss](results/curve.png)

## Notes

PointPainting (Vora et al. 2020): class scores of an image segmentation head are appended to the LiDAR points. Workshop: the head learns from projected points inside the 3D boxes; class AP [0.931, 0.752, 0.689]; with the image of another frame 0.0662; 10000 steps, batch 8; LiDAR only, same steps 0.8331 [0.935, 0.801, 0.763] (information, not part of the verdict); peak VRAM 2.3 GiB; seed 777

## Method and Workshop deviations

See the docstring at the top of `code/fusion3d.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/fusion3d.py --model pointpainting
python - <<'EOF'
import json; print(json.load(open("runs/fus4_pointpainting/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
