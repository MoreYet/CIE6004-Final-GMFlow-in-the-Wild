# FlowFormer in the Wild: Benchmarking and Fine-Tuning Optical Flow Models for Extremely Dense and Degraded Crowd Scenes

## Introduction

- Compare mainstream optical flow models on the TUB CrowdFlow dataset and report comparison results for optical flow evaluation metrics such as EPE, AE, and IE on that dataset.
- Based on an appropriate optical flow model, perform crowd motion analysis on the WuhanMetro dataset to achieve:
  - Recognition of crowd motion directions: obtain optical flow vectors for different crowd motion directions, output the number of distinct crowd motion directions, and display them separately as in the figure above. Use MAE and MSE as evaluation metrics.
  - Crowd motion region segmentation: obtain segmentation maps for crowds moving in different directions and evaluate the segmented regions using Pixel Accuracy and mIoU metrics.
- Integrate the selected algorithms and create a demo for representative scenes from the WuhanMetro dataset, producing outputs such as optical flow visualizations, crowd motion fields, and crowd segmentation maps.

## Data

- [TUB CrowdFlow](https://github.com/tsenst/CrowdFlow)
- Wuhan Metro

## Models

- [Ef-RAFT (CVPR 2024)](https://github.com/zhengcyyy/Dense-crowd-motion-analysis-based-on-optical-flow/tree/main/Ef-RAFT_commit)
- [Flow-Former (ECCV 2022)](https://github.com/zhengcyyy/Dense-crowd-motion-analysis-based-on-optical-flow/tree/main/Flow-Former)
- [GMA (ICCV 2021)](https://github.com/zhengcyyy/Dense-crowd-motion-analysis-based-on-optical-flow/tree/main/GMA)
- [GMFlow+ (TPAMI 2023)](https://github.com/zhengcyyy/Dense-crowd-motion-analysis-based-on-optical-flow/tree/main/GMFlow%2B)
- [GMFlowNet (CVPR 2022)](https://github.com/zhengcyyy/Dense-crowd-motion-analysis-based-on-optical-flow/tree/main/GMFlowNet)

## Other

* [Classic Optical Flow Methods](https://github.com/zhengcyyy/Dense-crowd-motion-analysis-based-on-optical-flow/tree/main/TraditionMethod)
  * Multithreaded classical optical flow annotation

* [Tools](https://github.com/zhengcyyy/Dense-crowd-motion-analysis-based-on-optical-flow/tree/main/utils)
  * MSE and mIoU metric analysis
  * Annotation data conversion
  * Video composition
  * TS video parsing
  * GIF generation

## References

* Baker, S., Scharstein, D., Lewis, J.P. et al. A Database and Evaluation Methodology for Optical Flow. Int J Comput Vis 92, 1–31 (2011). https://doi.org/10.1007/s11263-010-0390-2
