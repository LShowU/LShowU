<div align="center">

**LShowU**

### AI systems, built from scratch.

零依赖 · 手写实现 · 实测数字 &nbsp;·&nbsp; zero dependencies · hand-written · measured

</div>

---

I build the machinery that large language models stand on — and the classical systems
it borrows its bones from. No frameworks, no wrappers: every project here is written
from first principles with **zero required runtime dependencies**, and every claim ships with a
number you can reproduce.

### The stack, bottom to top

```
┌────────────────────────────────────────────────────────────────────────────┐
│  MEMORY       Weave       zero-LLM agent memory engine · Node.js           │
│               braid       compact co-occurrence graph index · Rust         │
├────────────────────────────────────────────────────────────────────────────┤
│  CONTEXT      ctxpack       repository → one token-budgeted context file   │
│               router-evo    task-aware prompt routing, −50–80 % tokens     │
│               promptcheck   golden-case regression tests for prompts       │
├────────────────────────────────────────────────────────────────────────────┤
│  EXECUTION    ember-exec    always-warm execution engine for agents        │
│                             PowerShell 668 ms → 16 ms · 41× speedup        │
├────────────────────────────────────────────────────────────────────────────┤
│  FOUNDATIONS  quarry        SQL engine: lexer → parser → binder →          │
│                             optimizer → executor → pages → B+ tree → WAL   │
│               quorax        Raft consensus + linearizable KV store         │
│               logmine       log template mining (Drain) + anomaly windows  │
└────────────────────────────────────────────────────────────────────────────┘
```

### Selected work

| Project | What it is | Headline |
|---|---|---|
| [weave](https://github.com/LShowU/weave) | Zero-LLM agent memory in pure Node.js: session transcripts in, significance-tested memory injections out — BM25 + local embeddings + verbatim event anchors + graph diffusion, with online null-distribution calibration and abstain | No generative model on write or read · 161 tests · single-writer SQLite (`node:sqlite`) |
| [braid](https://github.com/LShowU/braid) | Compact co-occurrence graph index for agent memory: CSR in flat typed arrays, personalized PageRank, `std`-only Rust | 1.11M edges in 10.3 MB vs 77 MB as SQLite rows · PPR 64 ms vs 226 s · build 39 ms vs 15.5 s |
| [quarry](https://github.com/LShowU/quarry) | A relational database engine in pure Python — hand-written lexer, recursive-descent parser, cost-based optimizer, volcano executor, slotted pages, on-disk B+ trees, ARIES-flavoured WAL | ~5,000 readable lines, real transactional and analytical workloads |
| [quorax](https://github.com/LShowU/quorax) | Raft consensus and a linearizable key-value store in pure `asyncio` — leader election, log replication, snapshots, ReadIndex, fault-injecting network, linearizability checker | Deterministic cluster harness that crashes, isolates and partitions nodes under a fuzz workload |
| [ember-exec](https://github.com/LShowU/ember-exec) | Always-warm execution engine for AI agents: persistent PowerShell/Python worker pools, stateful sessions, background jobs, native primitives | Cold shell → warm pool: **41× faster** tool calls |
| [router-evo](https://github.com/LShowU/router-evo) | Task-aware prompt routing: load only the prompt slices and tools a task needs, restore the full set once real work begins | **50–80 %** fewer first-turn prompt tokens |
| [ctxpack](https://github.com/LShowU/ctxpack) | Pack a repository into a single token-budgeted context file, ranked by usefulness | Zero deps, runs offline |
| [promptcheck](https://github.com/LShowU/promptcheck) | Regression tests for prompts: golden cases, assertions, mock provider for CI, baseline diffing | Catches drift before users see it |
| [logmine](https://github.com/LShowU/logmine) | Drain-based log template mining with severity timelines and spike detection | Thousands of lines → a handful of templates |

Also: [changelog-forge](https://github.com/LShowU/changelog-forge) turns Conventional Commits into release notes ·
[envlint](https://github.com/LShowU/envlint) keeps code and `.env.example` honest.

### How I work

- **Every green needs a red.** A check that cannot fail is not a check — each verification ships with a control that must go red.
- **Numbers never cross methodologies.** Compare like with like, re-measure before quoting, and say what a number excludes.
- **Bound everything.** Buffers, logs, queues and budgets all have ceilings; nothing grows until it hurts.
- **Artifacts are built, never hand-written.** Source is the only truth; everything else is derived and verified.
- **Zero dependencies on purpose.** It forces you to understand every layer, and it never breaks under you.

---

<p align="center"><sub>Node · Python · Rust — Windows-first, tested everywhere</sub></p>
