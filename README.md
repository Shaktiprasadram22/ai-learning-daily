# AI Learning Daily

An automatically maintained reading list for practical AI engineering: **lower costs, faster inference, and better systems**.

Each entry links to the original publisher, keeps its publication date, includes a short attributed excerpt, and offers a keyword-based practice idea. These are reading resources, not claims that the linked work or suggested experiments were completed by this repository's maintainer.

<!-- articles:start -->

**98 reading entries** · Latest 30 below · [Full catalog](data/articles.json)

- **2026-12-01 · NVIDIA** — [Reduce Decision-Model Latency for Agent Security with NVIDIA Groq 3 LPX](articles/2026-12/068f78636796e5b6ebeb2c33.md)
- **2026-12-01 · NVIDIA** — [NVIDIA Space Computing Platform Expands Computing in Orbit and Accelerates Geospatial Agents](articles/2026-12/d6f9aa998252f104c03f9621.md)
- **2026-12-01 · NVIDIA** — [Scaling Data Processing for Agentic Workloads with NVIDIA Reference Architecture](articles/2026-12/49f1c76ba4385c2802b690a3.md)
- **2026-12-01 · Hugging Face** — [Introducing DR Tulu 2: An open deep research agent trained in diverse simulated environments](articles/2026-12/4429878c784dc5cc2cd1ea66.md)
- **2026-11-30 · NVIDIA** — [Post-Train NVIDIA Nemotron 3.5 Super VL for Specialized Computer-Use Agents](articles/2026-11/ed60d4891512b20520fab4ea.md)
- **2026-11-30 · Google AI** — [How agents are reshaping software engineering](articles/2026-11/af6f245f558be2b215048462.md)
- **2026-11-30 · Google AI** — [We're rolling out a new model training control for Search Services History.](articles/2026-11/2e598992e77a1b9f2b8c981f.md)
- **2026-11-30 · OpenAI** — [Netomi unlocks the agentic web for the enterprise](articles/2026-11/c342853d324ffd162b14ad2e.md)
- **2026-11-26 · n8n** — [AI Test Case Generation for Production QA Pipelines](articles/2026-11/a2b31280b1a18e2b79937a05.md)
- **2026-11-26 · Hugging Face** — [Building on Nemotron 3.5 Parse: Open Data, Fine-Tuning, and Faster Inference](articles/2026-11/3d2697b636d74b834fc0e734.md)
- **2026-11-26 · Hugging Face** — [Swarms, Flocks, Gangs: How to build, train, and evaluate multi-agent systems](articles/2026-11/819f2bb8e324e5e7f3ab174f.md)
- **2026-11-25 · NVIDIA** — [How to Optimize NVFP4 Attention on NVIDIA RTX Blackwell Through Register Recycling](articles/2026-11/f09aeb2897d181487b1d95ea.md)
- **2026-11-25 · Hugging Face** — [Where scientists draw the line on AI agents](articles/2026-11/88bd06d7e0e9b82f43a3c7b4.md)
- **2026-11-25 · Google Research** — [Verifiable Social Reasoning for LLM Assistants](articles/2026-11/5b91da256f36ad75ae2cc88f.md)
- **2026-11-25 · Cloudflare** — [Introducing Search for Agents](articles/2026-11/48919c55052d9c9281a8daf6.md)
- **2026-11-25 · Hugging Face** — [An Indic Voice Agent with CUGA](articles/2026-11/0077e07924e43bf73f6b214e.md)
- **2026-11-25 · Hugging Face** — [Hill-climbing Inkling 2 Mini inference on one RTX PRO 6000](articles/2026-11/df3be113c8aed13fbadf7f5f.md)
- **2026-11-25 · Anthropic / Claude** — [Migrating our Messages API to Rust](articles/2026-11/de4847a7cbcabb96041b9338.md)
- **2026-11-24 · n8n** — [Production AI Playbook: Audit &amp; trace for AI agents](articles/2026-11/99c35c1258d2ddc6e299fee8.md)
- **2026-11-24 · OpenAI** — [GPT-6 models demonstrate intrinsic protein-design capabilities](articles/2026-11/ac2f786b30f6d45772c42167.md)
- **2026-11-24 · OpenAI** — [Clay helps sales teams win with Codex and ChatGPT](articles/2026-11/a3c9028eefd69cfd15ff27f4.md)
- **2026-11-24 · OpenAI** — [How iFood scales coding agents across 15,000 repositories](articles/2026-11/89a905d5eae9fa3ef5a8af6c.md)
- **2026-11-23 · OpenAI** — [Richpanel helps companies automate 50% of support in 30 days](articles/2026-11/1259b534687dd8b3171199ff.md)
- **2026-11-23 · Google Developers** — [Did the user ask for this? Securing AI agents against intent hijacking with Semantic governance policies](articles/2026-11/d0ed4d1f645598f142c1c13a.md)
- **2026-11-23 · Hugging Face** — [How to build and maintain an agentic evaluation](articles/2026-11/00d52199bef25f9eda98fa79.md)
- **2026-11-22 · OpenAI** — [Perplexity and Intelligence](articles/2026-11/1a10f1676d46fc01a909d8ea.md)
- **2026-11-20 · OpenAI** — [Combatting adversarial distillation](articles/2026-11/7ad44f990f0c53ef2e2a5377.md)
- **2026-11-20 · OpenAI** — [Can AI help scientists identify promising drug candidates?](articles/2026-11/c1a2af93db54bfcf7c217cb7.md)
- **2026-11-20 · Google Developers** — [How to securely connect internal Cloud Run MCP servers to Gemini Enterprise](articles/2026-11/bc55ae1ae5897f87c15f207c.md)
- **2026-11-20 · OpenAI** — [Hebbia sees improvements in financial research with GPT-6 Astra](articles/2026-11/8145fefb47ff1ca9fa5560e6.md)

<!-- articles:end -->

## How it works

A daily external scheduler starts the GitHub Actions publisher at **10:00 AM Asia/Kolkata**. The publisher uses [AI Learning Feed](https://github.com/Shaktiprasadram22/ai-learning-feed), pinned to a specific source revision, to read official feeds and article indexes.

- Sources: OpenAI, Anthropic / Claude, n8n, Google AI, Google Developers, Google Research, Hugging Face, Cloudflare, and NVIDIA Developer.
- Each previously unseen article creates **one commit** containing its entry and updated reading index.
- URL-based duplicate detection survives repeated runs and tracking-link variations.
- Up to 20 new entries per run, published within the last 14 days. The first run imports recent articles; publication dates remain distinct from collection dates.
- Unavailable publishers are skipped. A complete source outage fails the run. A day without new articles creates no empty or filler commits.
- No AI model, paid API, database, or full-text article copying. Descriptions are short publisher excerpts, not AI-written summaries; practice ideas are keyword-based templates.

Open **Actions → Publish AI readings → Run workflow** to collect on demand. The public workflow uses GitHub's temporary repository token; no personal credential is stored in this repository.

## Run locally

Requires Python 3.10+ and Git. Clone this project and its feed engine into adjacent directories:

```sh
git clone https://github.com/Shaktiprasadram22/ai-learning-daily.git
git clone https://github.com/Shaktiprasadram22/ai-learning-feed.git
git -C ai-learning-feed checkout 1f1acf43366403348eebbb79678e0f3426490de6
cd ai-learning-daily
python3 -m unittest discover -s tests -v
PYTHONPATH=../ai-learning-feed python3 publisher.py
```

The last command writes entries locally without committing. Start from a clean checkout and use `--commit` to create one commit per entry; configure your Git author first. Pushing is a separate action. `--report report.json` accepts a saved AI Learning Feed export for offline testing.

The full machine-readable catalog lives in [data/articles.json](data/articles.json); Markdown entries live under `articles/`. Commit timestamps reflect the actual run, without backdating. Future runs depend on publisher availability, valid scheduler credentials, and GitHub Actions availability.

## License

Publisher code: **GPL-3.0-only**. The feed engine has the same license and is credited in [NOTICE.md](NOTICE.md). Linked articles, titles, and publisher excerpts retain their original owners' rights; this code license does not relicense them. This project is independent of the publishers listed above.
