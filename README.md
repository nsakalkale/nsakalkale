<div align="center">


<img src="./header.svg" alt="Nimish Sakalkale - Distributed Systems Control Plane" width="100%"/>

<!-- Live Terminal Typing Prompt -->
<a href="https://github.com/nsakalkale">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=20&duration=2400&pause=850&color=00F5D4&center=true&vCenter=true&repeat=true&width=920&height=52&lines=%24+whoami+%E2%86%92+Software+Engineer+(Backend+%7C+Distributed+Systems+%7C+Cloud%2FSRE);%24+uptime+%E2%86%92+25+straight+weeks+shipping+162%2B+PRs+across+12+services;%24+git+diff+--stat+%E2%86%92+2%2C515+lines+of+legacy+code+happily+deleted;%24+status+%E2%86%92+debugging+Kafka+lag%2C+chasing+sub-50ms+APIs+%26+shipping+with+Claude" alt="Live Terminal Prompt" />
</a>

<br/>

<!-- Live Telemetry Status Pills -->
<p>
  <img src="https://img.shields.io/badge/CLUSTER-ONLINE-00F5D4?style=for-the-badge&logo=statuspage&logoColor=090d16&labelColor=0f172a"/>
  <img src="https://img.shields.io/badge/ROLE-BACKEND_%26_SRE-6366F1?style=for-the-badge&logo=gnubash&logoColor=white&labelColor=0f172a"/>
  <img src="https://img.shields.io/badge/BASE-BENGALURU_IN-10B981?style=for-the-badge&logo=googlemaps&logoColor=white&labelColor=0f172a"/>
  <a href="https://www.linkedin.com/in/nimishsakalkale/">
    <img src="https://img.shields.io/badge/LINKEDIN-PING_ME-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white&labelColor=0f172a"/>
  </a>
  <a href="mailto:nimishsakalkale.work@gmail.com">
    <img src="https://img.shields.io/badge/EMAIL-SAY_HI-F43F5E?style=for-the-badge&logo=gmail&logoColor=white&labelColor=0f172a"/>
  </a>
</p>

</div>

---

## `$ kubectl describe engineer/nimish`

<table>
<tr>
<td width="52%" valign="top">

```text
   _   _ _           _     _       ___  ____
  | \ | (_)_ __ ___ (_)___| |__   / _ \/ ___|
  |  \| | | '_ ` _ \| / __| '_ \ | | | \___ \
  | |\  | | | | | | | \__ \ | | || |_| |___) |
  |_| \_|_|_| |_| |_|_|___/_| |_| \___/|____/

  nimish@bengaluru-cluster
  ────────────────────────────────────────────
  Role       : Backend / Systems / Cloud-SRE
  Currently  : Backend Eng Intern @ Simpplr
  Education  : M.Tech CSE @ VIT Vellore (9.13)
  Graduating : 2027 (Bengaluru-bound)
  Uptime     : 162+ merged PRs | 12 services
  Armor      : ~1,100 automated tests (89.7%)
  Copilot    : Claude + structured prompts
  Hobby      : Turning 21 DB calls into 1
```

</td>
<td width="48%" valign="top">

```dockerfile
# How I actually operate in production
FROM coffee:latest AS builder

LABEL maintainer="Nimish Sakalkale"
LABEL philosophy="Deleting bad code > writing clever code"

ENV STACK="TypeScript, Node.js, Python, C++, Go-ing fast"
ENV INFRA="AWS (EKS, MSK, RDS, ECR), Redis, Kafka, ArgoCD"
ENV OBSERVABILITY="Kafka UI, Groundcover, Coralogix, Langfuse"

# My idea of a good Friday night:
RUN hunt --root-cause --no-bandaids \
 && kill --n-plus-one-queries --reduction="95%" \
 && write-tests --count=1100 --block-low-coverage \
 && triage --slack-channels="all" --fix-before-demo

# Always leave the cluster healthier than you found it
HEALTHCHECK --interval=10s CMD check-readiness-not-just-liveness || retry
ENTRYPOINT ["ship", "--reliable", "--zero-drama"]
```

</td>
</tr>
</table>

---

## `$ tail -f /var/log/production-war-stories.log`

> *Click any incident or architecture log below to inspect the trace.*

<details open>
<summary><b>🔥 [INCIDENT-01] The 63-Minute Replica-Lag Rescue @ Simpplr</b> — <code>PostgreSQL</code> <code>Primary-DB</code> <code>Zero-Data-Loss</code></summary>

<br/>

```log
[ALERT]  Sandbox refresh wiped old env, then stalled before provisioning the new one.
[TRACE]  Progress tracker was reading from a lagging read-replica -> saw stale state -> aborted.
[FIX]    Re-routed critical progress reads straight to the primary write DB (2 unsafe reads -> 0).
[RESULT] Resolved end-to-end in 63 minutes. Zero customers stranded without a sandbox.
```

</details>

<details>
<summary><b>⚡ [PERF-02] Teaching Redis to Serve 100K+ Terms Without Waking Postgres</b> — <code>RediSearch</code> <code>RedisJSON</code> <code>Throttling</code></summary>

<br/>

```log
[PROBLEM] AI assistant needed instant, permission-scoped acronym search during live chat.
[DESIGN]  Built 5 APIs backed by RediSearch over RedisJSON + distributed rebuild locks.
[GUARD]   Added throttled DB fallback + 5-min TTL so a cold cache never thundering-herds Postgres.
[RESULT]  3 cache calls, 0 DB queries per search. Built to scale past 100,000+ terms.
```

</details>

<details>
<summary><b>🚀 [SCALE-03] Replacing 5 Slow Loops with Parallel AWS EKS Worker Jobs</b> — <code>Kubernetes</code> <code>Multi-Service</code> <code>-709 LOC</code></summary>

<br/>

```log
[PROBLEM] Multi-service sandbox cloning was slow, brittle, and hammered an external provider in 5 loops.
[DESIGN]  Took end-to-end ownership across services -> parallelized EKS worker jobs
          (5 concurrent reads, 500-row transactional batches, 16 schema-conflict tables handled).
[BONUS]   Also trimmed Navigation API latency by 150-200ms (-1,296 LOC) & N+1 calls 21 -> 1 (-95%).
[RESULT]  5 external loops -> 0 (-100%), 709 lines deleted, rock-solid multi-service clones.
```

</details>

<details>
<summary><b>🛰️ [SRE-04] Kafka Lag Forensics, Idempotency & Midnight Demo Saves</b> — <code>AWS MSK</code> <code>Kafka UI</code> <code>EKS Probes</code> <code>Slack</code></summary>

<br/>

```log
[DEBUG]   Traced 4 silent Kafka consumer stalls (103 queued events) via Kafka UI lag/payload inspection
          + Groundcover, Coralogix & Langfuse traces -> restarted stalled EKS pods & tuned probe retries.
[SAFETY]  Enforced idempotency keys on sequential multi-tenant queues + atomic 2-way role rollback.
[ROLLOUT] Shipped language-enablement APIs (6 -> 31 languages, +417%) gated behind Harness feature flags.
[OWNERS]  Proactively jumped into Slack threads overnight to rescue live sales demos (2 fixed in <90m)
          and unblocked ~600 test environments from a single poison record.
```

</details>

<details>
<summary><b>👁️ [STREAM-05] Real-Time Industrial Vision Over WebSockets @ Jindal Steel & Power</b> — <code>Python</code> <code>YOLOv8</code> <code>WebSockets</code> <code>React</code></summary>

<br/>

```log
[SYSTEM]  Decoupled YOLOv8 PPE inference from ingestion over WebSockets for low-latency live streams.
[BACKEND] Built RESTful APIs + React dashboard with strict payload validation & structured DB logging.
[RESULT]  Real-time plant safety alerts, live visual tracking, and auditable compliance history.
```

</details>

---

## `$ ls -la ~/arsenal/`

<div align="center">

#### Core Languages, Frameworks & Data Engines
<p>
  <img src="https://skillicons.dev/icons?i=ts,js,py,cpp,java,c,nodejs,express,nestjs,react" alt="Languages and Frameworks"/>
</p>
<p>
  <img src="https://skillicons.dev/icons?i=postgres,mysql,mongodb,redis,kafka,docker,kubernetes,githubactions,jenkins,git,linux,postman,pytorch" alt="Data and DevOps"/>
</p>

#### Cloud Control Plane, Observability & AI Workflow
<p>
  <img src="https://img.shields.io/badge/AWS-EKS_%7C_MSK_%7C_EC2_%7C_RDS_%7C_ECR_%7C_Route53_%7C_CloudFront_%7C_S3_%7C_Lambda-FF9900?style=for-the-badge&labelColor=0f172a"/>
</p>
<p>
  <img src="https://img.shields.io/badge/RediSearch_%26_RedisJSON-DC382D?style=for-the-badge&logo=redis&logoColor=white&labelColor=0f172a"/>
  <img src="https://img.shields.io/badge/ArgoCD-EF7B4D?style=for-the-badge&logo=argo&logoColor=white&labelColor=0f172a"/>
  <img src="https://img.shields.io/badge/Harness_Flags-00ADE4?style=for-the-badge&logo=harness&logoColor=white&labelColor=0f172a"/>
  <img src="https://img.shields.io/badge/SpiceDB-6366F1?style=for-the-badge&logo=auth0&logoColor=white&labelColor=0f172a"/>
  <img src="https://img.shields.io/badge/SonarQube-4E9BCD?style=for-the-badge&logo=sonarqube&logoColor=white&labelColor=0f172a"/>
  <img src="https://img.shields.io/badge/Kafka_UI-38BDF8?style=for-the-badge&logo=apachekafka&logoColor=white&labelColor=0f172a"/>
  <img src="https://img.shields.io/badge/Groundcover_%E2%80%A2_Coralogix_%E2%80%A2_Langfuse-10B981?style=for-the-badge&labelColor=0f172a"/>
  <img src="https://img.shields.io/badge/Claude_Prompt_Eng-D97757?style=for-the-badge&logo=anthropic&logoColor=white&labelColor=0f172a"/>
</p>

</div>

---

## `$ git log --grep="side-quests" --oneline`

<table>
<tr>
<td width="50%" valign="top">

### 🤖 `cli-ai-agent` — *Talk to Your Terminal*
*Natural language in, validated shell execution out.*

```bash
$ agent "find all pods in CrashLoopBackOff and tail logs"
✔ parsed intent -> validated safety rules -> running concurrently
```

* Cross-platform **Python + Linux Shell + LLM** automation engine
* Strict pre-execution safety validation (so it never runs `rm -rf /`)
* Concurrent execution pipeline for fast multi-step ops

</td>
<td width="50%" valign="top">

### 🧹 `deepclean` — *Autopilot Data Hygiene*
*Because messy data ruins good pipelines.*

```bash
$ deepclean run --dataset raw.csv --benchmark all
✔ imputed nulls | encoded features | zero leakage | ranked models
```

* Automated preprocessing & **AutoML** benchmarking in **Python, Scikit-learn & PyTorch**
* Handles missing values, outliers, encoding, normalization & comparative model scoring

</td>
</tr>
<tr>
<td colspan="2" valign="top">

### 🏆 Achievements & Speed-Run Side Quests
* 🥇 **Winner — AgriHack (2025)** @ VIT Vellore
* 🥇 **Winner — Yantra Code4Change Hackathon (2024)** @ VIT Vellore
* ⚡ **Optimization Side Quest — [IEEE Xplore (ICOIICS 2025)](https://ieeexplore.ieee.org/document/11390225):** Built *MPAGS* (adaptive multi-fidelity grid refinement) to cut hyperparameter search compute by **>90%** — liked the speedup so much we published it as first author.

</td>
</tr>
</table>

---

## `$ htop --user=nsakalkale`

<div align="center">

<table>
<tr>
<td width="50%" align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=nsakalkale&show_icons=true&theme=tokyonight&hide_border=true&bg_color=090d16&title_color=00F5D4&icon_color=6366F1&text_color=E2E8F0&ring_color=00F5D4&include_all_commits=true&count_private=true" alt="GitHub Stats" width="100%"/>
</td>
<td width="50%" align="center">
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=nsakalkale&layout=compact&langs_count=8&theme=tokyonight&hide_border=true&bg_color=090d16&title_color=00F5D4&text_color=E2E8F0" alt="Top Languages" width="100%"/>
</td>
</tr>
</table>

<br/>

<img src="https://github-readme-streak-stats.herokuapp.com/?user=nsakalkale&theme=tokyonight&hide_border=true&background=090d16&stroke=1e293b&ring=00F5D4&fire=F59E0B&currStreakLabel=00F5D4&sideLabels=94A3B8&currStreakNum=E2E8F0&sideNums=E2E8F0&dates=94A3B8" alt="GitHub Streak"/>

<br/><br/>

<img src="https://github-readme-activity-graph.vercel.app/graph?username=nsakalkale&bg_color=090d16&color=00f5d4&line=6366f1&point=f59e0b&area=true&hide_border=true&custom_title=Commit%20Pulse" alt="Contribution Pulse" width="96%"/>

</div>

---

## `$ ping -c 1 nimish.dev`

<div align="center">

```bash
64 bytes from nimish.dev: icmp_seq=1 ttl=64 time=0.42ms — status="ALWAYS UP FOR COOL SYSTEMS, HARD BUGS & 2027 SWE ROLES IN BENGALURU"
```

<p>
  <a href="https://www.linkedin.com/in/nimishsakalkale/">
    <img src="https://img.shields.io/badge/LinkedIn-nimishsakalkale-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white&labelColor=0f172a"/>
  </a>
  <a href="mailto:nimishsakalkale.work@gmail.com">
    <img src="https://img.shields.io/badge/Email-nimishsakalkale.work@gmail.com-F43F5E?style=for-the-badge&logo=gmail&logoColor=white&labelColor=0f172a"/>
  </a>
  <img src="https://komarev.com/ghpvc/?username=nsakalkale&label=PINGS&color=00F5D4&style=for-the-badge&labelColor=0f172a"/>
</p>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:090d16,35:1e1b4b,70:1d4ed8,100:06b6d4&height=115&section=footer" width="100%"/>

</div>
