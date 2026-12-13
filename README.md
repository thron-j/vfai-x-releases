# VFAi-X Releases (archived)

Historical release channel for **VFAi-X**, an experimental Windows desktop app for options-market research. It paired a locally hosted vision-language model with a Tradier brokerage connection.

**Current product:** [Qovaryx on Microsoft Store](https://apps.microsoft.com/detail/9PM4GV91FGFC) · [Product information](https://jehorizon.com/qovaryx/)

> **Status:** Archived research project. VFAi-X is no longer developed; its work continues in **Qovaryx**, a Windows trading app by [JE Horizon](https://jehorizon.com/qovaryx/). The source code is private. This repository only holds the historical installer and update artifacts attached to its releases.

## What the software did

- Ran a fine-tuned Qwen3.5-9B vision-language model locally (vLLM in Docker on an NVIDIA GPU) to produce structured trade-decision drafts from price, volume and chart context.
- Connected to the user's own Tradier account (paper or live) with the user's own API keys. **The installer ships no secrets.**
- Accepted optional market-data provider keys (Alpha Vantage, Finnhub, Nasdaq Data Link) through Settings.
- Updated itself from this repository's releases using a JSON update manifest attached to each release.

## About performance

Earlier versions of this page quoted model accuracy figures from small internal evaluation sets. Those figures were **not** evidence of trading performance. Later historical-replay testing on real market data found no demonstrated trading edge, so the figures have been removed. The model weights remain on Hugging Face as [research references](https://huggingface.co/tjarvis91/vfai-x-3.5-9b-options).

## Historical system requirements

| | Minimum | Recommended |
|---|---|---|
| OS | Windows 10/11 64-bit | Windows 11 |
| GPU | NVIDIA, 12 GB VRAM | NVIDIA, 16 GB VRAM |
| RAM | 16 GB | 32 GB |
| Disk | 25 GB free after model download | 50 GB |
| Docker | Required for vLLM | — |

## Not financial advice

Model outputs are research output, not recommendations. Options trading can lose more than the premium paid.

## Attribution

Credit for the original documentation.

> Thomas D. Jarvis, JE Horizon LLC (https://jehorizon.com)

Questions or feedback? [Join the JE Horizon Discord][je-horizon-discord].

[je-horizon-discord]: https://discord.gg/PtuHZDv5ju
