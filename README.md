# AI Learning Daily

An automatically maintained reading list for practical AI engineering: **lower costs, faster inference, and better systems**.

Each entry links to the original publisher, keeps its publication date, includes a short attributed excerpt, and offers a keyword-based practice idea. These are reading resources, not claims that the linked work or suggested experiments were completed by this repository's maintainer.

<!-- articles:start -->

**122 reading entries** · Latest 30 below · [Full catalog](data/articles.json)

- **2026-12-08 · Hugging Face** — [SPECTER3: Embeddings for scientific search and patent retrieval](articles/2026-12/4816f202c85eefc0393d95a3.md)
- **2026-12-08 · NVIDIA** — [Evaluating GPU Node Health in AI Factories with NVIDIA Health Validation](articles/2026-12/4be7f359805b1b5a3fd25897.md)
- **2026-12-08 · NVIDIA** — [Scale Coding Agents with Amazon Ergo on NVIDIA Vera Rubin and NVIDIA Blackwell](articles/2026-12/515ad748ff1bd072b28fd10c.md)
- **2026-12-08 · n8n** — [What 1.7million builders taught us about automation at work in 2026](articles/2026-12/7d34a2c48b868a0557357ce5.md)
- **2026-12-08 · Google Developers** — [Securing machine-to-machine access to Gemini Enterprise agents](articles/2026-12/dfe129b34b8ed9667f20ed41.md)
- **2026-12-07 · n8n** — [Easy today, costly tomorrow. The risk in how you’re using AI agents.](articles/2026-12/563e27059d7b61e72dad13c9.md)
- **2026-12-07 · n8n** — [Skill Sync in n8n](articles/2026-12/05b781c3a5702fa46acfa41b.md)
- **2026-12-07 · Google AI** — [Join Google and Kaggle’s new AI Evaluation Intensive](articles/2026-12/cc0676b033594f75df681dc0.md)
- **2026-12-07 · Google Developers** — [Longitudinal simulations for evaluating AI health agents](articles/2026-12/22a8a23a1477a19673bbabf0.md)
- **2026-12-04 · NVIDIA** — [How NVIDIA NIM Tuning Delivers 2x Throughput for Open Models](articles/2026-12/173dc41b4f6961ff07ddb7d3.md)
- **2026-12-04 · NVIDIA** — [Measure GPU Compute Efficiency at Scale with NVIDIA Tensor Flop Utilization](articles/2026-12/d468bc9f4b51526f7b6b64a2.md)
- **2026-12-03 · n8n** — [LLM Evaluation: What To Measure, How To Score, and When To Automate](articles/2026-12/1375a96c7e00f04f50321f2a.md)
- **2026-12-03 · Google AI** — [Introducing mid-conversation instructions in the Gemini API](articles/2026-12/4346a676d698d15a2edc9f10.md)
- **2026-12-03 · Google AI** — [3 Gemini holiday trends — and prompts to try](articles/2026-12/f72d1d409366001528230d61.md)
- **2026-12-03 · Google Developers** — [Bringing Google Antigravity to Your Eclipse IDE!](articles/2026-12/94a5ae381b61849800d72d65.md)
- **2026-12-02 · OpenAI** — [The demand for frontier intelligence](articles/2026-12/b29cd02dde08de0185ebe863.md)
- **2026-12-02 · n8n** — [AI Agent Lifecycle Management for Production Workflows](articles/2026-12/e30374b655b5d88cc58471cc.md)
- **2026-12-02 · n8n** — [Skills over MCP support in n8n](articles/2026-12/426b2ea044c20ce176c8f988.md)
- **2026-12-02 · Hugging Face** — [Introducing MolmoWeb 2: Advancing open visual web agents with reinforcement learning](articles/2026-12/b63be8ae138dbd99f726b2ad.md)
- **2026-12-02 · NVIDIA** — [Run Low-Latency Quantum Workloads on NVIDIA Groq 3 LPX](articles/2026-12/c304407594bd76da7368ceae.md)
- **2026-12-02 · OpenAI** — [Momentic builds software tests that adapt as products change](articles/2026-12/b0b0d8a03e09294cc39e6c1f.md)
- **2026-12-02 · OpenAI** — [How GoDaddy brings OpenAI Daybreak into everyday security work](articles/2026-12/29451cfad35c65c6713a33b4.md)
- **2026-12-01 · NVIDIA** — [Reduce Decision-Model Latency for Agent Security with NVIDIA Groq 3 LPX](articles/2026-12/068f78636796e5b6ebeb2c33.md)
- **2026-12-01 · NVIDIA** — [NVIDIA Space Computing Platform Expands Computing in Orbit and Accelerates Geospatial Agents](articles/2026-12/d6f9aa998252f104c03f9621.md)
- **2026-12-01 · NVIDIA** — [Scaling Data Processing for Agentic Workloads with NVIDIA Reference Architecture](articles/2026-12/49f1c76ba4385c2802b690a3.md)
- **2026-12-01 · Hugging Face** — [Introducing DR Tulu 2: An open deep research agent trained in diverse simulated environments](articles/2026-12/4429878c784dc5cc2cd1ea66.md)
- **2026-12-01 · n8n** — [How we sped up product research 4x with our own n8n agent](articles/2026-12/da465654f057a680250fa5a1.md)
- **2026-11-30 · NVIDIA** — [Post-Train NVIDIA Nemotron 3.5 Super VL for Specialized Computer-Use Agents](articles/2026-11/ed60d4891512b20520fab4ea.md)
- **2026-11-30 · Google AI** — [How agents are reshaping software engineering](articles/2026-11/af6f245f558be2b215048462.md)
- **2026-11-30 · Google AI** — [We're rolling out a new model training control for Search Services History.](articles/2026-11/2e598992e77a1b9f2b8c981f.md)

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
