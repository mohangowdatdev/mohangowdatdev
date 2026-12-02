<!-- ============================================================ PROFILE README · mohangowdatdev Lives in the repo: github.com/mohangowdatdev/mohangowdatdev The snake animation needs .github/workflows/snake.yml (included) ============================================================ --> <!-- HEADER WAVE --> <p align="center"> <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=210&section=header&text=Mohan%20Gowda%20T&fontSize=52&fontColor=ffffff&animation=fadeIn&fontAlignY=36&desc=Data%20Engineer%20%E2%80%A2%20Systems%20Builder%20%E2%80%A2%20Applied%20AI&descAlignY=58&descSize=18" alt="Mohan Gowda T" width="100%" /> </p> <!-- TYPING ANIMATION --> <p align="center"> <a href="https://mohangowdat.com"> <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1200&color=36BCF7&center=true&vCenter=true&width=640&lines=Senior+Data+Engineer+%40+InclinedPlane;Lakehouses+on+Azure+%2B+Databricks;Bronze+%E2%86%92+Silver+%E2%86%92+Gold+%E2%86%92+Insight;Intern+%E2%86%92+Senior+in+under+2+years;Now+going+deep+on+Applied+AI+%F0%9F%A4%96" alt="Typing SVG" /> </a> </p> <!-- BADGES --> <p align="center"> <a href="https://mohangowdat.com"><img src="https://img.shields.io/badge/Website-mohangowdat.com-0f2027?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Website" /></a> <a href="https://www.linkedin.com/in/mohangowdat"><img src="https://img.shields.io/badge/LinkedIn-mohangowdat-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a> <a href="https://github.com/mohangowdatdev?tab=followers"><img src="https://img.shields.io/github/followers/mohangowdatdev?label=Followers&style=for-the-badge&logo=github&color=203a43&labelColor=0f2027" alt="Followers" /></a> <img src="https://komarev.com/ghpvc/?username=mohangowdatdev&label=Profile%20views&color=2c5364&style=for-the-badge" alt="Profile views" /> </p>
👨‍💻 About me
python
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

    def philosophy(self) -> str:
        return "Boring pipelines. Interesting insights."
🏗️ How I build data platforms

The pattern I run in production — raw data in, decisions out:

ADF ingestion
Databricks · PySpark
business logic
Source systemsERP · CRM · APIs · files
🥉 Bronzeraw · immutable
🥈 Silvercleaned · conformed
🥇 Goldanalytics-ready
Azure Synapse
📊 Power BI
<details> <summary><b>🔍 What actually makes this production-grade (click)</b></summary> <br/>
Concern	How it's handled
Idempotency	Re-runnable loads with Delta Lake MERGE — no duplicate rows on retry
Data quality	Validation gates between layers; bad records quarantined, not dropped
Incremental loads	Watermark-based ingestion instead of full reloads
Observability	Pipeline run logging and failure alerts before the business notices
Cost	Right-sized clusters, auto-termination, partitioning that matches query patterns
</details>
🐦 Currently building
<!-- TODO: once the repo is public, swap the heading below for a link: ### [Earlybird](https://github.com/mohangowdatdev/earlybird) -->
Earlybird — the early bird gets the job

An open-source job radar for data, AI and cybersecurity roles. It pulls fresh postings from company career pages, ATS feeds and job boards, uses AI to parse each description (seniority, location, skills, expectations), and puts the matches on one portal you check each morning.

Python · Scrapers + ATS APIs · LLM parsing · Scheduled pipelines

🧰 Tech stack
<details open> <summary><b>⚙️ Data engineering</b></summary> <br/> <p> <img src="https://img.shields.io/badge/Databricks-FF3621?style=for-the-badge&logo=databricks&logoColor=white" /> <img src="https://img.shields.io/badge/Apache%20Spark-E25A1C?style=for-the-badge&logo=apachespark&logoColor=white" /> <img src="https://img.shields.io/badge/PySpark-E25A1C?style=for-the-badge&logo=apachespark&logoColor=white" /> <img src="https://img.shields.io/badge/Delta%20Lake-00ADD4?style=for-the-badge" /> <img src="https://img.shields.io/badge/SQL-336791?style=for-the-badge&logo=postgresql&logoColor=white" /> </p> </details> <details open> <summary><b>☁️ Cloud — Azure</b></summary> <br/> <p> <img src="https://img.shields.io/badge/Azure%20Data%20Factory-0078D4?style=for-the-badge" /> <img src="https://img.shields.io/badge/Azure%20Synapse-0078D4?style=for-the-badge" /> <img src="https://img.shields.io/badge/ADLS%20Gen2-0078D4?style=for-the-badge" /> <img src="https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black" /> </p> </details> <details open> <summary><b>🛠️ Languages & tooling</b></summary> <br/> <p> <img src="https://skillicons.dev/icons?i=py,azure,git,github,githubactions,vscode,linux&theme=dark" /> </p> </details> <details> <summary><b>🤖 Exploring — Applied AI</b></summary> <br/> <p> <img src="https://img.shields.io/badge/LLM%20apps-111111?style=for-the-badge" /> <img src="https://img.shields.io/badge/RAG-111111?style=for-the-badge" /> <img src="https://img.shields.io/badge/AI%20agents-111111?style=for-the-badge" /> <img src="https://img.shields.io/badge/Vector%20search-111111?style=for-the-badge" /> </p> </details>
📊 GitHub analytics
<!-- Cards auto-switch between dark and light mode to match the viewer's GitHub theme --> <p align="center"> <picture> <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api?username=mohangowdatdev&show_icons=true&include_all_commits=true&count_private=true&theme=tokyonight&hide_border=true&bg_color=0d1117" /> <img height="170" src="https://github-readme-stats.vercel.app/api?username=mohangowdatdev&show_icons=true&include_all_commits=true&count_private=true&theme=default&hide_border=true" alt="GitHub stats" /> </picture> <picture> <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com?user=mohangowdatdev&theme=tokyonight&hide_border=true&background=0d1117" /> <img height="170" src="https://streak-stats.demolab.com?user=mohangowdatdev&theme=default&hide_border=true" alt="GitHub streak" /> </picture> </p> <details> <summary><b>📈 Contribution graph (click)</b></summary> <br/> <p align="center"> <img src="https://github-readme-activity-graph.vercel.app/graph?username=mohangowdatdev&theme=tokyo-night&hide_border=true&area=true&bg_color=0d1117" alt="Contribution graph" width="100%" /> </p> </details> <!-- SNAKE: generated by .github/workflows/snake.yml onto the `output` branch --> <p align="center"> <picture> <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/mohangowdatdev/mohangowdatdev/output/github-snake-dark.svg" /> <img src="https://raw.githubusercontent.com/mohangowdatdev/mohangowdatdev/output/github-snake.svg" alt="Snake eating my contributions" /> </picture> </p>
🗺️ Quest log
[x] Intern → Senior Data Engineer
[x] 4× Microsoft Azure certified
[x] Led an enterprise medallion lakehouse end to end
[ ] Ship Earlybird v1 publicly
[ ] Put an LLM-powered data tool into production
[ ] Write about what I learn, in public
🤝 Let's connect

I'm always up for a conversation about data platforms, lakehouse architecture, or applied AI.

<p align="center"> <a href="https://mohangowdat.com"><img src="https://img.shields.io/badge/Portfolio-0f2027?style=for-the-badge&logo=googlechrome&logoColor=white" /></a> <a href="https://www.linkedin.com/in/mohangowdat"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a> </p> <!-- FOOTER WAVE --> <p align="center"> <img src="https://capsule-render.vercel.app/api?type=waving&color=0:2c5364,50:203a43,100:0f2027&height=120&section=footer" width="100%" /> </p>