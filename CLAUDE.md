# CLAUDE.md — ProPrism Phase 2

## Contexte

ProPrism est un projet académique de fin d'études (EMSI, 2025-2026).
Cette Phase 2 est une application Streamlit qui prédit la durée et le coût
de projets informatiques à partir d'un cahier des charges PDF, en utilisant
l'API Google Gemini (`gemini-2.5-flash`) pour extraire les features et deux modèles
Random Forest pré-entraînés (Phase 1).

## Architecture

```
proprism-app/
├── app/
│   ├── streamlit_app.py      # Point d'entrée Streamlit
│   ├── config.py             # Constantes globales (chemins, features, plages)
│   ├── models/               # Dossier pour les .pkl (non versionnés)
│   └── modules/
│       ├── schemas.py        # Modèle Pydantic ProjectFeatures
│       ├── predictor.py      # Chargement modèles + prédiction
│       └── llm_extractor.py  # Extraction PDF + appel API Gemini
├── tests/                    # Tests pytest
└── outputs/                  # Fichiers générés (non versionnés)
```

## Features (ordre strict — ne jamais modifier)

```python
['type_projet', 'secteur', 'methodologie', 'nb_modules', 'nb_utilisateurs',
 'taille_equipe', 'complexite', 'nb_livrables', 'integration_externe',
 'migration_donnees', 'experience_chef', 'budget_initial']
```

### Variables catégorielles (LabelEncoder)

| Feature       | Valeurs acceptées                                          |
|---------------|------------------------------------------------------------|
| type_projet   | Data/BI, DevOps/Infra, ERP, Mobile, Web                   |
| secteur       | Commerce, Education, Finance, Immobilier, Industrie, Public, Sante, Tech |
| methodologie  | Agile, Hybride, Waterfall                                  |

### Variables numériques (plages de validation)

| Feature            | Min    | Max     |
|--------------------|--------|---------|
| nb_modules         | 3      | 22      |
| nb_utilisateurs    | 20     | 6000    |
| taille_equipe      | 2      | 15      |
| complexite         | 1      | 5       |
| nb_livrables       | 4      | 30      |
| experience_chef    | 1      | 20      |
| budget_initial     | 50000  | 2000000 |
| integration_externe| 0      | 1       |
| migration_donnees  | 0      | 1       |

## Modèles Phase 1

Performances entraînées :
- Modèle durée  : R² = 0.80
- Modèle coût   : R² = 0.93

Fichiers à déposer dans `app/models/` :
- `model_duree.pkl`
- `model_cout.pkl`
- `encoders.pkl`  (dict de LabelEncoders)

## Conventions de code

- Python 3.10+, PEP 8
- Docstrings et commentaires en **français**
- Textes de l'UI Streamlit en **français**
- Pas de `print()` en production — utiliser `logging`
- Pas de variables globales mutables
- Chaque module doit être importable indépendamment

## Commandes fréquentes

```bash
# Lancer l'application (depuis le dossier app/)
cd app && streamlit run streamlit_app.py

# Lancer les tests (depuis la racine)
pytest tests/ -v

# Lancer les tests sans les pkl (skip automatique)
pytest tests/ -v -k "not load_models"
```

## Équipe

OUTKIDA Redda, ETTAOUSSI Nouhaila, OUYHIA Ayoub, LAIOUEJ Anass
Encadrant : Pr. ESSABBAR Driss
