# AD YUBI

<p align="center">
  <img src="media/ad-yubi-glove-and-gripper.png" alt="AD YUBI Glove (back) and AD YUBI Gripper (front) by Algomatic Dynamics" width="800">
</p>

**This is AD YUBI.**

Built on [YUBI](https://github.com/Toyota/yubi-hw), an open-source data collection system for Physical AI developed by the AI Robot Association (AIRoA), Toyota Motor Corporation’s Frontier Research Center, and the National Institute of Advanced Industrial Science and Technology (AIST).

The AD YUBI Glove (back) and AD YUBI Gripper (front), reimagined by Algomatic Dynamics.

**Make it yours. See what you can teach a robot.**

> **AD YUBI Glove and AD YUBI Gripper are products of Algomatic Dynamics. Neither is an official product of, or endorsed or certified by, Toyota Motor Corporation or the AI Robot Association (AIRoA).**

We thank the teams at Toyota and AIRoA and all [original YUBI contributors](#original-yubi-contributors) for making this work available to the community.

[AD YUBI hardware repository](https://github.com/algomatic-dynamics/ad-yubi-hw) · [Original YUBI project](https://yubi.airoa.io/) · [AD YUBI announcement (Japanese)](https://prtimes.com/main/html/rd/p/000000005.000186966.html)

## Original YUBI hardware

The images below show the original YUBI system and are included for reference.

<p align="center">
  <img src="media/teaser_v3.png" alt="YUBI Overview" width="600">
</p>

### Part Overview

<p align="center">
  <img src="media/YUBI_part_names.png" alt="YUBI Part Names" width="600">
</p>

- **YUBI Glove** — A wearable device for collecting finger motion data during teleoperation.
- **YUBI Gripper** — A robot-mounted gripper actuated by DYNAMIXEL servos for dexterous manipulation.
- **Stationary data collection desk** — A desk-mounted rig for data collection.
- **Portable data collection rig** — A wearable rig for portable data collection.

<p align="center">
  <img src="media/Stationary.png" alt="Stationary data collection desk" height="250">
  &nbsp;&nbsp;
  <img src="media/Portable.png" alt="Portable data collection rig" height="250">
</p>

## Repository Structure

```
.
├── MCAD/                       # Mechanical CAD and 3D printing files
│   ├── glove/
│   │   ├── STEP/
│   │   └── STL/
│   ├── gripper/
│   │   ├── STEP/
│   │   └── STL/
│   └── accessories/
│       ├── brackets/
│       │   ├── STEP/
│       │   └── STL/
│       ├── portable/
│       │   ├── STEP/
│       │   └── STL/
│       └── stationary/
│           ├── STEP/           # Reserved; no STEP files yet
│           └── STL/
├── docs/
│   ├── BOM/                    # Bills of materials (Markdown)
│   └── AssemblyInstruction/    # Assembly guides (PDF)
└── media/                      # Images for documentation
```

## Supported Robot Flanges

The [brackets directory](MCAD/accessories/brackets/) contains the parts for mounting the YUBI Gripper to a robot arm. Each supported arm uses a robot-specific flange together with a YUBI-side attachment, as listed below.

| Robot arm | Flange | YUBI-side attachment |
|-----------|--------|----------------------|
| Franka    | `FRANKA_FLANGE`  | `YUBI_ATTACHMENT` |
| OpenArm   | `OPENARM_FLANGE` | `YUBI_ATTACHMENT` |
| Unitree G1 | `UNITREE_G1_FLANGE` | N/A |

## Getting Started

1. Check the [Bill of Materials](docs/BOM/) to source the required components.
2. Print the parts from the STL folder for your [Glove](MCAD/glove/STL/), [Gripper](MCAD/gripper/STL/), or [mounting brackets](MCAD/accessories/brackets/STL/). For data collection rigs, see the [portable](MCAD/accessories/portable/STL/) or [stationary](MCAD/accessories/stationary/STL/) STL files.
3. Follow the [Assembly Instructions](docs/AssemblyInstruction/) to build the hardware.

## Related Repository

- [yubi-sw](https://github.com/airoa-org/yubi-sw) — Software (control, teleoperation)

## Commercial Use

Commercial manufacturing and sale of products based on YUBI are permitted
subject to CERN-OHL-W v2. See the [Commercial Use Guidelines](COMMERCIAL.md)
for practical guidance.

## Original YUBI Contributors

| Name | Affiliation | Role |
|------|-------------|------|
| Kazutomo Misao | Frontier Research Center, Toyota Motor Corporation | Project Lead |
| Yoshihiro Okumatsu | Frontier Research Center, Toyota Motor Corporation | Project Sub-Lead |
| Daiki Fukunaga | Frontier Research Center, Toyota Motor Corporation | Mechanical Design |
| Jumpei Arima | Frontier Research Center, Toyota Motor Corporation | Concept Design |
| Yuki Noguchi | Frontier Research Center, Toyota Motor Corporation | Concept Design |
| Makoto Sugiura| AI Robot Association | Data Collection Rig Design |
| Takehiko Ohkawa| AI Robot Association | Data Collection Concept Design |
| Masayoshi Tsuchinaga | Frontier Research Center, Toyota Motor Corporation | Core Maintainer |
| Yusuke Mizuoka | Frontier Research Center, Toyota Motor Corporation | Maintainer |

## Citation for the Original YUBI Project

If you use YUBI in your research, please cite:

```bibtex
@misc{ohkawa2026yubi,
      title={{YUBI}: Yielding Universal Bidigital Interface for Bimanual Dexterous Manipulation at Scale},
      author={Takehiko Ohkawa and Jumpei Arima and Yuki Noguchi and Masatoshi Tateno and Makoto Sugiura and Takuya Okubo and Kengo Ikeuchi and Yuma Shin and Hiroki Nishizawa and Naoaki Kanazawa and Yuki Wakayama and Daiki Fukunaga and Koshi Makihara and Tomohiro Motoda and Floris Erich and Yukiyasu Domae and Tatsuya Matsushima and Yoshihiro Okumatsu and Kei Ota},
      year={2026},
      eprint={2606.10244},
      archivePrefix={arXiv},
      primaryClass={cs.RO},
      url={https://arxiv.org/abs/2606.10244},
}
```

## License

This project is licensed under the [CERN Open Hardware Licence Version 2 - Weakly Reciprocal (CERN-OHL-W v2)](LICENSE).

Copyright 2026 Toyota Motor Corporation

README modified by Algomatic Dynamics on 2026-12-28 to identify this fork and distinguish AD YUBI from the original project.
