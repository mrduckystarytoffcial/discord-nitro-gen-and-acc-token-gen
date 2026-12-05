Got it—**Rana Abdullah Javed**.

Here is your corrected `README.md` for **NormalGen** with **Javed** spelled properly:

```markdown
# ⚡ NormalGen — Multi-Worker Browser & ADB Automation Engine

![Python](https://img.shields.io/badge/Python-3.13-blue?style=for-the-badge&logo=python)
![Browser](https://img.shields.io/badge/Engine-Microsoft%20Edge%20%2B%20ADB-emerald?style=for-the-badge)
![Config](https://img.shields.io/badge/Config-YAML%20Driven-cyan?style=for-the-badge)
![Workers](https://img.shields.io/badge/Architecture-Multi--Worker%20Profiles-purple?style=for-the-badge)

**NormalGen** is a multi-threaded browser and Android Debug Bridge (ADB) automation suite built on Python 3.13. It orchestrates isolated Microsoft Edge worker profiles, automated proxy authentication extensions, CAPTCHA solver hooks, and behavioral humanization pipelines.

Maintained & Packaged by **Rana Abdullah Javed**.

---

## 🏗️ Core Architecture & Modules
* **`edge` (`edge.cpython-313.pyc`):** Core Microsoft Edge automation engine handling multi-worker browser sessions and isolated profile contexts.
* **`adb_manager` (`adb_manager.cpython-313.pyc`):** Android Debug Bridge (ADB) controller for mobile device/emulator orchestration and IP rotation.
* **`humanize` (`humanize.cpython-313.pyc`):** Behavioral humanization module that applies randomized avatars (`humanizer/avatar/`) and organic pacing to generated sessions.
* **`pv` (`pv.cpython-313.pyc`):** Phone/profile verification handler integrated into the main pipeline.
* **Extension & Proxy Workers (`extras/`):** Pre-configured worker extensions (`nonecap_ext_worker_0`–`4` and `_proxy_auth_ext`) for automated challenge solving and per-profile proxy authentication.

---

## 📁 Project Structure
```text
normalgen/
├── __pycache__/
│   ├── adb_manager.cpython-313.pyc
│   ├── edge.cpython-313.pyc
│   ├── humanize.cpython-313.pyc
│   └── pv.cpython-313.pyc
├── config/
│   └── config.yaml
├── extras/
│   ├── nonecap_ext/
│   ├── nonecap_ext_worker_0..4/
│   └── nonecap_profile_*/
├── humanizer/
│   └── avatar/
└── README.md

```

---

## ⚙️ Configuration & Setup

1. **Extract the Archive:**
Unzip `normalgen.zip` into a local working directory on Windows.
2. **Configure Runtime Settings:**
Open `config/config.yaml` to set your worker count, proxy credentials, API keys, and ADB preferences.
3. **Python 3.13 Runtime:**
Ensure **Python 3.13** is installed on your machine (compiled `.cpython-313.pyc` bytecode requires Python 3.13 to execute).

---

## ⚠️ Disclaimer

This repository is archived and shared for **educational, reverse-engineering, and automation research purposes only**. Ensure compliance with all applicable platform Terms of Service.

---

## 👨‍💻 Author

**Rana Abdullah Javed** — Full-Stack Web Developer, Cloud Infrastructure Engineer, Bot & Automation Developer.

=

