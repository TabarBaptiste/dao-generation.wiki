# PHP DAO Generator — Wiki (Accueil)

> **PHP DAO Generator** est une extension Visual Studio Code qui génère automatiquement des classes **DAO** (Data Access Object) PHP à partir des tables d’une base de données MySQL / MariaDB.
> Cette page est l’entrée principale du Wiki : installation, prise en main rapide, guides d’utilisation et liens vers la documentation technique.

---

## Table des matières

- [PHP DAO Generator — Wiki (Accueil)](#php-dao-generator--wiki-accueil)
  - [Table des matières](#table-des-matières)
  - [Présentation rapide](#présentation-rapide)
  - [Installation](#installation)
    - [Depuis la Marketplace](#depuis-la-marketplace)
    - [Installer un `.vsix` localement](#installer-un-vsix-localement)
    - [Développement (depuis le source)](#développement-depuis-le-source)
  - [Prise en main (Quick Start)](#prise-en-main-quick-start)
  - [Tour de l’interface (UI)](#tour-de-linterface-ui)
  - [Génération de DAO — flux complet](#génération-de-dao--flux-complet)
  - [Options de génération](#options-de-génération)
  - [Export / Import de connexions](#export--import-de-connexions)
  - [Dépannage rapide (FAQ)](#dépannage-rapide-faq)
  - [Documentation développeur (détails techniques)](#documentation-développeur-détails-techniques)
  - [Contribuer](#contribuer)
  - [Ressources \& assets](#ressources--assets)
  - [Licence \& contact](#licence--contact)
  - [Remarques finales](#remarques-finales)

---

## Présentation rapide

* **But** : automatiser la création de classes DAO PHP (CRUD + mapping attributs) à partir des tables SQL.
* **Public cible** : développeurs PHP qui veulent accélérer le mapping objet-relationnel et gagner du temps sur la création de classes d’accès aux données.

---

## Installation

### Depuis la Marketplace

1. Ouvrir VS Code → `Extensions` (Ctrl+Shift+X)
2. Rechercher **PHP DAO Generator** et cliquer sur `Install`.

### Installer un `.vsix` localement

1. `Extensions` → menu `...` → **Install from VSIX...**
2. Sélectionner le fichier `php-dao-generator-x.x.x.vsix`.

### Développement (depuis le source)

```bash
git clone https://github.com/TabarBaptiste/dao-generation.git
cd dao-generation
npm install
npm run build        # ou npm run watch en dev
code .               # ouvrir dans VSCode
```

* Lancer le débogage d’extension (F5) pour tester en mode développement.

---

## Prise en main (Quick Start)

1. Cliquer sur l’icône **PHP DAO Generator** dans la barre latérale gauche.
2. **Ajouter** un serveur : bouton `+` → remplir le formulaire (Connection Name, Type, Host, Port, Username, Password, Database).
3. Tester la connexion avec **Test Connection**.
4. Cliquer sur **Create** → la connexion apparaîtra dans la sidebar.
5. **Connect** à un serveur → la liste des bases s’affiche.
6. Cliquer sur une base → s’ouvre l’onglet **Génération DAO** avec la liste des tables.
7. Sélectionner les tables → choisir l’option **Sauvegarder** ou **Écraser** → cliquer **Générer DAO**.
8. Si le dossier `D:\wamp64\www` existe, sélectionner le projet : les fichiers DAO seront créés dans `D:\wamp64\www\[projet]\local\__classes\DAO`.

---

## Tour de l’interface (UI)

* **Sidebar (PHP DAO Generator)**

  * Boutons en tête : `+` (Add), `↻` (Refresh), `Collapse All`.
  * Items : Serveurs → Bases → Tables (selon l’état de connexion).
* **ConnectionFormPanel (Webview)**

  * Formulaire d’ajout/édition de connexion, test de connexion et sélection de DB.
* **TableSelectionPanel (Webview)**

  * Liste des tables (sélection/désélection), boutons `Select All`, `Clear`, et options de génération.

---

## Génération de DAO — flux complet

1. **Sélection** d’un serveur et d’une base.
2. **Choix** des tables (plusieurs sélectionables).
3. **Choix** du mode (Sauvegarder / Écraser).
4. **Sélection du dossier projet** (explorateur s’ouvre, suggestion `D:\wamp64\www` si présent).
5. **Génération** : création automatique des fichiers `DAO<ClassName>.php` dans `local/__classes/DAO/`.

---

## Options de génération

* **Sauvegarder** :

  * Si un DAO existe déjà, son ancienne version est déplacée dans un dossier `backup/` (horodaté), puis le nouveau fichier est créé.
* **Écraser** :

  * Le fichier existant est remplacé directement par la nouvelle génération.

---

## Export / Import de connexions

* **Export** : possibilité de sauvegarder la liste des connexions en JSON. Option de chiffrement des mots de passe (mot de passe maître demandé).
* **Import** : lecture d’un JSON exporté; si chiffré, le mot de passe de déchiffrement est demandé. Modes `Merge` ou `Replace`.

---

## Dépannage rapide (FAQ)

* **`SHOW TABLES FROM ??` / erreur SQL** → utilisez des requêtes qualifiées correctement, ex. `SHOW TABLES FROM \`db\`\`.
* **La sidebar n’affiche rien** → vérifier que la connexion est `Connect` et regarder la sortie `DAO Generator` dans les Output channels pour les erreurs.
* **Fichiers .vsix qui ne s’installent pas** → vérifier la version VSCode compatible (champ `engines.vscode` dans `package.json`).
* **Les mots de passe exportés sont en clair** → lors de l’export, utiliser la protection par mot de passe.

---

## Documentation développeur (détails techniques)

La documentation technique détaillée par fichier est dans le dossier `docs/` du repo. Chaque fichier source possède son `.md` associé (vue d’ensemble, méthodes, paramètres, exemples).

**Entrées importantes :**

* `docs/extension.md` — point d’entrée, activation/deactivation.
* `docs/services/DatabaseService.md` — accès MySQL, récupération databases/tables/columns.
* `docs/services/DaoGeneratorService.md` — logique de génération des fichiers DAO.
* `docs/panels/ConnectionFormPanel.md` — webview du formulaire.
* `docs/providers/DatabaseConnectionProvider.md` — TreeDataProvider et interactions.
* `docs/types/types.md` — définitions TypeScript (DatabaseConnection, TableInfo, ColumnInfo).

> Pour les contributeurs : commencez par `docs/extension.md` puis parcourez `docs/services/`.

---

## Contribuer

* Ouvrir une **issue** pour proposer une amélioration ou signaler un bug.
* Suivre la convention **Conventional Commits** (`feat:`, `fix:`, `chore:`…) pour des releases automatiques (semantic-release).
* Pour les PR : ajouter une description claire, lier l’issue (ex. `fixes #12`) et inclure des captures si nécessaire.

---

## Ressources & assets

* **Screenshots / images** : `assets/img/` (dans le repo) — utiles pour enrichir le Wiki.
* **README du repo** → version courte d’introduction et instructions principales.
* **CHANGELOG.md** → historique des versions (généré automatiquement si semantic-release est activé).

---

## Licence & contact

* **Licence** : MIT (voir fichier `LICENSE` du repo).
* **Contact / bugs** : créer une issue sur le repo GitHub : `https://github.com/TabarBaptiste/dao-generation/issues`.

---

## Remarques finales

* Cette page est conçue pour être **l’entrée utilisateur** du Wiki.
* Pour des détails techniques et des guides pas-à-pas pour développeurs, consultez les pages du répertoire `docs/`.
* Si tu veux, je peux générer automatiquement des **pages "How-to"** (ex : *How to add PostgreSQL support*, *How to write a DAO template*), ou préparer les **captures d’écran** et les intégrer dans le Wiki.