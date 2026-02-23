# Problématique

En tant que professeur de S2I en CPGE, je dois gérer une grande quantité de documents pédagogiques (plus de 600 cours, TD, TP, colles, QCM, DS, DM, etc.), avec de nombreux contenus scientifiques (équations, schémas, graphiques, etc.). Ce volume de documents à gérer rend la tâche ardue. Uniformiser et maintenir ces documents nécessite un peu d'organisation, et rend incontournables un certain nombre de micro tâches rébarbatives qu'il serait intéressant d'automatiser.

## Objectifs

L'objectif de ce projet est donc de faciliter cette gestion, en essayant d'atteindre les objectifs suivants :

### Créer des documents pédagogiques uniformisés

- Utiliser LaTeX pour faciliter l'écriture de documents scientifiques et utiliser une approche plus sémantique qu'un document Word, par exemple 
- Utiliser des packages LaTeX métier pour faciliter l'écriture de documents de S2I (et d'ITC)
- Utiliser des packages LaTeX pour uniformiser l'apparence des documents
- Permettre la création simultanée des versions prof, élève, à compéter ainsi que des versions spécifiques (élèves dys, déficients visuels, etc.)

### Maintenir les fichiers

- Adapter les documents rapidement en cas de mutation/changement de classe/filière
- Disposer d'un système de versionnage des documents
- Permettre l'utilisation de scripts pour modifier les documents par lot

### Organiser et gérer les fichiers

- Gérer automatiquement le nommage des fichiers en fonction de leur contenu
- Gérer automatiquement l'arborescence des fichiers

### Partager les documents

- Utiliser des packages LaTeX standardisés pour faciliter l'échange de documents LaTeX entre collègues
- Dissocier le contenu de la mise en forme (template) des documents pour faciliter l'adaptation à des templates personnels
- Permettre la mise à jour automatique d'un site ou d'un dépôt distant (sans travail supplémentaire)

## Idée générale

L'idée est de créer une surcouche python qui n'empêchera pas la gestion classique et manuelle des documents. Ainsi, n'importe qui utilisant les packages `upsti-latex`ou `UPSTI_Document` pourra utiliser **pyUPSITlatex** s'il le souhaite.

<div align="center">
<img width="500" height="345" alt="synopsis" src="https://github.com/user-attachments/assets/32915143-f25f-46ca-b7d8-9fe780417567" />
</div>

**pyUPSTIlatex** est donc une application python qui sera utilisée pour cette gestion globale des documents.

# Architecture et source de données

**pyUPSTIlatex** utilise un fichier `pyUSPTIlatex.json` comme source de données. Ce fichier peut être mis à jour automatiquement en utilisant la commande `pyupstilatex update-config`. Il peut aussi se télécharger à l'adresse suivante : https://s2i.bigeard.me/pyUPSTIlatex.

Ce fichier JSON contient les définitions :

- de toutes les métadonnées utilisables dans un document `upsti-latex` (ou par rétrocompatibilité, pour certaines, dans `UPSTI_Document`) ainsi que pour chacune d'entre elles, la liste des valeurs prises en charge (lorsque c'est nécessaire, par exemple pour les classes ou filières) ;
- des différentes variantes d'affichage des documents (selon les lycées) ;
- de tous les programmes de SI de CPGE depuis 2013 (toutes les filières), avec la liste des compétences, connaissances associées et commentaires pour chaque programme.

Il est possible de surcharger ce fichier (personnalisation, ajouts, etc.) en suivant la démarche présentée dans le wiki [Configuration et personnalisation](https://github.com/ebigeard/pyUPSTIlatex/wiki/Configuration-et-personnalisation#2-configuration-json)


# Structure du projet

```text
pyUPSTIlatex/
├── 📁 pyupstilatex/            # Code source principal
│   ├── 📁 config/              # Configuration par défaut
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
├── 📁 templates/               # Templates LaTeX par défaut
│   ├── 📁 latex/               # Templates de documents
│   └── 📁 yaml/                # Templates YAML
├── 📁 integration/             # Fichiers d'intégration OS
│   ├── 📁 commandes_windows/   # Scripts .cmd
│   ├── 📁 icones_et_logos/     # Icônes et logos
│   └── 📁 yaml/                # Configs YAML
├── 📁 latex/                   # Packages LaTeX et documentation
│   ├── 📁 upsti-latex/         # upsti-latex (en cours de développement)
│   └── 📁 UPSTI_Document/      # UPSTI_Document (rétrocompatibilité)
├── 📁 custom/                  # Configuration personnalisée (non versionné)
│   ├── 📁 templates/           # Overrides des templates LaTeX et YAML
│   ├── .env                    # Secrets (FTP, etc.)
│   ├── .env.template           # Secrets (Template à dupliquer)
│   ├── config.toml             # Surcharge de configuration
│   ├── config.toml.template    # Surcharge de configuration (Template à dupliquer)
│   └── document.py.template    # Template de classe personnalisée
└── 📁 exemples/                # Exemples
```