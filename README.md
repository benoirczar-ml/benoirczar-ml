# Jarosław Kata · BenoirCzar

I work close to the metal and close to production: **Linux kernel and drivers, servers and infrastructure, AI-assisted development, applied ML**.
Based in Poland, open to **remote** work (junior/mid: Linux admin, DevOps, embedded Linux, automation, AI-assisted web development).

## How I work

I use AI every day as a tool, not as autopilot: coding agents (Claude Code, opencode), local models on llama.cpp, my own MCP servers.
I define the problem, pick the direction, run and measure things on my own hardware, and decide the next step. What goes public here is work I can explain and defend.

Typical loop: `problem -> baseline -> measure -> change one thing -> measure again -> write it down`

## Low-level Linux & hardware

### [galaxy-s10-shannon-modem-aarch64-nura](https://github.com/benoirczar-ml/galaxy-s10-shannon-modem-aarch64-nura)
Bringing up the Samsung Shannon (S5000AP) modem of a Galaxy S10 (Exynos 9820) on mainline Linux / Nura (formerly postmarketOS), from scratch by reverse engineering, with no vendor code or blobs in the repo:
- own kernel modules: mailbox, shared memory, CP boot, SIPC5/SBD link layer, packet processor and `rmnet` network devices,
- userspace daemon that speaks Samsung IPC to the modem and emulates an AT port, so stock **ModemManager / NetworkManager / GNOME** just work,
- working: LTE registration, signal, **SMS, USSD, call control, LTE data**; still missing: call audio (needs an ABOX DSP driver),
- safety first: the real EFS partition is never written, everything runs against a sandbox copy.

### [nitro16-tuning](https://github.com/benoirczar-ml/nitro16-tuning)
Linux tuning for my Acer Nitro 16 (Ryzen 7840HS + RTX 4060), every change measured:
- GPU undervolt via V/F offset + clock lock (NVML): **2700 MHz instead of 2490, 6 °C cooler**, local LLM generation **+20%**,
- full-rate tensor cores (signed kernel module, Secure Boot on): **TF32 ×1.93, FP8 ×1.92, BF16 ×1.85**,
- ryzenadj CPU caps so the CPU doesn't cook the shared heatsink, one power-mode switch for CPU + GPU (systemd),
- workaround for an nvidia-powerd bug, own CUDA benchmark.

### [acer-nitro16-linuwu-fan-curve](https://github.com/benoirczar-ml/acer-nitro16-linuwu-fan-curve)
Custom fan-curve daemon for Acer Nitro 16 on Linux (Linuwu-Sense driver), asymmetric response to keep noise down.

## Web & infrastructure

### [webmeter](https://github.com/benoirczar-ml/webmeter) · [webmeter.pl](https://webmeter.pl)
Free website and online-shop audit, live in production. Enter an address, get a scored PDF report in about a minute: speed, SEO, security, accessibility, technology (WordPress versions vs the Wordfence vulnerability database) and Polish shop legal checks (terms, returns, Omnibus pricing).
Designed, built and run alone, from code to server to GDPR compliance:
- Astro + Fastify 5 + pg-boss on PostgreSQL 17, headless Chromium scanner in its own Docker network with a firewall that blocks private ranges (SSRF protection),
- Caddy with security headers and CSP, key-only SSH, automatic rollback of SSH changes, daily database backups,
- GitHub Actions: tests, types and build on every push, SSH deploy, monitoring every 15 min.

### Websites for small businesses
Fast, accessible, locally optimized sites built in my own workshop: Astro / Next.js templates, automated Lighthouse audits and separate AI agents for design, SEO, quality and security.

## AI tooling

### [local-llm-workbench](https://github.com/benoirczar-ml/local-llm-workbench)
A fully local Claude-Code-style agent on a laptop GPU: llama.cpp models, opencode agent with a strict "inspect -> change -> verify" loop, MCP tools (Playwright browser, web search). Plus a small eval with automatically checked tasks (logic, code with hidden tests, tool calling) across 7 local models, and honest notes on what it does and does not tell you.

### [ml-stack](https://github.com/benoirczar-ml/ml-stack)
One conda env with the whole NVIDIA GPU ML stack (RAPIDS, PyTorch, JAX, XGBoost/CatBoost, HF/PEFT/TRL, bitsandbytes, ONNX GPU, faster-whisper, nvcc), installed with one command on Ubuntu from a pinned lockfile and verified by a **25-check test that runs real work on the GPU**, not just imports.

## Applied ML

### [MovieLens](https://github.com/benoirczar-ml/MovieLens)
End-to-end recommender on MovieLens 25M: ALS / Two-Tower + FAISS retrieval -> XGBoost/LightGBM ranking, full-catalog temporal leave-last holdout. Best ensemble Recall@20 `0.179`, NDCG@20 `0.075` (+31% Recall vs ALS baseline); fast GPU profile runs the full pipeline in `134 s`.

### [MolHIV](https://github.com/benoirczar-ml/MolHIV)
Graph classification on `ogbg-molhiv` (PyTorch Geometric). Compared GraphMLP, GIN/GINE, GINv2 + Virtual Node; `N=10` seeds: `0.763 ± 0.023` test ROC-AUC, ensemble `0.795`.

### [RUL](https://github.com/benoirczar-ml/RUL)
Remaining Useful Life on NASA C-MAPSS. Macro RMSE `46.2 -> 17.0` (-63%) through leakage fixes, causal features and FD-specific specialists. Still open: `FD004` is the bottleneck.

### [metro3](https://github.com/benoirczar-ml/metro3)
Predictive maintenance / early fault warning: event recall `4/4`, `1.9` false alerts/day, median lead time `589 min`. CLI pipeline, tests, MLflow.

## Other

### [ITZLI](https://github.com/benoirczar-ml/ITZLI)
Design and Rust sketch of a tagging layer for the Aleph Zero Common shielded pool: ECDH shared secret -> Poseidon tag -> indexed lookup, instead of trial-decrypting every note (O(n) wallet sync).

## Stack

- **Embedded & RE:** Linux kernel modules, device tree, ARM64 disassembly (capstone), protocol reverse engineering, ModemManager / NetworkManager
- **Linux & infra:** Ubuntu, Alpine, bash, systemd, Docker, Caddy, PostgreSQL, DNS, SSH/firewall hardening, GitHub Actions, OVH, AWS, Cloudflare
- **AI:** Claude Code, opencode, llama.cpp, MCP, local LLM benchmarking, CUDA
- **Web:** Astro, Next.js, Fastify, TypeScript, Node.js, SEO, WCAG, Lighthouse
- **ML:** Python, PyTorch, PyTorch Geometric, RAPIDS, scikit-learn, XGBoost, LightGBM, MLflow, pytest
- **Other:** Rust

## Contact

- LinkedIn: [jaroslaw-kata](https://www.linkedin.com/in/jaroslaw-kata/)
- Written contact works best for me, feel free to message.
- If something here helped you: [buymeacoffee.com/benoirczar](https://buymeacoffee.com/benoirczar)
