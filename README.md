# TrustDrop v1.0 🛡️

<p align="center">
  <img src="assets/demo.gif" alt="TrustDrop Demo" width="600">
</p>

A specialized Android automation tool for seamless CA certificate injection and system-level trust management. Designed to simplify SSL pinning bypass and dynamic analysis for security researchers.

## ✨ Features

- **One-Click Injection:** Support for `.pem`, `.crt`, `.der`, and `.cer` formats.
- **System-Level Trust:** Automatically moves certificates to `/system/etc/security/cacerts/`.
- **Automatic Hashing:** Handles OpenSSL `subject_hash_old` generation internally.
- **Modern Root Support:** Fully compatible with **KernelSU**, Magisk, and custom ROMs.
- **Smart Reboot:** One-tap system reboot to apply trust changes immediately.

## 📋 Prerequisites

* **Root Access** (KernelSU or Magisk) for system partition modifications.

## 🚀 Installation

1. **Download** `trustdrop-v1.0.0.zip` from the releases.
2. **Open Root Manager** (KernelSU/Magisk) → **Modules** → tap **+**
3. **Select the zip** → **Reboot** your device.
4. **KSU Manager** → **Modules** → **TrustDrop** → tap **Open WebUI**
5. **Tap Choose File** and select your CA certificate to inject.


## 👤 Author

**Arvin Jangid** *Security Researcher & Developer*


<p align="left">
  <a href="https://github.com/arvinjangid">
    <img src="https://img.shields.io/badge/GitHub-arvinjangid-181717?style=for-the-badge&logo=github&logoColor=white" />
  </a>
</p>

> **Crafted with care by [arvinjangid](https://github.com/arvinjangid)**
