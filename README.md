# Fan Xinhang (`M47E1` / `FanShift`)

AI-native product builder bridging materials science, agent workflows, and production B2B systems.  
机械与材料科研出身，用 AI 工作流把复杂场景做成经得起真实流量与数据检验的可交付产品。

- **Personal Site**: [fanshift.me](https://fanshift.me/) ([Background](https://fanshift.me/background) · [Research](https://fanshift.me/research) · [Projects](https://fanshift.me/project) · [AI-Native](https://fanshift.me/ai-native) · [Lab / Infra](https://fanshift.me/lab-infra) · [CV & Contact](https://fanshift.me/connect))
- **Background**: BE (Hons) Mechanical Engineering, **USYD** · MPhil (ex-PhD) Materials Science, **NTU**
- **Focus**: AI for Science (materials & catalysis) · AI-native multi-agent systems · B2B product delivery
- **Based in**: Shanghai (open to Shanghai / Hangzhou / Shenzhen) · Open to **AI for Science (Materials)**, **AI Product**, and **AI-FDE / Workflow FDE** roles

---

## Selected Work / 代表工作

- **NappaBags — B2B OEM Platform & Hybrid-Cloud Multilingual AI Support**  
  Rebuilt from a 2C MVP into a B2B/OEM RFQ + CRM pipeline (~500 qualified inquiries in the first 4 months after launch, 20+ retained customers, 117 SKUs). Achieved `0.76s` first paint on live traffic with zero visual compromise (cutting 96% legacy jQuery overhead). Built a hybrid-cloud real-time AI sales assistant powered by local RTX 4090 (`150+ TPS` peak, second-level replies): 20 languages, 4-image visual SKU matching (`98.7%` Top-1 on degraded photos), `4.47 GB` legacy email RAG (`108 → 280/283`), hard guardrails (`66.7% → 0%` red-team violation rate), graceful offline fallback + one-click human takeover, with targeted SFT in progress. → [Case study](https://fanshift.me/project#nappabags)

- **SIGNAL:LINK — Multi-Device Local GPU & Agent Control Plane**  
  Unified local LLM switching (RTX 4090 ↔ tablet, mobile expansion in progress), multi-agent monitoring, cross-device briefings, and live customer-service takeover into a native WebView2 app (`58.9 KB` portable binary, `P95 < 0.3 ms` warm state). Runs strictly over Tailscale zero-trust private mesh with hardware-backed RSA-3072 signing and zero public exposure. → [Projects](https://fanshift.me/project)

- **3D-Printed Catalyst–Reactor (`NTU MPhil`, 2025) & Wet-Lab Data Audit**  
  DLP-printed porous zirconia TPMS scaffolds coated with Cu–ZnO for 1 atm CO₂ hydrogenation (`250–550 °C`): spiral vs. diamond CO yield per mass ≈2× (`250–450 °C`) and intact TPMS `+24.7%` vs. same-batch powder (`550 °C`). Audited 19 raw lab Excel sheets (`392` GC runs), caught a hidden `16×` flow-rate constant error, and built a reproducible Python verification pipeline. → [Research notes & data](https://fanshift.me/research)

- **Feedback Control v2 & Open Tools**  
  Rebuilt a bloated `135K`-line AI-generated feedback system down to `7,260` lines (`-94.6%`, zero production dependencies, isolated dual-worktree repair capped at Draft PR, `84/84` Win/WSL tests passing), alongside open-source utilities:
  - [`paradigm-shift-core`](https://github.com/M47E1/paradigm-shift-core) — Privacy-safe personal OS starter (Next.js + Three.js)
  - [`memory-clock`](https://github.com/M47E1/memory-clock) — Lightweight Windows memory dial & interval cleaner (C#, GPLv3)
  - [`paper-weather-widget`](https://github.com/M47E1/paper-weather-widget) — Native Win11 Liquid Glass weather widget (~13 MB RAM, 295 KB EXE)
  - [`leather-goods-imaging`](https://github.com/M47E1/leather-goods-imaging) — Identity-preserving product photography prompts & read-only checks
  - [`job-opportunity-scoring-model`](https://github.com/M47E1/job-opportunity-scoring-model) — Four-score framework for evaluating role fit and hiring feasibility

---

## Links & Machine-Readable Index

- **Website**: https://fanshift.me/
- **LinkedIn**: https://www.linkedin.com/in/xinhang-fan-4a890a1a5/
- **X**: https://x.com/M47E1
- **Email**: 2580054290qq@gmail.com
- **For AI Agents & Recruiters**: [`llms.txt`](https://fanshift.me/llms.txt) · [`llms-full.txt`](https://fanshift.me/llms-full.txt) · [`profile.json`](https://fanshift.me/profile.json) (core public pages also support `Accept: text/markdown`)
