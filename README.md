# POSE_Object6D_GDRNet

**PAI-SG Phase 11 `GDR-Net` - first-pass (S) check passed: it runs and does better than a simple reference on simple data**

Part of the Physical AI Spider Grid (PAI-SG) of the Statera Working Group. **S level**: one fixed setting, no tuning, judged on seed 777, small controlled data. It is not a benchmark and not evidence for a robot, a Jetson or a driving stack.

## Status

| item | function (Taxonomy) | learning paradigm | evidence_level | S verdict (seed 777) | value (seed 777) | seeds passed |
|---|---|---|---|---|---|---|
| GDR-Net | `perception.pose_keypoint` | supervised | from_scratch, S budget | pass | 0.940 | 8 / 8 |

## Method

Dense object coordinates, mask and surface regions feed a learned Patch-PnP that outputs rotation and translation. Reference: the best constant pose; minimum = reference + 0.20.

This is a **light re-implementation of the core idea** written for this check (small network, short schedule), not the authors' code and not a reproduction of the paper's numbers.

Paper: Wang et al., GDR-Net: Geometry-guided direct regression network for monocular 6D object pose estimation, CVPR 2021

## Results

Data: synthetic objects made of five coloured ellipsoids, ray-cast at 64x64; 1,024 fixed test images (one known object, RGB).

Value: share of images with ADD below 10 % of the object diameter.

| seed | run | value | reference | minimum | loss first 10 % -> last 10 % | S verdict |
|---|---|---|---|---|---|---|
| 777 | `pp_gdrnet` | 0.940 | 0.001 | 0.201 | 2.522 -> 0.416 | pass |
| 778 | `pp_gdrnet_s778` | 0.949 | 0.000 | 0.200 | 2.544 -> 0.417 | pass |
| 779 | `pp_gdrnet_s779` | 0.947 | 0.000 | 0.200 | 2.495 -> 0.416 | pass |
| 780 | `pp_gdrnet_s780` | 0.930 | 0.000 | 0.200 | 2.627 -> 0.416 | pass |
| 781 | `pp_gdrnet_s781` | 0.937 | 0.001 | 0.201 | 2.429 -> 0.416 | pass |
| 782 | `pp_gdrnet_s782` | 0.952 | 0.000 | 0.200 | 2.507 -> 0.411 | pass |
| 783 | `pp_gdrnet_s783` | 0.938 | 0.001 | 0.201 | 2.562 -> 0.412 | pass |
| 784 | `pp_gdrnet_s784` | 0.943 | 0.000 | 0.200 | 2.468 -> 0.415 | pass |

All 8 finished seeds: mean 0.942, range 0.930 - 0.952 (failed runs included).

![training loss](curve.png)

<details><summary>Details of the seed-777 run</summary>

| key | value |
|---|---|
| params | 2718829 |
| bs | 32 |
| simple_reference | 0.001 |
| train_min | 2.8 |
| peak_vram_gb | 0.34 |

</details>

Synthetic data only: this says nothing about accuracy on real images or on COCO, BOP or hand benchmarks.

S rule: completed; mean training loss of the last 10 % of the steps <= 0.8 x the first 10 %; value >= minimum. All limits were fixed before the runs.

## Weights

Release v1.0: `pp_gdrnet_model.pth` (10.9 MB), SHA-256 `67c46961dbdffe9a45563dae3520e8e66fecf6cd2f8a5f1d944131c78c579bb8`.

## Reproduce

```bash
export P2_ROOT=$PWD/work && mkdir -p $P2_ROOT/datasets   # put the data named above in $P2_ROOT/datasets
cd code
P2_SEED=777 python p11_pose2.py --model gdrnet --name pp_gdrnet
python s_table.py
```

Environment: RTX 4070 Laptop 8 GB, Ubuntu, PyTorch 2.5.1 + CUDA 12.4. Code license: MIT.
