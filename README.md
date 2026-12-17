<h1 align="center">EgoTrack</h1>

<p align="center">
  <strong>Learning Humanoid Loco-Manipulation from Human Egocentric Demonstrations</strong>
</p>

<p align="center">
  <a href="https://arxiv.org/abs/2612.25410">arXiv:2612.25410</a> ·
  <a href="https://arxiv.org/pdf/2612.25410">Paper (PDF)</a> ·
  <strong>Code coming soon</strong>
</p>

![EgoTrack turns first-person human demonstrations into training data for a world action model that controls a Unitree G1.](assets/egotrack.png)

**EgoTrack** teaches humanoids to walk, reach, and manipulate objects using first-person human demonstrations. People can record a new task with a wearable camera and motion trackers, without a robot on site.

- **Pretraining.** We keep the original viewpoint of public videos and render robot arms following the human motions. We use 308,000 such episodes to train a 6B world action model to predict future video and whole-body motion together.
- **Task adaptation.** We replay human demonstrations in simulation, correct the motion commands, and reconstruct the scene through the robot’s head camera. We combine the aligned images, body states, and commands with a few teleoperated demonstrations.

## Real-world results

We tested the Unitree G1 on three tasks across 36 trials per method. The robot had to carry a bottle to a shelf, walk to a table and grasp a red bottle, or load clothes into a washing machine.

| Training data | Teleoperated demos per task | Mean process success | Task completion |
|:---|:---:|---:|---:|
| Teleoperation only | 5 | 32.9% | 8.3% |
| Teleoperation only | 80 | 44.1% | 19.4% |
| **EgoTrack** with human demonstrations | **5** | **63.2%** | **38.9%** |

Process success gives partial credit for intermediate steps. Task completion counts only trials that reached the final step. See [Table 1 in the paper](https://arxiv.org/pdf/2612.25410).

## Citation

```bibtex
@article{wang2026egotrack,
  title   = {{EgoTrack}: Learning Humanoid Loco-Manipulation from Human Egocentric Demonstrations},
  author  = {Wang, Bin and Tang, Zenghao and Zhang, Pingrui and Wang, ZiRui and
             Chen, Zhangrui and Xu, Furui and Xing, Liangjun and Xue, Yufei and
             Chen, Xinyi and Chen, Kaixu and Xu, Xiaoxu and Wang, Jingbo and
             Li, Kailin and Zhang, Weinan},
  journal = {arXiv preprint arXiv:2612.25410},
  year    = {2026},
  url     = {https://arxiv.org/abs/2612.25410}
}
```
