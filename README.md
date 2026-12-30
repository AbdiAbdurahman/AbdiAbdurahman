<h1 align="center">hey, i'm abdi 👋</h1>

<p align="center">prev sde intern @ aws · cs + applied math student @ osu · <b>always building something</b></p>

i like building software that acts on its own, and then building the thing that stops it from doing something stupid. so far that's a gateway that tells ai agents no, a coding agent that has to ask permission, and a trip planner that doesn't trust its own llm.

away from the keyboard: pickleball, the gym, and *gardens of the moon*, which has more moving parts than my distributed systems.

<p align="center">
  <picture>
    <source media="(max-width: 600px)" srcset="assets/terminal-small.svg">
    <img src="assets/terminal.svg" width="100%" alt="terminal. abdi: security, ai infrastructure, backend and distributed systems. cs and applied math at ohio state. sde intern at amazon web services, summer 2026. projects: atlas, aegis, roam, rewind.">
  </picture>
</p>

<p align="center">
  <img src="assets/icons/python.svg" width="44" alt="Python" />
  <img src="assets/icons/go.svg" width="44" alt="Go" />
  <img src="assets/icons/typescript.svg" width="44" alt="TypeScript" />
  <img src="assets/icons/swift.svg" width="44" alt="Swift" />
  <img src="assets/icons/postgresql.svg" width="44" alt="PostgreSQL" />
  <img src="assets/icons/redis.svg" width="44" alt="Redis" />
  <img src="assets/icons/fastapi.svg" width="44" alt="FastAPI" />
  <img src="assets/icons/nextjs.svg" width="44" alt="Next.js" />
  <img src="assets/icons/react.svg" width="44" alt="React" />
  <img src="assets/icons/docker.svg" width="44" alt="Docker" />
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/abdi-abdurahman"><img src="assets/linkedin.svg" alt="connect on linkedin" /></a>
</p>

source is private, numbers are not. every one comes from a real benchmark or test run, including the ones i'm not proud of.

## `~/src/atlas`

**code intelligence engine.** parses seven languages into a symbol graph, searches it four ways at once, and runs an agent whose patches have to survive a sandbox and a human.

```mermaid
flowchart LR
  C[commit] --> T[tree-sitter] --> R[resolver] --> G[(symbol graph)]
  T --> E[embedder] --> V[(pgvector)]
  Q[query] --> F{fusion}
  G --> F
  V --> F
  B[(BM25)] --> F
  F --> A[agent] --> S[sandbox] --> H[human approval]
  H ~~~ pad["&emsp;&emsp;&emsp;&emsp;"]:::hide
  classDef hide fill:none,stroke:none
```

<p align="center">
  <img src="assets/atlas.gif" width="85%" alt="atlas demo: a question in plain words, the file that answers it, and the dependency graph" />
</p>

| benchmark | atlas | baseline |
| :-- | --: | --: |
| search recall@10, 79 queries | **77%** | 47% `git grep` |
| call and type edges, precision | **93.6%** | 63.4% name matching |
| reindex Django after a commit touching 10 files | **1.8 s** | 55 s full reindex |
| search p95 on Django, 10 clients | **142 ms** | |
| sandbox escape attempts blocked | **28 / 28** | |
| agent tasks solved, small local model, 2 runs | 8 and 11 / 17 | 3 / 17 single call |

- Postgres is the queue, the event log and the vector store. jobs are leased, so when a worker dies another one picks up its job.
- every edge is tagged `exact` or `heuristic`. in the benchmark, 2,309 of 2,310 `exact` edges were right.
- sandbox: no network, root filesystem locked to reads, dropped capabilities, no root user. no isolation available means no execution.

## `~/src/aegis`

**zero trust gateway for services and ai agents.** verifies identity, asks policy, writes the decision to a log, and only then forwards the request.

```mermaid
flowchart LR
  C[user / service / agent] -->|token| G[gateway, Go]
  G <-->|250 ms budget| O[OPA]
  G -->|1. record| R[(Redis Streams)]
  G -->|2. signed assertion| S[service]
  R --> W[audit writer, Go] --> P[(hash chain)]
  R --> D[detection] --> I[alerts]
  I ~~~ pad["&emsp;&emsp;&emsp;&emsp;"]:::hide
  classDef hide fill:none,stroke:none
```

<p align="center">
  <img src="assets/aegis.gif" width="85%" alt="aegis console on test data: an alert about an ai agent that asked for a tool it may not use, and the incident opened from it" />
</p>

| benchmark, one machine, 4 cores | result |
| :-- | --: |
| authorization p95 at 100 req/s | **2.84 ms** |
| throughput, 128 clients | **1,019 req/s**, 9,335 without the gateway |
| forbidden requests refused under attack | **963 / 963** |
| allowed without a record, `SIGKILL` on 5 services in turn | **0 / 10,000** |
| hash chain verified | **726,275 records** |
| attack to committed alert, p95 | **39.6 ms** |
| detection on independent synthetic traffic | 70% recall, 49% precision |

- fails closed. OPA slow, Redis full or an invalid answer all end in a `503`, never in a pass.
- upstreams trust no headers. each request carries a signed assertion that works once, bound to one action and one object.
- an agent acting for a user gets the intersection of both sets of rights. no model takes part in the decision.

## `~/src/roam`

**trip planner where the llm never decides feasibility.** the model proposes, OR-Tools CP-SAT schedules, and a verifier that shares no code with the solver checks the result.

```mermaid
flowchart LR
  U[prompt] --> L[local llm] --> P[candidate places] --> S[CP-SAT]
  M[(OpenStreetMap)] --> P
  S --> V{verifier}
  V -->|valid| T[versioned trip]
  S -->|infeasible| X[minimal conflict + fix]
  T ~~~ pad["&emsp;&emsp;&emsp;&emsp;"]:::hide
  classDef hide fill:none,stroke:none
```

<p align="center">
  <img src="assets/roam.gif" width="85%" alt="roam on development data with a scripted assistant: three days in tokyo are planned, thinned out, and restored with undo" />
</p>

| benchmark | roam | greedy |
| :-- | --: | --: |
| valid schedules, 98 solvable random trips | **98** | 87 |
| hard constraints broken, 14,000+ checks | **0** | 17 |
| replan one day | **0.03 to 0.26 s** | |
| impossible trips explained correctly | **32 / 32** | |
| agent scenarios, local model on development data | **50 / 54** | |

- each day is a circuit, each visit a set of slot literals, and each arc implies `end[i] + travel <= start[j]`.
- a greedy pass seeds CP-SAT with a complete hint and is the fallback if time runs out.
- when a trip is impossible, constraints are removed one by one until the minimal conflict is left.

## `~/src/rewind`

**encrypted, searchable memory of your mac's screen.** native Swift, and everything stays on the device.

```mermaid
flowchart LR
  K[ScreenCaptureKit] --> D[dedupe] --> O[Vision ocr] --> R[redact] --> E[embed] --> S[(ChaCha20 SQLite)]
  Q[query] --> F{RRF}
  S -->|FTS5 / BM25| F
  S -->|vectors| F
  F ~~~ pad["&emsp;&emsp;&emsp;&emsp;"]:::hide
  classDef hide fill:none,stroke:none
```

| benchmark, M2, sample screens | result |
| :-- | --: |
| search p95, 20,000 captures | **15 ms** |
| ocr per 1440 x 900 screen, median | **192 ms** |
| peak memory, 20,000 captures | **111 mb** |

- vector search in two stages: compare sign bits in memory, then rescore the best with 8 bit vectors.
- the database is the queue. a capture is saved before the slow work starts, so a crash resumes from the last finished step.
