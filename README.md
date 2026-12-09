<!-- hero: self-drawn SVG; the pulse line is a worker heartbeat -->
<p align="center">
  <img src="assets/hero.svg" width="100%" alt="Pradeep Kumar Mahapatra: backend + AI systems, software that survives crashes" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/DISTRIBUTED%20SYSTEMS-0d1117?style=for-the-badge&labelColor=0d1117&color=d29922" alt="Distributed systems" />
  <img src="https://img.shields.io/badge/BACKEND-0d1117?style=for-the-badge&color=3fb950" alt="Backend" />
  <img src="https://img.shields.io/badge/LLM%20EVALS-0d1117?style=for-the-badge&color=58a6ff" alt="LLM evals" />
  <img src="https://img.shields.io/badge/CRASH%20RECOVERY-0d1117?style=for-the-badge&color=f85149" alt="Crash recovery" />
</p>

## `~/about`

<img align="right" src="assets/chaos.svg" width="360" alt="Terminal: chaos benchmark kills workers 324 times across 10,000 workflows; 0 lost, 0 duplicate emails, 0 wrong results" />

- 🎓 **B.Tech CSE** @ SRM Institute of Science and Technology, Chennai (2025 → 2029)
- ⚙️ I build backends that keep their promises when a process dies halfway
- 🔒 Comfortable with the hard parts: row locks, leases, fencing tokens, idempotency, retries
- 🤖 I don't trust LLM output, I **measure** it: precision, recall, cost per call
- 🧪 Every claim on this page comes from a benchmark or a test suite in my repos
- 🎯 Open to **backend / AI engineering internships**

<br clear="right"/>

## `systemctl status pradeep`

```console
● pradeep.service - backend + AI systems engineer (in training)
     Loaded: B.Tech CSE @ SRM, Chennai (2025 → 2029)
     Active: active (running)
      Ships: 2 systems · 183 tests passing · CI green
      Tasks: concurrency, crash recovery, idempotency, LLM evals
    Seeking: backend / AI engineering internships

Dec 09 durable-agent-engine[4f5bdc8]: chaos run passed: 10,000 workflows, 324 SIGKILLs, 0 lost
Dec 09 durable-agent-engine[915debc]: README + interview notes shipped, CI green (8/8)
Dec 08 ai-github-code-reviewer[39640f2]: GitHub App auth shipped, 145 tests green
```

## `./deployments`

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

## Tech I Use

<div align="center">

  <sub><b>LANGUAGES</b></sub><br/>
  <img src="https://skillicons.dev/icons?i=python,java,cpp,c" alt="Python, Java, C++, C" />

  <br/><br/>

  <sub><b>BACKEND &amp; DATA</b></sub><br/>
  <img src="https://skillicons.dev/icons?i=fastapi,postgres,sqlite" alt="FastAPI, PostgreSQL, SQLite" /><br/>
  <img src="https://img.shields.io/badge/Pydantic-0d1117?style=flat-square&logo=pydantic&logoColor=3fb950" alt="Pydantic" />
  <img src="https://img.shields.io/badge/psycopg%203-0d1117?style=flat-square&logo=postgresql&logoColor=3fb950" alt="psycopg 3" />
  <img src="https://img.shields.io/badge/httpx-0d1117?style=flat-square&logo=python&logoColor=3fb950" alt="httpx" />
  <img src="https://img.shields.io/badge/REST%20APIs-0d1117?style=flat-square&logo=openapiinitiative&logoColor=3fb950" alt="REST APIs" />
  <img src="https://img.shields.io/badge/Webhooks-0d1117?style=flat-square&logo=github&logoColor=3fb950" alt="Webhooks" />
  <img src="https://img.shields.io/badge/JWT-0d1117?style=flat-square&logo=jsonwebtokens&logoColor=3fb950" alt="JWT" />

  <br/><br/>

  <sub><b>AI &amp; LLM</b></sub><br/>
  <img src="https://img.shields.io/badge/Gemini%20API-0d1117?style=flat-square&logo=googlegemini&logoColor=58a6ff" alt="Gemini API" />
  <img src="https://img.shields.io/badge/Structured%20outputs-0d1117?style=flat-square&logo=json&logoColor=58a6ff" alt="Structured outputs" />
  <img src="https://img.shields.io/badge/Prompt%20engineering-0d1117?style=flat-square&logo=googlegemini&logoColor=58a6ff" alt="Prompt engineering" />
  <img src="https://img.shields.io/badge/LLM%20evals-0d1117?style=flat-square&logo=pytest&logoColor=58a6ff" alt="LLM evals" />
  <img src="https://img.shields.io/badge/Semgrep-0d1117?style=flat-square&logo=semgrep&logoColor=58a6ff" alt="Semgrep" />

  <br/><br/>

  <sub><b>INFRA &amp; TOOLS</b></sub><br/>
  <img src="https://skillicons.dev/icons?i=docker,githubactions,git,github,vscode" alt="Docker, GitHub Actions, Git, GitHub, VS Code" /><br/>
  <img src="https://img.shields.io/badge/Docker%20Compose-0d1117?style=flat-square&logo=docker&logoColor=d29922" alt="Docker Compose" />
  <img src="https://img.shields.io/badge/pytest-0d1117?style=flat-square&logo=pytest&logoColor=d29922" alt="pytest" />
  <img src="https://img.shields.io/badge/Ruff-0d1117?style=flat-square&logo=ruff&logoColor=d29922" alt="Ruff" />
  <img src="https://img.shields.io/badge/GHCR-0d1117?style=flat-square&logo=github&logoColor=d29922" alt="GHCR" />

</div>

## GitHub

<div align="center">
  <img height="190" src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=PradeepMahapatra&theme=github_dark" alt="profile summary" />
  <br/><br/>
  <img height="180" src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=PradeepMahapatra&theme=github_dark" alt="repos per language" />
  <img height="180" src="https://github-profile-summary-cards.vercel.app/api/cards/productive-time?username=PradeepMahapatra&theme=github_dark&utcOffset=5.5" alt="productive time" />
  <br/><br/>
  <img src="https://streak-stats.demolab.com/?user=PradeepMahapatra&hide_border=true&background=0d1117&ring=d29922&fire=d29922&currStreakLabel=d29922&sideNums=c9d1d9&currStreakNum=c9d1d9&sideLabels=8b949e&dates=8b949e&stroke=30363d" alt="contribution streak" />
</div>

## Connect

<div align="center">
  <a href="mailto:mahapatrapradeep2007@gmail.com"><img src="https://img.shields.io/badge/Email-0d1117?style=for-the-badge&logo=gmail&logoColor=d29922" alt="Email" /></a>
  <a href="https://linkedin.com/in/pradeepmahapatra"><img src="https://img.shields.io/badge/LinkedIn-0d1117?style=for-the-badge&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iIzU4YTZmZiI+PHBhdGggZD0iTTIwLjQ1IDIwLjQ1aC0zLjU1di01LjU3YzAtMS4zMy0uMDMtMy4wNC0xLjg1LTMuMDQtMS44NSAwLTIuMTQgMS40NS0yLjE0IDIuOTR2NS42N0g5LjM1VjloMy40MXYxLjU2aC4wNWMuNDgtLjkgMS42NC0xLjg1IDMuMzctMS44NSAzLjYgMCA0LjI3IDIuMzcgNC4yNyA1LjQ2djYuMjh6TTUuMzQgNy40M2EyLjA2IDIuMDYgMCAxIDEgMC00LjEzIDIuMDYgMi4wNiAwIDAgMSAwIDQuMTN6TTcuMTIgMjAuNDVIMy41NlY5aDMuNTZ2MTEuNDV6TTIyLjIyIDBIMS43N0MuNzkgMCAwIC43NyAwIDEuNzN2MjAuNTRDMCAyMy4yMy43OSAyNCAxLjc3IDI0aDIwLjQ1Yy45OCAwIDEuNzgtLjc3IDEuNzgtMS43M1YxLjczQzI0IC43NyAyMy4yIDAgMjIuMjIgMHoiLz48L3N2Zz4=" alt="LinkedIn" /></a>
  <a href="https://github.com/PradeepMahapatra"><img src="https://img.shields.io/badge/GitHub-0d1117?style=for-the-badge&logo=github&logoColor=3fb950" alt="GitHub" /></a>
</div>

<br/>

<div align="center">
  <img src="https://komarev.com/ghpvc/?username=PradeepMahapatra&label=PROFILE+VIEWS&color=d29922&style=flat-square" alt="profile views" />
  <img src="https://img.shields.io/github/followers/PradeepMahapatra?label=FOLLOWERS&style=flat-square&color=3fb950&labelColor=0d1117" alt="followers" />
</div>

<p align="center"><sub><code>$ exit</code> · process exited with code 0 · last heartbeat just now</sub></p>
