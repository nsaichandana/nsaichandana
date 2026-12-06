<div align="center">

<img src="https://capsule-render.vercel.app/api?type=rect&color=0B1220&height=110&section=header&text=saichandana%40sathyabama%3A~%24&fontSize=34&fontColor=60A5FA&fontAlign=50&fontAlignY=50" width="100%" alt="saichandana@sathyabama:~$" />

<a href="https://git.io/typing-svg"><img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=18&duration=3500&pause=1200&color=60A5FA&center=true&vCenter=true&width=640&lines=%24+build+things%2C+break+them%2C+learn+why;%24+full-stack+%C2%B7+ai+agents+%C2%B7+applied+nlp;%24+aiming+for+SDE+roles+at+product-based+companies" alt="Typing SVG" /></a>

</div>

<br/>

```console
$ whoami
nunna saichandana

$ cat profile.conf
studying      B.E. Computer Science Engineering
institution   Sathyabama Institute of Science and Technology, Chennai
graduation    2028
focus         full-stack web, AI agents, applied NLP
github        nsaichandana
```

I care more about understanding how a system works than about the length of my technology list. I build projects that can be opened and used, then take them apart to see where they break.

<p align="center">
<a href="#metrics">metrics</a> &nbsp;|&nbsp;
<a href="#projects">projects</a> &nbsp;|&nbsp;
<a href="#stack">stack</a> &nbsp;|&nbsp;
<a href="#recognition">recognition</a> &nbsp;|&nbsp;
<a href="#experience">experience</a> &nbsp;|&nbsp;
<a href="#contact">contact</a>
</p>

---

## Metrics

```console
$ cat metrics.txt
countries supported (RoadSOS)                    21+
automated tests passing (Intent Agent)           372
tweets analysed (hate-speech classifier)         24,783
classifier accuracy (weighted DistilBERT)        90.7%
```

---

## Projects

```console
$ ls projects/
roadsos/   intent-clarification-agent/   hate-speech-detector/   civictrust/
```

### `roadsos/`

Emergency decision platform for road accidents. Team project (team CRASH PREVENTERS), built for the IIT Madras National Road Safety Hackathon 2026.

| Field | Detail |
|---|---|
| Problem | Navigation apps show locations, but a person in an emergency needs to know what to do and where to go. |
| Approach | Gemini 2.0 Flash classifies the emergency and its severity, then routes to the right kind of care (trauma, cardiac, neurology, burns) and finds hospitals, police, mechanics and towing nearby. |
| Scale | 21+ countries, 26 verified trauma centres, search radius up to 30 km, 12 reliability layers, 8 offline features |
| Resilience | SOS alerts over SMS and WhatsApp, a retry queue, cached location and resources, and first-aid guidance that works offline |
| Stack | React, TypeScript, Vite, Tailwind CSS, Gemini API, Firebase, Leaflet, Overpass API, Workbox PWA |
| Links | [Live demo](https://roadhack.netlify.app) / [Repository](https://github.com/nsaichandana/roadside-rescue) |

<details>
<summary><code>$ roadsos --trace</code></summary>

```mermaid
flowchart LR
  A["Emergency description"] --> B["Gemini analysis"]
  B --> C["Severity and classification"]
  B -. "AI unavailable" .-> FB["Fallback engine"]
  FB --> C
  C --> D["Hospital hint"]
  D --> E["Location engine: Overpass, Nominatim"]
  E --> F["Resource discovery"]
  F --> G["Ranking by distance and relevance"]
  G --> H["Recommended action plan"]
```

</details>

### `intent-clarification-agent/`

An agent that finds ambiguity in a software requirement, asks targeted questions instead of guessing, and produces a structured specification.

| Field | Detail |
|---|---|
| Problem | AI systems silently fill gaps in vague requirements with assumptions that may not match what the user meant. |
| Approach | A staged LangGraph workflow: analyse the request, assess which uncertainties matter, ask focused questions, re-analyse after each answer, and keep unresolved behaviour explicit in the final specification. |
| Quality | Schema and rule-based validation of coverage and consistency, evaluation datasets, and 372 passing automated tests |
| Stack | Python, LangGraph, Ollama (local LLMs), Streamlit, Pydantic, Pytest |
| Links | [Repository](https://github.com/nsaichandana/intent-clarification-agent) |

<details>
<summary><code>$ intent-agent --trace</code></summary>

```mermaid
flowchart LR
  A["User requirement"] --> B["Requirement analysis"]
  B --> C["Materiality assessment"]
  C --> D["Audit and decision validation"]
  D --> E["Question selection"]
  E --> F["Ask user, receive answer"]
  F --> G["Reanalyse decisions"]
  G -- "more clarification needed" --> E
  G --> H["Final specification"]
  H --> I["Validation and coverage checks"]
  I --> J["Structured requirement specification"]
```

</details>

### `hate-speech-detector/`

A text classifier that labels social media posts as hate speech, offensive language or neither.

| Field | Detail |
|---|---|
| Problem | Hate speech is a small minority of posts, so a standard classifier can score well overall while missing it. |
| Approach | Compared 5 models on 24,783 tweets and applied class-weighted loss to DistilBERT to improve minority-class detection. |
| Result | 90.7% accuracy, 0.776 macro-F1, 0.798 balanced accuracy |
| Stack | Python, PyTorch, Hugging Face Transformers, scikit-learn, Streamlit |
| Links | [Live app](https://hate-speechdetection.streamlit.app/) / [Model on Hugging Face](https://huggingface.co/nsaichandana/hate-speech-weighted-distilbert) |

<details>
<summary><code>$ classifier --pipeline</code></summary>

```mermaid
flowchart LR
  A["Raw tweets"] --> B["Cleaning and feature engineering"]
  B --> C["Train and test split"]
  C --> D["Logistic Regression, Random Forest, XGBoost"]
  C --> E["DistilBERT"]
  E --> F["Weighted DistilBERT"]
  D --> G["Evaluation and comparison"]
  F --> G
  G --> H["Inference system"]
  H --> I["Streamlit app"]
```

</details>

### `civictrust/`

A platform for municipal corporations to manage complaints that arrive from citizens, ward offices, staff and news sources, where the same issue is often reported several times.

| Field | Detail |
|---|---|
| Problem | Duplicate reports lead to duplicate records, delayed action and wasted effort. |
| Built | Live dashboard, searchable and filterable reports, issue and assignment tracking, analytics, and a normalised PostgreSQL schema |
| Planned | Gemini-based duplicate detection, issue grouping and priority prediction |
| Stack | React, TypeScript, Tailwind CSS, Supabase, PostgreSQL, Vite |
| Links | [Repository](https://github.com/nsaichandana/civic-issue-sync) |

<details>
<summary><code>$ civictrust --architecture</code></summary>

```mermaid
flowchart LR
  A["Citizens, ward offices, municipality"] --> B["React and TypeScript frontend"]
  B --> C["Supabase"]
  C --> D["PostgreSQL"]
  D --> E["Operations dashboard"]
  C -. "planned" .-> F["Gemini duplicate detection"]
```

</details>

---

## Stack

```console
$ ls stack/
```

`languages/`

![JavaScript](https://img.shields.io/badge/JavaScript-0B1220?style=flat-square&logo=javascript&logoColor=F7DF1E)
![TypeScript](https://img.shields.io/badge/TypeScript-0B1220?style=flat-square&logo=typescript&logoColor=5AA0E8)
![Python](https://img.shields.io/badge/Python-0B1220?style=flat-square&logo=python&logoColor=FFD43B)
![Java](https://img.shields.io/badge/Java-0B1220?style=flat-square&logo=openjdk&logoColor=ED8B00)
![HTML](https://img.shields.io/badge/HTML-0B1220?style=flat-square&logo=html5&logoColor=E34F26)
![CSS](https://img.shields.io/badge/CSS-0B1220?style=flat-square&logo=css3&logoColor=3B9BE8)

`frontend/`

![React](https://img.shields.io/badge/React-0B1220?style=flat-square&logo=react&logoColor=61DAFB)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-0B1220?style=flat-square&logo=tailwindcss&logoColor=06B6D4)
![Bootstrap](https://img.shields.io/badge/Bootstrap-0B1220?style=flat-square&logo=bootstrap&logoColor=A67EDB)
![Vite](https://img.shields.io/badge/Vite-0B1220?style=flat-square&logo=vite&logoColor=646CFF)

`backend-and-data/`

![Node.js](https://img.shields.io/badge/Node.js-0B1220?style=flat-square&logo=nodedotjs&logoColor=7FCB6A)
![Express](https://img.shields.io/badge/Express-0B1220?style=flat-square&logo=express&logoColor=E2E8F0)
![MongoDB](https://img.shields.io/badge/MongoDB-0B1220?style=flat-square&logo=mongodb&logoColor=47A248)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-0B1220?style=flat-square&logo=postgresql&logoColor=6B9BE8)
![MySQL](https://img.shields.io/badge/MySQL-0B1220?style=flat-square&logo=mysql&logoColor=5BB4D6)
![Supabase](https://img.shields.io/badge/Supabase-0B1220?style=flat-square&logo=supabase&logoColor=3ECF8E)
![Firebase](https://img.shields.io/badge/Firebase-0B1220?style=flat-square&logo=firebase&logoColor=FFCA28)

`ai-and-ml/`

![Gemini API](https://img.shields.io/badge/Gemini_API-0B1220?style=flat-square&logo=googlegemini&logoColor=AE9BD6)
![LangGraph](https://img.shields.io/badge/LangGraph-0B1220?style=flat-square&logo=langchain&logoColor=3CCFA9)
![Ollama](https://img.shields.io/badge/Ollama-0B1220?style=flat-square&logo=ollama&logoColor=E2E8F0)
![PyTorch](https://img.shields.io/badge/PyTorch-0B1220?style=flat-square&logo=pytorch&logoColor=EE4C2C)
![Hugging Face](https://img.shields.io/badge/Hugging_Face-0B1220?style=flat-square&logo=huggingface&logoColor=FFD21E)
![scikit-learn](https://img.shields.io/badge/scikit--learn-0B1220?style=flat-square&logo=scikitlearn&logoColor=F7931E)
![Pandas](https://img.shields.io/badge/Pandas-0B1220?style=flat-square&logo=pandas&logoColor=F25CAE)
![NumPy](https://img.shields.io/badge/NumPy-0B1220?style=flat-square&logo=numpy&logoColor=4DABCF)
![Streamlit](https://img.shields.io/badge/Streamlit-0B1220?style=flat-square&logo=streamlit&logoColor=FF4B4B)
![Pydantic](https://img.shields.io/badge/Pydantic-0B1220?style=flat-square&logo=pydantic&logoColor=F5557F)

`tools-and-deploy/`

![Git](https://img.shields.io/badge/Git-0B1220?style=flat-square&logo=git&logoColor=F05032)
![GitHub](https://img.shields.io/badge/GitHub-0B1220?style=flat-square&logo=github&logoColor=E2E8F0)
![Pytest](https://img.shields.io/badge/Pytest-0B1220?style=flat-square&logo=pytest&logoColor=0A9EDC)
![Netlify](https://img.shields.io/badge/Netlify-0B1220?style=flat-square&logo=netlify&logoColor=00C7B7)
![Google Cloud](https://img.shields.io/badge/Google_Cloud-0B1220?style=flat-square&logo=googlecloud&logoColor=4285F4)

---

## Recognition

```console
$ git log --oneline recognition/
2026        2nd Runner-Up          RCE Hackathon 2026
2026        Stage 2                ET Times Hackathon
2025        Winner                 Techy Freezy, Voyage'25
2025-26     Luminary Award         Department
ongoing     Gemini Student Ambassador
```

---

## Experience

```console
$ cat experience.log
```

| Role | Organisation | Notes |
|---|---|---|
| Web Developer Intern | Apixy Solutions | 3D/WebGL frontend for a real client |
| Cybersecurity Virtual Intern | Cisco | Security concepts and threat identification |
| Technical Team | CODE HUB Sathyabama | Worked on the Projects page of the club website ([repo](https://github.com/NavaneethJ03/CodeHubWebsite_dev)) |
| Management Team | ACM-W SIST | |
| Student Coordinator | Sathyabama Startup Cell | Built the website for SHELIX 2026, a national women's innovation hackathon |

```console
$ cat currently.txt
- Java OOP fundamentals and backend mini projects with SQL
- DSA topic by topic on LeetCode, from arrays to linked lists to trees
- Building with AI agents and local LLMs
```

---

## Activity

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/nsaichandana/nsaichandana/output/github-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/nsaichandana/nsaichandana/output/github-snake.svg" />
  <img alt="Contribution graph" src="https://raw.githubusercontent.com/nsaichandana/nsaichandana/output/github-snake.svg" />
</picture>

</div>

---

## Contact

```console
$ contact --all
```

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0B1220?style=flat-square&logo=linkedin&logoColor=3B9BE8)](https://www.linkedin.com/in/nunna-saichandana-8ab188326/)
[![GitHub](https://img.shields.io/badge/GitHub-0B1220?style=flat-square&logo=github&logoColor=E2E8F0)](https://github.com/nsaichandana)
[![Email](https://img.shields.io/badge/Email-0B1220?style=flat-square&logo=gmail&logoColor=EA4335)](mailto:nsaichandana2006@gmail.com)

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=rect&color=0B1220&height=60&section=footer&text=exit%200&fontSize=16&fontColor=60A5FA&fontAlignY=65" width="100%" alt="" />

</div>
