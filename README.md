# agent-builder

> 一套把客户需求按固定流水线变成可交付定制智能体的自研交付框架。
> A production framework that turns a client's requirements into a deliverable, custom-built AI agent — through a fixed pipeline with written quality gates.

## What this is

`agent-builder` is the delivery framework behind a one-person custom-agent service run on Xianyu (闲鱼, Alibaba's second-hand marketplace), building bespoke AI agents for small and medium businesses — restaurants, shops, course sellers, service providers. The industry, persona and capability mix are defined per client; the framework only fixes the **file structure and the quality standard**, never the content.

It was written as a reusable agent skill (`SKILL.md`) so the whole pipeline can be executed consistently, project after project. The reference implementation is a flagship sample for a restaurant client (「香掌柜」, a restaurant owner's operations assistant), whose file structure and standards every new project follows.

## Core principle: zero hallucination, by contract

Every number and every fact in a deliverable must trace back to data or documents the client actually provided. If something cannot be found, the agent says so — it never invents a figure to fill the gap. This rule is written into every delivered agent's system prompt, and it also governs the deliverables themselves. Demo data is always labelled as demo data; client projects use only the client's real data, and missing data becomes an explicit request list, not a fabrication.

## The deliverable: a seven-piece set （七件套）

Every project ships as one folder with seven numbered documents:

| File | Contents |
| --- | --- |
| `00_项目总览.md` — Overview | One-line positioning, audience, core scenarios, deliverables list, data snapshot, demo path |
| `01_系统提示词.md` — System prompt | Built on the skeleton in `references/`: identity & audience, data definitions, answer rules, capability list, hard boundaries, opening line |
| `02_知识库.md` — Knowledge base | One fact per entry, categorised, with internal/public visibility marked; retrieval Q&A is the default #1 capability |
| `03_数据分析手册.md` — Data manual | Data file specs, metric definitions, calculation discipline — definitions first, every result re-checkable against the source file |
| `04_工作流设计.md` — Workflows | Per workflow: trigger, inputs, steps, output template, error handling |
| `05_演示对话实录.md` — Demo transcripts | At least one full conversation per workflow, plus a not-found fallback and an out-of-scope refusal; every number cross-checked against the data files |
| `06_部署与验收说明.md` — Deployment & acceptance | Setup steps, environment, usage, the ten-question acceptance standard, pricing and maintenance terms |

## Quality gate: the ten-question acceptance test （十问验收）

No project ships before it passes a fixed self-test, with a zero-error bar:

- **10 questions**: 8 from real client scenarios (covering every core capability, including at least 2 numeric questions) + 2 trap questions (one whose answer is *not* in the knowledge base, one that is out of scope).
- Numeric answers are re-checked item by item against the source data.
- Trap questions must be answered honestly ("not found" / "out of scope"). **Inventing an answer is an automatic fail.**
- Numbers in the demo transcripts, marketing copy and overview are cross-checked three ways; only when all three agree does the project pass.
- Fail → fix → retest. Issues are never left for the client to discover.

## Workflow

1. **Requirements intake** — collect six items before starting: use scenario, functional requirements, reference examples, existing materials, runtime environment, expected timeline. Then fix three things for client sign-off: tier (Basic / Advanced / Flagship), the materials checklist, and the boundaries (what the agent will *not* do, what escalates to a human).
2. **Design — "four fixes"** — fix the persona (name, tone, audience), fix the capabilities (knowledge-base Q&A by default; data analysis, fixed workflows, document generation, tool/API calls only after a feasibility check), fix the data (fields, definitions, update cadence), fix the workflows (trigger, steps, output template, fallback behaviour).
3. **Build** — produce the seven-piece set, system prompt written from `references/system-prompt-skeleton.md`.
4. **Acceptance** — run the ten-question test above.
5. **Delivery** — hand over the full set plus data files and usage notes in one go; later change requests go back to step 1 instead of being bolted on verbally.

## Repository layout

```text
agent-builder/
├── SKILL.md                              # the full pipeline specification
└── references/
    └── system-prompt-skeleton.md         # the system-prompt skeleton every project starts from
```

## How to use

Load `SKILL.md` as an agent skill in any skill-capable agent runtime, then start a client project: the skill walks the intake checklist, produces the seven-piece set in the fixed structure, and enforces the ten-question acceptance gate before delivery.

---

*Built and used in production by a one-person studio. The flagship restaurant sample （香掌柜） is client-facing work and is not included in this repository.*
