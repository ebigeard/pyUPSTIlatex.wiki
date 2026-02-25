# Guide des commandes CLI

Ce guide détaille toutes les commandes disponibles dans **pyUPSTIlatex** avec leurs options et exemples d'utilisation.

## Table des matières

1. [Utilisation générale](#utilisation-générale)
2. [Options globales](#options-globales)
3. [Commande `version`](#commande-version)
4. [Commande `infos`](#commande-infos)
5. [Commande `liste-fichiers`](#commande-liste-fichiers)
6. [Commande `compile`](#commande-compile)
7. [Commande `poly`](#commande-poly)
8. [Commande `update-config`](#commande-update-config)
9. [Commande `prepare`](#commande-prepare)
10. [Exemples de workflows](#exemples-de-workflows)

---

## Utilisation générale

La syntaxe générale des commandes pyUPSTIlatex est :

```bash
pyupstilatex [OPTIONS_GLOBALES] COMMANDE [OPTIONS_COMMANDE] [ARGUMENTS]
```

Pour obtenir de l'aide :

```bash
# Aide générale
pyupstilatex --help

# Aide sur une commande spécifique
pyupstilatex COMMANDE --help
```

---

## Options globales

Ces options s'appliquent à toutes les commandes et doivent être placées **avant** le nom de la commande.

### `--log-file` / `-L`

Enregistre les messages dans un fichier de log.

**Syntaxe :**

```bash
pyupstilatex --log-file CHEMIN_FICHIER_LOG COMMANDE [...]
pyupstilatex -L CHEMIN_FICHIER_LOG COMMANDE [...]
```

**Exemple :**

```bash
pyupstilatex --log-file ~/logs/compilation.log compile document.tex
pyupstilatex -L C:\Logs\ma_compilation.txt compile mon_dossier/
```

### `--no-verbose`

Désactive les messages d'information (mode silencieux, seules les erreurs sont affichées).

**Syntaxe :**

```bash
pyupstilatex --no-verbose COMMANDE [...]
```

**Exemple :**

```bash
pyupstilatex --no-verbose compile dossier_cours/
```

---

## Commande `version`

Affiche la version du document (pyUPSTIlatex et LaTeX).

### Syntaxe

```bash
pyupstilatex version FICHIER
```

### Arguments

| Argument  | Type   | Description                              |
| --------- | ------ | ---------------------------------------- |
| `FICHIER` | Chemin | Chemin vers le fichier `.tex` à analyser |

### Exemples

```bash
# Afficher la version d'un document
pyupstilatex version cours/CI01-cinematique.tex

# Avec log
pyupstilatex -L versions.log version TD/TD01.tex
```

### Sortie

La commande affiche :

- Version pyUPSTIlatex détectée (ex: `v2.0`)
- Version LaTeX détectée (ex: `UPSTI_Document`, `upsti-latex`)

**Exemple de sortie :**

```
════════════════════════════════════════════════════════════════════════════════════════
VERSION : CI01-cinematique.tex
════════════════════════════════════════════════════════════════════════════════════════
  OK : Version correctement détectée
    ├─ pyUPSTIlatex : v1
    └─ latex : UPSTI_Document
════════════════════════════════════════════════════════════════════════════════════════
```

---

## Commande `infos`

Affiche les informations complètes du document : version, métadonnées, et détection d'erreurs.

### Syntaxe

```bash
pyupstilatex infos FICHIER
```

### Arguments

| Argument  | Type   | Description                              |
| --------- | ------ | ---------------------------------------- |
| `FICHIER` | Chemin | Chemin vers le fichier `.tex` à analyser |

### Exemples

```bash
# Afficher toutes les infos d'un document
pyupstilatex infos cours/CI02-dynamique.tex

# Mode silencieux
pyupstilatex --no-verbose infos document.tex
```

### Sortie

La commande affiche :

1. **Version** du document (pyUPSTIlatex + LaTeX)
2. **Métadonnées** extraites du fichier :
   - Titre, auteur, classe, matière
   - Chapitre, numéro, version
   - Date, durée, etc.
3. **Légende des symboles** :
   - `=>` (vert) : valeur définie dans le fichier
   - `=>` (vert clair) : valeur déduite automatiquement
   - `=>` (gris) : valeur par défaut utilisée
   - `=>` (orange) : warning (valeur corrigée)
   - `=>` (rouge) : erreur (valeur ignorée)
   - `=>` (bleu clair) : information

**Exemple de sortie :**

```
════════════════════════════════════════════════════════════════════════════════════════
INFOS : TD01-cinematique.tex
════════════════════════════════════════════════════════════════════════════════════════
  Version
    ├─ pyUPSTIlatex : v1
    └─ latex : UPSTI_Document
────────────────────────────────────────────────────────────────────────────────────────
                   id => EB1506861789
              Version => 1.4
              Matière => S2I
             Variante => Lycée Jean Zay
     Type de document => Travaux Dirigés
               Classe => PT
          Thématiques => Cinématique
    Titre du document => Cinématique
  Titre de l'activité => Appontage sur le Charles de Gaulle
               Auteur => Emmanuel BIGEARD
              Filière => PTSI-PT
            Programme => 2021
          Compétences => {'PTSI-PT': {'2021': ['C1-05', 'C2-08', 'C2-09']}}
────────────────────────────────────────────────────────────────────────────────────────
  INFO : Métadonnées overridées depuis le fichier de paramètres (Métadonnée(s) changée(s) : thematiques)
════════════════════════════════════════════════════════════════════════════════════════
  => valeur définie dans le fichier tex, => valeur déduite, => valeur par défaut
  => WARNING, => ERROR, => INFO
════════════════════════════════════════════════════════════════════════════════════════
```

---

## Commande `liste-fichiers`

Liste tous les fichiers LaTeX compatibles UPSTI_Document/upsti-latex dans un ou plusieurs dossiers.

### Syntaxe

```bash
pyupstilatex liste-fichiers [OPTIONS] [DOSSIERS...]
```

### Arguments

| Argument   | Type      | Description                                    |
| ---------- | --------- | ---------------------------------------------- |
| `DOSSIERS` | Chemin(s) | Un ou plusieurs dossiers à scanner (optionnel) |

> **Note** : Si aucun dossier n'est spécifié, utilise la configuration `[traitement_par_lot].dossiers_a_traiter` du fichier `config.toml`.

### Options

#### `--exclude`

Motifs d'exclusion au format glob (peut être répété).

**Syntaxe :**

```bash
pyupstilatex liste-fichiers --exclude "MOTIF1" --exclude "MOTIF2" DOSSIER
```

**Exemple :**

```bash
pyupstilatex liste-fichiers --exclude "*_old*" --exclude "*backup*" cours/
```

> Si absent, utilise `OS_TRAITEMENT_PAR_LOT_FICHIERS_A_EXCLURE` du fichier `.env`.

#### `--show-full-path`

Affiche le chemin complet au lieu du chemin tronqué (par défaut limité à 88 caractères).

**Exemple :**

```bash
pyupstilatex liste-fichiers --show-full-path cours/
```

#### `--filter-mode`

Mode de filtrage des fichiers selon leur compatibilité.

**Valeurs possibles :**

- `compatible` (défaut) : uniquement les fichiers compatibles pyUPSTIlatex
- `incompatible` : uniquement les fichiers non compatibles
- `all` : tous les fichiers `.tex`

**Exemple :**

```bash
# Lister seulement les fichiers incompatibles
pyupstilatex liste-fichiers --filter-mode incompatible cours/

# Lister tous les fichiers .tex
pyupstilatex liste-fichiers --filter-mode all cours/
```

#### `--compilability`

Mode de filtrage selon la possibilité de compilation.

**Valeurs possibles :**

- `all` (défaut) : tous les fichiers
- `compilable` : uniquement les fichiers compilables
- `non-compilable` : uniquement les fichiers non compilables

**Exemple :**

```bash
# Lister seulement les fichiers compilables
pyupstilatex liste-fichiers --compilability compilable cours/
```

### Exemples

```bash
# Lister les fichiers d'un dossier
pyupstilatex liste-fichiers cours/

# Lister les fichiers de plusieurs dossiers
pyupstilatex liste-fichiers cours/ TD/ TP/

# Utiliser la configuration (aucun argument)
pyupstilatex liste-fichiers

# Combinaison d'options
pyupstilatex liste-fichiers \
  --filter-mode compatible \
  --compilability compilable \
  --exclude "*_backup*" \
  --show-full-path \
  cours/
```

### Sortie

La commande affiche :

- Nombre total de fichiers trouvés
- Liste des fichiers avec leur version
- Chemins des fichiers (tronqués ou complets selon l'option)

**Exemple de sortie :**

```
════════════════════════════════════════════════════════════════════════════════════════
LISTE des fichiers UPSTI_document contenus dans : C:\PT\Dynamique\TD
════════════════════════════════════════════════════════════════════════════════════════
  C:\PT\Dynamique\TD\Appontage\LaTeX\PFD-PT-TD-appontage_sur_le_charles_de_gaulle.tex    │ v1 - UPSTI_Document
  C:\...\TD\Arbre de navire\LaTeX\PFD-PT-TD-arbre_de_navire_phenomenes_gyroscopiques.tex │ v1 - UPSTI_Document
  C:\PT\Dynamique\TD\LaTeX\PFD-PT-TD-bras_de_robot_a_muscles_artificiels.tex             │ v1 - UPSTI_Document
  C:\PT\Dynamique\TD\Hélicoptère\LaTeX\PFD-PT-TD-helicoptere.tex                         │ v1 - UPSTI_Document
  C:\PT\Dynamique\TD\Indicateur de virage\LaTeX\PFD-PT-TD-indicateur_de_virage.tex       │ v1 - UPSTI_Document
  C:\PT\Dynamique\TD\Lecteur de DVD\LaTeX\PFD-PT-TD-lecteur_de_dvd.tex                   │ v1 - UPSTI_Document
────────────────────────────────────────────────────────────────────────────────────────
  Total de 6 document(s) trouvé(s).
════════════════════════════════════════════════════════════════════════════════════════
```

---

## Commande `compile`

Compile un fichier `.tex` ou tous les fichiers compatibles d'un dossier.

### Syntaxe

```bash
pyupstilatex compile [OPTIONS] FICHIER_OU_DOSSIER
```

### Arguments

| Argument             | Type   | Description                          |
| -------------------- | ------ | ------------------------------------ |
| `FICHIER_OU_DOSSIER` | Chemin | Fichier `.tex` ou dossier à compiler |

### Options

#### `--mode` / `-m`

Mode de compilation.

**Valeurs possibles :**

- `normal` (défaut) : compilation standard
- `quick` : compilation rapide (une seule passe)
- `deep` : compilation complète (régénération totale, plusieurs passes)

**Exemple :**

```bash
# Compilation rapide
pyupstilatex compile --mode quick document.tex
pyupstilatex compile -m quick document.tex

# Compilation complète
pyupstilatex compile --mode deep document.tex
```

#### `--dry-run`

Mode test : affiche les actions sans les exécuter (simulation).

**Exemple :**

```bash
# Simuler une compilation
pyupstilatex compile --dry-run document.tex

# Simuler une compilation complète d'un dossier
pyupstilatex compile --mode deep --dry-run cours/
```

#### `--verbose` / `-v`

Niveau de verbosité de la compilation.

**Valeurs possibles :**

- `normal` (défaut) : affiche les erreurs et warnings
- `all` : affiche tout, y compris les détails des erreurs (lignes d'erreur du `.log` LaTeX, messages HTTP du webhook, etc.)
- `silent` : n'affiche rien

> **Conseil** : Utilisez `--verbose all` pour diagnostiquer rapidement un problème de compilation ou de déploiement (affichage détaillé de chaque étape et des erreurs LaTeX).

**Exemple :**

```bash
# Compilation standard (défaut : erreurs et warnings uniquement)
pyupstilatex compile document.tex

# Compilation avec affichage complet (toutes les étapes + détails erreurs)
pyupstilatex compile --verbose all document.tex
pyupstilatex compile -v all document.tex

# Compilation silencieuse
pyupstilatex compile --verbose silent cours/
```

### Comportement

#### Compilation d'un fichier unique

```bash
pyupstilatex compile document.tex
```

- Compile immédiatement le fichier
- Affiche les détails de la compilation
- Génère les versions configurées (prof, élève, etc.)
- Upload FTP si configuré

#### Compilation d'un dossier

```bash
pyupstilatex compile cours/
```

1. Scan du dossier pour trouver les fichiers compatibles et compilables
2. Affichage de la liste des fichiers trouvés
3. **Demande de confirmation** avant de lancer la compilation
4. Compilation séquentielle de tous les fichiers
5. Rapport final avec succès/warnings/erreurs

> **Note** : La compilation par lot peut être très longue selon le nombre de fichiers.

### Exemples

```bash
# Compiler un seul document
pyupstilatex compile TD/TD01.tex

# Compiler tous les documents d'un dossier
pyupstilatex compile cours/

# Compilation rapide d'un dossier
pyupstilatex compile -m quick TD/

# Compilation complète avec simulation
pyupstilatex compile --mode deep --dry-run TP/

# Compilation silencieuse avec log
pyupstilatex --no-verbose -L compilation.log compile cours/
```

### Sortie

**Pour un fichier unique :**

```
════════════════════════════════════════════════════════════════════════════════════════
COMPILATION de C:\PT\Dynamique\TD\Arbre de navire\LaTeX\[Dyn][TD]Arbre_de_navire.tex
════════════════════════════════════════════════════════════════════════════════════════
────────────────────────────────────────────────────────────────────────────────────────
Préparation de la compilation
────────────────────────────────────────────────────────────────────────────────────────
  Vérification de l'intégrité du fichier
  Détection de la version du document
  Lecture des paramètres de compilation
  Lecture des métadonnées du fichier tex
    └─ i : Métadonnées overridées depuis le fichier de paramètres (Métadonnée(s) changée(s) : thematiques)
  Vérification de l'id unique du document
    └─ i : L'id unique n'était pas dans le bon format (EB:1506861790). Il a été corrigé: EB1506861790
  Vérification du nom de fichier
    └─ i : Le fichier a été renommé : PFD-PT-TD-arbre_de_navire_phenomenes_gyroscopiques.tex
  Génération du QR code du document
────────────────────────────────────────────────────────────────────────────────────────
Compilation du document LaTeX
────────────────────────────────────────────────────────────────────────────────────────
  Préparation de la compilation (environnement et fichiers à compiler)
  Compilation de la version élève (passe n°1)
  Compilation de la version élève (passe n°2)
  Compilation de la version élève [dys] (passe n°1)
  Compilation de la version élève [dys] (passe n°2)
  Compilation de la version prof (passe n°1)
  Compilation de la version prof (passe n°2)
────────────────────────────────────────────────────────────────────────────────────────
Post-traitements après compilation
────────────────────────────────────────────────────────────────────────────────────────
  Copie des fichiers compilés dans le dossier cible
  Création du fichier miniature (thumbnail)
  Création du fichier zip
  Création du fichier de synthèse JSON à uploader
  Upload des fichiers sur le FTP
  Déclenchement du webhook
  Nettoyage des fichiers temporaires
════════════════════════════════════════════════════════════════════════════════════════
  OK : Compilation réussie
════════════════════════════════════════════════════════════════════════════════════════
```

**Pour un dossier :**

```
════════════════════════════════════════════════════════════════════════════════════════
COMPILATION de C:\PT\Dynamique\TD
════════════════════════════════════════════════════════════════════════════════════════
────────────────────────────────────────────────────────────────────────────────────────
Recherche de tous les fichiers tex UPSTI_document à compiler
────────────────────────────────────────────────────────────────────────────────────────
  PFD-PT-TD-appontage_sur_le_charles_de_gaulle.tex        │ v1 - UPSTI_Document
  PFD-PT-TD-arbre_de_navire_phenomenes_gyroscopiques.tex  │ v1 - UPSTI_Document
  PFD-PT-TD-bras_de_robot_a_muscles_artificiels.tex       │ v1 - UPSTI_Document
  PFD-PT-TD-helicoptere.tex                               │ v1 - UPSTI_Document
  PFD-PT-TD-indicateur_de_virage.tex                      │ v1 - UPSTI_Document
  PFD-PT-TD-lecteur_de_dvd.tex                            │ v1 - UPSTI_Document
────────────────────────────────────────────────────────────────────────────────────────
Souhaitez-vous réellement compiler ces 6 documents (la procédure peut-être très longue) ? (O/N)
────────────────────────────────────────────────────────────────────────────────────────
 > o
────────────────────────────────────────────────────────────────────────────────────────
Démarrage de la compilation...
────────────────────────────────────────────────────────────────────────────────────────
  1/6 - PFD-PT-TD-appontage_sur_le_charles_de_gaulle.tex
    └─ i : Métadonnées overridées depuis le fichier de paramètres (Métadonnée(s) changée(s) : thematiques)
  2/6 - PFD-PT-TD-arbre_de_navire_phenomenes_gyroscopiques.tex
    └─ i : Métadonnées overridées depuis le fichier de paramètres (Métadonnée(s) changée(s) : thematiques)
  3/6 - PFD-PT-TD-bras_de_robot_a_muscles_artificiels.tex
    └─ i : Métadonnées overridées depuis le fichier de paramètres (Métadonnée(s) changée(s) : thematiques)
  4/6 - PFD-PT-TD-helicoptere.tex
    └─ i : Métadonnées overridées depuis le fichier de paramètres (Métadonnée(s) changée(s) : thematiques)
  5/6 - PFD-PT-TD-indicateur_de_virage.tex
    └─ i : Métadonnées overridées depuis le fichier de paramètres (Métadonnée(s) changée(s) : thematiques)
  6/6 - PFD-PT-TD-lecteur_de_dvd.tex
    └─ i : Métadonnées overridées depuis le fichier de paramètres (Métadonnée(s) changée(s) : thematiques)
════════════════════════════════════════════════════════════════════════════════════════
  Compilation terminée
════════════════════════════════════════════════════════════════════════════════════════
```

---

## Commande `poly`

Crée un poly (recueil de TD/TP/Colles) à partir de plusieurs fichiers ou compile le poly à partir du fichier YAML.

### Syntaxe

```bash
pyupstilatex poly [OPTIONS] DOSSIER_OU_FICHIER_YAML
```

### Arguments

| Argument                  | Type   | Description                                           |
| ------------------------- | ------ | ----------------------------------------------------- |
| `DOSSIER_OU_FICHIER_YAML` | Chemin | Dossier contenant les fichiers OU fichier `poly.yaml` |

### Options

#### `--type` / `-t`

Type de poly à créer.

**Valeurs possibles :**

- `td` (défaut) : poly de TD
- `colle` : poly de colle
- `tp` : poly de TP

**Exemple :**

```bash
pyupstilatex poly --type colle colles/semestre1/
pyupstilatex poly -t tp TP/mecanique/
```

### Comportement

La commande `poly` fonctionne en **deux étapes** :

#### Étape 1 : Génération du fichier YAML

Lorsqu'on passe un **dossier** en argument :

```bash
pyupstilatex poly C:\PT\Dynamique\TD
```

1. Scan du dossier pour trouver les fichiers compatibles
2. Création d'un fichier `poly.yaml` dans `_poly/` (sous-dossier créé automatiquement)
3. Le fichier YAML contient la liste des documents à inclure

**Structure créée :**

```
📁 C:/PT/Dynamique/TD
├── 📁 Appontage
├── 📁 Arbre de navire
├── 📁 Bras de robot
├── 📁 Hélicoptère
├── 📁 Indicateur de virage
├── 📁 Lecteur de DVD
└── 📁 _poly/
    └── poly.yaml
```

#### Étape 2 : Compilation du poly

Lorsqu'on passe le **fichier YAML** en argument :

```bash
pyupstilatex poly C:/PT/Dynamique/TD/_poly/poly.yaml
```

1. Lecture du fichier YAML
2. Compilation LaTeX du poly
3. Génération des PDFs (versions prof/élève selon configuration)

### Le fichier `poly.yaml`

Le fichier YAML généré peut être édité pour personnaliser le poly :

```yaml
# ============================================================================
# Configuration du poly
# ============================================================================
version_latex: UPSTI_Document

metadonnees:
  type_document: td
  titre: Dynamique
  thematiques:
    - pfd
  variante: jean-zay
  classe: PT
  version: "1.0"
  competences:
    PTSI-PT:
      "2021":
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
      - C:/PT/Dynamique/TD/Lecteur de DVD/LaTeX/PFD-PT-TD-lecteur_de_dvd.tex
  - section: TD
    liste:
      - C:/PT/Dynamique/TD/Appontage/LaTeX/PFD-PT-TD-appontage_sur_le_charles_de_gaulle.tex
      - C:/PT/Dynamique/TD/Arbre de navire/LaTeX/PFD-PT-TD-arbre_de_navire_phenomenes_gyroscopiques.tex
      - C:/PT/Dynamique/TD/Bras de robot à muscles artificiels/LaTeX/PFD-PT-TD-bras_de_robot_a_muscles_artificiels.tex
      - C:/PT/Dynamique/TD/Hélicoptère/LaTeX/PFD-PT-TD-helicoptere.tex
      - C:/PT/Dynamique/TD/Indicateur de virage/LaTeX/PFD-PT-TD-indicateur_de_virage.tex
```

### Exemples

```bash
# Étape 1 : Créer le fichier YAML pour les TD
pyupstilatex poly C:/PT/Dynamique/TD

# Éditer le fichier généré si nécessaire
# nano C:/PT/Dynamique/TD/_poly/poly.yaml

# Étape 2 : Compiler le poly
pyupstilatex poly C:/PT/Dynamique/TD/_poly/poly.yaml
```

### Sortie

**Étape 1 (génération YAML) :**

```
════════════════════════════════════════════════════════════════════════════════════════
CRÉATION DU FICHIER YAML à partir de C:\PT\Dynamique\TD
════════════════════════════════════════════════════════════════════════════════════════
  Récupération de la liste des fichiers tex dans le dossier
    └─ ✓ : 6 fichiers trouvés dans le dossier.
  Récupération des informations du cours associé
    └─ ✓ : Informations correctement récupérées depuis : C:\PT\Dynamique\Cours\LaTeX\PFD-PT-CO-dynamique.tex
  Filtrage des documents de type "Travaux Dirigés" et récupération des infos nécessaires
    └─ ✓ : 6 fichiers de type "Travaux Dirigés" trouvés
  Génération du fichier YAML
    └─ ✓ : Fichier YAML créé : C:\PT\Dynamique\TD\_poly\poly.yaml
════════════════════════════════════════════════════════════════════════════════════════
  OK : Le fichier YAML a été créé avec succès
════════════════════════════════════════════════════════════════════════════════════════
```

**Étape 2 (compilation) :**

```
════════════════════════════════════════════════════════════════════════════════════════
CRÉATION DU POLY à partir du fichier YAML
════════════════════════════════════════════════════════════════════════════════════════
  Lecture du fichier YAML et récupération des données
    └─ ✓ : Données YAML récupérées avec succès
  Création du fichier de page de garde
    └─ ✓ : Page de garde créée : C:\PT\Dynamique\TD\_poly\page_de_garde\LaTeX\pdg_tmp.tex
  Compilation de la page de garde
    ├─ i : L'id unique (EB1771883268) a été créé et ajouté au fichier.
    └─ i : Le fichier a été renommé : PFD-PT-TD-dynamique.tex
  Préparation de la création des PDF
    └─ ✓ : Tout est prêt pour la création des fichiers PDF
────────────────────────────────────────────────────────────────────────────────────────
Création des fichiers PDF à partir des fichiers sources
────────────────────────────────────────────────────────────────────────────────────────
  Création du fichier PDF : PFD-PT-TD-dynamique-poly.pdf
    └─ ✓ : PDF créé avec succès
  Création du fichier PDF : PFD-PT-TD-dynamique-poly-prof.pdf
    └─ ✓ : PDF créé avec succès
  Création du fichier PDF : PFD-PT-TD-dynamique-poly-dys.pdf
    └─ ✓ : PDF créé avec succès
════════════════════════════════════════════════════════════════════════════════════════
  OK : Les polys PDF ont été créés avec succès
════════════════════════════════════════════════════════════════════════════════════════
```

---

## Commande `update-config`

Met à jour le fichier `pyUPSTIlatex.json` depuis le serveur distant.

Ce fichier contient les métadonnées de configuration (thématiques, chapitres, etc.) nécessaires au bon fonctionnement de pyUPSTIlatex.

### Syntaxe

```bash
pyupstilatex update-config
```

### Arguments

Aucun argument requis.

### Options

Aucune option spécifique.

### Exemples

```bash
# Mettre à jour la configuration
pyupstilatex update-config

# Avec log
pyupstilatex -L update.log update-config
```

### Comportement

1. Vérifie si le fichier local existe et affiche sa version
2. Télécharge la dernière version depuis `https://s2i.bigeard.me`
3. Compare les versions
4. Crée ou met à jour le fichier local `custom/pyUPSTIlatex.json`

### Sortie

**Si le fichier n'existe pas :**

```
════════════════════════════════════════════════════════════════════════════════════════
MISE À JOUR du fichier de configuration : pyUPSTIlatex.json
════════════════════════════════════════════════════════════════════════════════════════
  Vérification de la version du fichier pyUPSTIlatex.json, s'il existe...
    └─ ! : Le fichier de configuration n'existe pas
  Récupération de la configuration depuis https://s2i.bigeard.me
    └─ ✓ : Version distante récupérée : 1.0.7 (23/02/2026)
  Écriture du fichier pyUPSTIlatex.json...
════════════════════════════════════════════════════════════════════════════════════════
  OK : Fichier pyUPSTIlatex.json téléchargé avec succès : version 1.0.7
════════════════════════════════════════════════════════════════════════════════════════
```

**Si le fichier est à jour :**

```
════════════════════════════════════════════════════════════════════════════════════════
MISE À JOUR du fichier de configuration : pyUPSTIlatex.json
════════════════════════════════════════════════════════════════════════════════════════
  Vérification de la version du fichier pyUPSTIlatex.json, s'il existe...
    └─ ✓ : Version actuelle : 1.0.7 (23/02/2026)
  Récupération de la configuration depuis https://s2i.bigeard.me
    └─ ✓ : Version distante récupérée : 1.0.7 (23/02/2026)
════════════════════════════════════════════════════════════════════════════════════════
  INFO : pyUPSTIlatex.json est à jour
════════════════════════════════════════════════════════════════════════════════════════
```

**Si une mise à jour est disponible :**

```
════════════════════════════════════════════════════════════════════════════════════════
MISE À JOUR du fichier de configuration : pyUPSTIlatex.json
════════════════════════════════════════════════════════════════════════════════════════
  Vérification de la version du fichier pyUPSTIlatex.json, s'il existe...
    └─ ✓ : Version actuelle : 1.0.7 (23/02/2026)
  Récupération de la configuration depuis https://s2i.bigeard.me
    └─ ✓ : Version distante récupérée : 1.0.8 (23/02/2026)
  Écriture du fichier pyUPSTIlatex.json...
════════════════════════════════════════════════════════════════════════════════════════
  OK : Fichier pyUPSTIlatex.json mis à jour avec succès : version 1.0.8
════════════════════════════════════════════════════════════════════════════════════════
```

### Quand utiliser cette commande ?

- Lors de la première installation
- Après une mise à jour de pyUPSTIlatex
- Lorsque de nouvelles thématiques ou chapitres sont ajoutés
- En cas d'erreur de détection de métadonnées

---

## Commande `prepare`

Prépare ou convertit un dossier de documents pour être compatible avec une version cible de pyUPSTIlatex.

Cette commande est utile pour :

- Migrer d'anciennes versions vers pyUPSTIlatex v2
- Réorganiser l'arborescence des fichiers
- Ajouter les fichiers YAML de métadonnées

### Syntaxe

```bash
pyupstilatex prepare [OPTIONS] DOSSIER
```

### Arguments

| Argument  | Type   | Description                                |
| --------- | ------ | ------------------------------------------ |
| `DOSSIER` | Chemin | Dossier contenant les documents à préparer |

### Options

#### `--version` / `-c`

Version cible pour la conversion.

**Valeurs possibles :**

- `pyupstilatex_v2` (défaut et seule option actuellement)

**Exemple :**

```bash
pyupstilatex prepare --version pyupstilatex_v2 anciens_cours/
pyupstilatex prepare -c pyupstilatex_v2 TD/
```

### Comportement

La commande fonctionne de manière **interactive** :

1. **Scan du dossier** pour trouver tous les fichiers compatibles
2. **Affichage de la liste** des fichiers trouvés avec numérotation
3. **Questions interactives** :
   - Quels fichiers doivent être complètement ignorés ?
   - Quels fichiers ne doivent pas être compilés automatiquement ?
   - Quelle thématique utiliser pour ces documents ?
4. **Préparation** de chaque document :
   - Renommage si nécessaire
   - Ajout de métadonnées YAML
   - Réorganisation de l'arborescence

### Exemples

```bash
# Préparer un dossier de cours
pyupstilatex prepare cours/mecanique/

# Préparer avec log
pyupstilatex -L preparation.log prepare TD/semestre1/
```

### Sortie interactive

```
════════════════════════════════════════════════════════════════════════════════════════
CONVERSION de C:\PT\Dynamique vers pyUPSTIlatex v2
════════════════════════════════════════════════════════════════════════════════════════
────────────────────────────────────────────────────────────────────────────────────────
Recherche de tous les fichiers tex UPSTI_document à traiter
────────────────────────────────────────────────────────────────────────────────────────
  1. [Dyn][CO]Dynamique.tex                            │ v1 - UPSTI_Document
  2. [Dyn][FO]Formulaire_dynamique.tex                 │ v1 - UPSTI_Document
  3. [Dyn][TD]Appontage.tex                            │ v1 - UPSTI_Document
  4. [Dyn][TD]Arbre_de_navire.tex                      │ v1 - UPSTI_Document
  5. [Dyn][TD]Bras_de_robot_a_muscles_artificiels.tex  │ v1 - UPSTI_Document
  6. [Dyn][TD]Helicoptere.tex                          │ v1 - UPSTI_Document
  7. [Dyn][TD]Indicateur_de_virage - TEC.tex           │ v1 - UPSTI_Document
  8. [Dyn][TD]Indicateur_de_virage.tex                 │ v1 - UPSTI_Document
  9. [Dyn][TD]Lecteur_de_DVD.tex                       │ v1 - UPSTI_Document
────────────────────────────────────────────────────────────────────────────────────────
Vos choix pour ces fichiers
────────────────────────────────────────────────────────────────────────────────────────
  Indiquer les numéros des fichiers qui devront être complètement ignorés, séparés par des virgules (ex: 2,5,7). Laisser vide pour traiter tous les fichiers.
    >
----------------------------------------------------------------------------------------
  Indiquer les numéros des fichiers qui ne devront pas être automatiquement compilés, séparés par des virgules (ex: 2,5,7). Laisser vide pour traiter tous les fichiers.
    > 7
    └─ ✓ : Marqué pour ne pas compiler : [Dyn][TD]Indicateur_de_virage - TEC.tex
----------------------------------------------------------------------------------------
  Quelle doit être la thématique utilisée pour ces documents ?
    > pfd
    └─ ✓ : Thématique sélectionnée : Principe Fondamental de la Dynamique (pfd)
────────────────────────────────────────────────────────────────────────────────────────
Préparation des documents
────────────────────────────────────────────────────────────────────────────────────────
  Préparation de [Dyn][CO]Dynamique.tex
    └─ ✓ : OK !
  Préparation de [Dyn][FO]Formulaire_dynamique.tex
    └─ ✓ : OK !
  Préparation de [Dyn][TD]Appontage.tex
    └─ ✓ : OK !
  Préparation de [Dyn][TD]Arbre_de_navire.tex
    └─ ✓ : OK !
  Préparation de [Dyn][TD]Bras_de_robot_a_muscles_artificiels.tex
    └─ ✓ : OK !
  Préparation de [Dyn][TD]Helicoptere.tex
    └─ ✓ : OK !
  Préparation de [Dyn][TD]Indicateur_de_virage - TEC.tex
    └─ ✓ : OK !
  Préparation de [Dyn][TD]Indicateur_de_virage.tex
    └─ ✓ : OK !
  Préparation de [Dyn][TD]Lecteur_de_DVD.tex
    └─ ✓ : OK !
════════════════════════════════════════════════════════════════════════════════════════
  OK : Opération terminée
════════════════════════════════════════════════════════════════════════════════════════
```

### Quand utiliser cette commande ?

- Migration depuis une ancienne version d'UPSTI_Document
- Préparation d'un nouveau dossier de documents
- Ajout de métadonnées standardisées à des documents existants

---

## Exemples de workflows

### Workflow 1 : Création et compilation d'un nouveau document

```bash
# 1. Créer un nouveau document .tex (avec votre éditeur)
# 2. Vérifier les informations
pyupstilatex infos TD/TD05-nouveau.tex

# 3. Compiler le document
pyupstilatex compile TD/TD05-nouveau.tex
```

### Workflow 2 : Compilation par lot d'un semestre

```bash
# 1. Lister les documents qui seront compilés
pyupstilatex liste-fichiers --compilability compilable cours/semestre2/

# 2. Compiler tous les documents (avec confirmation)
pyupstilatex compile cours/semestre2/

# 3. Consulter le log si nécessaire
pyupstilatex -L compilation-s2.log compile cours/semestre2/
```

### Workflow 3 : Création d'un poly de TD

```bash
# 1. Générer le fichier YAML
pyupstilatex poly TD/mecanique/

# 2. Éditer le fichier poly.yaml (optionnel)
nano TD/mecanique/_poly/poly.yaml

# 3. Compiler le poly
pyupstilatex poly TD/mecanique/_poly/poly.yaml
```

### Workflow 4 : Migration de documents vers v2

```bash
# 1. Mettre à jour la configuration
pyupstilatex update-config

# 2. Préparer le dossier de documents
pyupstilatex prepare anciens_cours/

# 3. Vérifier les documents migrés
pyupstilatex liste-fichiers anciens_cours/

# 4. Tester la compilation d'un document
pyupstilatex compile --dry-run anciens_cours/CI01.tex

# 5. Compiler tous les documents migrés
pyupstilatex compile anciens_cours/
```

### Workflow 5 : Debugging et vérification

```bash
# 1. Vérifier la version d'un document problématique
pyupstilatex version TD/probleme.tex

# 2. Afficher toutes les infos et erreurs
pyupstilatex infos TD/probleme.tex

# 3. Tester la compilation en mode simulation
pyupstilatex compile --dry-run TD/probleme.tex

# 4. Compiler en mode détaillé avec log (--verbose all pour voir toutes les étapes)
pyupstilatex -L debug.log compile --verbose all TD/probleme.tex
```

### Workflow 6 : Maintenance régulière

```bash
# Lister tous les documents du workspace
pyupstilatex liste-fichiers

# Vérifier les documents incompatibles
pyupstilatex liste-fichiers --filter-mode incompatible

# Mettre à jour la configuration
pyupstilatex update-config

# Compiler tous les documents modifiés (selon config)
pyupstilatex compile
```

---

## Conseils et bonnes pratiques

### 1. Utilisation des logs

Pour les opérations longues ou par lot, utilisez toujours l'option `--log-file` :

```bash
pyupstilatex -L compilation-$(date +%Y%m%d).log compile dossier/
```

### 2. Mode test (dry-run)

Avant une compilation importante, testez avec `--dry-run` :

```bash
pyupstilatex compile --dry-run --mode deep dossier/
```

### 3. Combinaison d'options

Les options globales et spécifiques peuvent être combinées :

```bash
pyupstilatex --no-verbose -L compile.log compile --mode deep --dry-run dossier/
```

### 4. Filtrage intelligent

Utilisez les options de filtrage pour cibler précisément les fichiers :

```bash
# Seulement les fichiers compilables compatibles
pyupstilatex liste-fichiers \
  --filter-mode compatible \
  --compilability compilable \
  dossier/
```

### 5. Automatisation

Créez des scripts shell pour automatiser les tâches répétitives :

**Exemple (bash/zsh) :**

```bash
#!/bin/bash
# Script de compilation hebdomadaire

DATE=$(date +%Y%m%d)
LOG_FILE="logs/compile-$DATE.log"

echo "Mise à jour de la configuration..."
pyupstilatex update-config

echo "Compilation des documents..."
pyupstilatex -L "$LOG_FILE" compile --mode normal ~/Documents/Cours/

echo "Compilation terminée. Log : $LOG_FILE"
```

**Exemple (PowerShell) :**

```powershell
# Script de compilation hebdomadaire

$Date = Get-Date -Format "yyyyMMdd"
$LogFile = "logs\compile-$Date.log"

Write-Host "Mise à jour de la configuration..."
pyupstilatex update-config

Write-Host "Compilation des documents..."
pyupstilatex -L $LogFile compile --mode normal C:\Users\Moi\Documents\Cours\

Write-Host "Compilation terminée. Log : $LogFile"
```

---

## Notes techniques

### Codes de sortie

Les commandes retournent un code de sortie selon le résultat :

- `0` : Succès
- `1` : Erreur ou échec

Utile pour les scripts d'automatisation :

```bash
if pyupstilatex compile document.tex; then
    echo "Succès !"
else
    echo "Échec de la compilation"
fi
```

### Gestion des chemins

- Les chemins relatifs sont supportés
- Les chemins absolus sont recommandés pour les scripts
- Sur Windows, utilisez `/` ou `\\` dans les chemins
- Les espaces dans les chemins doivent être entourés de guillemets

```bash
# Windows
pyupstilatex compile "C:\Mes Documents\Cours\TD01.tex"

# macOS/Linux
pyupstilatex compile "/home/user/Documents/Cours/TD01.tex"
```

### Variables d'environnement

pyUPSTIlatex utilise les variables du fichier `.env` :

- Secrets FTP
- Configuration personnalisée
- Chemins par défaut

---

## Dépannage

### La commande n'est pas reconnue

**Symptôme :** `pyupstilatex: command not found`

**Solutions :**

1. Vérifier que l'environnement virtuel est activé
2. Réinstaller : `pip install -e .`
3. Utiliser le chemin complet : `python -m pyupstilatex.cli`

### Erreur "Permission denied"

**Symptôme :** Erreur de permission lors de la lecture/écriture de fichiers

**Solutions :**

1. Vérifier les permissions des fichiers : `chmod +r fichier.tex`
2. Vérifier que les fichiers ne sont pas ouverts dans un autre programme
3. Sur Windows : exécuter en tant qu'administrateur

### Les options ne sont pas reconnues

**Symptôme :** `Error: no such option: --mode`

**Solutions :**

1. Vérifier l'ordre : options globales **avant** la commande
2. Vérifier l'orthographe des options
3. Utiliser `pyupstilatex COMMANDE --help` pour voir les options disponibles

### La compilation échoue

**Symptôme :** Erreur lors de la compilation LaTeX

**Solutions :**

1. Vérifier les infos du document : `pyupstilatex infos fichier.tex`
2. Tester en mode simulation : `pyupstilatex compile --dry-run fichier.tex`
3. Vérifier les packages LaTeX installés
4. Consulter les logs de compilation

---

## Ressources

- [Wiki GitHub](https://github.com/ebigeard/pyUPSTIlatex/wiki)
- [Guide d'installation](https://github.com/ebigeard/pyUPSTIlatex/wiki/Guide-d'installation-détaillé)
- [Configuration](https://github.com/ebigeard/pyUPSTIlatex/wiki/Configuration-et-personnalisation)
- [GitHub Issues](https://github.com/ebigeard/pyUPSTIlatex/issues)
- [GitHub Discussions](https://github.com/ebigeard/pyUPSTIlatex/discussions)

---

**Dernière mise à jour** : Février 2026  
**Version du guide** : 2.0.0
