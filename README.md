<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0B1F33,100:C4572D&height=210&section=header&text=Abdoulaye%20Djigo&fontSize=54&fontColor=ffffff&fontAlignY=38&desc=DATA%20ENGINEER%20%C2%B7%20BIG%20DATA%20%C2%B7%20ENGINEERING%20OPERATIONS&descSize=17&descAlignY=60" width="100%" alt="Abdoulaye Djigo"/>

<a href="https://github.com/abdoudjigo">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&pause=1200&color=C4572D&center=true&vCenter=true&width=720&lines=Je+construis+des+pipelines+de+donn%C3%A9es+fiables;De+la+donn%C3%A9e+brute+%C3%A0+la+d%C3%A9cision;Lauréat+P.A.S+Challenge+2026+%C2%B7+Agriculture;Dakar%2C+S%C3%A9n%C3%A9gal+%F0%9F%87%B8%F0%9F%87%B3" alt="typing"/>
</a>

<br/>

[![Winner](https://img.shields.io/badge/🏆_P.A.S_CHALLENGE_2026-WINNER_·_AGRICULTURE-C4572D?style=for-the-badge)](https://assaman-suuf.tech/)
[![ODC](https://img.shields.io/badge/ORANGE_DIGITAL_CENTER-DEV_DATA_P8-FF7900?style=for-the-badge)](https://www.orange.sn/)

[🌍 Assaman & Suuf](https://assaman-suuf.tech/) · [💼 LinkedIn](https://www.linkedin.com/in/abdoulaye-djigo-9898241b6/) · [💻 GitHub](https://github.com/abdoudjigo)

</div>

---

## ⚡ About me

Je suis **Data Engineer**. Je conçois, construis et fais tourner des systèmes de données : de l'ingestion de sources hétérogènes jusqu'à l'API, la mise en production et le tableau de bord que quelqu'un utilise vraiment pour décider.

Ma formation en **géographie**, complétée par la **informatique et les télécoms**, m'a donné un goût pour la donnée spatiale, le climat et tout ce qui touche à la décision sur un territoire. Aujourd'hui, je pousse vers un profil **Data All-round** : Data Engineering au cœur, avec Data Analysis et Data Science autour.

**Ma façon de travailler**

- Comprendre la donnée avant de la traiter.
- Choisir l'outil selon le problème, pas selon la mode.
- Des pipelines reproductibles, testés, maintenables.
- Mesurer avant d'affirmer : un modèle ou un choix technique se justifie par un chiffre.
- Relier chaque solution à un besoin réel.

---

## 🏆 Recognition

<div align="center">

### P.A.S CHALLENGE 2026 · AGRICULTURE WINNER

**SALTIS Techinov · African AI & Deep Tech Forum · Dakar**

</div>

Notre équipe **AKAI** a été désignée **lauréate de la thématique Agriculture** à l'issue du pitch final devant les jurys, avec **Assaman & Suuf**.

| 102 | 327 | 11 | 4 |
|:---:|:---:|:---:|:---:|
| équipes | jeunes | pays | thématiques gagnantes |

---

# 🚀 Featured projects

## 01 · Assaman & Suuf — *Ciel & Terre*

### Agroclimatic intelligence & agricultural decision support

[![Winner](https://img.shields.io/badge/P.A.S_CHALLENGE_2026-AGRICULTURE_WINNER-C4572D?style=flat-square)](https://assaman-suuf.tech/)
[![Live](https://img.shields.io/badge/PLATEFORME-EN_LIGNE-2EA44F?style=flat-square)](https://assaman-suuf.tech/)
[![45](https://img.shields.io/badge/45_DÉPARTEMENTS-COUVERTS-0B1F33?style=flat-square)](https://assaman-suuf.tech/)

**Assaman & Suuf** (« le ciel et la terre » en wolof) est une plateforme d'aide à la décision agricole et climatique pour le Sénégal. Elle prévoit la pluie de la saison **avant les semis** et la transforme en décisions concrètes : quoi semer, quand semer, combien d'intrants, et où les envoyer en priorité.

Elle s'adresse à deux publics, avec deux parcours : **agriculteurs et conseillers**, et **ONG et services de l'État**. Elle fonctionne sur mobile, avec des réponses en français et en wolof (lecture vocale).

### Ce que j'ai construit

- **Ingestion & collecte** : agrégation par département de sources ouvertes (CHIRPS, NASA POWER, NOAA, SoilGrids, DAPSA…), 11 sources, 1981-2026.
- **Data warehouse** : entrepôt Snowflake, 22 tables sources, couches staging, intermediate et marts.
- **Transformation** : modélisation dbt en constellation, **345 tests de données** automatiques.
- **Machine Learning** : prévision de la saison fin mai, risque de faux départ au semis, alerte de chute de récolte, moteur de répartition des stocks.
- **API** : FastAPI à réponses précalculées, validation Pydantic, cache Redis.
- **Front & carte** : React, TypeScript, Mapbox, PWA.
- **Production** : Docker, Caddy (HTTPS), GitHub Actions, déploiement sur VPS.

### Résultats mesurés sur des années jamais vues (test 2016-2025)

| Mesure | Notre modèle | Référence |
|---|:---:|:---:|
| Erreur sur la pluie de saison | **111 mm** | 122 mm (normale) |
| Bonne classe de saison prévue | **58,7 %** | 38,4 % (climatologie) |
| Détection du faux départ (AUC) | **0,83** | 0,76 |

> Principe directeur : une valeur inconnue n'est jamais affichée comme zéro, et chaque prévision porte sa fourchette et sa fiabilité.

`Python` `SQL` `Snowflake` `dbt` `FastAPI` `Pydantic` `Redis` `Scikit-learn` `React` `TypeScript` `Mapbox` `Docker` `GitHub Actions`

[🌍 Plateforme en ligne](https://assaman-suuf.tech/) · [💻 Code source](https://github.com/abdoudjigo/assaman-suuf)

---

## 02 · SenMarket

### End-to-end data engineering platform

![Statut](https://img.shields.io/badge/STATUT-EN_COURS-F2C811?style=flat-square)
![Modules](https://img.shields.io/badge/MODULES_TERMINÉS-2_/_11-2EA44F?style=flat-square)

Une marketplace sénégalaise simulée (clients, vendeurs, produits, commandes, paiements **Wave** et **Orange Money**, avis, navigation) utilisée comme **fil rouge** pour construire, module après module, une plateforme de données complète : alimentée, transformée, testée, automatisée, déployée et surveillée.

```mermaid
flowchart LR
    S["Sources<br/>générateur · API paiements · navigation"] --> I["Ingestion<br/>Python · Airbyte · Kafka"]
    I --> B["Lakehouse<br/>Bronze → Silver → Gold"]
    B --> T["Spark · dbt"]
    T --> A["Analytics<br/>& indicateurs"]
    O["Airflow"] -.-> I
    D["Docker · Kubernetes · Terraform · AWS"] -.-> B
    M["Prometheus · Grafana"] -.-> D
```

**Livré** : génération et nettoyage des données (lignes rejetées avec leur motif), bases PostgreSQL, MongoDB et Redis.
**Au programme** : Spark, Kafka, Lakehouse, dbt, Airflow, Docker, Kubernetes, CI/CD, AWS, Terraform, monitoring.

*Principe : Build → Break → Measure → Justify → Ship.*

`Python` `PostgreSQL` `MongoDB` `Redis` `Spark` `Kafka` `Airbyte` `dbt` `Airflow` `Docker` `Kubernetes` `Terraform` `AWS` `Prometheus` `Grafana`

[💻 Explorer SenMarket](https://github.com/abdoudjigo/senmarket)

---

## 03 · Gestion des données étudiantes

### Full-stack application · Data management & analytics

![Full Stack](https://img.shields.io/badge/PROJET-FULL_STACK-6F42C1?style=flat-square)

Application web full stack pour gérer, organiser et analyser les informations des étudiants. Elle relie une **API REST**, une **base relationnelle** et une **interface web** avec tableau de bord statistique.

- Gestion complète des étudiants (CRUD).
- Notes et calcul des moyennes.
- Archivage et restauration des étudiants.
- Import de données JSON avec aperçu avant validation.
- Dashboard et visualisations statistiques.
- Séparation nette entre frontend, backend et logique métier.

```
HTML5 · Tailwind CSS · JavaScript  ──►  FastAPI · Pydantic  ──►  PostgreSQL
                  └─────────── Chart.js (visualisation) ───────────┘
```

`Python` `FastAPI` `Pydantic` `PostgreSQL` `SQL` `JavaScript` `HTML5` `Tailwind CSS` `Chart.js` `Linux` `Bash` `Git`

[💻 Explorer le dépôt](https://github.com/abdoudjigo/Gestion-donnees-etudiantes)

---

# 🧰 Tech stack

### Languages & scripting

![Python](https://skillicons.dev/icons?i=py,js,ts,bash,html,css&perline=6)

![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat&logo=postgresql&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat&logo=numpy&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat&logo=jupyter&logoColor=white)

### Databases & storage

![DB](https://skillicons.dev/icons?i=postgres,mysql,mongodb,redis,elasticsearch,kibana&perline=6)

![Snowflake](https://img.shields.io/badge/Snowflake-29B5E8?style=flat&logo=snowflake&logoColor=white)
![Parquet](https://img.shields.io/badge/Parquet-50ABF1?style=flat&logo=apache&logoColor=white)

### Data engineering & orchestration

![DE](https://skillicons.dev/icons?i=kafka,airflow,spark,hadoop&perline=6)

![dbt](https://img.shields.io/badge/dbt-FF694B?style=flat&logo=dbt&logoColor=white)
![Airbyte](https://img.shields.io/badge/Airbyte-615EFF?style=flat&logo=airbyte&logoColor=white)
![NiFi](https://img.shields.io/badge/Apache_NiFi-728E9B?style=flat&logo=apachenifi&logoColor=white)
![PySpark](https://img.shields.io/badge/PySpark-E25A1C?style=flat&logo=apachespark&logoColor=white)
![ELK](https://img.shields.io/badge/ELK_Stack-005571?style=flat&logo=elastic&logoColor=white)

### Data science & machine learning

![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=flat&logo=scikitlearn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-EC6B23?style=flat)
![Random Forest](https://img.shields.io/badge/Random_Forest-2E7D32?style=flat)
![SPI](https://img.shields.io/badge/Time_Series-0B1F33?style=flat)
![Feature](https://img.shields.io/badge/Feature_Engineering-6F42C1?style=flat)

### Backend, APIs & web

![Web](https://skillicons.dev/icons?i=fastapi,react,tailwind,vite&perline=6)

![Pydantic](https://img.shields.io/badge/Pydantic-E92063?style=flat&logo=pydantic&logoColor=white)
![REST](https://img.shields.io/badge/REST_APIs-009688?style=flat)
![Mapbox](https://img.shields.io/badge/Mapbox-000000?style=flat&logo=mapbox&logoColor=white)
![Chart.js](https://img.shields.io/badge/Chart.js-FF6384?style=flat&logo=chartdotjs&logoColor=white)

### DevOps, cloud & observability

![Ops](https://skillicons.dev/icons?i=linux,ubuntu,docker,kubernetes,terraform,ansible,aws,git,github,githubactions,jenkins,grafana,prometheus&perline=7)

### Business intelligence & analytics

![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=flat&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-F2C811?style=flat&logo=powerbi&logoColor=black)
![Excel](https://img.shields.io/badge/Excel-217346?style=flat&logo=microsoftexcel&logoColor=white)
![Tableau](https://img.shields.io/badge/Tableau-E97627?style=flat&logo=tableau&logoColor=white)

### Geospatial & climate data

![CHIRPS](https://img.shields.io/badge/CHIRPS-1B6CA8?style=flat)
![NASA POWER](https://img.shields.io/badge/NASA_POWER-0B3D91?style=flat&logo=nasa&logoColor=white)
![MODIS](https://img.shields.io/badge/MODIS-0B3D91?style=flat&logo=nasa&logoColor=white)
![SoilGrids](https://img.shields.io/badge/SoilGrids-8B5A2B?style=flat)
![ERA5](https://img.shields.io/badge/ERA5--Land-1B6CA8?style=flat)
![GIS](https://img.shields.io/badge/Spatial_Analysis-2EA44F?style=flat)

### Engineering practices

`ETL / ELT` · `Data Modeling` · `Data Warehousing` · `Lakehouse (Bronze / Silver / Gold)` · `Batch & Stream Processing` · `Data Quality & Testing` · `CI/CD` · `Infrastructure as Code` · `Containerization` · `Monitoring & Observability` · `API Design` · `Scrum`

---

# 🎓 Education & certifications

### Education

| Formation | Établissement |
|---|---|
| **Dev Data P8** · Data Development & AI | Sonatel Académie · Orange Digital Center |
| **Licence** · Systèmes, Réseaux et Télécommunications | Université Dakar Bourguiba |
| **Géographie** | Université Cheikh Anta Diop de Dakar |

### Certifications

| Certification | Émetteur | Preuve |
|---|---|---|
| **Python** | freeCodeCamp | [Voir le certificat](https://www.freecodecamp.org/certification/abdoulaye_djigo/python-v9) |
| **Relational Databases** | freeCodeCamp | [Voir le certificat](https://www.freecodecamp.org/certification/abdoulaye_djigo/relational-databases-v9) |
| **Elastic Ecosystem and Technical Essentials** | Elastic | [Voir le badge](https://learn.elastic.co/share/gamification/badges/external/1e8b51e8-7ddf-4fdb-b333-46f2d263414e?lang=en) |
| **Statement of Accomplishment (track)** | DataCamp | [Voir le certificat](https://www.datacamp.com/completed/statement-of-accomplishment/track/d887a549ddf73ef9461ce6c2e3f45aceb0c3b5cd?utm_medium=organic_social&utm_campaign=sharewidget&utm_content=soa) |

---

# 📊 GitHub activity

<div align="center">

![Stats](https://github-readme-stats.vercel.app/api?username=abdoudjigo&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0B1F33&title_color=C4572D&icon_color=C4572D)
![Top langs](https://github-readme-stats.vercel.app/api/top-langs/?username=abdoudjigo&layout=compact&theme=tokyonight&hide_border=true&bg_color=0B1F33&title_color=C4572D)

![Streak](https://streak-stats.demolab.com?user=abdoudjigo&theme=tokyonight&hide_border=true&background=0B1F33&ring=C4572D&fire=C4572D&currStreakLabel=C4572D)

</div>

---

# 🤝 Let's connect

Je suis ouvert aux opportunités et collaborations autour de :

- **Data Engineering** : pipelines, entrepôts, lakehouse, qualité de données.
- **Big Data** et systèmes distribués.
- **Cloud, DevOps** et industrialisation.
- **Data & IA appliquées** à l'agriculture, au climat et au développement.

<div align="center">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/abdoulaye-djigo-9898241b6/)
[![Assaman & Suuf](https://img.shields.io/badge/assaman--suuf.tech-Live-0B7A75?style=for-the-badge&logo=googlechrome&logoColor=white)](https://assaman-suuf.tech/)

**BUILD. CONNECT. TRANSFORM.** · *AKAI — Alliance for Knowledge, Action & Innovation*

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:C4572D,100:0B1F33&height=110&section=footer" width="100%" alt=""/>

</div>
