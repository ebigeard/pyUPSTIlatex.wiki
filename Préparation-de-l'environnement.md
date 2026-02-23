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

# Intégration à Windows

## Commandes Windows

Les scripts présents sont des fichiers `.cmd` destinés à être placés dans le menu Windows « Envoyer vers ». Vous pouvez aussi utiliser l'icône `icone/pyUPSTIlatex.ico` pour illustrer des raccourcis.

Pour ouvrir le dossier « Envoyer vers », lancez la commande suivante depuis la boîte Exécuter (Win+R) :

```powershell
shell:SendTo
```

Pour ajouter une commande au menu, copiez simplement le fichier `.cmd` dans ce dossier... ou mieux : y créer un raccourci !

## YAML

Le fichier `@parametres.pyUPSTIlatex.yaml` peut être copié dans le même dossier que un fichier `.tex` qui utilise `UPSTI_Document` ou `upsti-latex`. Cela permet :

1. de surcharger les métadonnées du document,
2. de préciser les paramètres de compilation pour ce fichier uniquement.

> **Note**: le fichier est automatiquement créé quand on exécute `pyupstilatex prepare DOSSIER`

Exemples de copie :

```cmd
rem Exemple Windows (cmd)
copy @parametres.pyUPSTIlatex.yaml C:\chemin\vers\mon\document\
```

```bash
# Exemple POSIX (bash)
cp @parametres.pyUPSTIlatex.yaml /chemin/vers/mon/document/
```

Placez le fichier YAML au même niveau que votre `.tex` pour que pyUPSTIlatex le découvre automatiquement.
