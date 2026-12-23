# Transformer models in autonomous driving

A review paper I wrote during my master's at Technische Hochschule Ingolstadt (8 pages, 22 references). It follows how transformers developed in two parts of the driving stack: perception (what is around the car?) and prediction (where will it move next?).

**[Read the paper (PDF)](./reviewpaper.pdf)**

## Main finding

Transformers set the state of the art on the benchmarks, but the models I compared are not ready for real-time use in a car. The gains in accuracy often cost speed.

Two camera-only 3D detectors on the nuScenes validation set show this:

| Model | mAP | NDS | FPS |
|---|---|---|---|
| PETR (ResNet-50) | 0.351 | 0.421 | 10.7 |
| BEVFormer (ResNet-101) | 0.416 | 0.517 | 1.7 |

BEVFormer is more accurate, but it is about six times slower. The backbones differ, so this is not a pure comparison of the two ideas. Automotive vision needs more than 20 FPS, and neither model reaches that.

## What the paper covers

**Perception.** DETR made object detection end-to-end, but only in 2D. PETR brought the idea to 3D with several cameras. BEVFormer builds a bird's-eye view and adds information from earlier frames. The paper then looks at their successors PETRv2 and BEVFormer v2, and briefly at StreamPETR and BEVFusion.

**Prediction.** MultiPath works with fixed anchor trajectories, and MultiPath++ makes them learnable. Wayformer uses a transformer for the whole scene, but predicts each road user separately. MTR++ predicts several road users together. MotionLM treats motion like language and generates it token by token.

On joint prediction (Waymo Open Motion Dataset), MTR++ is ahead of MotionLM and MTR:

| Model | minADE (lower is better) | mAP (higher is better) |
|---|---|---|
| MTR | 0.9132 | 0.1992 |
| MotionLM | 0.8911 | 0.2178 |
| MTR++ | 0.8859 | 0.2398 |

All numbers come from the original papers. I did not run the models myself.

## What is still open

- Speed and memory on the hardware that fits into a car
- Rare but dangerous situations, which hardly appear in the datasets
- Understanding why a model made a decision

The first point is the one that stayed with me. In my own projects I now work on models that have to fit the hardware, for example in [openmv-n6-face-recognition](https://github.com/linusjrgs/openmv-n6-face-recognition).
