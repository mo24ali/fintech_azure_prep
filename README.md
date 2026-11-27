# Prévision de la demande électrique horaire PJME sur Azure

Projet de prévision de la consommation électrique horaire PJME (`PJME_MW`). Le parcours documenté va de l'ingestion des données à l'entraînement, à l'évaluation et à l'exécution d'un graphe d'inférence dans Azure ML Designer.

## Chaîne et livrables

**Azure Data Factory (ADF) → Azure Data Lake Storage Gen2 (ADLS Gen2) → Azure ML Designer** : le pipeline ADF `ingest_pjme_hourly` copie le CSV vers le lac de données ; Designer prépare les données, entraîne et évalue un modèle de régression, puis exécute le graphe d'inférence. L'exécution réussie de ce graphe dans Designer ne signifie **pas** qu'un endpoint REST a été déployé.

- [Rapport technique (PDF)](rapport.pdf) : démarche, résultats et limites.
- [Données brutes PJME](data/raw/pjme-hourly.csv) : copie locale unique du CSV.
- [Export ADF principal du 27 novembre (ZIP)](artifacts/adf/arm_template_v1_inference.zip) : restaure les ressources ARM de la factory `adf-pjme-moali-27` (factory, service lié ADLS Gen2, jeux de données, pipeline `ingest_pjme_hourly`). Malgré son nom, ce ZIP ne restaure **pas** un graphe d'inférence Azure ML. Les paramètres de clé et de jeton SAS y sont vides et doivent être renseignés dans l'environnement cible.
- [Export du modèle Azure ML (ZIP)](artifacts/models/fintech_model_v1_.zip) : fichiers du modèle enregistré (`data.ilearner`, schéma, environnement Conda et script de scoring) ; ne restaure ni le pipeline Designer ni un endpoint déployé.
- [Captures de la soumission (ZIP)](artifacts/evidence/screenshots.zip) : restaure les huit captures du dossier `screenshots/`. Les [figures individuelles](proof/2026-11-27/screenshots/) sont aussi conservées pour consultation, dont le [pipeline ADF](proof/2026-11-27/screenshots/afd_ingest_pipeline.png), l'[évaluation](proof/2026-11-27/screenshots/evaluate_model.png) et le [graphe d'inférence](proof/2026-11-27/screenshots/model_inference.png).

## Historique et vérification

Les [exports ADF historiques](artifacts/adf/archive/) sont distincts : `arm_template_25.zip` cible `pjme-moali` (25 novembre), `arm_template.zip` cible `adf-pjme-moali-26` (26 novembre) et `arm_template_v1.zip` cible `adf-pjme-moali-27` (27 novembre). Chacun contient `ingest_pjme_hourly`. L'export principal du 27 et `arm_template_v1.zip` ont les mêmes fichiers et ressources, mais diffèrent par l'ordre des ressources ARM ; aucune preuve de version finale unique ne permet de supprimer l'un des candidats.

Les [journaux et captures complémentaires](proof/) conservent les essais ADF et Azure ML ; la capture `pipelines_tires.png` montre une inférence encore en cours, tandis que `pipelines_tries.png` montre son achèvement. Le CSV de `proof/` était identique octet pour octet à celui de `data/raw/` et a été retiré.

Le manque de quota vCPU en **North Europe** a conduit à exécuter le cluster Azure ML `pjme-cpu-nee` en **France Central**, tandis que les autres ressources Azure documentées sont en North Europe. Le [notebook d'exploration](notebooks/eda.ipynb), le [code Python](src/dataco_recengine/), [pyproject.toml](pyproject.toml) et [uv.lock](uv.lock) restent dans le dépôt.
