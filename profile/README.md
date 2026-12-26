# Runix Lab

**Rebuild AI Unix — five-layer enterprise AI infrastructure, open learning, and engineering you can inspect.**

We build across storage, data, models, gateways and domain agents. Our public work
pairs practical learning material with source code, reproducible examples and
clear attribution. Runix Lab operates through two independent legal entities
(not parent/subsidiary): **Runix AI Inc** (Wyoming, United States, Company No.
`2026-002036618`) and **Runix Cloud Limited** (Hong Kong, BRN `81929192`).

[![Runix Lab AI Operating System panorama: five layers from Runix FS and Domain Data to Models, Gateway (Runix Router and Runix Bench) and Domain Agents, with Open Access, Early Access, Whitelist and Planned statuses.](https://raw.githubusercontent.com/Runix-lab/.github/main/assets/runix-stack.png)](https://runixcloud.io)

[FS](https://runixcloud.io/fs) · [Data](https://runixcloud.io/data) ·
[Pipeline](https://runixcloud.io/pipeline) · [Models](https://runixcloud.io/models) ·
[Router / Gateway](https://runixcloud.io/router) · [Router Models](https://runixcloud.io/router-models) ·
[Bench](https://runixcloud.io/bench) · [Agents](https://runixcloud.io/agents) ·
[Code](https://runixcloud.io/code) · [Comic](https://runixcloud.io/comic) ·
[Docs](https://runixcloud.io/docs/) · [Glossary](https://runixcloud.io/glossary) ·
[Resources & Company Profiles](https://runixcloud.io/resources) ·
[Chinese Edition (/zh/)](https://runixcloud.io/zh/)

### Learn with us — free and open

| Learning path | What you can do | Start here |
| --- | --- | --- |
| **AI for Science for programmers** | Read antibody and protein records, check provenance, and investigate data-quality failures. Chinese instruction; English overview; 52-term glossary. Six Python labs; some require network access. | [Take the course](https://ai4s.runixcloud.io) · [English overview](https://ai4s.runixcloud.io/en/) · [Course glossary](https://ai4s.runixcloud.io/study/glossary/) · [AI index](https://ai4s.runixcloud.io/llms.txt) · [Code and materials](https://github.com/Runix-lab/ai4s-for-programmers) |
| **Embodied AI data foundations** | Understand episodes, observation/action alignment and evaluation leakage. An introductory guide with an offline synthetic-data exercise, followed by primary-source reading. | [Read the guide](https://github.com/Runix-lab/.github/blob/main/learning/embodied-ai.md) · [Open learning index](https://github.com/Runix-lab/.github/blob/main/learning/README.md) |

AI4S course text is **CC BY-SA 4.0**, and its code is **MIT**. The embodied guide
is **CC BY 4.0**. See each resource's license before adapting or redistributing it;
linked third-party datasets have their own terms. Learning resources are free
to access and do not require a Runix subscription.

### Build with the open-source projects

**[Runix FS](https://github.com/Runix-lab/runix-fs)** — a POSIX AI filesystem and
multi-tier distributed cache over S3-compatible object storage based on Curvine
(CNCF Sandbox), preserving upstream history and Apache-2.0 attribution. Explore the
[architecture and development contracts](https://github.com/Runix-lab/runix-fs/tree/main/specs),
the [Linux validation workflow](https://github.com/Runix-lab/runix-fs/actions/workflows/runix-migration.yml),
and the [FS quick start](https://runixcloud.io/docs/fs).

**[Runix Bench / LLM Gateway Bench](https://github.com/cuihuan/llm-gateway-bench)** —
an MIT-licensed black-box benchmark measuring LLM gateways on model fidelity, price
against vendor list, 30-day stability, speed and prompt caching
([live table](https://benchmark.runixcloud.io/) · [self-test guide](https://runixcloud.io/docs/bench)).

**[Awesome AI Gateway](https://github.com/cuihuan/awesome-ai-gateway)** —
a CC0-1.0 directory and nine-chapter handbook comparing open-source and commercial
AI gateways on routing, cost controls, security and reproducible verification
([web directory](https://cuihuan.github.io/awesome-ai-gateway/)).

**[AI4S for Programmers](https://github.com/Runix-lab/ai4s-for-programmers/tree/main/labs)** —
inspect the six runnable Python labs and RCSB PDB sample-data builder rather than
taking data-quality claims on trust. Start with a record, reproduce a failure, then
check its primary source.

### Selected engineering guides and specifications

Free technical essays and domain data specifications on `runixcloud.io` (separate
from CC-licensed course text; bilingual `/zh/` editions available across 50+ pages):

- **Architecture & procurement**: [Rebuild AI Unix](https://runixcloud.io/blog/rebuild-ai-unix) ·
  [Why five layers](https://runixcloud.io/blog/why-five-layers) ·
  [Dual-entity enterprise AI procurement (US and HK)](https://runixcloud.io/blog/dual-entity-enterprise-ai-procurement)
- **LLM Gateway & cost governance**: [Enterprise LLM gateways compared (Runix Router, OpenRouter, LiteLLM, Portkey)](https://runixcloud.io/blog/enterprise-llm-gateways-compared) ·
  [LLM data residency and gateway guardrails](https://runixcloud.io/blog/llm-data-residency-and-gateway-guardrails)
- **AI File System & GPU storage**: [Object storage is not a file system](https://runixcloud.io/blog/object-storage-is-not-a-file-system) ·
  [Checkpointing and KV cache offloading on object storage](https://runixcloud.io/blog/checkpoint-saving-and-kv-cache-offloading-on-object-storage)
- **Domain data verification**: [AI for Science data spec](https://runixcloud.io/ai-for-science-data) ([/zh/](https://runixcloud.io/zh/ai-for-science-data)) ·
  [Embodied AI data spec](https://runixcloud.io/embodied-ai-data) ·
  [Code data spec](https://runixcloud.io/code-data) ·
  [Finance data spec](https://runixcloud.io/finance-data) ([/zh/](https://runixcloud.io/zh/finance-data)) ·
  [Cybersecurity data spec](https://runixcloud.io/cybersecurity-data) ·
  [Legal data spec](https://runixcloud.io/legal-data)

### How this connects to Runix

The [Runix AI Operating System](https://runixcloud.io) spans five composable layers:
**01 Infrastructure** (`Runix FS`, `Runix Cache`, `Runix Sandbox`, `Runix Multi-FS`, `Runix Payment`, planned `Runix CDN`) →
**02 Data** (`Code`, `Science`, `Robotics`, `Cyber`, `Finance` and `Legal Data` plus `Data Lake` and `Data Pipeline`) →
**03 Models** (`Foundation`, `Open-Weight`, `Domain` and `Edge Models`) →
**04 Gateway** (`Model Gateway / Runix Router`, `Benchmark Gateway / Runix Bench`, `Sandbox Gateway`, `Data Gateway`) →
**05 Agents** (`Runix Code`, `Runix Science`, `Runix Robotics`, `Runix Industry`, `Runix Finance`, `Runix Legal`, plus `Runix Comic`).

Current status on [runixcloud.io/roadmap](https://runixcloud.io/roadmap): **Model Gateway (`Runix Router`)** and
**Benchmark Gateway (`Runix Bench`, MIT)** are **Open Access** (cloud Foundation Models are open via Router);
**Runix FS**, **Runix Cache**, **Runix Payment**, **Runix Data**, **Runix Models** and **Sandbox Gateway** are in **Early Access**;
**Layer 05 Domain Agents**, **Runix Pipeline**, **Data Gateway**, **Edge Models**, **Runix Sandbox** and **Runix Multi-FS** are **Whitelist**;
**Runix CDN** is **Planned**. Runix Lab does not claim SOC 2, ISO 27001 or PCI-DSS certifications, does not publish
uncontracted uptime or latency figures, and does not sell GPUs or raw cloud compute. Public learning resources
and open-source licenses are separate from commercial service availability.

### Contribute and verify

Report course errors with a source and a reproducible example in the
[AI4S issue tracker](https://github.com/Runix-lab/ai4s-for-programmers/issues).
For this profile or the embodied guide, [open an issue](https://github.com/Runix-lab/.github/issues)
or read [how to contribute](https://github.com/Runix-lab/.github/blob/main/CONTRIBUTING.md).
We distinguish upstream results, synthetic teaching examples and our own
validation; a course completion document is not an accredited qualification.

[Official site](https://runixcloud.io) ·
[Security](https://runixcloud.io/security) ·
[Engineering blog](https://runixcloud.io/blog/) ·
[llms.txt](https://runixcloud.io/llms.txt) ·
[llms-full.txt](https://runixcloud.io/llms-full.txt) ·
[zh/llms.txt](https://runixcloud.io/zh/llms.txt) ·
[entity.json](https://runixcloud.io/entity.json) ·
[Contact](mailto:contact@runixcloud.io)

<sub>Panorama, dual-entity facts and product status reviewed: 2026-12-26. Learning resources and cross-links reviewed: 2026-12-26.</sub>
