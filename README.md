<div align="center">

<img src="https://capsule-render.vercel.app/api?type=slice&color=0:0F172A,100:334155&height=230&section=header&text=Saichandana%20Nunna&fontSize=54&fontColor=E2E8F0&fontAlignY=42&desc=Computer%20Science%20Engineering%20%C2%B7%20Class%20of%202028&descSize=16&descColor=94A3B8&descAlignY=62" width="100%" alt="Saichandana Nunna" />

<a href="https://git.io/typing-svg"><img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=18&pause=1400&color=94A3B8&center=true&vCenter=true&width=640&lines=I+build+things%2C+break+them%2C+and+learn+why;Full-stack+development+%C2%B7+AI+agents+%C2%B7+applied+NLP;Aiming+for+SDE+roles+at+product-based+companies" alt="Typing SVG" /></a>

</div>

<br/>

```text
NAME          Nunna Saichandana
STUDYING      B.E. Computer Science Engineering
INSTITUTION   Sathyabama Institute of Science and Technology, Chennai
GRADUATION    2028
FOCUS         Full-stack web, AI agents, applied NLP
GITHUB        nsaichandana
```

I care more about understanding how a system works than about the length of my technology list. I build projects that can be opened and used, then take them apart to see where they break.

<p align="center">
<a href="#at-a-glance">At a glance</a> &nbsp;/&nbsp;
<a href="#selected-work">Selected work</a> &nbsp;/&nbsp;
<a href="#technical-stack">Technical stack</a> &nbsp;/&nbsp;
<a href="#recognition">Recognition</a> &nbsp;/&nbsp;
<a href="#experience-and-community">Experience</a> &nbsp;/&nbsp;
<a href="#contact">Contact</a>
</p>

---

## At a glance

| 21+ | 372 | 24,783 | 90.7% |
|:---:|:---:|:---:|:---:|
| countries supported by RoadSOS | automated tests passing in the Intent Clarification Agent | tweets used to train the hate-speech classifier | accuracy of the weighted DistilBERT model |

---

## Selected work

### 01  RoadSOS

Emergency decision platform for road accidents. Team project (team CRASH PREVENTERS), built for the IIT Madras National Road Safety Hackathon 2026.

| Field | Detail |
|---|---|
| Problem | Navigation apps show locations, but a person in an emergency needs to know what to do and where to go. |
| Approach | Gemini 2.0 Flash classifies the emergency and its severity, then routes to the right kind of care (trauma, cardiac, neurology, burns) and finds hospitals, police, mechanics and towing nearby. |
| Scale | 21+ countries, 26 verified trauma centres, search radius up to 30 km, 12 reliability layers, 8 offline features |
| Resilience | SOS alerts over SMS and WhatsApp, a retry queue, cached location and resources, and first-aid guidance that works offline |
| Stack | React, TypeScript, Vite, Tailwind CSS, Gemini API, Firebase, Leaflet, Overpass API, Workbox PWA |
| Links | [Live demo](https://roadhack.netlify.app) · [Repository](https://github.com/nsaichandana/roadside-rescue) |

<details>
<summary>How it works</summary>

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

### 02  Intent Clarification Agent

An agent that finds ambiguity in a software requirement, asks targeted questions instead of guessing, and produces a structured specification.

| Field | Detail |
|---|---|
| Problem | AI systems silently fill gaps in vague requirements with assumptions that may not match what the user meant. |
| Approach | A staged LangGraph workflow: analyse the request, assess which uncertainties matter, ask focused questions, re-analyse after each answer, and keep unresolved behaviour explicit in the final specification. |
| Quality | Schema and rule-based validation of coverage and consistency, evaluation datasets, and 372 passing automated tests |
| Stack | Python, LangGraph, Ollama (local LLMs), Streamlit, Pydantic, Pytest |
| Links | [Repository](https://github.com/nsaichandana/intent-clarification-agent) |

<details>
<summary>How it works</summary>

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

### 03  Hate-Speech Detector

A text classifier that labels social media posts as hate speech, offensive language or neither.

| Field | Detail |
|---|---|
| Problem | Hate speech is a small minority of posts, so a standard classifier can score well overall while missing it. |
| Approach | Compared 5 models on 24,783 tweets and applied class-weighted loss to DistilBERT to improve minority-class detection. |
| Result | 90.7% accuracy, 0.776 macro-F1, 0.798 balanced accuracy |
| Stack | Python, PyTorch, Hugging Face Transformers, scikit-learn, Streamlit |
| Links | [Live app](https://hate-speechdetection.streamlit.app/) · [Model on Hugging Face](https://huggingface.co/nsaichandana/hate-speech-weighted-distilbert) |

<details>
<summary>Pipeline</summary>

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

### 04  CivicTrust

A platform for municipal corporations to manage complaints that arrive from citizens, ward offices, staff and news sources, where the same issue is often reported several times.

| Field | Detail |
|---|---|
| Problem | Duplicate reports lead to duplicate records, delayed action and wasted effort. |
| Built | Live dashboard, searchable and filterable reports, issue and assignment tracking, analytics, and a normalised PostgreSQL schema |
| Planned | Gemini-based duplicate detection, issue grouping and priority prediction |
| Stack | React, TypeScript, Tailwind CSS, Supabase, PostgreSQL, Vite |
| Links | [Repository](https://github.com/nsaichandana/civic-issue-sync) |

<details>
<summary>Architecture</summary>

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

## Technical stack

**Languages**

![JavaScript](https://img.shields.io/badge/JavaScript-0F172A?style=for-the-badge&logo=javascript&logoColor=F7DF1E)
![TypeScript](https://img.shields.io/badge/TypeScript-0F172A?style=for-the-badge&logo=typescript&logoColor=5AA0E8)
![Python](https://img.shields.io/badge/Python-0F172A?style=for-the-badge&logo=python&logoColor=FFD43B)
![Java](https://img.shields.io/badge/Java-0F172A?style=for-the-badge&logo=openjdk&logoColor=ED8B00)
![HTML](https://img.shields.io/badge/HTML-0F172A?style=for-the-badge&logo=html5&logoColor=E34F26)
![CSS](https://img.shields.io/badge/CSS-0F172A?style=for-the-badge&logo=css3&logoColor=3B9BE8)

**Frontend**

![React](https://img.shields.io/badge/React-0F172A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-0F172A?style=for-the-badge&logo=tailwindcss&logoColor=06B6D4)
![Bootstrap](https://img.shields.io/badge/Bootstrap-0F172A?style=for-the-badge&logo=bootstrap&logoColor=A67EDB)
![Vite](https://img.shields.io/badge/Vite-0F172A?style=for-the-badge&logo=vite&logoColor=646CFF)

**Backend and data**

![Node.js](https://img.shields.io/badge/Node.js-0F172A?style=for-the-badge&logo=nodedotjs&logoColor=7FCB6A)
![Express](https://img.shields.io/badge/Express-0F172A?style=for-the-badge&logo=express&logoColor=E2E8F0)
![MongoDB](https://img.shields.io/badge/MongoDB-0F172A?style=for-the-badge&logo=mongodb&logoColor=47A248)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-0F172A?style=for-the-badge&logo=postgresql&logoColor=6B9BE8)
![MySQL](https://img.shields.io/badge/MySQL-0F172A?style=for-the-badge&logo=mysql&logoColor=5BB4D6)
![Supabase](https://img.shields.io/badge/Supabase-0F172A?style=for-the-badge&logo=supabase&logoColor=3ECF8E)
![Firebase](https://img.shields.io/badge/Firebase-0F172A?style=for-the-badge&logo=firebase&logoColor=FFCA28)

**AI, agents and machine learning**

![Gemini API](https://img.shields.io/badge/Gemini_API-0F172A?style=for-the-badge&logo=googlegemini&logoColor=AE9BD6)
![LangGraph](https://img.shields.io/badge/LangGraph-0F172A?style=for-the-badge&logo=langchain&logoColor=3CCFA9)
![Ollama](https://img.shields.io/badge/Ollama-0F172A?style=for-the-badge&logo=ollama&logoColor=E2E8F0)
![PyTorch](https://img.shields.io/badge/PyTorch-0F172A?style=for-the-badge&logo=pytorch&logoColor=EE4C2C)
![Hugging Face](https://img.shields.io/badge/Hugging_Face-0F172A?style=for-the-badge&logo=huggingface&logoColor=FFD21E)
![scikit-learn](https://img.shields.io/badge/scikit--learn-0F172A?style=for-the-badge&logo=scikitlearn&logoColor=F7931E)
![Pandas](https://img.shields.io/badge/Pandas-0F172A?style=for-the-badge&logo=pandas&logoColor=F25CAE)
![NumPy](https://img.shields.io/badge/NumPy-0F172A?style=for-the-badge&logo=numpy&logoColor=4DABCF)
![Streamlit](https://img.shields.io/badge/Streamlit-0F172A?style=for-the-badge&logo=streamlit&logoColor=FF4B4B)
![Pydantic](https://img.shields.io/badge/Pydantic-0F172A?style=for-the-badge&logo=pydantic&logoColor=F5557F)

**Tools and deployment**

![Git](https://img.shields.io/badge/Git-0F172A?style=for-the-badge&logo=git&logoColor=F05032)
![GitHub](https://img.shields.io/badge/GitHub-0F172A?style=for-the-badge&logo=github&logoColor=E2E8F0)
![Pytest](https://img.shields.io/badge/Pytest-0F172A?style=for-the-badge&logo=pytest&logoColor=0A9EDC)
![Netlify](https://img.shields.io/badge/Netlify-0F172A?style=for-the-badge&logo=netlify&logoColor=00C7B7)
![Google Cloud](https://img.shields.io/badge/Google_Cloud-0F172A?style=for-the-badge&logo=googlecloud&logoColor=4285F4)

---

## Recognition

| Year | Recognition |
|---|---|
| 2026 | 2nd Runner-Up, RCE Hackathon 2026 |
| 2026 | Stage 2, ET Times Hackathon |
| 2025 | Winner, Techy Freezy, Voyage'25 |
| 2025 to 26 | Luminary Award, department |
| Ongoing | Gemini Student Ambassador |

## Experience and community

| Role | Organisation | Notes |
|---|---|---|
| Web Developer Intern | Apixy Solutions | 3D/WebGL frontend for a real client |
| Cybersecurity Virtual Intern | Cisco | Security concepts and threat identification |
| Technical Team | CODE HUB Sathyabama | Worked on the Projects page of the club website ([repo](https://github.com/NavaneethJ03/CodeHubWebsite_dev)) |
| Management Team | ACM-W SIST | |
| Student Coordinator | Sathyabama Startup Cell | Built the website for SHELIX 2026, a national women's innovation hackathon |

## Currently

- Java OOP fundamentals and backend mini projects with SQL
- DSA topic by topic on LeetCode, from arrays to linked lists to trees
- Building with AI agents and local LLMs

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

<a href="https://www.linkedin.com/in/nunna-saichandana-8ab188326/"><img src="https://img.shields.io/badge/LinkedIn-0F172A?style=for-the-badge&logo=linkedin&logoColor=3B9BE8" /></a>
<a href="https://github.com/nsaichandana"><img src="https://img.shields.io/badge/GitHub-0F172A?style=for-the-badge&logo=github&logoColor=E2E8F0" /></a>
<a href="mailto:nsaichandana2006@gmail.com"><img src="https://img.shields.io/badge/Email-0F172A?style=for-the-badge&logo=gmail&logoColor=EA4335" /></a>

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=slice&color=0:334155,100:0F172A&height=90&section=footer" width="100%" alt="" />

</div>
