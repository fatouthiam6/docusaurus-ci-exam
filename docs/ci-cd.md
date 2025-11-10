# CI/CD avec GitHub Actions

Chaque push sur `main` déclenche le workflow CI/CD :

- Installation des dépendances : `npm install`
- Construction du site : `npm run build`
- Création automatique de `version.txt`
- Déploiement automatique sur GitHub Pages

Made by me
