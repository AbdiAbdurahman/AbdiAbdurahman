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

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/diagrams/atlas-dark.svg">
    <img src="assets/diagrams/atlas-light.svg" width="100%" alt="how atlas works: a commit goes through tree-sitter, the resolver and the embedder into a symbol graph and pgvector. a query is answered by fusing them with BM25. the agent uses the result, and its patch needs the sandbox and human approval.">
  </picture>
</p>

<p align="center">
  <img src="assets/atlas.gif" width="85%" alt="atlas demo: a question in plain words, the file that answers it, and the dependency graph" />
</p>

| benchmark | atlas | baseline |
| :-- | --: | --: |
| search recall@10, 79 queries | **90%** | 47% `git grep` |
| call and type edges, precision | **93.9%** | 63.4% name matching |
| reindex Django after a commit touching 10 files | **2.7 s** | 65 s full reindex |
| search p95 on Django, 10 clients | **143 ms** | |
| sandbox escape attempts blocked | **28 / 28** | |
| agent tasks solved, free local model, 5 runs | **63 / 85** | 10 / 17 single call |
| the same with a smaller model, 2 runs | 7 and 7 / 17 | 2 / 17 single call |

- Postgres is the queue, the event log and the vector store. jobs are leased, so when a worker dies another one picks up its job.
- every edge is tagged `exact` or `heuristic`. in the benchmark, 2,475 of 2,480 `exact` edges were right.
- sandbox: no network, root filesystem locked to reads, dropped capabilities, no root user. no isolation available means no execution.

## `~/src/aegis`

**zero trust gateway for services and ai agents.** verifies identity, asks policy, writes the decision to a log, and only then forwards the request.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/diagrams/aegis-dark.svg">
    <img src="assets/diagrams/aegis-light.svg" width="100%" alt="how aegis works: a user, service or agent sends a token to the gateway, written in Go. it asks OPA within a 250 ms budget, records the decision in Redis Streams, then forwards a signed assertion to the service. the audit writer extends the hash chain, and detection raises alerts.">
  </picture>
</p>

<p align="center">
  <a href="https://aegis-demo.abdimoabdurahman.workers.dev"><img src="assets/aegis.gif" width="85%" alt="aegis recorded demo: an alert about an ai agent that called tools it may not use, the incident with its timeline, and the policy simulator refusing the agent a delete" /></a>
</p>

<p align="center"><b><a href="https://aegis-demo.abdimoabdurahman.workers.dev">open the recorded demo</a></b> · simulated attacks on made up people, and the real policy running in your browser</p>

| benchmark, one machine, 4 cores | result |
| :-- | --: |
| authorization p95 at 100 req/s | **2.8 ms** |
| throughput, 32 clients | **910 req/s**, 8,162 without the gateway |
| forbidden requests refused under attack | **963 / 963** |
| allowed without a record, `SIGKILL` on 5 services in turn | **0 / 10,000** |
| hash chain verified | **794,246 records** |
| attack to committed alert, p95 | **29 ms** idle, 56 ms under load |
| detection on independent synthetic traffic | 55% recall, 70% precision |

- fails closed. OPA slow, Redis full or an invalid answer all end in a `503`, never in a pass.
- upstreams trust no headers. each request carries a signed assertion that works once, bound to one action and one object.
- an agent acting for a user gets the intersection of both sets of rights. no model takes part in the decision.

## `~/src/roam`

**trip planner where the llm never decides feasibility.** the model proposes, OR-Tools CP-SAT schedules, and a verifier that shares no code with the solver checks the result.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/diagrams/roam-dark.svg">
    <img src="assets/diagrams/roam-light.svg" width="100%" alt="how roam works: a prompt goes to a local llm, which with OpenStreetMap gives candidate places. CP-SAT schedules them. a verifier passes valid trips on, and infeasible ones become a minimal conflict with a fix.">
  </picture>
</p>

<p align="center">
  <img src="assets/roam.gif" width="85%" alt="roam on development data with a scripted assistant: three days in tokyo are planned, thinned out, and restored with undo" />
</p>

| benchmark | roam | greedy |
| :-- | --: | --: |
| valid schedules, 98 solvable random trips | **98** | 86 |
| hard constraints broken, 14,000+ checks | **0** | 18 |
| replan one day | **0.04 to 0.20 s** | |
| impossible trips explained correctly | **32 / 32** | |
| agent scenarios on development data, 19 of them need the local model | **80 / 80** | |

- each day is a circuit, each visit a set of slot literals, and each arc implies `end[i] + travel <= start[j]`.
- a greedy pass seeds CP-SAT with a complete hint and is the fallback if time runs out.
- when a trip is impossible, constraints are removed one by one until the minimal conflict is left.

## `~/src/rewind`

**encrypted, searchable memory of your mac's screen.** native Swift, and everything stays on the device.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/diagrams/rewind-dark.svg">
    <img src="assets/diagrams/rewind-light.svg" width="100%" alt="how rewind works: ScreenCaptureKit, dedupe, Vision ocr, redact and embed lead into an encrypted SQLite store. a query fuses FTS5 / BM25 and vector results with RRF.">
  </picture>
</p>

| benchmark, M2, sample screens | result |
| :-- | --: |
| search p95, 20,000 captures | **15 ms** |
| ocr per 1440 x 900 screen, median | **192 ms** |
| peak memory, 20,000 captures | **111 mb** |

- vector search in two stages: compare sign bits in memory, then rescore the best with 8 bit vectors.
- the database is the queue. a capture is saved before the slow work starts, so a crash resumes from the last finished step.
