# Configuration VS Code de l'équipe / Team VS Code Settings

Ce dépôt contient la configuration partagée de Visual Studio Code pour notre équipe de développement.

## 🇫🇷 Pourquoi cette configuration ?

- **Cohérence** : Plus de débats sur le style de code
- **Qualité** : Formatage automatique, suppression des espaces inutiles
- **Productivité** : Raccourcis optimisés, sauvegarde automatique
- **Lisibilité** : Couleurs des parenthèses, retour à la ligne automatique

## 🇬🇧 Why this configuration?

- **Consistency**: No more code style debates
- **Quality**: Automatic formatting, trailing whitespace removal
- **Productivity**: Optimized shortcuts, auto-save
- **Readability**: Bracket colors, word wrap

## 📦 Fichiers / Files

- `settings.json` : Configuration VS Code
- `extensions.txt` : Extensions recommandées

## 🚀 Installation

```bash
git clone https://github.com/GUMP971/team-vscode-config.git
cp team-vscode-config/settings.json ~/Library/Application\ Support/Code/User/
cat team-vscode-config/extensions.txt | xargs -n 1 code --install-extension