<div align="center">

<img src="assets/hero-crimson.png" alt="Yusra Batool portfolio artwork in a crimson anime aesthetic" width="100%">

<br>

<a href="https://github.com/Yusra-Shah"><img src="https://img.shields.io/badge/GitHub-181818?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"></a>
<a href="https://www.linkedin.com/in/yusra-batool-ml/"><img src="https://img.shields.io/badge/LinkedIn-A50021?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>

### Computer Science Student  |  AI and Machine Learning  |  Data Science

*I turn complex ideas into useful, responsible systems.*

</div>

## About me

I'm a Computer Science student at **Sukkur IBA University, Pakistan**, focused on machine learning, data science, and AI engineering. I enjoy taking a problem from raw data and early research through feature engineering, model evaluation, application development, and deployment.

My current interests include **machine learning, agentic AI, Generative AI, geospatial intelligence, and production minded software**. I care about building systems that are useful, carefully evaluated, and honest about their limitations.

<div align="center">

<img src="assets/binary-globe-dark.gif" alt="Animated globe formed from binary digits" width="210">

</div>

## Featured work

### Thermal Anomaly Classifier

<div align="center">
<img src="assets/satellite-orbit.gif" alt="Satellite orbiting Earth for the Thermal Anomaly Classifier project" width="100%">
</div>

**Separating temporary fire activity from persistent industrial heat using satellite observations.**

A machine learning project that classifies NASA FIRMS VIIRS 375 m detections as fire, static, or uncertain. I led a team of three, built the data and feature pipeline, and presented the project.

**What I built**

- Created two feature tiers with 10 instant features and 29 historical features, including repeat detection, persistence, and deviation from a cell's usual heat.
- Compared Logistic Regression, Random Forest, XGBoost, and MLP. Selected a 100 tree XGBoost model with a 0.3 MB footprint compared with 714 MB for Random Forest.
- Designed rigorous evaluation using spatially grouped splits, temporal holdouts, five random seeds, leave one region out testing, out of fold thresholds, leakage checks, and baseline comparisons.
- Built a Streamlit application, FastAPI service, live NOAA data pipeline, geospatial context, CSV inference flow, and automated tests.

**Results**

| Measure | Result |
|:--|--:|
| History model on unseen locations | **0.905 PR AUC** |
| History model on future months | **0.927 PR AUC** |
| Five seed average | **0.921 PR AUC** |
| Precision, recall, F1 on unseen places | **0.893 / 0.781 / 0.833** |
| Transfer to NOAA 20 and NOAA 21 | **0.910 / 0.921 PR AUC** |
| History calibration error | **0.0280 to 0.0007** |

The dataset contains **2,349,116 detections** across eight regions on five continents from January to June 2025. The key finding was that historical time based features, rather than a larger model, drove the improvement from 0.244 to 0.905 PR AUC.

**My role and impact**

- Engineered a two tier feature pipeline with 10 instant and 29 historical features across 2.35 million NASA FIRMS detections from eight regions.
- Evaluated four model families with spatial, temporal, five seed, and regional validation, achieving 0.905 PR AUC on unseen locations and 0.927 on future months.
- Reduced expected calibration error from 0.0280 to 0.0007 and implemented a calibrated three band classifier with an operating precision target of at least 0.90.
- Delivered an integrated platform combining Streamlit, FastAPI, live NOAA 20 and NOAA 21 data, geospatial enrichment, CSV inference, and automated tests.

**Technology:** Python, pandas, scikit learn, XGBoost, Streamlit, FastAPI, MapLibre, Parquet, pytest, NASA FIRMS, NOAA

[View the project repository](https://github.com/Yusra-Shah/thermal-anomaly-classifier)

<sub>Research limitations: labels originate from NASA's type field and are partly circular with historical features. Live predictions are not independently verified against ground truth. The fire class includes crop burning.</sub>

## More projects

<table>
<tr>
<td width="50%" valign="top">
<strong><a href="https://github.com/Yusra-Shah/Pneumo-Scan">Pneumo Scan</a></strong><br>
Explainable chest X ray classification with visual explanations.<br>
<sub>PyTorch · DenseNet 121 · Grad CAM · Streamlit</sub>
</td>
<td width="50%" valign="top">
<strong><a href="https://github.com/Yusra-Shah/job-application-assistant">SmartApply</a></strong><br>
Multi agent job application workflow with persistent tracking and memory.<br>
<sub>Google ADK · Gemini · FastMCP · Firestore · Cloud Run</sub>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<strong>ElderBridge GuardianOS</strong><br>
Android safety assistant for older adults. Top 75 of 424 teams in the USAII Global AI Hackathon 2026.<br>
<sub>Kotlin · Jetpack Compose · FastAPI · LangGraph</sub>
</td>
<td width="50%" valign="top">
<strong><a href="https://github.com/Yusra-Shah/Medi-Guide-AI-Agent">MediGuide AI</a></strong><br>
Multi agent medical information assistant.<br>
<sub>Google ADK · Gemini · LangChain · Cloud Run</sub>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<strong><a href="https://github.com/Yusra-Shah/AI-Journal">Matcha Journal</a></strong><br>
AI journaling companion built solo in under 24 hours at MLH AI Hackfest 2026.<br>
<sub>Streamlit · Groq · LLaMA 3.3 · MongoDB</sub>
</td>
<td width="50%" valign="top">
<strong><a href="https://github.com/Yusra-Shah/maze-adventure">Maze Adventure</a></strong><br>
Interactive maze game with animated BFS, DFS, and Dijkstra pathfinding.<br>
<sub>Java · Swing · Graph Algorithms</sub>
</td>
</tr>
</table>

<div align="center">
<a href="https://github.com/Yusra-Shah?tab=repositories">Explore all repositories</a>
<br><br>
<img src="assets/project-card-flip-dark.gif" alt="Animated project cards" width="78%">
</div>

## Technical toolkit

<div align="center">

**Programming**

![Python](https://img.shields.io/badge/Python-181818?style=flat-square&logo=python&logoColor=white)
![Java](https://img.shields.io/badge/Java-181818?style=flat-square&logo=openjdk&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-181818?style=flat-square&logo=cplusplus&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-181818?style=flat-square&logo=mysql&logoColor=white)

**AI, machine learning, and data**

![PyTorch](https://img.shields.io/badge/PyTorch-A50021?style=flat-square&logo=pytorch&logoColor=white)
![Scikit learn](https://img.shields.io/badge/Scikit--learn-181818?style=flat-square&logo=scikitlearn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-181818?style=flat-square&logo=pandas&logoColor=white)
![Google ADK](https://img.shields.io/badge/Google_ADK-A50021?style=flat-square&logo=google&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-181818?style=flat-square)

**Application development and cloud**

![FastAPI](https://img.shields.io/badge/FastAPI-181818?style=flat-square&logo=fastapi&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-181818?style=flat-square&logo=streamlit&logoColor=white)
![Google Cloud](https://img.shields.io/badge/Google_Cloud-A50021?style=flat-square&logo=googlecloud&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-181818?style=flat-square&logo=mysql&logoColor=white)
![Git](https://img.shields.io/badge/Git-181818?style=flat-square&logo=git&logoColor=white)

</div>

## Recognition and milestones

- **Google Cloud Builder Stories:** SmartApply featured for its agentic AI workflow and Google Cloud deployment.
- **Google Cloud Gen AI Academy, APAC:** selected for the Build and Deploy AI Agents track.
- **USAII Global AI Hackathon 2026:** ElderBridge GuardianOS placed in the **Top 75 of 424 teams**.
- **MLH AI Hackfest 2026:** built Matcha Journal solo in under 24 hours.
- **Harvard Aspire Leaders Program:** completed leadership development modules.
- **McKinsey Forward Program:** completed professional development program.
- **AI and Computer Science Expo 2024:** recognition for Maze Adventure.

## Certifications and learning

- **Google Cloud:** Generative AI Leader Professional Certificate.
- **Google:** Google Data Analytics Professional Certificate.
- **IBM SkillsBuild:** Data Analytics Certificate.
- **IBM:** Excel Essentials for Data Analytics.
- **HackerRank:** SQL Intermediate and Java Basic.
- **McKinsey and Company:** McKinsey Forward Program.

Additional learning includes Deloitte Data Analytics Job Simulation, AWS Aurora MySQL Basics, Microsoft AI Skills Fest, and Google Arcade Facilitator Program.

## Community and leadership

I enjoy helping create spaces where students can explore AI, software development, cloud technologies, and practical problem solving. I have contributed to student technology activities and event organization, including the organizing team for **SIBAthon'26** at Sukkur IBA University.

## GitHub activity

<div align="center">

<img src="https://raw.githubusercontent.com/Yusra-Shah/Yusra-Shah/output/github-contribution-grid-snake.svg" alt="Animated GitHub contribution snake" width="100%">

[![Yusra's GitHub activity graph](https://github-readme-activity-graph.vercel.app/graph?username=Yusra-Shah&bg_color=00000000&color=A50021&line=A50021&point=FFFFFF&area=true&hide_border=true)](https://github.com/Yusra-Shah)

<img src="https://github-readme-stats.vercel.app/api?username=Yusra-Shah&show_icons=true&hide_border=true&rank_icon=github&theme=transparent&title_color=A50021&icon_color=A50021" height="165" alt="GitHub statistics">
<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Yusra-Shah&layout=compact&hide_border=true&theme=transparent&title_color=A50021" height="165" alt="Most used languages">

<img src="https://streak-stats.demolab.com?user=Yusra-Shah&hide_border=true&theme=transparent&ring=A50021&fire=A50021&currStreakLabel=A50021" height="165" alt="GitHub contribution streak">

</div>

## Beyond the code

I believe growth comes from building, collaborating, and sharing what we learn. I enjoy learning from different disciplines, contributing to student communities, and turning ambitious ideas into working projects.

## Let's connect

<div align="center">

<a href="https://github.com/Yusra-Shah"><img src="https://img.shields.io/badge/GitHub-Explore_my_work-181818?style=for-the-badge&logo=github&logoColor=white" alt="Explore my GitHub"></a>
<a href="https://www.linkedin.com/in/yusra-batool-ml/"><img src="https://img.shields.io/badge/LinkedIn-Connect-A50021?style=for-the-badge&logo=linkedin&logoColor=white" alt="Connect on LinkedIn"></a>

<br><br>

*Build with purpose. Stay curious. Keep creating.*

</div>
