简体中文 | [English](README_en.md)

# Lite-teleop · 发布下载仓库

**Prime-Lite** 是 DeepCybo 的双臂机器人平台：每条手臂 7 个旋转关节 + 1 个夹爪（共 16 电机），通过 VR 头显手柄的 6D 位姿实时遥操作，内置逆运动学解算、重力补偿、标定与安全防护。

本仓库仅用于发布 **Lite-teleop VR 遥操作程序**的安装包（`.deb`），不含源代码。

## 下载

前往 [Releases](../../releases) 页面下载最新版本。

| 发行版 | 适配硬件 | 说明 |
| --- | --- | --- |
| `lite-teleop-pico4ultra-v1.1.0` | PICO 4 Ultra | 4 个 deb 安装包 + 安装使用指南 |

## 安装（摘要）

- **系统要求**：Ubuntu 24.04（amd64），Python 3.12，磁盘 ≥ 5GB，安装时需联网
- **安装命令**：

```bash
cd <deb所在目录>
sha256sum -c SHA256SUMS.txt          # 校验完整性（4 行 OK 即可）
sudo apt install ./prime-lite-vr-*.deb
```

完整流程（自检、装头显 APK、标定、连接、启动）请阅读发行版附件中的**《安装使用指南（客户版）》**。

## 许可

版权所有 © 2026 DeepCybo。保留所有权利。

安装包为闭源商业软件，仅授权 DeepCybo 客户按交付协议使用；不得再分发、反编译或用于其他用途。安装包内嵌的第三方开源组件遵循其各自附带的许可文件（安装后见 `/opt/prime-lite-vr/` 下的许可证目录）。

## 联系

如需购买、授权或技术支持，请联系 DeepCybo。
