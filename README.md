<p align="center">
  <img src="assets/terminal.svg" alt="Terminal: Pradeep's status, then a worker is killed and another resumes the run with nothing lost" width="100%" />
</p>

```yaml
# pradeep.yaml
name:        Pradeep Kumar Mahapatra
studying:    B.Tech CSE @ SRM Institute of Science and Technology  # 2025 – 2029
builds:      [backend systems, AI tooling]
obsessed_with:
  - what happens when the process dies halfway
  - concurrency, idempotency, retries
  - measuring LLM output instead of trusting it
open_to:     backend / AI engineering internships
reach:       linkedin.com/in/pradeepmahapatra · mahapatrapradeep2007@gmail.com
```

### ▍ systems status

| | system | what it does | proof |
|:-:|---|---|---|
| 🟢 | **[durable-agent-engine](https://github.com/PradeepMahapatra/durable-agent-engine)** | Autosave for AI agents. Every finished step is checkpointed in Postgres; a crashed run resumes on another worker. | **10,000** workflows · **324** `SIGKILL`s · **0** lost · **0** duplicate side effects |
| 🟢 | **[ai-github-code-reviewer](https://github.com/PradeepMahapatra/ai-github-code-reviewer)** | GitHub App: Semgrep flags issues, Gemini confirms them and writes the fix, inline on the PR. | **0.91** precision / recall · **145** tests · CI/CD to GHCR |

<details>
<summary><b>under the hood</b></summary>
<br>

**durable-agent-engine:** `FOR UPDATE SKIP LOCKED` claiming · heartbeat leases · fencing tokens · idempotency keys · exponential backoff with jitter · dead-letter queue · durable timers and human-approval signals · chaos benchmark

**ai-github-code-reviewer:** HMAC-SHA256 webhooks · async processing with commit-level dedupe · GitHub App JWT auth · labeled PR benchmark with precision / recall / cost per review

</details>

### ▍ toolbox

![Python](https://img.shields.io/badge/Python-0d1117?style=flat-square&logo=python&logoColor=d29922)
![Java](https://img.shields.io/badge/Java-0d1117?style=flat-square&logo=openjdk&logoColor=d29922)
![C++](https://img.shields.io/badge/C%2B%2B-0d1117?style=flat-square&logo=cplusplus&logoColor=d29922)
![C](https://img.shields.io/badge/C-0d1117?style=flat-square&logo=c&logoColor=d29922)
![SQL](https://img.shields.io/badge/SQL-0d1117?style=flat-square&logo=postgresql&logoColor=d29922)
<br>
![FastAPI](https://img.shields.io/badge/FastAPI-0d1117?style=flat-square&logo=fastapi&logoColor=3fb950)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-0d1117?style=flat-square&logo=postgresql&logoColor=3fb950)
![SQLite](https://img.shields.io/badge/SQLite-0d1117?style=flat-square&logo=sqlite&logoColor=3fb950)
![Pydantic](https://img.shields.io/badge/Pydantic-0d1117?style=flat-square&logo=pydantic&logoColor=3fb950)
![Gemini](https://img.shields.io/badge/Gemini_API-0d1117?style=flat-square&logo=googlegemini&logoColor=3fb950)
<br>
![Docker](https://img.shields.io/badge/Docker-0d1117?style=flat-square&logo=docker&logoColor=58a6ff)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-0d1117?style=flat-square&logo=githubactions&logoColor=58a6ff)
![Git](https://img.shields.io/badge/Git-0d1117?style=flat-square&logo=git&logoColor=58a6ff)
![pytest](https://img.shields.io/badge/pytest-0d1117?style=flat-square&logo=pytest&logoColor=58a6ff)
![Semgrep](https://img.shields.io/badge/Semgrep-0d1117?style=flat-square)

### ▍ uptime

<img src="https://streak-stats.demolab.com/?user=PradeepMahapatra&hide_border=true&background=0d1117&ring=d29922&fire=d29922&currStreakLabel=d29922&sideNums=c9d1d9&currStreakNum=c9d1d9&sideLabels=8b949e&dates=8b949e&stroke=30363d" alt="GitHub streak" />

<sub>`$ uptime` · building since 2025, one crash at a time</sub>
