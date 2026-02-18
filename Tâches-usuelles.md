# Tâches usuelles

Ce guide présente les tâches les plus fréquentes dans l'utilisation quotidienne de pyUPSTIlatex, avec des exemples pratiques et des méthodes alternatives.

## Table des matières

1. [Compiler un document unique](#compiler-un-document-unique)
2. [Compiler un dossier de documents](#compiler-un-dossier-de-documents)
3. [Créer un poly de TD/TP/Colles](#créer-un-poly-de-tdtpcolles)
4. [Vérifier les informations d'un document](#vérifier-les-informations-dun-document)
5. [Lister les documents d'un dossier](#lister-les-documents-dun-dossier)
6. [Mettre à jour la configuration](#mettre-à-jour-la-configuration)
7. [Astuces et raccourcis](#astuces-et-raccourcis)

---

## Compiler un document unique

La compilation d'un document LaTeX génère automatiquement les différentes versions configurées (prof, élève, à compléter, etc.) et peut uploader les fichiers selon votre configuration.

### Méthode 1 : En ligne de commande

#### Compilation normale

```bash
pyUPSTIlatex compile chemin/vers/document.tex
```

**Exemple :**

```bash
pyUPSTIlatex compile TD/TD01-cinematique.tex
```

#### Compilation rapide (quick)

Pour une compilation rapide (une seule passe LaTeX) :

```bash
pyUPSTIlatex compile --mode quick TD/TD01-cinematique.tex
```

#### Compilation complète (deep)

Pour une compilation complète avec régénération totale :

```bash
pyUPSTIlatex compile --mode deep TD/TD01-cinematique.tex
```

#### Mode simulation (dry-run)

Pour tester sans exécuter réellement la compilation :

```bash
pyUPSTIlatex compile --dry-run TD/TD01-cinematique.tex
```

### Méthode 2 : Via le menu contextuel Windows (SendTo)

> **Prérequis** : Avoir configuré l'intégration Windows (voir [Configuration avancée](https://github.com/ebigeard/pyUPSTIlatex/wiki/Configuration-avancée#intégration-windows))

#### Étapes

1. **Clic droit** sur le fichier `.tex` dans l'explorateur Windows
2. **Envoyer vers** → **pyUPSTIlatex - Compiler**
3. Une fenêtre de commande s'ouvre et affiche la progression
4. Appuyer sur une touche quand la compilation est terminée

> **Note** : Le raccourci dans "Envoyer vers" utilise le mode `deep` par défaut.

### Ce qui se passe lors de la compilation

1. **Détection de la version** du document (pyUPSTIlatex v2.0, UPSTI_Document, etc.)
2. **Extraction des métadonnées** (titre, auteur, classe, chapitre, etc.)
3. **Compilation LaTeX** pour chaque version configurée :
   - Version prof : `document-prof.pdf`
   - Version élève : `document-eleve.pdf`
   - Version à compléter : `document-a-completer.pdf` (si configuré)
4. **Upload FTP** si activé dans la configuration
5. **Webhook** optionnel pour synchroniser avec un site web

### Exemple de sortie console

```
═══════════════════════════════════════════════════════════
COMPILATION de TD01-cinematique.tex
═══════════════════════════════════════════════════════════

✓ Détection de la version : v2.0 - UPSTI_Document
✓ Métadonnées extraites

Compilation version prof...
  ✓ Compilation LaTeX réussie
  ✓ PDF généré : TD01-cinematique-prof.pdf

Compilation version élève...
  ✓ Compilation LaTeX réussie
  ✓ PDF généré : TD01-cinematique-eleve.pdf

Upload FTP...
  ✓ TD01-cinematique-prof.pdf → /documents/TD/
  ✓ TD01-cinematique-eleve.pdf → /documents/TD/

───────────────────────────────────────────────────────────
✓ Compilation réussie
───────────────────────────────────────────────────────────
```

---

## Compiler un dossier de documents

La compilation par lot permet de traiter automatiquement tous les documents compatibles d'un dossier en une seule opération.

### Méthode 1 : En ligne de commande

#### Compilation normale

```bash
pyUPSTIlatex compile chemin/vers/dossier/
```

**Exemple :**

```bash
pyUPSTIlatex compile TD/semestre1/
```

#### Avec options

```bash
# Compilation rapide de tous les documents
pyUPSTIlatex compile --mode quick cours/mecanique/

# Compilation complète avec log
pyUPSTIlatex -L compilation.log compile --mode deep TD/
```

### Méthode 2 : Via le menu contextuel Windows (SendTo)

#### Étapes

1. **Clic droit** sur le **dossier** dans l'explorateur Windows
2. **Envoyer vers** → **pyUPSTIlatex - Compiler**
3. La liste des documents trouvés s'affiche
4. **Confirmer** en tapant `O` (Oui)
5. La compilation de tous les documents se lance

### Processus de compilation par lot

1. **Scan du dossier** : recherche automatique des fichiers `.tex` compatibles et compilables
2. **Affichage de la liste** des documents trouvés avec leur version
3. **Demande de confirmation** : tapez `O` ou `o` pour continuer, autre chose pour annuler
4. **Compilation séquentielle** de chaque document
5. **Rapport final** avec le nombre de succès/warnings/erreurs

### Exemple de sortie console

```
═══════════════════════════════════════════════════════════
COMPILATION de TD/semestre1/
═══════════════════════════════════════════════════════════

Recherche de tous les fichiers tex UPSTI_document à compiler
───────────────────────────────────────────────────────────

TD01-cinematique.tex       │ v2.0 - UPSTI_Document
TD02-dynamique.tex         │ v2.0 - UPSTI_Document
TD03-energetique.tex       │ v2.0 - UPSTI_Document
TD04-liaisons.tex          │ v2.0 - upsti-latex
TD05-frottements.tex       │ v2.0 - upsti-latex

───────────────────────────────────────────────────────────
Souhaitez-vous réellement compiler ces 5 documents
(la procédure peut être très longue) ? (O/N)
───────────────────────────────────────────────────────────
 > O

Démarrage de la compilation...
───────────────────────────────────────────────────────────
1/5 - TD01-cinematique.tex
  ✓ OK !
2/5 - TD02-dynamique.tex
  ✓ OK !
3/5 - TD03-energetique.tex
  ⚠ Compilation partielle (1 warning)
4/5 - TD04-liaisons.tex
  ✓ OK !
5/5 - TD05-frottements.tex
  ✓ OK !

───────────────────────────────────────────────────────────
Compilation terminée :
  - 1 fichier partiellement compilé :
      - TD03-energetique.tex
───────────────────────────────────────────────────────────
```

### Conseils pour la compilation par lot

- **Durée** : La compilation par lot peut être très longue (plusieurs minutes selon le nombre de fichiers)
- **Logs** : Utilisez toujours l'option `--log-file` pour garder une trace
- **Test préalable** : Listez d'abord les fichiers avec `pyUPSTIlatex liste-fichiers dossier/`
- **Simulation** : Testez avec `--dry-run` avant la vraie compilation

---

## Créer un poly de TD/TP/Colles

La création d'un poly (recueil de plusieurs TD/TP/Colles en un seul document) se fait **en deux étapes** : génération du fichier de configuration YAML, puis compilation du poly.

### Vue d'ensemble du processus

```
Dossier TD/
  ├── TD01.tex
  ├── TD02.tex
  └── TD03.tex
         │
         │ Étape 1: pyUPSTIlatex poly TD/
         ▼
Dossier TD/
  ├── TD01.tex
  ├── TD02.tex
  ├── TD03.tex
  └── _poly/
      └── poly.yaml  ← Fichier de configuration généré
         │
         │ Étape 2: Éditer poly.yaml (optionnel)
         │
         │ Étape 3: pyUPSTIlatex poly TD/_poly/poly.yaml
         ▼
Dossier TD/
  ├── TD01.tex
  ├── TD02.tex
  ├── TD03.tex
  └── _poly/
      ├── poly.yaml
      ├── poly-TD-S1-prof.pdf  ← PDF générés
      └── poly-TD-S1-eleve.pdf
```

---

### Étape 1 : Générer le fichier YAML

Cette étape scan le dossier et crée un fichier `poly.yaml` avec la liste des documents trouvés.

#### Méthode 1a : En ligne de commande

```bash
pyUPSTIlatex poly chemin/vers/dossier/
```

**Exemples :**

```bash
# Créer un poly de TD (type par défaut)
pyUPSTIlatex poly TD/mecanique/

# Créer un poly de colles
pyUPSTIlatex poly --type colle colles/semestre1/

# Créer un poly de TP
pyUPSTIlatex poly --type tp TP/automatisme/
```

#### Méthode 1b : Via le menu contextuel Windows

1. **Clic droit** sur le **dossier** contenant les TD/TP/Colles
2. **Envoyer vers** → **pyUPSTIlatex - Créer poly**
3. Le fichier `poly.yaml` est créé dans le sous-dossier `_poly/`

#### Sortie console (Étape 1)

```
═══════════════════════════════════════════════════════════
CRÉATION DU FICHIER YAML à partir de TD/mecanique/
═══════════════════════════════════════════════════════════

✓ 5 documents trouvés
✓ Fichier YAML créé : TD/mecanique/_poly/poly.yaml

Prochaine étape :
  1. Éditer le fichier poly.yaml si nécessaire
  2. Compiler le poly avec :
     pyUPSTIlatex poly TD/mecanique/_poly/poly.yaml

───────────────────────────────────────────────────────────
```

---

### Étape 2 : Vérifier et modifier le fichier poly.yaml

Le fichier `poly.yaml` généré contient la configuration du poly. **Il est recommandé de le vérifier et de le modifier** avant de compiler.

#### Ouvrir le fichier

```bash
# Windows
notepad TD/mecanique/_poly/poly.yaml

# macOS
open TD/mecanique/_poly/poly.yaml

# Linux
nano TD/mecanique/_poly/poly.yaml

# Ou avec votre éditeur préféré (VS Code, Sublime, etc.)
code TD/mecanique/_poly/poly.yaml
```

#### Structure du fichier poly.yaml

```yaml
# ============================================================================
# Configuration du poly
# ============================================================================
version_latex: UPSTI_Document

metadonnees:
  type_document: td
  titre: Dynamique
  thematique: pfd
  variante: jean-zay
  classe: PT
  version: '1.0'
  competences:
    PTSI-PT:
      '2021':
      - B2-10
      - B2-12
      - C1-05
      - C2-08
      - C2-09
      - F2-03

parametres_compilation:
  versions_accessibles:
  - dys

logo: ../../../../Cours/LaTeX/src/images/Pdg-dynamique.png

fichiers:
- section: TD d'application directe du cours
  liste:
  - D:/tmp/DynTest/TD/Matrices d'inertie/LaTeX/PFD-PT-TD-calcul_de_matrices_d_inertie.tex
- section: TD
  liste:
  - D:/tmp/DynTest/TD/Appontage/LaTeX/PFD-PT-TD-appontage_sur_le_charles_de_gaulle.tex
  - D:/tmp/DynTest/TD/Arbre de navire/LaTeX/PFD-PT-TD-arbre_de_navire_phenomenes_gyroscopiques.tex
  - D:/tmp/DynTest/TD/Bras de robot à muscles artificiels/LaTeX/PFD-PT-TD-bras_de_robot_a_muscles_artificiels.tex
  - D:/tmp/DynTest/TD/Équilibreuse/LaTeX/PFD-PT-TD-equilibreuse.tex
```

#### Modifications courantes

##### Exclure un document du poly

Mettre `inclure: false` :

```yaml
- path: "../TD03-energetique.tex"
  inclure: false # Ce document sera ignoré
  titre: "TD03 - Énergétique"
```

##### Modifier le titre du poly

```yaml
titre: "Poly TD - Mécanique du solide"
sous_titre: "Semestre 1 - PTSI 2025-2026"
```

##### Réorganiser l'ordre des documents

Déplacer les blocs dans l'ordre souhaité (l'ordre dans le fichier YAML détermine l'ordre dans le poly).

##### Modifier les titres des documents

```yaml
- path: "../TD01-cinematique.tex"
  inclure: true
  titre: "TD01 - Cinématique (version simplifiée)" # Titre modifié
```

#### Exemple de fichier poly.yaml complet modifié

```yaml
type: td
titre: "Poly TD - Mécanique - Semestre 1"
sous_titre: "PTSI - Lycée Ampère - 2025-2026"

documents:
  # Cinématique
  - path: "../TD01-cinematique-point.tex"
    inclure: true
    titre: "TD01 - Cinématique du point"

  - path: "../TD02-cinematique-solide.tex"
    inclure: true
    titre: "TD02 - Cinématique du solide"

  # Dynamique
  - path: "../TD03-PFD-translation.tex"
    inclure: true
    titre: "TD03 - PFD en translation"

  - path: "../TD04-PFD-rotation.tex"
    inclure: true
    titre: "TD04 - PFD en rotation"

  # TD avancé (exclu pour ce semestre)
  - path: "../TD05-systemes-complexes.tex"
    inclure: false
    titre: "TD05 - Systèmes complexes"
```

---

### Étape 3 : Compiler le poly

Une fois le fichier `poly.yaml` vérifié/modifié, on peut compiler le poly.

#### Méthode 3a : En ligne de commande

```bash
pyUPSTIlatex poly chemin/vers/_poly/poly.yaml
```

**Exemple :**

```bash
pyUPSTIlatex poly TD/mecanique/_poly/poly.yaml
```

#### Méthode 3b : Via le menu contextuel Windows

1. **Clic droit** sur le fichier `poly.yaml`
2. **Envoyer vers** → **pyUPSTIlatex - Créer poly**
3. Les PDFs du poly sont générés

#### Sortie console (Étape 3)

```
═══════════════════════════════════════════════════════════
CRÉATION DU POLY à partir du fichier YAML
═══════════════════════════════════════════════════════════

✓ Lecture du fichier poly.yaml
✓ Configuration : Poly TD - Mécanique - Semestre 1
✓ 4 documents inclus (1 exclu)

Génération du poly...
───────────────────────────────────────────────────────────

Traitement de TD01-cinematique-point.tex...
  ✓ Contenu extrait et intégré

Traitement de TD02-cinematique-solide.tex...
  ✓ Contenu extrait et intégré

Traitement de TD03-PFD-translation.tex...
  ✓ Contenu extrait et intégré

Traitement de TD04-PFD-rotation.tex...
  ✓ Contenu extrait et intégré

Compilation LaTeX...
  ✓ poly-TD-Mecanique-S1-prof.pdf
  ✓ poly-TD-Mecanique-S1-eleve.pdf

Upload FTP...
  ✓ Fichiers uploadés

───────────────────────────────────────────────────────────
✓ Les polys PDF ont été créés avec succès
───────────────────────────────────────────────────────────
```

### Résultat final

Après la compilation, votre dossier ressemble à :

```
TD/mecanique/
├── TD01-cinematique-point.tex
├── TD02-cinematique-solide.tex
├── TD03-PFD-translation.tex
├── TD04-PFD-rotation.tex
├── TD05-systemes-complexes.tex
└── _poly/
    ├── poly.yaml
    ├── poly-TD-Mecanique-S1-prof.pdf      ← Poly version prof
    ├── poly-TD-Mecanique-S1-eleve.pdf     ← Poly version élève
    └── poly-TD-Mecanique-S1.tex           ← Source LaTeX générée
```

### Workflow complet pour créer un poly

```bash
# 1. Générer le fichier YAML
pyUPSTIlatex poly TD/mecanique/

# 2. Éditer le fichier YAML (optionnel)
code TD/mecanique/_poly/poly.yaml

# 3. Compiler le poly
pyUPSTIlatex poly TD/mecanique/_poly/poly.yaml
```

### Conseils

- **Vérifiez toujours** le fichier `poly.yaml` avant de compiler
- **Testez avec peu de documents** d'abord avant de faire un gros poly
- **Commentez** les documents à exclure avec `inclure: false` plutôt que de les supprimer
- **Sauvegardez** le fichier `poly.yaml` : il peut être réutilisé/modifié ultérieurement
- **Nommez explicitement** vos polys dans les champs `titre` et `sous_titre`

---

## Vérifier les informations d'un document

Pour afficher toutes les métadonnées d'un document (version, titre, auteur, classe, etc.).

### En ligne de commande

```bash
pyUPSTIlatex infos chemin/vers/document.tex
```

**Exemple :**

```bash
pyUPSTIlatex infos TD/TD01-cinematique.tex
```

### Via le menu contextuel Windows

1. **Clic droit** sur le fichier `.tex`
2. **Envoyer vers** → **pyUPSTIlatex - Infos**
3. Les métadonnées s'affichent dans la console

### Sortie

```
═══════════════════════════════════════════════════════════
INFOS : TD01-cinematique.tex
═══════════════════════════════════════════════════════════

Version
  pyUPSTIlatex : v2.0
  latex : UPSTI_Document

───────────────────────────────────────────────────────────

       titre => TD01 - Cinématique du point
      auteur => Emmanuel Bigeard
      classe => PT
     matiere => S2I
    chapitre => Mécanique
      numero => 01
     version => 1.2
        date => 2026-02-18
       duree => 2h
  thematique => mecanique

───────────────────────────────────────────────────────────
```

### Quand utiliser cette commande ?

- Vérifier que les métadonnées sont correctement détectées
- Diagnostiquer des problèmes de compilation
- Vérifier la version du document (pyUPSTIlatex / LaTeX)
- Visualiser les valeurs par défaut utilisées

---

## Lister les documents d'un dossier

Pour afficher la liste de tous les documents compatibles dans un dossier.

### En ligne de commande

```bash
pyUPSTIlatex liste-fichiers chemin/vers/dossier/
```

**Exemples :**

```bash
# Lister tous les documents compatibles
pyUPSTIlatex liste-fichiers TD/

# Lister seulement les documents compilables
pyUPSTIlatex liste-fichiers --compilability compilable TD/

# Lister avec chemins complets
pyUPSTIlatex liste-fichiers --show-full-path cours/
```

### Sortie

```
═══════════════════════════════════════════════════════════
LISTE des fichiers UPSTI_document contenus dans : TD/
═══════════════════════════════════════════════════════════

TD01-cinematique.tex          │ v2.0 - UPSTI_Document
TD02-dynamique.tex            │ v2.0 - UPSTI_Document
TD03-energetique.tex          │ v2.0 - upsti-latex

3 fichier(s) trouvé(s)
───────────────────────────────────────────────────────────
```

### Quand utiliser cette commande ?

- Avant une compilation par lot pour voir ce qui sera compilé
- Vérifier la compatibilité des documents d'un dossier
- Identifier les documents problématiques (incompatibles ou non compilables)
- Obtenir une vue d'ensemble d'un dossier

---

## Mettre à jour la configuration

Pour télécharger la dernière version du fichier `pyUPSTIlatex.json` contenant les métadonnées de configuration.

### En ligne de commande

```bash
pyUPSTIlatex update-config
```

### Sortie

```
═══════════════════════════════════════════════════════════
MISE À JOUR du fichier de configuration : pyUPSTIlatex.json
═══════════════════════════════════════════════════════════

Vérification de la version du fichier pyUPSTIlatex.json...
  ✓ Version actuelle : 2.0.3 (2026-01-10)

Récupération depuis https://s2i.bigeard.me
  ✓ Version distante : 2.0.5 (2026-02-15)

Écriture du fichier pyUPSTIlatex.json...
  ✓ Fichier mis à jour avec succès

───────────────────────────────────────────────────────────
```

### Quand mettre à jour ?

- **Après installation** de pyUPSTIlatex
- **Après une mise à jour** de pyUPSTIlatex
- Quand de **nouvelles thématiques** sont disponibles
- En cas de **problèmes de métadonnées** mal détectées
- **Régulièrement** (une fois par mois par exemple)

---

## Astuces et raccourcis

### 1. Configuration du dossier SendTo (Windows)

Pour utiliser les raccourcis "Envoyer vers", copiez les fichiers `.cmd` dans votre dossier SendTo :

#### Localisation du dossier SendTo

```
C:\Users\VotreNom\AppData\Roaming\Microsoft\Windows\SendTo\
```

#### Accès rapide

1. Appuyez sur `Windows + R`
2. Tapez `shell:sendto`
3. Appuyez sur `Entrée`

#### Fichiers à copier

Depuis le dossier `integration/commandes_windows/` :

- `pyUPSTIlatex_compilation.cmd`
- `pyUPSTIlatex_infos_fichier.cmd`
- `pyUPSTIlatex_poly.cmd`

### 2. Raccourcis clavier dans l'explorateur

Une fois les fichiers `.cmd` dans SendTo :

1. Sélectionner un fichier ou dossier
2. Appuyer sur `Maj + F10` (ou clic droit)
3. `E` pour "Envoyer vers"
4. Choisir le raccourci pyUPSTIlatex

### 3. Compilation rapide depuis VS Code

Si vous utilisez VS Code, créez une tâche personnalisée :

**`.vscode/tasks.json` :**

```json
{
  "version": "2.0.0",
  "tasks": [
    {
      "label": "pyUPSTIlatex - Compiler",
      "type": "shell",
      "command": "pyUPSTIlatex",
      "args": ["compile", "${file}"],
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

Puis appuyez sur `Ctrl + Shift + B` pour compiler le fichier actif.

### 4. Aliases shell pour aller plus vite

#### Bash/Zsh (Linux/macOS)

Ajouter dans `~/.bashrc` ou `~/.zshrc` :

```bash
alias puc='pyUPSTIlatex compile'
alias pui='pyUPSTIlatex infos'
alias pul='pyUPSTIlatex liste-fichiers'
alias pup='pyUPSTIlatex poly'
```

Utilisation :

```bash
puc document.tex          # Compiler
pui document.tex          # Infos
pul dossier/              # Lister
pup dossier/              # Créer poly
```

#### PowerShell (Windows)

Ajouter dans votre profil PowerShell (`$PROFILE`) :

```powershell
function puc { pyUPSTIlatex compile $args }
function pui { pyUPSTIlatex infos $args }
function pul { pyUPSTIlatex liste-fichiers $args }
function pup { pyUPSTIlatex poly $args }
```

### 5. Scripts batch pour tâches répétitives

#### Script de compilation hebdomadaire

**`compile-hebdo.bat` :**

```bat
@echo off
echo ========================================
echo Compilation hebdomadaire
echo ========================================

REM Mettre à jour la config
echo Mise à jour de la configuration...
pyUPSTIlatex update-config

REM Compiler le dossier cours
echo.
echo Compilation du dossier Cours...
pyUPSTIlatex -L logs\compile-cours-%date:~-4,4%%date:~-7,2%%date:~-10,2%.log compile C:\Documents\Cours\

REM Compiler le dossier TD
echo.
echo Compilation du dossier TD...
pyUPSTIlatex -L logs\compile-td-%date:~-4,4%%date:~-7,2%%date:~-10,2%.log compile C:\Documents\TD\

echo.
echo ========================================
echo Compilation terminée!
echo ========================================
pause
```

#### Script de création poly mensuel

**`creer-poly-mensuel.bat` :**

```bat
@echo off
set MOIS=%date:~-7,2%
set ANNEE=%date:~-4,4%

echo Création du poly TD du mois %MOIS%/%ANNEE%

REM Générer le YAML
pyUPSTIlatex poly C:\Documents\TD\Mois-%MOIS%\

echo.
echo YAML créé. Vérifiez et modifiez si nécessaire:
echo C:\Documents\TD\Mois-%MOIS%\_poly\poly.yaml
echo.
pause

REM Compiler le poly
pyUPSTIlatex poly C:\Documents\TD\Mois-%MOIS%\_poly\poly.yaml

echo Poly créé !
pause
```

### 6. Utiliser les logs efficacement

Toujours utiliser les logs pour les opérations importantes :

```bash
# Avec horodatage
pyUPSTIlatex -L "logs/compile-$(date +%Y%m%d-%H%M%S).log" compile dossier/

# Log unique par jour
pyUPSTIlatex -L "logs/compile-$(date +%Y%m%d).log" compile dossier/
```

### 7. Compilation conditionnelle

Pour compiler uniquement certains types de documents :

```bash
# Seulement les documents compilables
pyUPSTIlatex liste-fichiers --compilability compilable dossier/ > liste.txt

# Lire la liste et compiler un par un
# (à automatiser avec un script si besoin)
```

### 8. Vérifier avant de compiler

Workflow recommandé pour éviter les surprises :

```bash
# 1. Lister ce qui sera compilé
pyUPSTIlatex liste-fichiers dossier/

# 2. Vérifier un document suspect
pyUPSTIlatex infos dossier/document-suspect.tex

# 3. Tester en simulation
pyUPSTIlatex compile --dry-run dossier/

# 4. Compiler réellement
pyUPSTIlatex compile dossier/
```

---

## Résumé des commandes essentielles

| Tâche                | Commande                                    |
| -------------------- | ------------------------------------------- |
| Compiler un document | `pyUPSTIlatex compile document.tex`         |
| Compiler un dossier  | `pyUPSTIlatex compile dossier/`             |
| Créer poly (étape 1) | `pyUPSTIlatex poly dossier/`                |
| Créer poly (étape 2) | `pyUPSTIlatex poly dossier/_poly/poly.yaml` |
| Afficher les infos   | `pyUPSTIlatex infos document.tex`           |
| Lister les documents | `pyUPSTIlatex liste-fichiers dossier/`      |
| Mettre à jour config | `pyUPSTIlatex update-config`                |
| Aide                 | `pyUPSTIlatex --help`                       |

---

## Ressources

- [Guide d'installation détaillé](https://github.com/ebigeard/pyUPSTIlatex/wiki/Guide-d'installation-détaillé)
- [Guide des commandes CLI](https://github.com/ebigeard/pyUPSTIlatex/wiki/Commandes-CLI)
- [Configuration et personnalisation](https://github.com/ebigeard/pyUPSTIlatex/wiki/Configuration-et-personnalisation)
- [GitHub Issues](https://github.com/ebigeard/pyUPSTIlatex/issues)
- [GitHub Discussions](https://github.com/ebigeard/pyUPSTIlatex/discussions)

---

**Dernière mise à jour** : Février 2026  
**Version du guide** : 2.0.0
