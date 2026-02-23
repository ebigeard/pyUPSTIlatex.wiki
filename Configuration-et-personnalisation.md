# Configuration

## Architecture

```text
pyupstilatex/
├── 📁 config/
│   ├── pyUPSTIlatex.json      # Données de configuration (versionné)
│   └── config.default.toml    # Configuration par défaut (versionné)
├── 📁 custom/
│   ├── .env                    # Secrets (non versionné)
│   ├── .env.template           # Template pour les secrets
│   ├── config.toml             # Overrides locaux (non versionné)
│   ├── config.toml.template    # Template pour les overrides
│   └── pyUPSTIlatex.json       # Overrides des données de configuration (non versionné)
└── config.py                   # Chargement de la configuration
```

pyUPSTIlatex.json peut-être mis à jour avec `pyupstilatex update-config`

## Ordre de chargement

La configuration est chargée dans cet ordre (les valeurs suivantes écrasent les précédentes) :

1. **config.default.toml** : Valeurs par défaut versionnées
2. **custom/config.toml** : Overrides locaux (si existe)
3. **custom/.env** : Secrets et variables d'environnement

## Utilisation

### Dans votre code

```python
from pyupstilatex.config import load_config

cfg = load_config()
print(cfg.meta.auteur)                    # "Emmanuel BIGEARD"
print(cfg.compilation.latex_nombre_compilations)  # 2
print(cfg.ftp.host)                       # Depuis custom/.env
```

### Personnalisation

1. **Copier les templates** :

   ```bash
   cp custom/.env.template custom/.env
   cp custom/config.toml.template custom/config.toml
   ```

2. **Éditer custom/.env** avec vos secrets :

   ```dotenv
   FTP_USER=votre_utilisateur
   FTP_PASSWORD=votre_mot_de_passe
   SITE_SECRET_KEY=votre_clé_secrète
   ```

3. **Éditer custom/config.toml** avec vos overrides :

   ```toml
   [meta.default]
   auteur = "Votre Nom"
   variante = "votre-lycee"
   ```

## Format TOML

Le fichier TOML est structuré en sections :

- `[meta.default]` : Métadonnées par défaut des documents
- `[compilation.defaut]` : Paramètres de compilation
- `[compilation.latex]` : Paramètres LaTeX
- `[os.format]` : Formats de noms de fichiers
- `[os.suffixe]` : Suffixes pour les noms
- `[os.dossier]` : Arborescence des dossiers
- `[traitement_par_lot]` : Traitement par lot
- `[poly]` : Configuration des polys
- `[ftp]` : Configuration FTP
- `[site]` : Configuration du site web
- `[legacy]` : Compatibilité avec anciennes versions

## Notes

- Les fichiers `custom/.env` et `custom/config.toml` ne sont **jamais versionnés**
- Les templates (`.template`) sont versionnés pour faciliter la configuration initiale
- La rétrocompatibilité avec `.env` uniquement est maintenue
- Les variables d'environnement système prennent toujours le dessus sur les fichiers TOML


# Personnalisation

## 1. Configuration personnalisée

### Fichiers de configuration

- **`.env`** : Secrets et informations sensibles (mots de passe, clés API)
- **`config.toml`** : Configuration métier (valeurs par défaut, chemins, etc.)

Ces fichiers ne sont **jamais versionnés** (ajoutés au `.gitignore`).

### Mise en place

```bash
# Copier les templates
cp .env.template .env
cp config.toml.template config.toml

# Éditer avec vos valeurs
notepad .env
notepad config.toml
```

### Exemple `.env`

```dotenv
# Secrets uniquement
FTP_USER=mon_utilisateur
FTP_PASSWORD=mon_mot_de_passe
FTP_HOST=mon-serveur.com
SITE_SECRET_KEY=ma-clé-secrète
```

### Exemple `config.toml`

```toml
# Overrides de configuration métier
[meta.default]
auteur = "Mon Nom"
variante = "mon-lycee"

[ftp]
mode_local = true
mode_local_dossier = "D:\\MesFichiers"
```

### Ordre de priorité

1. `pyupstilatex/config/config.default.toml` (défauts versionnés)
2. `custom/config.toml` (vos overrides)
3. `custom/.env` (vos secrets)
4. Variables d'environnement système (priorité absolue)

## 2. Configuration JSON

Le fichier `custom/pyUPSTIlatex.json` permet de surcharger la configuration par défaut avec deux opérations :

- `"remove"` : supprimer des clés de configuration
- `"create_or_modify"` : ajouter ou modifier des valeurs

Il suffit de reprendre la structure JSON du fichier original et de suivre les exemples donnés dans le dossier custom.

## 3. Surcharge de templates

### Fonctionnement

Lorsque pyUPSTIlatex cherche un template, il le recherche **d'abord dans ce dossier `custom/templates/`**. Si le fichier n'existe pas ici, il utilise celui du dossier `templates/` par défaut.

## Structure

Conservez la même structure de sous-dossiers que dans `templates/` :

```text
custom/
└── templates/
    ├── yaml/
    │   ├── poly.yaml.j2
    │   └── ...
    ├── latex/
    │   └── ...
    └── ...
```

## Utilisation

1. **Copiez** le template que vous souhaitez modifier depuis `templates/` vers `custom/templates/` en conservant le chemin relatif.
2. **Modifiez** le fichier copié selon vos besoins.
3. pyUPSTIlatex utilisera automatiquement votre version personnalisée.

## Exemple

Pour personnaliser le template YAML des polys :

```bash
# Copier le template par défaut
cp templates/yaml/poly_config.yaml.j2 custom/templates/yaml/poly_config.yaml.j2

# Modifier le fichier copié
# Les modifications seront automatiquement utilisées
```

## Remarques

- Les sous-dossiers de `custom/` doivent être **exclus du contrôle de version** (ajoutez-le à `.gitignore`).
- Vous pouvez ainsi personnaliser vos templates sans risquer de perdre vos modifications lors des mises à jour.
- Si vous supprimez un fichier de `custom/templates/`, pyUPSTIlatex reviendra automatiquement au template par défaut.

## 4. Surcharge de la classe UPSTILatexDocument

### Principe

Vous pouvez créer une classe personnalisée qui hérite de `UPSTILatexDocument` pour :

- Ajouter de nouvelles méthodes
- Modifier le comportement existant
- Implémenter des hooks de traitement
- Personnaliser les validations

### Installation

1. **Copiez le template** :

   ```bash
   cp custom/document.py.template custom/document.py
   ```

2. **Modifiez** `custom/document.py` selon vos besoins

3. **Utilisez** pyUPSTIlatex normalement :

   ```python
   from pyupstilatex import UPSTILatexDocument

   # Si custom/document.py existe, UPSTILatexDocument sera votre classe personnalisée
   doc = UPSTILatexDocument(source="fichier.tex")
   ```

### Structure requise

Votre fichier `custom/document.py` doit :

- Définir une classe nommée **exactement** `CustomUPSTILatexDocument`
- Hériter de `UPSTILatexDocument`
- Ne **pas** créer de `__init__.py` dans `custom/`

### Exemple simple

```python
from pyupstilatex.document import UPSTILatexDocument

class CustomUPSTILatexDocument(UPSTILatexDocument):
    """Ma classe personnalisée."""

    def compile(self, version="eleve", clean=False, output_dir=None):
        """Compilation avec log personnalisé."""
        self.msg.info(f"🚀 Compilation de {self.source}")
        super().compile(version=version, clean=clean, output_dir=output_dir)
        self.msg.success("✅ Terminé !")
```

### Désactivation

Pour revenir au comportement par défaut, supprimez ou renommez `custom/document.py`.
