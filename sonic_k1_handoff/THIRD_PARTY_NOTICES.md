# Third-Party Software and Assets

This project incorporates third-party software, pretrained
machine learning models, robot descriptions, and motion assets.

## SONIC-K1

Author: Kyrylo Kolesnichenko, ATR Lab
Repository: https://github.com/Kyk0/sonic-k1
License: Apache License 2.0

Applicable components include the SONIC-K1 motion tracking
implementation and associated source code.

License: licenses/sonic_k1/LICENSE
Notice: licenses/sonic_k1/NOTICE

## NVIDIA SONIC

Copyright (c) 2026 NVIDIA CORPORATION & AFFILIATES.

Repository: https://github.com/NVlabs/GR00T-WholeBodyControl
License: Apache License 2.0

SONIC-K1 builds upon NVIDIA's SONIC whole-body motion
tracking framework.

## Booster Robotics

Copyright (c) 2025, BoosterRobotics.

Repository: https://github.com/BoosterRobotics/booster_assets
License: BSD 3-Clause

Applicable components:
- assets/meshes/
- assets/k1.xml

License: licenses/booster_robotics/LICENSE

## SONIC-K1 Pretrained Model

Copyright (c) 2026 Kyrylo Kolesnichenko, ATR Lab.

Source: https://huggingface.co/Kyry10/sonic-k1
License: CC BY-NC 4.0
https://creativecommons.org/licenses/by-nc/4.0/

Applicable components:
- policy/policy_g1.onnx

License: licenses/model_release/LICENSE
Notice: licenses/model_release/NOTICE

## SONIC-K1 Sample Motions

Source: https://github.com/Kyk0/sonic-k1
License: CC BY-NC 4.0
https://creativecommons.org/licenses/by-nc/4.0/

The ten upstream sample motions are robot trajectories
recorded from SONIC-K1 in simulation.

Additional attribution and licensing information:
licenses/sample_motions/README.md

## Licensing Scope

All third-party components retain their respective licenses.
The pretrained model and upstream sample motions are restricted
to noncommercial use.

Any license covering original contributions to this repository
does not override the licensing terms of third-party components.
