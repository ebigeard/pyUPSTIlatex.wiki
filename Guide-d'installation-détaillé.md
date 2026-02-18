# Guide d'installation détaillé

Ce guide vous accompagne pas à pas dans l'installation complète de pyUPSTIlatex, de la préparation de l'environnement jusqu'à la configuration finale.

## Table des matières

1. [Prérequis système](#prérequis-système)
2. [Installation de Python](#installation-de-python)
3. [Installation de LaTeX](#installation-de-latex)
4. [Installation de Git](#installation-de-git)
5. [Installation de pyUPSTIlatex](#installation-de-pyupstilatex)
6. [Configuration initiale](#configuration-initiale)
7. [Vérification de l'installation](#vérification-de-linstallation)
8. [Installation des packages LaTeX](#installation-des-packages-latex)
9. [Configuration avancée](#configuration-avancée)
10. [Dépannage](#dépannage)

---

## Prérequis système

pyUPSTIlatex fonctionne sur les systèmes d'exploitation suivants :

- **Windows** 10 ou supérieur
- **macOS** 10.15 (Catalina) ou supérieur
- **Linux** (distributions récentes : Ubuntu 20.04+, Debian 11+, Fedora 35+, etc.)

### Configuration minimale recommandée

- **Espace disque** : 5 Go (dont ~4 Go pour LaTeX)
- **RAM** : 4 Go minimum (8 Go recommandé pour la compilation de gros documents)
- **Processeur** : Compatible 64 bits

---

## Installation de Python

pyUPSTIlatex nécessite **Python 3.9 ou supérieur**.

### Windows

#### Option 1 : Installation depuis python.org (recommandé)

1. Télécharger Python depuis [python.org/downloads](https://www.python.org/downloads/)
2. Lancer l'installateur téléchargé
3. **Important** : Cocher **"Add Python to PATH"** avant de cliquer sur "Install Now"
4. Suivre les instructions d'installation

#### Option 2 : Installation via Microsoft Store

1. Ouvrir le **Microsoft Store**
2. Rechercher "Python 3.12" (ou version supérieure)
3. Cliquer sur **Obtenir** puis **Installer**

#### Vérification

Ouvrir un **invite de commandes** (cmd) ou **PowerShell** et exécuter :

```powershell
python --version
```

Résultat attendu : `Python 3.9.x` ou supérieur

> **Note** : Sur certains systèmes, la commande peut être `python3` au lieu de `python`

### macOS

#### Option 1 : Installation via Homebrew (recommandé)

1. Installer Homebrew si ce n'est pas déjà fait :

   ```bash
   /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
   ```

2. Installer Python :
   ```bash
   brew install python@3.12
   ```

#### Option 2 : Installation depuis python.org

1. Télécharger Python depuis [python.org/downloads](https://www.python.org/downloads/)
2. Ouvrir le fichier `.pkg` téléchargé
3. Suivre les instructions d'installation

#### Vérification

Ouvrir le **Terminal** et exécuter :

```bash
python3 --version
```

### Linux

#### Ubuntu/Debian

```bash
sudo apt update
sudo apt install python3 python3-pip python3-venv
```

#### Fedora

```bash
sudo dnf install python3 python3-pip
```

#### Arch Linux

```bash
sudo pacman -S python python-pip
```

#### Vérification

```bash
python3 --version
pip3 --version
```

---

## Installation de LaTeX

pyUPSTIlatex nécessite une distribution LaTeX complète avec `pdflatex`.

### Windows

#### Option 1 : MiKTeX (recommandé pour Windows)

1. Télécharger MiKTeX depuis [miktex.org/download](https://miktex.org/download)
2. Lancer l'installateur
3. Choisir l'installation **complète** pour éviter les packages manquants
4. Suivre les instructions (accepter les paramètres par défaut)

#### Option 2 : TeX Live

1. Télécharger TeX Live depuis [tug.org/texlive](https://tug.org/texlive/)
2. Suivre les instructions d'installation du site
3. L'installation peut prendre 1 à 2 heures

### macOS

#### MacTeX (recommandé)

1. Télécharger MacTeX depuis [tug.org/mactex](https://tug.org/mactex/)
2. Ouvrir le fichier `.pkg` téléchargé (~4 Go)
3. Suivre les instructions d'installation

> **Alternative légère** : BasicTeX (plus petit mais nécessite l'installation manuelle de packages)

### Linux

#### Ubuntu/Debian

```bash
sudo apt update
sudo apt install texlive-full
```

> **Alternative légère** : remplacer `texlive-full` par `texlive-latex-extra` si l'espace disque est limité

#### Fedora

```bash
sudo dnf install texlive-scheme-full
```

#### Arch Linux

```bash
sudo pacman -S texlive-most
```

### Vérification

Dans un terminal ou invite de commandes :

```bash
pdflatex --version
```

Résultat attendu : informations sur la version de pdfLaTeX

---

## Installation de Git

Git est nécessaire pour cloner le dépôt pyUPSTIlatex.

### Windows

1. Télécharger Git depuis [git-scm.com/download/win](https://git-scm.com/download/win)
2. Lancer l'installateur
3. Accepter les options par défaut (ou personnaliser selon vos préférences)

### macOS

#### Option 1 : via Homebrew

```bash
brew install git
```

#### Option 2 : via Xcode Command Line Tools

```bash
xcode-select --install
```

### Linux

#### Ubuntu/Debian

```bash
sudo apt install git
```

#### Fedora

```bash
sudo dnf install git
```

#### Arch Linux

```bash
sudo pacman -S git
```

### Vérification

```bash
git --version
```

---

## Installation de pyUPSTIlatex

### 1. Cloner le dépôt

Ouvrir un terminal dans le dossier de votre choix et exécuter :

```bash
git clone https://github.com/ebigeard/pyUPSTIlatex.git
cd pyUPSTIlatex
```

> **Alternative sans Git** : Télécharger le ZIP depuis [GitHub](https://github.com/ebigeard/pyUPSTIlatex) puis le décompresser

#### Arborescence recommandée

L'environnement virtuel doit être créé **à l'intérieur** du dossier du projet cloné. Voici l'arborescence finale recommandée :

```text
📁 pyUPSTIlatex/                    # Dossier racine du projet (cloné)
├── 📁 venv/                        # Environnement virtuel (à créer)
│   ├── 📁 Scripts/ (Windows)       # ou bin/ (macOS/Linux)
│   ├── 📁 Lib/
│   └── 📄 pyvenv.cfg
├── 📁 pyupstilatex/                # Code source du package
│   ├── 📄 __init__.py
│   ├── 📄 cli.py
│   └── ...
├── 📁 custom/                      # Configuration personnalisée
│   ├── config.toml.template
│   ├── .env.template
│   └── ...
├── 📁 templates/
├── 📁 tests/
├── 📄 pyproject.toml
├── 📄 README.md
└── ...
```

> **Pourquoi cette structure ?**
>
> - Le dossier `venv/` est automatiquement ignoré par Git (`.gitignore`)
> - Facilite la suppression/recréation de l'environnement
> - Convention standard Python pour les projets en développement
> - Compatible avec les IDE (VS Code, PyCharm, etc.)

> **Note** : Ne pas créer de dossier parent supplémentaire ni placer pyUPSTIlatex dans le venv

### 2. Créer un environnement virtuel (recommandé)

Un environnement virtuel permet d'isoler les dépendances Python.

#### Windows (PowerShell)

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

#### Windows (cmd)

```cmd
python -m venv venv
venv\Scripts\activate.bat
```

#### macOS/Linux

```bash
python3 -m venv venv
source venv/bin/activate
```

Votre prompt devrait maintenant afficher `(venv)` au début.

### 3. Installer pyUPSTIlatex et ses dépendances

```bash
pip install -e .
```

Cette commande installe automatiquement :

- PyYAML
- click
- python-dotenv
- regex
- tomli (pour Python < 3.11)

> **Option** : Pour installer les dépendances de développement (tests, linting) :
>
> ```bash
> pip install -e ".[dev]"
> ```

---

## Configuration initiale

### 1. Copier les fichiers template

```bash
# Windows (PowerShell)
Copy-Item custom\config.toml.template custom\config.toml
Copy-Item custom\.env.template custom\.env

# macOS/Linux
cp custom/config.toml.template custom/config.toml
cp custom/.env.template custom/.env
```

### 2. Configurer config.toml

Éditer `custom/config.toml` avec votre éditeur de texte préféré et décommenter/modifier les sections nécessaires :

```toml
[meta.default]
auteur = "Votre Nom"
classe = "MPSI"  # ou PCSI, PT, etc.
matiere = "S2I"
variante = "votre-lycee"

[compilation.defaut]
versions_a_compiler = ["prof", "eleve"]
upload = false  # Désactiver l'upload par défaut en local

[ftp]
mode_local = true
mode_local_dossier = "C:/tmp/documents"  # Adapter le chemin
```

> **Voir aussi** : [Configuration et personnalisation](https://github.com/ebigeard/pyUPSTIlatex/wiki/Configuration-et-personnalisation)

### 3. Configurer .env (optionnel)

Si vous prévoyez d'utiliser l'upload FTP ou des webhooks, éditer `custom/.env` :

```bash
FTP_HOST=ftp.example.com
FTP_USER=votre-nom-utilisateur
FTP_PASSWORD=votre-mot-de-passe
FTP_PORT=21

SITE_SECRET_KEY=votre-cle-secrete
```

> **Important** : Ces fichiers ne doivent **jamais** être versionnés (ils sont dans `.gitignore`)

---

## Vérification de l'installation

### Test de base

```bash
pyUPSTIlatex --version
```

Résultat attendu : `pyUPSTIlatex version 2.0.0`

### Test avec un fichier exemple

Si vous avez des fichiers LaTeX compatibles :

```bash
# Afficher les informations d'un document
pyUPSTIlatex infos chemin/vers/document.tex

# Lister les fichiers compatibles dans un dossier
pyUPSTIlatex liste-fichiers chemin/vers/dossier
```

### Désactiver l'environnement virtuel

Quand vous avez terminé :

```bash
# Windows
deactivate

# macOS/Linux
deactivate
```

---

## Installation des packages LaTeX

pyUPSTIlatex nécessite des packages LaTeX spécifiques pour fonctionner avec vos documents.

### Package UPSTI_Document (version actuelle)

1. Télécharger le package depuis [s2i.pinault-bigeard.com](https://s2i.pinault-bigeard.com/ressources/latex/69-packages-latex-pour-les-sciences-de-l-ingenieur-upsti)
2. Extraire le contenu dans votre dossier de packages LaTeX locaux :

#### Windows (MiKTeX)

```
C:\Users\VotreNom\AppData\Local\MiKTeX\<version>\tex\latex\local\
```

Puis ouvrir MiKTeX Console et actualiser la base de données des packages.

#### macOS

```
~/Library/texmf/tex/latex/local/
```

Puis exécuter `sudo texhash` dans le terminal.

#### Linux

```
~/texmf/tex/latex/local/
```

Puis exécuter `texhash` ou `sudo texhash`.

### Package upsti-latex (en développement)

Ce package remplacera à terme `UPSTI_Document`. Il sera disponible via CTAN et installable automatiquement.

### Vérification

Compiler un document test pour vérifier que les packages sont accessibles :

```bash
pyUPSTIlatex compile document-test.tex
```

---

## Configuration avancée

### Intégration avec l'explorateur Windows

Pour ajouter pyUPSTIlatex au menu contextuel de l'explorateur :

1. Consulter le dossier `integration/commandes_windows/`
2. Suivre les instructions dans le README correspondant

### Configuration de l'éditeur

Pour une meilleure expérience de développement, configurer votre éditeur :

#### VS Code

Installer les extensions recommandées :

- Python
- LaTeX Workshop
- markdownlint

#### PyCharm

Configurer l'interpréteur Python pour pointer vers `venv/bin/python` (ou `venv\Scripts\python.exe` sur Windows)

### Scripts personnalisés

Vous pouvez créer vos propres scripts Python utilisant l'API de pyUPSTIlatex :

```python
from pyupstilatex import UPSTILatexDocument
from pyupstilatex.config import load_config

cfg = load_config()
doc, errors = UPSTILatexDocument.from_path("document.tex")
# ... votre code
```

---

## Dépannage

### Python n'est pas reconnu

**Symptôme** : `python: command not found` ou `'python' n'est pas reconnu...`

**Solution** :

- Vérifier que Python est bien installé
- Vérifier que Python est dans le PATH :
  - Windows : Panneau de configuration → Système → Variables d'environnement
  - macOS/Linux : Vérifier `.bashrc` ou `.zshrc`
- Essayer `python3` au lieu de `python`

### pip n'est pas reconnu

**Symptôme** : `pip: command not found`

**Solution** :

```bash
# Windows
python -m pip --version

# macOS/Linux
python3 -m pip --version
```

Si pip n'est pas installé :

```bash
python -m ensurepip --upgrade
```

### Erreur lors de l'installation des dépendances

**Symptôme** : Échec de l'installation de certains packages

**Solution** :

```bash
# Mettre à jour pip
pip install --upgrade pip setuptools wheel

# Réessayer l'installation
pip install -e .
```

### pdflatex n'est pas trouvé

**Symptôme** : `pdflatex: command not found`

**Solution** :

- Vérifier que LaTeX est installé
- Vérifier que LaTeX est dans le PATH
- Redémarrer le terminal après l'installation de LaTeX

### Packages LaTeX manquants lors de la compilation

**Symptôme** : `! LaTeX Error: File 'package.sty' not found.`

**Solution** :

#### MiKTeX (Windows)

- Ouvrir MiKTeX Console
- Onglet "Packages"
- Rechercher et installer le package manquant
- Ou activer l'installation automatique : Settings → General → "Install missing packages on-the-fly" → Yes

#### TeX Live (macOS/Linux)

```bash
# Chercher le package
tlmgr search --global package-name

# Installer le package
sudo tlmgr install package-name
```

### Permission denied sur Windows

**Symptôme** : Erreurs de permissions lors de l'activation de l'environnement virtuel

**Solution** :

```powershell
# Autoriser l'exécution de scripts PowerShell (exécuter en tant qu'administrateur)
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

### Problèmes de chemins avec des espaces

**Symptôme** : Erreurs lors de la compilation de fichiers avec des chemins contenant des espaces

**Solution** :

- Utiliser des guillemets autour des chemins : `pyUPSTIlatex compile "C:\Mon Dossier\document.tex"`
- Ou éviter les espaces dans les noms de dossiers/fichiers

### Encodage des caractères

**Symptôme** : Caractères accentués mal affichés

**Solution** :

- S'assurer que les fichiers sont en UTF-8
- Sur Windows, utiliser PowerShell plutôt que cmd
- Ajouter `# -*- coding: utf-8 -*-` en début de fichier Python si nécessaire

### L'environnement virtuel ne s'active pas

**Symptôme** : Le prompt ne change pas, `(venv)` n'apparaît pas

**Solution** :

Windows PowerShell :

```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
.\venv\Scripts\Activate.ps1
```

Windows cmd :

```cmd
venv\Scripts\activate.bat
```

macOS/Linux :

```bash
source venv/bin/activate
```

---

## Support et ressources

### Documentation

- [Wiki GitHub](https://github.com/ebigeard/pyUPSTIlatex/wiki)
- [README.md](https://github.com/ebigeard/pyUPSTIlatex)
- [CHANGELOG.md](https://github.com/ebigeard/pyUPSTIlatex/blob/main/CHANGELOG.md)

### Aide et assistance

- **Questions** : [GitHub Discussions](https://github.com/ebigeard/pyUPSTIlatex/discussions)
- **Bugs** : [GitHub Issues](https://github.com/ebigeard/pyUPSTIlatex/issues)
- **Contact** : [s2i@bigeard.me](mailto:s2i@bigeard.me)

### Contribuer

Les contributions sont les bienvenues ! Consultez [CONTRIBUTING.md](https://github.com/ebigeard/pyUPSTIlatex/blob/main/CONTRIBUTING.md)

---

## Prochaines étapes

Une fois l'installation terminée :

1. Lire la documentation [Préparation de l'environnement](https://github.com/ebigeard/pyUPSTIlatex/wiki/Préparation-de-l'environnement)
2. Consulter les [Commandes CLI](https://github.com/ebigeard/pyUPSTIlatex/wiki/Commandes-CLI)
3. Explorer les [Tâches usuelles](https://github.com/ebigeard/pyUPSTIlatex/wiki/Tâches-usuelles)
4. Découvrir les exemples dans le dossier `exemples/`

---

**Dernière mise à jour** : Février 2026  
**Version du guide** : 2.0.0
