# Pré-requis

Vous pouvez facilement utiliser **pyUPSTIlatex** avec vos documents préexistant s'ils utilisent les packages `UPSTI_Document`.

Dans le cas contraire, cela risque de vous demander un peu de travail...

**Avant de passer à la suite, je vous conseille de faire une sauvegarde de vos documents.**

# Adaptation des documents existant à **pyUPSTIlatex**

## Mise en place et configuration de l'environnement **pyUPSTIlatex**

Installer et configurer pyUPSTIlatex (voir le [wiki](https://github.com/ebigeard/pyUPSTIlatex/wiki/Guide-d'installation-détaillé)).

## Préparation des dossiers

> **Note** : je vous conseille de regrouper vos documents dans des dossiers par thématique, comme l'indique l'exemple d'arborescence ci-dessous.

```text
PT/
├── 📁 01-dynamique/
│   ├── 📁 Cours/
│   │   ├── 📁 pfd
│   │   │   ├── 📁 src          # Sources (images, etc.)
│   │   │   └── nom_cours.tex       # Fichier LaTeX
│   │   └── 📁 methodes_energetiques/
│   │       ├── 📁 src          # Sources (images, etc.)
│   │       └── nom_cours.tex       # Fichier LaTeX
│   ├── 📁 TD/
│   │   ├── 📁 nom_du_td_1/
│   │   │   ├── 📁 src          # Sources (images, etc.)
│   │   │   └── nom_td.tex       # Fichier LaTeX
│   │   ├── 📁 nom_du_td_2
│   │   │   ├── 📁 src          # Sources (images, etc.)
│   │   │   └── nom_td.tex       # Fichier LaTeX
│   │   └── 📁 nom_du_td_3/
│   │       ├── 📁 src          # Sources (images, etc.)
│   │       └── nom_td.tex       # Fichier LaTeX
├── 📁 02-rdm/
│   ├── 📁 Cours/
│   │   ├── 📁 src              # Sources (images, etc.)
│   │   └── nom_cours.tex           # Fichier LaTeX
│   ├── 📁 TD/
│   │   ├── 📁 nom_du_td_1/
│   │   │   ├── 📁 src          # Sources (images, etc.)
│   │   │   └── nom_td.tex       # Fichier LaTeX
etc.
```

Ensuite, pour chaque dossier (chaque thématique), il faut exécuter la commande :

```bash
pyupstilatex prepare PT/01-dynamique/
```

> **Note** : en savoir plus en consultant le [wiki](https://github.com/ebigeard/pyUPSTIlatex/wiki/Commandes-CLI#commande-prepare))

## Compilation

Compiler ensuite tous les fichiers du dossier ainsi préparé :

```bash
pyupstilatex compile PT/01-dynamique/ --mode deep
```

et voila !

## Fichier YAML de paramétrage

Le fichier `@parametres.pyUPSTIlatex.yaml` peut être placé dans le même dossier qu'un fichier `.tex` utilisant `UPSTI_Document` ou `upsti-latex`. Il permet :

1. de surcharger les métadonnées du document,
2. de préciser les paramètres de compilation pour ce fichier uniquement.

> **Note :** ce fichier est automatiquement créé par la commande `pyupstilatex prepare DOSSIER`.

Placez le fichier YAML au même niveau que votre `.tex` pour que pyUPSTIlatex le découvre automatiquement.

# Intégration à l'OS

## Menu « Envoyer vers » (Windows)

Les scripts `.cmd` fournis sont destinés à être placés dans le menu Windows « Envoyer vers ». Vous pouvez utiliser l'icône `icone/pyUPSTIlatex.ico` pour illustrer des raccourcis.

Pour ouvrir le dossier « Envoyer vers », lancez la commande suivante depuis la boîte Exécuter (`Win+R`) :

```powershell
shell:SendTo
```

Pour ajouter une commande au menu, copiez simplement le fichier `.cmd` dans ce dossier — ou mieux : créez-y un raccourci !

## Compilation rapide depuis VS Code

Créez une tâche personnalisée dans `.vscode/tasks.json` :

```json
{
  "version": "2.0.0",
  "tasks": [
    {
      "label": "pyUPSTIlatex - Compiler",
      "type": "shell",
      "command": "pyUPSTIlatex",
      "args": ["compile", "--mode", "deep", "${file}"],
      "group": {
        "kind": "build",
        "isDefault": true
      },
      "presentation": {
        "reveal": "always",
        "panel": "new"
      }
    }
  ]
}
```

Puis appuyez sur `Ctrl+Shift+B` pour compiler le fichier actif.

## Aliases shell

### Bash / Zsh (Linux / macOS)

Ajouter dans `~/.bashrc` ou `~/.zshrc` :

```bash
alias puc='pyupstilatex compile'
alias pui='pyupstilatex infos'
alias pul='pyupstilatex liste-fichiers'
alias pup='pyupstilatex poly'
```

Utilisation :

```bash
puc document.tex          # Compiler
pui document.tex          # Infos
pul dossier/              # Lister
pup dossier/              # Créer poly
```

### PowerShell (Windows)

Ajouter dans votre profil PowerShell (`$PROFILE`) :

```powershell
function puc { pyupstilatex compile $args }
function pui { pyupstilatex infos $args }
function pul { pyupstilatex liste-fichiers $args }
function pup { pyupstilatex poly $args }
```
