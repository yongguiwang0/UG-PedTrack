# UG-PedTrack

**UG-PedTrack** is an underground multimodal pedestrian tracking dataset collected in a physical cave-like environment. It is designed to support research on reliable pedestrian tracking under challenging conditions, including low illumination, uneven lighting, complex backgrounds, occlusion, and simultaneous motion of the sensing platform and pedestrians.

The dataset provides synchronized visible/near-infrared (NIR) images, LiDAR point clouds, ego-motion information, and pedestrian annotations for evaluating multimodal multi-object tracking and identity continuity.

## Dataset Features

- **Multimodal sensing:** An adaptive visible/NIR camera, a Livox Mid-360 LiDAR, and ego-motion information from inertial and LiDAR–inertial sensing.
- **Challenging environment:** A physical cave-like site with degraded lighting, clutter, and partial occlusion.
- **Tracking annotations:** Pedestrian 2D bounding boxes, LiDAR-based 3D bounding boxes, and cross-frame identity labels.
- **Two identity protocols:** Global identity evaluation and observable short-term identity evaluation for assessing different aspects of track continuity.

## Dataset Statistics

| Item | Description |
|---|---|
| Environment | Physical site simulating natural cave conditions |
| Camera | Adaptive visible/NIR camera |
| Image resolution | 640 × 480 |
| Average camera frame rate | 29.67 Hz |
| LiDAR | Livox Mid-360 (approximately 10 Hz) |
| Unlabeled frames | 4,461 |
| Annotated frames | 3,291 |
| Pedestrian observations | 4,165 |
| Global identities | 7 |
| Observable short-term identities | 12 |
| Camera–LiDAR timestamp offset | 7.234 ms mean; 15.483 ms 95th percentile |

## Annotations and Evaluation Protocols

UG-PedTrack includes manually verified pedestrian 2D bounding boxes, cross-frame identities, and LiDAR-based 3D annotations containing target centers, dimensions, orientations, and validity information.

Two complementary identity evaluation protocols are provided:

- **Global identity:** Maintains each pedestrian's identity across observation intervals, including extended departures and reappearances.
- **Observable short-term identity:** Uses manually reviewed observable trajectory segments and assigns a new identity after reappearance following a prolonged departure.

Both protocols use the same annotated frames and bounding boxes; only the identity partitioning differs.

## Dataset Access

**Dataset archive:** `UG-PedTrack.zip`

**Baidu Netdisk:** [Access UG-PedTrack.zip](https://pan.baidu.com/s/1PWQsnQEGqJsNoBxpNVFBsQ)

The dataset is currently available **upon request**. To obtain the Baidu Netdisk access code, please contact:

**Email:** [2410300@tongji.edu.cn](mailto:2410300@tongji.edu.cn)

We will reply with the access code. Public release of the complete dataset is planned after acceptance of the associated manuscript.

## Associated Manuscript

*Evidence-Constrained Cognitive Multi-Object Tracking in Degraded Environments*

Citation details will be added when the manuscript is published.
