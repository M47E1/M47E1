# Fan Xinhang (`M47E1` / `FanShift`)

**AI-native Product Builder | Multi-Agent Systems & AI for Science**  
Building [HyperADE](https://github.com/M47E1/HyperADE) and [NappaBags](https://nappabags.com/). Materials research at NTU (MPhil), mechanical engineering at USYD (BE Hons); previously North America Liquid Cooling PM Intern at Envicool.

机械工程与材料科研背景，目前专注多智能体协作系统、真实业务 AI 落地与 AI for Science 工作流。

- **Personal Site**: [fanshift.me](https://fanshift.me/) ([Background](https://fanshift.me/background) · [Projects](https://fanshift.me/project) · [AI-Native](https://fanshift.me/ai-native) · [Research](https://fanshift.me/research) · [Lab / Infra](https://fanshift.me/lab-infra) · [CV & Contact](https://fanshift.me/connect))
- **Focus**: Multi-agent orchestration & human-in-the-loop tooling · Enterprise RAG & agent commerce · Scientific data QA & AI4S workflows
- **Based in**: Shanghai · Open to **AI-FDE / Workflow FDE**, **AI Product Manager**, and **AI for Science** roles (Shanghai / Hangzhou / Shenzhen)

---

## Selected Work / 代表工作

### 1. [HyperADE](https://github.com/M47E1/HyperADE) — Local-First Multi-Agent Workspace (`MIT`, `v1.0.0`)
Local-first war room and multi-device command deck for existing AI coding CLIs (`Claude Code`, `Codex`, `Gemini CLI`, and custom ACP agents) across Windows, macOS, Linux, and mobile PWA.
- **Architecture**: Python 3.10+ stdlib core (`0` third-party runtime dependencies), zero telemetry, zero Docker, zero Electron; Tailscale mesh discovery, LAN AEAD v2 encryption, and optional native Windows shell.
- **Multi-Agent Collaboration**: Multi-agent Rooms with isolated Git worktrees for non-read-only seats, `divide` / `independent` synthesis workflows, cross-agent **Second Look** review, unified approval inbox, built-in MCP Server / Room MCP, bidirectional Drop v2 file streaming, 11 optional modules, and HMAC-verified automations (never auto-pushes or auto-merges).
- **Evolution**: Evolved from a private 3-device zero-trust RTX 4090 control plane into an open-source multi-machine workspace.  
  → [Repository](https://github.com/M47E1/HyperADE) · [Architecture](https://github.com/M47E1/HyperADE/blob/main/docs/architecture.md) · [Releases](https://github.com/M47E1/HyperADE/releases)

### 2. [NappaBags](https://nappabags.com/) — B2B OEM Sourcing Platform, Hybrid-Cloud AI Support & [Public MCP](https://github.com/M47E1/nappabags-oem-mcp)
- **Commercial Pivot & Performance**: Falsified a working 2C retail MVP on cross-border shipping and B2B pricing conflicts; pivoted to a B2B/OEM shortlist + RFQ workflow (~500 valid inquiries and 20+ retained customers in the first 4 months after launch; ~117 maintained SKUs; inquiries do not establish revenue). Rebuilt the 117-SKU catalog without jQuery (`-96%` redundant code, `0.76s` public-network first text, all 55 CLS checks `≤0.059`, `SSIM 0.99+`).
- **Hybrid-Cloud Multilingual AI Support (Live on key pages)**: Cloud-edge chat powered by local RTX 4090 (`150+ TPS` peak, 20 languages, graceful offline draft fallback + one-click human takeover). Cleaned `4.47 GB` of historical emails into `8,884` traceable records (`108 → 280/283` hybrid RAG dev set), improved degraded visual SKU Top-1 from `29.9% → 98.7%` (`384` queries), and reduced adversarial policy violations from `66.7% → 0.0%` (`42` cases / `84` runs on local 27B; targeted SFT in progress).
- **Agent Commerce (`MCP 0.3.0`)**: Published a free, anonymous, read-only Streamable HTTP MCP endpoint (`https://nappabags.com/mcp`) with 5 sourcing tools so external buyer agents can query SKUs/terms and draft human-reviewed RFQs.  
  → [Case Study](https://fanshift.me/project#nappabags) · [OEM MCP Repo](https://github.com/M47E1/nappabags-oem-mcp)

### 3. 3D-Printed Catalyst–Reactor (`NTU MPhil`) & Wet-Lab Data QA Audit
- **Research (`2022–2025`)**: Owned Cu–ZnO synthesis, `1 atm` fixed-bed CO₂ hydrogenation (`250–550 °C`), GC quantification, and analysis across three DLP-printed ZrO₂ scaffold architectures (ceramic scaffolds and parts of SEM/XRD/CT completed with NTU collaborators). Observed `1.97–2.33×` C/B mass-normalized CO yield (`250–450 °C`) and `+24.7%` intact vs. same-batch powder at `550 °C` (loading vs. transport separation remains open).
- **Reproducibility Audit (`2026.09`)**: Audited `19` raw Excel workbooks (`17` samples, `392` GC rows), traced a `16×` flow-rate calculation error to an inherited template constant (`2.142`), and rebuilt a reproducible Python + Excel verification pipeline.  
  → [Research Data & Boundaries](https://fanshift.me/research)

### 4. Feedback Control v2 & Open Tools
- **Feedback Control v2**: Rebuilt a `135,113`-line (`303`-file) system into a `7,260`-line (`70`-file, `-94.6%`, `0` production dependencies) single Cloudflare Worker + D1 + R2 service with isolated dual-worktree repair, PostCSS AST gates, offline CDP visual diffs (`review.html`), and human-gated Draft PRs (`84/84` Win/WSL tests passing). → [Build Field](https://fanshift.me/lab-infra#feedback-loop)
- **Open-Source Utilities**:
  - [`paradigm-shift-core`](https://github.com/M47E1/paradigm-shift-core) — Personal OS starter (Next.js + Three.js)
  - [`paper-weather-widget`](https://github.com/M47E1/paper-weather-widget) — Native Windows 11 Liquid Glass WPF weather widget
  - [`leather-goods-imaging`](https://github.com/M47E1/leather-goods-imaging) — Fidelity-constrained bag product photo workflow & read-only QA
  - [`memory-compression`](https://github.com/M47E1/memory-compression) — Scheduled Windows memory cleanup utility for long coding sessions
  - [`codex-banked-reset-guard`](https://github.com/M47E1/codex-banked-reset-guard) — Read-only-by-default Codex reset quota guard

---

## Links & Machine-Readable Endpoints

- **Website**: https://fanshift.me/
- **LinkedIn**: https://www.linkedin.com/in/xinhang-fan-4a890a1a5/
- **X**: https://x.com/M47E1
- **Email**: 2580054290qq@gmail.com
- **For AI Agents**: [`llms.txt`](https://fanshift.me/llms.txt) · [`llms-full.txt`](https://fanshift.me/llms-full.txt) · [`profile.json`](https://fanshift.me/profile.json) (core pages also support `Accept: text/markdown`)
