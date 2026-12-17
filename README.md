### Hi, I'm Ilya 👋

Backend & Applied AI engineer based in Warsaw, authorized to work in Poland
and the EU. I build production LLM systems and the backend underneath them:
agent workflows, evals in CI, job queues, billing, and the tests that prove
they hold up.

I'm the sole engineer at [NudgeLink](https://nudgelink.co), an AI SDR for
LinkedIn outreach that I designed and built end to end — durable multi-week
agent workflows on Postgres + Celery, Stripe billing, per-call LLM cost
metering, 4,400+ unit and 460+ integration tests — and I run it in production.

I also work on contract as a DevOps engineer for a healthcare technology
company: a locked-down PostgreSQL environment for medical data, with
restore-tested backups, host hardening and alerting.

Finishing a B.Eng. in Cybersecurity (VIZJA University, 2027), so security is
part of how I build from the start. I write about what the tests find at
[kage7047.github.io](https://kage7047.github.io).

**Open to full-time Backend / Applied AI / Founding Engineer roles — EU
remote or Warsaw hybrid.**

- **Backend:** Python · Go · FastAPI · Celery · PostgreSQL / pgvector · Redis · REST APIs & webhooks
- **Full-stack:** TypeScript · Next.js · Astro · React · Supabase
- **DevOps & security:** Linux · Docker · Kubernetes · GitHub Actions · pgBackRest · Kyverno · Sigstore/cosign · SBOM & SLSA · gitleaks · Postgres RLS
- **Testing:** deterministic simulation · `kill -9` chaos tests · linearizability checking (Porcupine) · measured false-positive rate and power · pytest · Playwright
- **AI:** Claude API & Agent SDK · LLM evals in CI · prompt caching · model routing · cost metering

### Selected work

**Systems**

- **[NudgeLink](https://nudgelink.co)** (private, in production): a multi-tenant SaaS. Durable
  multi-week agent workflows on Postgres + Celery (`FOR UPDATE SKIP LOCKED` claiming, leases for
  crash recovery, idempotent writes, a Redis kill switch), Stripe subscriptions with idempotent
  webhooks, envelope-encrypted third-party credentials, per-call LLM cost metering, and
  4,400+ unit and 460+ integration tests behind a gitleaks-guarded pipeline.
- **[faultline](https://github.com/Kage7047/faultline)**: Raft consensus and a replicated
  key-value store in Go. A deterministic simulator replays any hostile run (crashes, partitions,
  loss, reordering) from its seed, and a chaos test `kill -9`s and freezes real processes; both
  check every client history for linearizability. Seven deliberately broken builds prove the
  checks can fail. Write-ahead log with torn-tail repair, ReadIndex reads, snapshots.
- **[supply-chain-fortress](https://github.com/Kage7047/supply-chain-fortress)**: a software
  supply chain where every defence has an attack that proves it. Images signed keyless by one
  workflow, SBOM and SLSA provenance, Kyverno and built-in admission policies; 14 cluster attacks
  and 5 workflow attacks run in CI, each with a control that shows it gets in without that
  defence. The tests found that scaling Kyverno to zero makes it delete its own webhooks.
- **[pg-lease-queue](https://github.com/Kage7047/pg-lease-queue)**: a crash-safe job queue on
  plain Postgres: `SKIP LOCKED` claims, leases with fencing tokens and exactly-once effects, proven
  by a `kill -9` chaos test on Postgres 14 to 17. 2,700 jobs/s on a laptop after
  [finding why more workers made it 5× slower](https://kage7047.github.io/writing/more-workers-slower/).

**Security and operations tools**

- **[crosstenant](https://github.com/Kage7047/crosstenant)**: finds cross-tenant access bugs
  (BOLA / IDOR) in HTTP APIs by replaying every route as a second tenant and anonymously. A follow-up
  check catches the API that answers 404 but deletes the data anyway, which a status-code check misses.
  Proven on a demo API with six planted bugs and zero findings on the fixed version.
- **[restore-drill](https://github.com/Kage7047/restore-drill)**: proves the newest Postgres backup
  restores: checksum, restore into a throwaway server as an unprivileged role, exact row counts from
  the dump's own snapshot, and data age from a heartbeat. It catches a job that dumps the schema
  without the data, and a dump of a stale replica, both of which restore cleanly. Prometheus alerts included.
- **[pg-lockcheck](https://github.com/Kage7047/pg-lockcheck)**: measures whether a migration blocks
  writes, on 3M rows under write load, instead of guessing from rules. Found that the textbook safe
  foreign-key pattern still blocks in one transaction, and that a 3 s report query turns an instant
  `ADD COLUMN` into a 3 s write outage. On a migration I had shipped in NudgeLink, it found a
  [16 s write stall](https://kage7047.github.io/writing/lock-timeout-did-not-help/) that a `lock_timeout` did not prevent.
- **[evalgate](https://github.com/Kage7047/evalgate)**: a CI gate for LLM prompts and models. CI
  replays recorded responses, so it never holds an API key, and a signed-rank test blocks real
  regressions, not noise. In simulation, a naive gate blocks 44% of PRs that changed nothing; evalgate blocks under 5%.
  Real run: it [blocks swapping Opus for Haiku](https://github.com/Kage7047/evalgate/pull/8) on a 100-case suite (−11 points, p = 0.002).
- **[tamperlog](https://github.com/Kage7047/tamperlog)**: a tamper-evident audit log in Go:
  hash-chained entries and ed25519 checkpoints kept by a witness, with 11 attacks showing what each
  layer catches and the one gap that remains.

**Other projects**

- **[kioku-assistant](https://github.com/Kage7047/kioku-assistant)**: a self-hosted agentic
  personal assistant. FastAPI + Celery + Postgres/pgvector, the Claude Agent SDK over a git-backed
  markdown vault, and a default-deny approval gate on every outbound action, backed by a written
  threat model. Hybrid retrieval measured on a labelled set (recall@5 0.97), 220+ tests with a
  scripted model, a one-command demo, and a signed container image.
- **[Sidequest](https://github.com/Kage7047/Sidequest)**: a full-stack shared planner (Astro +
  Supabase). PostgreSQL row-level security is the authorization boundary, sign-up is invite-only
  through an auth hook, Web Push reminders run from an Edge Function on `pg_cron`, and GitHub
  Actions builds and deploys it.
- **[edgefeed](https://github.com/Kage7047/edgefeed)**: detects cross-venue arbitrage on
  prediction markets (Kalshi / Polymarket), net of real fees and order-book depth. A validation
  spike: test whether the edge exists before building the product.

### Writing

- [My migration had a lock_timeout. It still blocked writes for 16 seconds.](https://kage7047.github.io/writing/lock-timeout-did-not-help/)
- [My admission policy said Fail. Kyverno let everything in.](https://kage7047.github.io/writing/kyverno-fails-open/)
- [Every feature I added to my Raft hid a bug from my tests](https://kage7047.github.io/writing/features-hide-bugs/)
- [Adding workers made my Postgres queue 5× slower](https://kage7047.github.io/writing/more-workers-slower/)

<sub>Frontend side work: [a concept homepage](https://github.com/Kage7047/acl-landscaping-mockup)
built with React, GSAP and Lenis.</sub>

### Contact

📫 ilya.nesterenok.work@gmail.com · [LinkedIn](https://www.linkedin.com/in/nesterenokilya)
