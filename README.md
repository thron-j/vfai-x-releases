# VFAi-X Releases

This repository hosts **release artifacts** (update ZIPs and manifests) for the [VFAi-X options trading desktop app](https://github.com/thron-j/vfxai-trader).

> The source code lives in a separate private repository. This repo only contains the binary update packages that the in-app updater downloads.

---

## 📦 Latest release

Get the latest update package from [Releases](https://github.com/thron-j/vfai-x-releases/releases/latest).

Each release contains:

- `vfai-x-update-<version>.zip` — the update payload (app + Python backend + scripts)
- `vfai-update-manifest-<version>.json` — version, asset name, SHA-256 hash, timestamp

The desktop app's built-in updater pulls these automatically. You don't need to download manually unless you're doing a fresh install.

---

## 🧠 Model weights

The trading model (~17 GB merged 9B) lives on Hugging Face:

**[tjarvis91/vfai-x-3.5-9b-options](https://huggingface.co/tjarvis91/vfai-x-3.5-9b-options)**

The desktop app downloads the model on first run after you accept the gated terms on Hugging Face.

---

## 🖥️ Desktop app

The full desktop application — Electron UI, Python backend, Tradier integration, paper + live trading modes — installs via the update packages in this repo.

First-time setup walkthrough is in the source repo's README *(coming with the public-source release)*.

---

## ⚖️ License & disclaimer

Apache 2.0 (inherits from underlying [Qwen3-VL-9B-Instruct](https://huggingface.co/Qwen/Qwen3-VL-9B-Instruct) base model).

**This is a research and educational tool. It is NOT investment advice.** Trading involves risk of substantial loss. Paper-trade for at least 90 days before risking real capital. The authors are not Registered Investment Advisors and accept no liability for losses incurred from use of this software.

---

## 🔐 Verifying a release

Each release ZIP has a SHA-256 hash in its manifest. To verify:

```powershell
$expected = (Get-Content vfai-update-manifest-3.5v2.json | ConvertFrom-Json).sha256
$actual = (Get-FileHash vfai-x-update-3.5v2.zip -Algorithm SHA256).Hash.ToLower()
if ($expected -eq $actual) { "OK" } else { "MISMATCH — do not install" }
```
