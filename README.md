<div align="center">

<a href="https://aryan-portfolio-delta-six.vercel.app"><img src="./assets/neofetch.svg" alt="neofetch: Aryan Kumar, Software Engineer at Loop Health" width="100%" /></a>

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=16&duration=2600&pause=800&color=7D8590&center=true&vCenter=true&width=640&height=30&lines=%3E+designing+services+that+fail+loudly+and+recover+quietly;%3E+event-driven+pipelines+%C2%B7+idempotent+retries+%C2%B7+exactly-once-ish;%3E+on-call+brain%2C+builder+heart;%3E+currently%3A+making+distributed+systems+boring" alt="tagline" />

<a href="https://www.linkedin.com/in/aryankriitb/"><img src="https://img.shields.io/badge/linkedin-aryankriitb-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white&labelColor=0d1117" alt="LinkedIn"></a>
<a href="https://aryan-portfolio-delta-six.vercel.app"><img src="https://img.shields.io/badge/portfolio-~%2Faryan-39D353?style=for-the-badge&logo=gnubash&logoColor=39D353&labelColor=0d1117" alt="Portfolio"></a>
<a href="https://github.com/Aryan-xo"><img src="https://img.shields.io/badge/side_projects-Aryan--xo-c9d1d9?style=for-the-badge&logo=github&logoColor=white&labelColor=0d1117" alt="Personal GitHub"></a>

</div>

---

### `$ cat ~/.config/aryan.yaml`

```yaml
engineer:
  role:       Software Engineer @ Loop Health
  based_in:   Bengaluru, IN
  alma_mater: IIT Bombay (B.Tech '26)

  works_on:
    - messaging_infra         # one service for SMS, WhatsApp, email and Slack
    - event_driven_pipelines  # Pub/Sub topics + Temporal workflows, idempotent retries
    - graph_retrieval         # Neo4j paths that keep LLM output grounded
    - state_machines          # config-driven onboarding flows, server-driven UI
    - observability           # Datadog APM, custom spans, alerts on error rate

  principles:
    - "if it isn't observable, it isn't done"
    - "retries are a feature; idempotency is the price"
    - "boring infrastructure is a compliment"
```

### `$ tree ./how-i-build`

```mermaid
flowchart LR
    svc["🧩 product services"] -- "publish event" --> topic[("📨 Pub/Sub topic")]
    topic --> wf["⏱️ Temporal workflow<br/><sub>idempotent steps · retries · timeouts</sub>"]
    wf --> router{"🔀 channel router"}
    router --> sms["SMS"] & wa["WhatsApp"] & mail["Email"] & slack["Slack"]
    sms & wa & mail & slack -.-> recon["🔁 status reconciler<br/><sub>delivery webhooks</sub>"]
    recon --> wf
    wf -. "spans · metrics · alerts" .-> dd["🐶 Datadog"]

    classDef core fill:#0d1117,stroke:#39d353,color:#e6edf3,stroke-width:2px
    classDef edge fill:#161b22,stroke:#30363d,color:#c9d1d9
    class topic,wf,router,recon core
    class svc,sms,wa,mail,slack,dd edge
```

### `$ ls ~/stack`

<p>
  <img src="https://skillicons.dev/icons?i=java,spring,py,ts,rust,cpp,graphql&theme=dark" alt="languages" /><br>
  <img src="https://skillicons.dev/icons?i=postgres,redis,kafka,gcp,aws,docker,linux&theme=dark" alt="infra" /><br>
  <img src="https://skillicons.dev/icons?i=react,nextjs,nodejs,fastapi,pytorch,git&theme=dark" alt="frameworks" />
</p>
<p>
  <img src="https://img.shields.io/badge/Temporal-000000?style=flat-square&logo=temporal&logoColor=white" alt="Temporal">
  <img src="https://img.shields.io/badge/Pub%2FSub-4285F4?style=flat-square&logo=googlecloud&logoColor=white" alt="Pub/Sub">
  <img src="https://img.shields.io/badge/Neo4j-4581C3?style=flat-square&logo=neo4j&logoColor=white" alt="Neo4j">
  <img src="https://img.shields.io/badge/jOOQ-005571?style=flat-square" alt="jOOQ">
  <img src="https://img.shields.io/badge/Datadog-632CA6?style=flat-square&logo=datadog&logoColor=white" alt="Datadog">
  <img src="https://img.shields.io/badge/React_Native-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React Native">
</p>

### `$ ls ~/side-projects --built-from-scratch`

| | Project | What | Stack |
|---|---|---|---|
| 📦 | [**edgebox**](https://github.com/Aryan-xo/edgebox) | A self-hosted serverless runtime for WebAssembly. **27 µs** cold starts, ~70k req/s, a sandbox per request | Rust · wasmtime |
| 🌳 | [**uGit**](https://github.com/Aryan-xo/uGit) | Git rebuilt with no dependencies: a SHA-1 object store, zlib blobs and trees, staging, branches | Java |
| 🚆 | [**EmptySeats**](https://github.com/Aryan-xo/EmptySeats) | Finds empty berths on Indian Railways trains from IRCTC charts, accurate to the station. [live ↗](https://emptyseats.vercel.app) | Rust · React |
| 💻 | [**terminal portfolio**](https://github.com/Aryan-xo/personal-portfolio) | A CRT shell with ~25 commands. The ASCII portrait above was generated from a photo | Next.js · TS |

### `$ git log --stat --since=jun-2026`

<img src="https://streak-stats.demolab.com?user=aryankumar-loop&theme=dark&hide_border=true&background=0d1117&ring=39D353&fire=39D353&currStreakLabel=39D353" alt="contribution streak" />

<sub><code>aryan@loop:~$ exit</code> &nbsp;·&nbsp; load average: shipping, on-call, coffee ☕</sub>
