# Concepts

En tant que professeur de S2I en CPGE, je dois gérer une grande quantité de documents pédagogiques (plus de 600 cours, TD, TP, colles, QCM, DS, DM, etc.), avec de nombreux contenus scientifiques (équations, schémas, graphiques, etc.). Ce volume de documents à gérer rend la tâche ardue. Uniformiser et maintenir ces documents nécessite un peu d'organisation, et rend incontournables un certain nombre de micro tâches rébarbatives qu'il serait intéressant d'automatiser.

L'objectif de ce projet est donc de faciliter cette gestion, en essayant d'atteindre les objectifs suivants :

## Création des documents pédagogiques

# Structure du projet

```text
pyUPSTIlatex/
├── pyupstilatex/               # Code source principal
│   ├── config/                 # Configuration par défaut
│   │   ├── pyUPSTIlatex.json   # Possiblité de mettre à jour par le CLI
│   │   └── config.default.toml # Configuration métier par défaut
│   ├── accessibilite.py        # Configuration des fichiers accessibles
│   ├── cli.py                  # Interface en ligne de commande
│   ├── config.py               # Gestion de la configuration
│   ├── document.py             # Classe principale UPSTILatexDocument
│   ├── document_registery.py   # Pour permettre la surcharge de UPSTILatexDocument
│   ├── exceptions.py           # Gestion des erreurs (pas ouf..)
│   ├── file_helpers.py         # Utilitaires de manipulation de fichiers
│   ├── file_latex_helpers.py   # Parsing LaTeX
│   ├── file_system.py          # Gestion I/O sur le disque
│   ├── handlers.py             # Handlers de version (v1, v2)
│   └── logger.py               # Système de messages dans la console et logger
├── templates/                  # Templates LaTeX par défaut
│   ├── latex/                  # Templates de documents
│   └── yaml/                   # Templates YAML
├── integration/                # Fichiers d'intégration OS
│   ├── commandes_windows/      # Scripts .cmd
│   ├── icones_et_logos/        # Icônes et logos
│   └── yaml/                   # Configs YAML
├── custom/                     # Configuration personnalisée (non versionné)
│   ├── .env                    # Secrets (FTP, etc.)
│   ├── .env.template           # Secrets (Template à dupliquer)
│   ├── config.toml             # Surcharge de configuration
│   ├── config.toml.template    # Surcharge de configuration (Template à dupliquer)
│   ├── document.py.template    # Template de classe personnalisée
│   └── templates/              # Overrides des templates LaTeX et YAML
└── exemples/                   # Exemples
```