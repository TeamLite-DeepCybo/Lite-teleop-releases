[简体中文](README.md) | English

# Lite-teleop · Release Downloads

**Prime-Lite** is DeepCybo's dual-arm robot platform — each arm has 7 rotary joints + 1 gripper (16 motors total) — teleoperated via the 6D pose of VR headset controllers, with inverse kinematics, gravity compensation, calibration, and safety guards built in.

This repository is for distributing **Lite-teleop VR teleoperation** installer packages (`.deb`) only. It contains no source code.

## Downloads

Go to the [Releases](../../releases) page for the latest version.

| Release | Hardware | Contents |
| --- | --- | --- |
| `lite-teleop-pico4ultra-v1.1.0` | PICO 4 Ultra | 4 deb packages + installation guide |

## Install (summary)

- **Requirements**: Ubuntu 24.04 (amd64), Python 3.12, ≥ 5GB disk, internet access during installation
- **Install**:

```bash
cd <directory-with-debs>
sha256sum -c SHA256SUMS.txt          # verify integrity (all 4 lines OK)
sudo apt install ./prime-lite-vr-*.deb
```

For the full workflow (self-check, headset APK install, calibration, connection, launch), read the **Installation Guide** attached to the release.

## License

Copyright © 2026 DeepCybo. All rights reserved.

The packages are closed-source commercial software, licensed to DeepCybo customers under their delivery agreement only; redistribution, decompilation, or any other use is prohibited. Third-party open-source components bundled inside follow their own licenses (see the license directory under `/opt/prime-lite-vr/` after installation).

## Contact

For purchasing, licensing, or technical support, please contact DeepCybo.
