SONIC-K1 BOOSTER K1 ROBOT TEST
=====================================
Inference model:    policy/policy_g1.onnx
Inference core:     sonic_k1.py
Robot interface:    robot.py
Deployment app:     app.py
Startup wrapper:    run.sh
Configuration:      policy/k1_plant.json
Robot model:        assets/k1.xml, assets/meshes/
Kata trajectory:    motions/kata_back_view_k1.npz
Original kata:      source_motions/kata_back_view_k1_sonic_original.npz
Stand test clip:    motions/00_stand_10s.npz
SHA256 checksums:   SHA256SUMS.txt

Origin:
 Code: https://github.com/Kyk0/sonic-k1 (sonic_k1_deploy/)
 Weights: https://huggingface.co/Kyry10/sonic-k1
 Source motion: GMR retargeted from user's kata, converted to SONIC-K1 format.

REQUIRED CHECKS BEFORE PHYSICAL ACTUATION
- Confirm Booster K1 version, firmware, ROS 2 / SDK compatibility, and joint map.
- Confirm hardware joint/velocity/torque and torque-speed limits and safe stop.
- Start with non-actuating `./run.sh --dry-run` on the robot computer.
- Rehearse `python3 app.py --sim` on an appropriate testing machine.
- Only a qualified hardware operator should perform supported, restrained
  live tests with physical emergency stop and fall protection.
- Do NOT immediately run the full 46-second kata on the robot.

Known limitations from prior tests:
- Raw SONIC policy requested joint targets outside mechanical joint limits.
- Guarded MuJoCo run limited targets during 1,381 / 2,318 kata control steps.
- Guarded MuJoCo actual positions exceeded configured limits by up to 0.0301 rad.
- Hardware torque-speed constraints and full kata execution NOT validated.
- Successful simulation or --dry-run is not a safety certification.

Licenses:
 Verify source and model weight licenses before redistribution or commercial use.
 Review licenses/ and the upstream release pages.
