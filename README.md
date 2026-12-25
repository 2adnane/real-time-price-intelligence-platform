# Real-Time Price Intelligence Platform

Plateforme de collecte et d'analyse des prix e-commerce au Maroc (Jumia, Kitea, Ikea).

> Projet d'équipe, dépôt original : [achirelhatimi/real-time-price-intelligence-platform](https://github.com/achirelhatimi/real-time-price-intelligence-platform)

![Architecture](architecture.png)

## Ma contribution (Adnane Biyoud)

Module [`analytics/prix_intelligence`](analytics/prix_intelligence) :

- Analyse statistique des prix (notebook Jupyter)
- Prédiction des prix par machine learning
- API REST avec FastAPI
- Dashboard interactif avec Streamlit
- Rapport PDF généré automatiquement
- Tests avec pytest

Détails : [README du module](analytics/prix_intelligence/README.md)

## Technologies

| Rôle | Outils |
|------|--------|
| Scraping | Scrapy |
| Streaming | Kafka, NiFi |
| Orchestration | Airflow |
| Stockage et transformation | PostgreSQL, dbt |
| Analyse et ML | Pandas, scikit-learn |
| API et dashboard | FastAPI, Streamlit |
| Conteneurs | Docker |
