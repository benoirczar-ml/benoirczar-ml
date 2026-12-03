# Jarosław Kata

Linux, servers and AI-driven automation · websites (Astro, SEO, accessibility) · applied ML.
Based in Poland, open to **remote** work (junior/mid: Linux admin, DevOps, automation, AI-assisted web development).

## How I work

I use AI every day as a tool, not as autopilot: coding agents (Claude Code, opencode), local models on llama.cpp, my own MCP servers.
I define the problem, pick the direction, run and measure things on my own hardware, and decide the next step. What goes public here is work I can explain and defend.

Typical loop: `problem -> baseline -> measure -> change one thing -> measure again -> write it down`

## Now

### [WebMeter](https://github.com/benoirczar-ml/webmeter): [webmeter.pl](https://webmeter.pl)
Free website & online shop audit: technical SEO, visibility in AI chats (llms.txt, AI bots, JSON-LD), security & GDPR (headers, SSL, SPF/DMARC, trackers before consent), accessibility (WCAG), local SEO and performance.
Also detects WordPress core/plugin/theme versions against Wordfence vulnerability data and checks online shops for legal basics (terms, returns, VAT ID, Omnibus pricing).
Built from scratch: Astro front end, Fastify API, pg-boss queue on PostgreSQL, headless Chromium scanner isolated in its own Docker network with an SSRF firewall, Caddy, hardened OVH VPS, GDPR processing register in the repo.

### [nitro16-tuning](https://github.com/benoirczar-ml/nitro16-tuning)
Linux tuning for my Acer Nitro 16 (Ryzen 7840HS + RTX 4060), every change measured:
- GPU undervolt via V/F offset + clock lock (NVML): **2700 MHz instead of 2490, 6 °C cooler**, local LLM generation **+20%**,
- full-rate tensor cores (signed kernel module, Secure Boot on): **TF32 ×1.93, FP8 ×1.92, BF16 ×1.85**,
- ryzenadj CPU caps so the CPU doesn't cook the shared heatsink, one power-mode switch for CPU + GPU (systemd),
- workaround for an nvidia-powerd bug, own CUDA benchmark.

### [local-llm-workbench](https://github.com/benoirczar-ml/local-llm-workbench)
A fully local Claude-Code-style agent on a laptop GPU: llama.cpp models, opencode agent with a strict "inspect -> change -> verify" loop, MCP tools (Playwright browser, web search). Plus a small eval with automatically checked tasks (logic, code with hidden tests, tool calling) across 7 local models, and honest notes on what it does and does not tell you.

### Websites for small businesses
Fast, accessible, locally optimized sites built in my own workshop: Astro / Next.js templates, automated Lighthouse audits and separate AI agents for design, SEO, quality and security.

## Earlier: applied ML

### [MovieLens](https://github.com/benoirczar-ml/MovieLens)
End-to-end recommender on MovieLens 25M: ALS / Two-Tower + FAISS retrieval -> XGBoost/LightGBM ranking, full-catalog temporal leave-last holdout. Best ensemble Recall@20 `0.179`, NDCG@20 `0.075` (+31% Recall vs ALS baseline); fast GPU profile runs the full pipeline in `134 s`.

### [MolHIV](https://github.com/benoirczar-ml/MolHIV)
Graph classification on `ogbg-molhiv` (PyTorch Geometric). Compared GraphMLP, GIN/GINE, GINv2 + Virtual Node; `N=10` seeds: `0.763 ± 0.023` test ROC-AUC, ensemble `0.795`.

### [RUL](https://github.com/benoirczar-ml/RUL)
Remaining Useful Life on NASA C-MAPSS. Macro RMSE `46.2 -> 17.0` (-63%) through leakage fixes, causal features and FD-specific specialists. Still open: `FD004` is the bottleneck.

### [metro3](https://github.com/benoirczar-ml/metro3)
Predictive maintenance / early fault warning: event recall `4/4`, `1.9` false alerts/day, median lead time `589 min`. CLI pipeline, tests, MLflow.

### [acer-nitro16-linuwu-fan-curve](https://github.com/benoirczar-ml/acer-nitro16-linuwu-fan-curve)
Custom fan-curve daemon for Acer Nitro 16 on Linux (Linuwu-Sense driver), asymmetric response to keep noise down.

## Stack

- **Linux & infra:** Ubuntu, bash, systemd, Docker, Caddy, DNS, SSH/firewall hardening, OVH, AWS, Cloudflare
- **AI:** Claude Code, opencode, llama.cpp, MCP, local LLM benchmarking, CUDA
- **Web:** Astro, Next.js, TypeScript, Node.js, SEO, WCAG, Lighthouse
- **ML:** Python, PyTorch, PyTorch Geometric, scikit-learn, XGBoost, LightGBM, MLflow, pytest

## Contact

- LinkedIn: [jaroslaw-kata](https://www.linkedin.com/in/jaroslaw-kata/)
- Written contact works best for me, feel free to message.
