* **`SHOW TABLES FROM ??` / erreur SQL** → utilisez des requêtes qualifiées correctement, ex. `SHOW TABLES FROM \`db\`\`.
* **La sidebar n’affiche rien** → vérifier que la connexion est `Connect` et regarder la sortie `DAO Generator` dans les Output channels pour les erreurs.
* **Fichiers .vsix qui ne s’installent pas** → vérifier la version VSCode compatible (champ `engines.vscode` dans `package.json`).
* **Les mots de passe exportés sont en clair** → lors de l’export, utiliser la protection par mot de passe.