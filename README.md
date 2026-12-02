<!-- ==================================================================================
     PROFILE README · github.com/mohangowdatdev/mohangowdatdev

     Repo layout this file expects:
       README.md
       assets/terminal.svg   assets/pipeline.svg   assets/offline.svg   (hand-built animations)
       .github/workflows/profile-animations.yml   (snake, pac-man, breakout, 3D calendar → `output` branch)

     Cards that look empty today fill in automatically as you commit more.
     ================================================================================== -->

<!-- ─────────────────────────── HEADER ─────────────────────────── -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=220&section=header&text=Mohan%20Gowda%20T&fontSize=56&fontColor=ffffff&animation=fadeIn&fontAlignY=36&desc=Data%20Engineer%20%E2%80%A2%20Systems%20Builder%20%E2%80%A2%20Applied%20AI&descAlignY=58&descSize=18" alt="Mohan Gowda T" width="100%" />
</p>

<p align="center">
  <a href="https://mohangowdat.com">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1200&color=36BCF7&center=true&vCenter=true&width=680&lines=Senior+Data+Engineer+%40+InclinedPlane;Lakehouses+on+Azure+%2B+Databricks;Bronze+%E2%86%92+Silver+%E2%86%92+Gold+%E2%86%92+Insight;Intern+%E2%86%92+Senior+in+under+2+years;Now+going+deep+on+Applied+AI+%F0%9F%A4%96;Training+for+a+triathlon+on+the+side+%F0%9F%8F%8A" alt="Typing SVG" />
  </a>
</p>

<p align="center">
  <a href="https://mohangowdat.com"><img src="https://img.shields.io/badge/Website-mohangowdat.com-0f2027?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Website" /></a>
  <a href="https://www.linkedin.com/in/mohangowdat"><img src="https://img.shields.io/badge/LinkedIn-mohangowdat-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://github.com/mohangowdatdev?tab=followers"><img src="https://img.shields.io/github/followers/mohangowdatdev?label=Followers&style=for-the-badge&logo=github&color=203a43&labelColor=0f2027" alt="Followers" /></a>
  <!-- base=1534 carries over the count from the previous counter -->
  <img src="https://komarev.com/ghpvc/?username=mohangowdatdev&label=Profile%20views&color=2c5364&style=for-the-badge&base=1534" alt="Profile views" />
</p>

<!-- ─────────────────────────── TERMINAL INTRO ─────────────────────────── -->
<p align="center">
  <img src="./assets/terminal.svg" alt="whoami — Mohan Gowda T, Senior Data Engineer" width="100%" />
</p>

---

## 👨‍💻 About me

```python
class MohanGowdaT:
    role        = "Senior Data Engineer @ InclinedPlane"
    based_in    = "Bangalore, India 🇮🇳"
    trajectory  = "Intern → Senior Data Engineer in < 2 years"
    certified   = "4× Microsoft Azure"

    day_job = [
        "Leading an Azure medallion lakehouse for a FTSE-listed enterprise",
        "ADF → Databricks → Synapse → Power BI, end to end",
        "Scrum Master + tech lead for the data team",
    ]

    currently_learning = ["LLM apps", "RAG", "Agents in production"]
    building_in_public = "Earlybird 🐦 — the early bird gets the job"
    off_the_clock      = ["triathlon + Hyrox training", "guitar", "travel"]

    def philosophy(self) -> str:
        return "Boring pipelines. Interesting insights."
```

<!-- ─────────────────────────── FUN FACTS (rotating) ─────────────────────────── -->
<p align="center">
  <img src="./assets/offline.svg" alt="Off the keyboard — rotating fun facts" width="100%" />
</p>

<details>
<summary><b>🎲 All the fun facts at once (click)</b></summary>
<br/>

| | |
|:---:|---|
| 🏊 | Training for a **triathlon and Hyrox**: boxing, running, swimming, calisthenics |
| 🎸 | Learning **guitar and singing**, the one system I can't debug with print statements |
| ✈️ | Target: **a new trip every ~6 weeks** |
| 🖐️ | Built **H.O.V.E.R** in college, a virtual mouse you control with hand gestures |
| 🚀 | Went from **intern to senior** in under two years |
| 🎤 | Dream: **speak on a TED stage** |

</details>

---

## 🏗️ How I build data platforms

<p align="center">
  <img src="./assets/pipeline.svg" alt="Animated medallion pipeline: Sources → Bronze → Silver → Gold → Insight" width="100%" />
</p>

<details>
<summary><b>🔍 What makes this production-grade (click)</b></summary>
<br/>

| Concern | How it's handled |
|---|---|
| **Idempotency** | Re-runnable loads with Delta Lake `MERGE`, so retries never create duplicate rows |
| **Data quality** | Validation gates between layers; bad records go to quarantine instead of being dropped |
| **Incremental loads** | Watermark-based ingestion instead of full reloads |
| **Observability** | Run logging and failure alerts that fire before the business notices |
| **Cost** | Right-sized clusters, auto-termination, partitioning that matches query patterns |

</details>

<details>
<summary><b>🧭 Same flow as a diagram (click)</b></summary>
<br/>

```mermaid
flowchart LR
    S[("Source systems<br/>ERP · CRM · APIs · files")] -->|"ADF ingestion"| B["🥉 Bronze<br/>raw · immutable"]
    B -->|"Databricks · PySpark"| SV["🥈 Silver<br/>cleaned · conformed"]
    SV -->|"business logic"| G["🥇 Gold<br/>analytics-ready"]
    G --> SY["Azure Synapse"]
    SY --> P["📊 Power BI"]

    style B fill:#cd7f32,color:#fff,stroke:#8a5522
    style SV fill:#c0c0c0,color:#111,stroke:#7a7a7a
    style G fill:#d4af37,color:#111,stroke:#8f7522
```

</details>

---

## 🐦 Currently building

<!-- TODO: once the repo is public, turn the heading into a link:
     ### [Earlybird](https://github.com/mohangowdatdev/earlybird)  -->
### Earlybird: *the early bird gets the job*

An open-source job radar for **data, AI and cybersecurity** roles. It pulls fresh postings from company career pages, ATS feeds and job boards, uses AI to parse each description (seniority, location, skills, expectations), and puts the matches on one portal you check each morning.

`Python` · `Scrapers + ATS APIs` · `LLM parsing` · `Scheduled pipelines`

---

## 🧰 Tech stack

<details open>
<summary><b>⚙️ Data engineering</b></summary>
<br/>
<p>
  <img src="https://img.shields.io/badge/Databricks-FF3621?style=for-the-badge&logo=databricks&logoColor=white" />
  <img src="https://img.shields.io/badge/Apache%20Spark-E25A1C?style=for-the-badge&logo=apachespark&logoColor=white" />
  <img src="https://img.shields.io/badge/PySpark-E25A1C?style=for-the-badge&logo=apachespark&logoColor=white" />
  <img src="https://img.shields.io/badge/Delta%20Lake-00ADD4?style=for-the-badge" />
  <img src="https://img.shields.io/badge/SQL-336791?style=for-the-badge&logo=postgresql&logoColor=white" />
</p>
</details>

<details open>
<summary><b>☁️ Cloud: Azure</b></summary>
<br/>
<p>
  <img src="https://img.shields.io/badge/Azure%20Data%20Factory-0078D4?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Azure%20Synapse-0078D4?style=for-the-badge" />
  <img src="https://img.shields.io/badge/ADLS%20Gen2-0078D4?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black" />
</p>
</details>

<details open>
<summary><b>🛠️ Languages & tooling</b></summary>
<br/>
<p>
  <img src="https://skillicons.dev/icons?i=py,azure,git,github,githubactions,vscode,linux&theme=dark" />
</p>
</details>

<details>
<summary><b>🤖 Exploring: Applied AI</b></summary>
<br/>
<p>
  <img src="https://img.shields.io/badge/LLM%20apps-111111?style=for-the-badge" />
  <img src="https://img.shields.io/badge/RAG-111111?style=for-the-badge" />
  <img src="https://img.shields.io/badge/AI%20agents-111111?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Vector%20search-111111?style=for-the-badge" />
</p>
</details>

---

## 🌌 Contribution universe

<!-- Generated daily by the workflow. Light mode gets the animated seasonal calendar. -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/mohangowdatdev/mohangowdatdev/output/profile-night-rainbow.svg" />
    <img src="https://raw.githubusercontent.com/mohangowdatdev/mohangowdatdev/output/profile-season-animate.svg" alt="3D contribution calendar" width="100%" />
  </picture>
</p>

<details>
<summary><b>🌱 Animated 3D version (click)</b></summary>
<br/>
<p align="center">
  <img src="https://raw.githubusercontent.com/mohangowdatdev/mohangowdatdev/output/profile-green-animate.svg" alt="Animated 3D contribution calendar" width="100%" />
</p>
</details>

---

## 📊 GitHub analytics

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api?username=mohangowdatdev&show_icons=true&include_all_commits=true&count_private=true&theme=tokyonight&hide_border=true&bg_color=0d1117" />
    <img height="170" src="https://github-readme-stats.vercel.app/api?username=mohangowdatdev&show_icons=true&include_all_commits=true&count_private=true&theme=default&hide_border=true" alt="GitHub stats" />
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com?user=mohangowdatdev&theme=tokyonight&hide_border=true&background=0d1117" />
    <img height="170" src="https://streak-stats.demolab.com?user=mohangowdatdev&theme=default&hide_border=true" alt="GitHub streak" />
  </picture>
</p>

<p align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=mohangowdatdev&theme=tokyonight" alt="Profile details" width="100%" />
</p>

<p align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=mohangowdatdev&theme=tokyonight" alt="Stats" height="165" />
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/productive-time?username=mohangowdatdev&theme=tokyonight&utcOffset=5.5" alt="When I commit (IST)" height="165" />
</p>

<details>
<summary><b>🗂️ Languages breakdown (click)</b></summary>
<br/>
<p align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=mohangowdatdev&theme=tokyonight" alt="Repos per language" height="165" />
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=mohangowdatdev&theme=tokyonight" alt="Most-committed language" height="165" />
</p>
</details>

<details>
<summary><b>📈 Contribution graph (click)</b></summary>
<br/>
<p align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=mohangowdatdev&theme=tokyo-night&hide_border=true&area=true&bg_color=0d1117" alt="Contribution graph" width="100%" />
</p>
</details>

<details>
<summary><b>⏱️ Weekly coding time (click)</b></summary>
<br/>
<!-- Shows an error card until a public WakaTime profile exists:
     1. Sign up at wakatime.com and install the VS Code extension
     2. Settings → Profile: make the profile + "coding activity" public
     3. If your WakaTime username differs, replace it in the URL below -->
<p align="center">
  <img src="https://github-readme-stats.vercel.app/api/wakatime?username=mohangowdatdev&layout=compact&theme=tokyonight&hide_border=true&bg_color=0d1117" alt="WakaTime stats" />
</p>
</details>

---

## 🕹️ Contribution arcade

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/mohangowdatdev/mohangowdatdev/output/github-snake-dark.svg" />
    <img src="https://raw.githubusercontent.com/mohangowdatdev/mohangowdatdev/output/github-snake.svg" alt="Snake eating my contributions" width="100%" />
  </picture>
</p>

<details>
<summary><b>👾 Pac-Man mode (click)</b></summary>
<br/>
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/mohangowdatdev/mohangowdatdev/output/pacman-contribution-graph-dark.svg" />
    <img src="https://raw.githubusercontent.com/mohangowdatdev/mohangowdatdev/output/pacman-contribution-graph.svg" alt="Pac-Man eating my contributions" width="100%" />
  </picture>
</p>
</details>

<details>
<summary><b>🧱 Breakout mode (click)</b></summary>
<br/>
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/mohangowdatdev/mohangowdatdev/output/breakout-contribution-graph-dark.svg" />
    <img src="https://raw.githubusercontent.com/mohangowdatdev/mohangowdatdev/output/breakout-contribution-graph.svg" alt="Breakout on my contributions" width="100%" />
  </picture>
</p>
</details>

---

## 🗺️ Quest log

- [x] Intern → Senior Data Engineer
- [x] 4× Microsoft Azure certified
- [x] Led an enterprise medallion lakehouse end to end
- [ ] Ship Earlybird v1 publicly
- [ ] Put an LLM-powered data tool into production
- [ ] Finish my first triathlon
- [ ] Write about what I learn, in public

---

## 🤝 Let's connect

Always up for a conversation about **data platforms, lakehouse architecture, or applied AI**.

<p align="center">
  <a href="https://mohangowdat.com"><img src="https://img.shields.io/badge/Portfolio-0f2027?style=for-the-badge&logo=googlechrome&logoColor=white" /></a>
  <a href="https://www.linkedin.com/in/mohangowdat"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:2c5364,50:203a43,100:0f2027&height=120&section=footer" width="100%" />
</p>
