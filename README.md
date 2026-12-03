<div align="center">
  <h1>DALIO</h1>
  <h2>Degeneracy-Aware, Efficient LiDAR-Inertial Odometry With Adaptive Multiresolution Mapping</h2>
  <h3>IEEE/ASME Transactions on Mechatronics · 2026</h3>
  <p>
    Haoda Zhu, Fangcheng Zhu, Yuhao Fang, Jiale Han, Yunfan Ren,<br>
    Siqi Liang, Longji Yin, Jie Mei, and Fu Zhang
  </p>
  <p><a href="https://haodazhu.com/projects/dalio/"><img src="./assets/dalio-mark.svg" width="62" height="62" alt="DALIO logo"></a></p>
  <p>
    <a href="https://haodazhu.com/projects/dalio/"><img src="./assets/badge-project.svg" alt="Project page" height="28"></a>
    <a href="./paper/DALIO.pdf"><img src="./assets/badge-paper.svg" alt="Accepted manuscript PDF" height="28"></a>
    <a href="https://arxiv.org/abs/2611.40511"><img src="./assets/badge-arxiv.svg" alt="arXiv: 2611.40511" height="28"></a>
    <a href="https://doi.org/10.1109/TMECH.2026.3743676"><img src="./assets/badge-ieee.svg" alt="IEEE Xplore publication" height="28"></a>
    <a href="https://www.youtube.com/watch?v=pYbZVOGdy2s"><img src="./assets/badge-youtube.svg" alt="YouTube: DALIO project film" height="28"></a>
    <a href="https://b23.tv/8bFkk7p"><img src="./assets/badge-bilibili.svg" alt="Bilibili: DALIO project film" height="28"></a>
  </p>
</div>

## Updates

- **Dec. 3, 2026** — Code access requests: a first batch of requests has already been reviewed and answered. GitHub limits how many repository invitations we can send over a given period, so the remaining requests will be approved over the next few days rather than all at once. If your request has not been approved after a long wait, please contact us at [haodazhumars@connect.hku.hk](mailto:haodazhumars@connect.hku.hk).
- **Dec. 1, 2026** — Added the [accepted manuscript](./paper/DALIO.pdf), field-experiment figures, and demo clips to this showcase.
- **Nov. 2, 2026** — The paper's DOI was registered. Read the version of record on [IEEE Xplore](https://doi.org/10.1109/TMECH.2026.3743676).

## Source Code

The source code is distributed separately. To request access, please fill out the [DALIO Code Access Request form](https://docs.google.com/forms/d/e/1FAIpQLSfFVwHnwylZmJ0zMI8Z0hrNX7rCVel0nxTsePd24kVJlwoWgw/viewform). Requests are reviewed individually.

## Highlights

### Computation on demand

How many points does a pose update really need? DALIO answers from the geometry of the current scan. Registration can stop early, while the map still receives observations from the whole scan.

[![DALIO system overview and MultiMap structure](./assets/system-overview.webp)](https://haodazhu.com/projects/dalio/#method)

- **Choose enough points.** Process undistorted scan points in batches. Stop registration once the accumulated measurements constrain the pose sufficiently.
- **Protect weak directions.** If all batches have been used and degeneracy persists, suppress LiDAR corrections along poorly observed directions.
- **Refine where needed.** Keep a representative observed point where a coarse voxel is sufficient. Subdivide non-planar regions to retain finer geometry.

### Across the indoor–outdoor boundary

On a 181 m flight reaching 5 m/s, the UAV leaves the building, completes an outdoor loop and returns indoors. The map preserves fine indoor structure without storing the entire outdoor scene at the finest scale.

![Paper teaser: velocity-coloured outdoor flight trajectory, indoor view and multiresolution point map](./assets/indoor-outdoor-flight.webp)

*The trajectory is coloured by speed. In the MultiMap inset, green denotes lower resolution and red denotes higher resolution.*

[![Animated preview of the indoor–outdoor transition and live point-cloud map](./assets/indoor-outdoor-preview.gif)](./assets/indoor-outdoor-flight.mp4)

[Watch the indoor–outdoor flight clip (MP4)](./assets/indoor-outdoor-flight.mp4)

### Forest flight

In a separate high-speed trial, the aircraft completed two loops between five waypoints and reached 8 m/s.

![Forest flight point cloud, velocity-coloured trajectory, planning displays and recorded flight views](./assets/forest-flight.webp)

[Watch the forest flight clip (MP4)](./assets/forest-flight.mp4)

## Contributions

Many thanks to our labmates Zhengzhe Xu and Kaiwen Jiang for their outstanding contributions to the Forest Flight experiments. This impressive demo wouldn't have been possible without their support. You can watch demos of other flight strategies here: https://b23.tv/ZIs5sRk

## Citation

If you use DALIO in your research, please cite:

```bibtex
@article{zhu2026dalio,
  author  = {Zhu, Haoda and Zhu, Fangcheng and Fang, Yuhao and Han, Jiale
             and Ren, Yunfan and Liang, Siqi and Yin, Longji and Mei, Jie
             and Zhang, Fu},
  title   = {{DALIO}: Degeneracy-Aware, Efficient {LiDAR}-Inertial Odometry
             With Adaptive Multiresolution Mapping},
  journal = {IEEE/ASME Transactions on Mechatronics},
  year    = {2026},
  pages   = {1--12},
  doi     = {10.1109/TMECH.2026.3743676}
}
```
