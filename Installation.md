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