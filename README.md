<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/readme-banner-dark.svg">
  <img src="assets/readme-banner-light.svg" alt="Code With Boi: every reel, every link, one repo" width="100%">
</picture>

**The link-in-bio for [@codewithboi](https://www.instagram.com/codewithboi): every resource from every reel, in one place.**

[![Instagram](https://img.shields.io/badge/Instagram-@codewithboi-833AB4?style=flat-square&logo=instagram&logoColor=white)](https://www.instagram.com/codewithboi)
[![Last commit](https://img.shields.io/github/last-commit/BoineeloMoyo/instagram_projects?style=flat-square&color=2BB3A8&label=last%20drop)](https://github.com/BoineeloMoyo/instagram_projects/commits/main)
[![License: MIT](https://img.shields.io/badge/license-MIT-1E2A38?style=flat-square)](LICENSE)
[![Links checked](https://img.shields.io/github/actions/workflow/status/BoineeloMoyo/instagram_projects/link-check.yml?branch=main&style=flat-square&label=links&color=2BB3A8)](https://github.com/BoineeloMoyo/instagram_projects/actions/workflows/link-check.yml)

[**Library**](#the-library) · [**Paths**](#pick-your-path) · [**Projects**](#build-something-real) · [**Numbers**](#by-the-numbers) · [**Scripts**](#code-from-the-reels) · [**Contribute**](#help-keep-it-sharp)

</div>

Hi, I'm **Boi**, a data scientist and geoinformatics professional. I document my coding journey on Instagram, and this repo is where the links live: data science, data engineering, SQL, machine learning, geospatial work and the habits that make you a better engineer.

## Why this exists

A 30 second reel can spark the idea, but it can't hold the roadmap. So every time I post one, the full version lands here: the links, the learning order, and the reasoning behind each pick.

> **You don't need more tutorials. You need one good resource and the discipline to finish it.**
> Pick one guide. Give it an hour a day. Ship something you can show.

## How it works

```mermaid
flowchart LR
    A["🎬 Watch a reel<br/>on @codewithboi"] --> B["💬 Comment<br/>the keyword"]
    B --> C["📩 Get the link<br/>in your DMs"]
    C --> D["📖 Open the guide<br/>in Links/"]
    D --> E["🛠️ Build it"]
    E --> F["🚀 Ship it and<br/>tag @codewithboi"]
    F -. "next reel" .-> A

    classDef teal fill:#2BB3A8,stroke:#1E2A38,color:#fff;
    classDef sun fill:#FFE08A,stroke:#1E2A38,color:#1E2A38;
    class A,B,C,D teal;
    class E,F sun;
```

## The library

Came from a reel? Find your guide below. Every file lives in [`Links/`](Links). `NEW` marks the latest drops.

| Track | Guide | What you get | Read |
|---|---|---|:---:|
| 🧪 **Data Science & ML** | [5 Data Projects That Actually Get You Hired](Links/data_science_projects_with_data.md) `NEW` | 5 end-to-end projects on real, messy data | 7&nbsp;min |
| | [4 Data Projects That Will Get You Hired in 2027](Links/5_data_projects.md) | EDA, A/B testing, Databricks and SQL builds | 6&nbsp;min |
| | [6 GitHub Repos That Teach ML](Links/6-github-repos-that-teach-ml.md) | Free courses from Microsoft, NVIDIA and Google | 5&nbsp;min |
| | [Data Science Roadmap](Links/Data_Science_Roadmap.md) | 13 free courses, Python to TensorFlow | 1&nbsp;min |
| 🏗️ **Data Engineering & SQL** | [Data Engineering & Pipelines Guide](Links/data_engineering.md) | 5 videos in a set learning order | 4&nbsp;min |
| | [5 Free Data Engineering Resources](Links/data-engineering-resources.md) `NEW` | Handbook, Zoomcamp, Kleppmann, newsletters | 4&nbsp;min |
| | [Database Relations & SQL Joins](Links/database_relations.md) | 4 visual explainers for joins | 2&nbsp;min |
| 🗺️ **Geo & Data Viz** | [5 Geoinformatics Projects](Links/geoinformaticd%20projects.md) `NEW` | Floods, heat, drought, air and access | 8&nbsp;min |
| | [Flourish Charts, No Code](Links/flourish_roadmap.md) | 7 steps to an interactive chart | 2&nbsp;min |
| 🧠 **Engineering Craft** | [7 Coding Patterns From Senior Engineers](Links/7_coding_patterns.md) | Before/after TypeScript you can apply today | 9&nbsp;min |
| | [Data Structures & Algorithms](Links/data_structures.md) | 6 open-source repos and a learning order | 4&nbsp;min |
| | [Git & GitHub](Links/git_versioning.md) | 5 channels, beginner to team workflows | 4&nbsp;min |
| 📰 **Tech News** | [EU Tech News: Week 35](Links/EU_tech_news_week35.md) | The stories, with primary sources | 4&nbsp;min |

## Pick your path

Not sure where to start? Choose the role you're aiming for and follow the guides in order.

```mermaid
flowchart TD
    Q{"🎯 What do you<br/>want to become?"}

    Q -->|Data Analyst| A1["SQL Joins"] --> A2["Flourish Charts"] --> A3["4 Projects for 2027"]
    Q -->|Data Engineer| E1["Git & GitHub"] --> E2["Data Engineering Guide"] --> E3["5 Free DE Resources"]
    Q -->|Data Scientist / ML| S1["Data Science Roadmap"] --> S2["6 ML Repos"] --> S3["5 Projects That Get You Hired"]
    Q -->|Geospatial| G1["Git & GitHub"] --> G2["Flourish Charts"] --> G3["5 Geoinformatics Projects"]
    Q -->|Software Engineer| W1["Data Structures"] --> W2["7 Coding Patterns"] --> W3["Git & GitHub"]

    classDef q fill:#1E2A38,stroke:#1E2A38,color:#fff;
    classDef step fill:#2BB3A8,stroke:#1E2A38,color:#fff;
    classDef goal fill:#FFE08A,stroke:#1E2A38,color:#1E2A38;
    class Q q;
    class A1,A2,E1,E2,S1,S2,G1,G2,W1,W2 step;
    class A3,E3,S3,G3,W3 goal;
```

## Build something real

Ten portfolio projects on real, messy data, each ending in a decision someone can act on. Click a card to open its build plan.

<details open>
<summary><b>🧪 Data science projects</b></summary>
<br>

<table>
<tr>
<td width="50%"><a href="Links/data_science_projects_with_data.md#1-fraud-detection"><img src="assets/01-fraud-detection.svg" alt="Fraud detection"></a></td>
<td width="50%"><a href="Links/data_science_projects_with_data.md#2-complaint-triage--retrieval"><img src="assets/02-complaint-triage.svg" alt="Complaint triage and retrieval"></a></td>
</tr>
<tr>
<td><a href="Links/data_science_projects_with_data.md#3-fashion-recommender"><img src="assets/03-fashion-recommendations.svg" alt="Fashion recommender"></a></td>
<td><a href="Links/data_science_projects_with_data.md#4-retention-risk"><img src="assets/04-retention-risk.svg" alt="Retention risk"></a></td>
</tr>
<tr>
<td colspan="2" align="center"><a href="Links/data_science_projects_with_data.md#5-bike-demand-forecasting"><img src="assets/05-bike-demand.svg" alt="Bike demand forecasting" width="50%"></a></td>
</tr>
</table>

</details>

<details>
<summary><b>🗺️ Geoinformatics projects</b></summary>
<br>

<table>
<tr>
<td width="50%"><a href="Links/geoinformaticd%20projects.md#1-flood-mapping-with-sar--deep-learning"><img src="assets/01-flood-mapping.svg" alt="Flood mapping with SAR and deep learning"></a></td>
<td width="50%"><a href="Links/geoinformaticd%20projects.md#2-urban-heat-risk"><img src="assets/02-urban-heat.svg" alt="Urban heat risk"></a></td>
</tr>
<tr>
<td><a href="Links/geoinformaticd%20projects.md#3-drought--crop-stress-early-warning"><img src="assets/03-drought-crop-stress.svg" alt="Drought and crop stress early warning"></a></td>
<td><a href="Links/geoinformaticd%20projects.md#4-air-pollution-exposure"><img src="assets/04-air-pollution.svg" alt="Air pollution exposure"></a></td>
</tr>
<tr>
<td colspan="2" align="center"><a href="Links/geoinformaticd%20projects.md#5-healthcare-accessibility"><img src="assets/05-healthcare-access.svg" alt="Healthcare accessibility" width="50%"></a></td>
</tr>
</table>

</details>

## By the numbers

**13 guides · 81 curated links · 14 project briefs · 0 paywalls to get started**

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'pie1': '#2BB3A8', 'pie2': '#FFE08A', 'pie3': '#77AEB2', 'pie4': '#FF6B6B', 'pieStrokeColor': '#ffffff', 'pieSectionTextColor': '#1E2A38', 'pieOpacity': '1'}}}%%
pie showData
    title Where the 81 links take you
    "YouTube videos" : 20
    "GitHub repos" : 16
    "Free courses" : 13
    "Datasets, docs & primary sources" : 32
```

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'cScale0': '#2BB3A8', 'cScaleLabel0': '#ffffff', 'cScale1': '#FFE08A', 'cScaleLabel1': '#1E2A38', 'cScale2': '#2BB3A8', 'cScaleLabel2': '#ffffff', 'cScale3': '#FFE08A', 'cScaleLabel3': '#1E2A38', 'cScale4': '#2BB3A8', 'cScaleLabel4': '#ffffff', 'cScale5': '#FFE08A', 'cScaleLabel5': '#1E2A38', 'cScale6': '#1E2A38', 'cScaleLabel6': '#ffffff'}}}%%
timeline
    title When each guide landed
    May 2025 : Flourish Charts : Data Science Roadmap
    May 2026 : SQL Joins
    Jun 2026 : 7 Coding Patterns : Data Engineering Guide
    Jul 2026 : Data Structures : Git & GitHub
    Aug 2026 : 4 Projects for 2027 : EU Tech News Week 35
    Sep 2026 : 6 ML Repos
    Nov 2026 : 5 Free DE Resources : 5 Data Science Projects : 5 Geoinformatics Projects
```

## Code from the reels

The [`Scripts/`](Scripts) folder holds the code behind some of the visuals.

| Script | Language | What it makes |
|---|---|---|
| [`Isochromes_BS.R`](Scripts/Isochromes_BS.R) | R · `sf` · `leaflet` · openrouteservice | Travel-time isochrones: an interactive 1-hour cycling catchment map, a static version, and a panel comparing travel modes |
| [`sunburst.R`](Scripts/sunburst.R) | R · `echarts4r` | A hierarchical sunburst chart with a custom teal palette |
| [`scrolling.html`](Scripts/scrolling.html) | HTML · CSS | A phone-sized, scrolling "Coding Still Matters" reel built entirely in the browser |

> [!TIP]
> The isochrone script needs a free [openrouteservice API key](https://openrouteservice.org/dev/#/signup). Put your own key in `api_key` before you run it.

## How to get the most out of it

1. **⭐ Star this repo** so you can find it again when the reel is gone from your feed.
2. **Pick one guide.** Not three. Finishing one beats starting five.
3. **Block one hour a day.** Two 30-minute sessions work too.
4. **Build in public.** Put your project in its own repo with a proper README.
5. **Tag [@codewithboi](https://www.instagram.com/codewithboi)** when you ship. I love seeing what you build.

## Help keep it sharp

Found a gem that belongs here, or a link that stopped working?

[![Suggest a resource](https://img.shields.io/badge/💡_Suggest_a_resource-2BB3A8?style=for-the-badge)](https://github.com/BoineeloMoyo/instagram_projects/issues/new?template=suggest-a-resource.yml)
[![Report a broken link](https://img.shields.io/badge/🔗_Report_a_broken_link-1E2A38?style=for-the-badge)](https://github.com/BoineeloMoyo/instagram_projects/issues/new?template=broken-link.yml)

---

<div align="center">

**Built with**

![Python](https://img.shields.io/badge/Python-1E2A38?style=flat-square&logo=python&logoColor=FFE08A)
![R](https://img.shields.io/badge/R-1E2A38?style=flat-square&logo=r&logoColor=FFE08A)
![SQL](https://img.shields.io/badge/SQL-1E2A38?style=flat-square&logo=postgresql&logoColor=FFE08A)
![JavaScript](https://img.shields.io/badge/JavaScript-1E2A38?style=flat-square&logo=javascript&logoColor=FFE08A)
![HTML](https://img.shields.io/badge/HTML%20%26%20CSS-1E2A38?style=flat-square&logo=html5&logoColor=FFE08A)
![Quarto](https://img.shields.io/badge/Quarto-1E2A38?style=flat-square&logo=quarto&logoColor=FFE08A)
![Git](https://img.shields.io/badge/Git-1E2A38?style=flat-square&logo=git&logoColor=FFE08A)
![GIS](https://img.shields.io/badge/GIS-1E2A38?style=flat-square&logo=qgis&logoColor=FFE08A)

Made with ☕ by **Boi** · Follow [@codewithboi](https://www.instagram.com/codewithboi) for the next drop · [MIT License](LICENSE)

</div>
