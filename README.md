# VFAi-X Releases

Public release channel for the **VFAi-X options-trading desktop app**.

> Source code lives in a private repository. This repo hosts the installer + update artifacts.

## 📥 Download the app

**[➜ VFAi-X-3.5v6-Setup.exe](https://github.com/thron-j/vfai-x-releases/releases/latest)** — 1.1 GB Windows installer

> A free GitHub account is required to download release assets (GitHub policy).

On first launch the app downloads the trading model (17 GB) from Hugging Face. A free Hugging Face account is required for that.

## 🧠 About the model

VFAi-X is powered by the **[VFAi-X 3.5 V2.7 model](https://huggingface.co/tjarvis91/vfai-x-3.5-9b-options)** on Hugging Face — a Volume/Price-Action options-trading model fine-tuned on Qwen3.5-9B. **228 of 233 correct calls** across three independent eval suites, including a 33-case hostile adversarial battery.

## ⚠️ Broker requirement: Tradier

The app trades through [Tradier](https://tradier.com) (paper or live). You bring your own Tradier API keys — **the installer ships zero secrets**.

Optional data-provider keys (Alpha Vantage, Finnhub, Nasdaq Data Link, xAI Grok) plug into Settings the same way.

## ⚠️ Chat behavior is degraded

V2.7 is fine-tuned **exclusively for structured trading decisions**. It is not a general-purpose chatbot. Knowing how to trade came at the cost of knowing how to chat — that trade-off was intentional.

## System requirements

| | Minimum | Recommended |
|---|---|---|
| OS | Windows 10/11 64-bit | Windows 11 |
| GPU | NVIDIA RTX 3060 12GB | RTX 5070 Ti 16GB |
| RAM | 16 GB | 32 GB |
| Disk | 25 GB free after model download | 50 GB |
| Docker | Required for vLLM (auto-installable) | — |

## Auto-updates

The installed app's built-in updater checks this repo for new releases. On first run you'll be prompted once for a free GitHub Personal Access Token (read-only, `public_repo` scope). The token is cached locally and reused on subsequent checks.

## Not financial advice

Outputs are model predictions. Past eval performance does not guarantee future returns. Options can lose more than their premium. Paper-trade before going live.
