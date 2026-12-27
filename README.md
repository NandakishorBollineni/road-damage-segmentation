# Road damage segmentation: single-scale vs multi-scale U-Net

Semantic segmentation of potholes and road damage, comparing a standard single-scale U-Net against a multi-scale variant that keeps a fine-resolution branch for small defects.

**Live demo:** https://pothole-detection-and-road-damage-s.vercel.app

Upload an image and the app runs both models, returns the masks side by side, grades the damage severity and stores the inspection.

## The two models

| | Parameters | Best validation IoU | Training time |
|---|---|---|---|
| Baseline U-Net | 4,318,401 | 0.5810 | 585 s |
| Multi-scale | 2,137,172 | 0.6051 | 221 s |

Both trained for 15 epochs on CPU. The multi-scale model is half the parameters and trains in under half the time.

## Results on the 10-image test split

| Metric | Baseline U-Net | Multi-scale |
|---|---|---|
| mIoU | 0.4251 | 0.5087 |
| Dice | 0.5966 | 0.6744 |
| Small-pothole IoU | 0.0300 | 0.0431 |
| CPU latency | 163 ms | 65 ms |

## Known gaps

- The held-out set is 10 images, so these numbers are directional, not a benchmark.
- The small-pothole IoU of 3.0 percent and 4.3 percent is the part that did not work: the fine-resolution branch helps, but neither model finds small potholes reliably.
- Trained on 90 images. More data is the obvious next step.

## Screenshot

![The inspector: a split slider over the original and segmented image, with the severity grade for the uploaded photo.](docs/inspector.png)

## Source and licence

This repository is the public overview of the project: description, live demo and licence. The source code, trained weights and training data are private.

All rights reserved. No permission is granted to copy, modify, distribute, sublicense or reuse the project or the material here without prior written permission. See [LICENSE](LICENSE).
