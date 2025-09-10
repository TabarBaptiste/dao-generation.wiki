La documentation technique détaillée par fichier est dans le dossier `docs/` du repo. Chaque fichier source possède son `.md` associé (vue d’ensemble, méthodes, paramètres, exemples).

**Entrées importantes :**

* `docs/extension.md` — point d’entrée, activation/deactivation.
* `docs/services/DatabaseService.md` — accès MySQL, récupération databases/tables/columns.
* `docs/services/DaoGeneratorService.md` — logique de génération des fichiers DAO.
* `docs/panels/ConnectionFormPanel.md` — webview du formulaire.
* `docs/providers/DatabaseConnectionProvider.md` — TreeDataProvider et interactions.
* `docs/types/types.md` — définitions TypeScript (DatabaseConnection, TableInfo, ColumnInfo).

> Pour les contributeurs : commencez par `docs/extension.md` puis parcourez `docs/services/`.