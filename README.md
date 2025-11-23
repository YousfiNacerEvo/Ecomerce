# Ecommerce Monorepo

Monorepo pour une application e-commerce avec Turbo.

## Structure du projet

```
.
├── apps/
│   ├── backend/          # Application backend Node.js
│   └── frontend/         # Application frontend Next.js
├── packages/
│   ├── db/               # Package de base de données
│   ├── ui/               # Package de composants UI
│   └── utils/            # Package d'utilitaires
└── turbo.json            # Configuration Turbo

```

## Prérequis

- Node.js >= 18.0.0
- npm >= 9.0.0

## Installation

```bash
npm install
```

## Scripts disponibles

- `npm run dev` - Démarrer tous les apps en mode développement
- `npm run build` - Construire tous les packages et apps
- `npm run start` - Démarrer tous les apps en mode production
- `npm run lint` - Linter tous les packages et apps
- `npm run test` - Exécuter les tests

## Développement

Pour démarrer le projet en mode développement :

```bash
npm run dev
```

## Build

Pour construire le projet :

```bash
npm run build
```

## Docker

Pour construire l'image Docker du backend :

```bash
docker build -f apps/backend/Dockerfile -t ecommerce-backend .
```

Pour exécuter le conteneur :

```bash
docker run -p 3000:3000 ecommerce-backend
```

## Déploiement

Le workflow GitHub Actions est configuré dans `.github/workflows/deploy.yml`.

Pour déployer, vous devez configurer les secrets suivants dans GitHub :
- `DOCKER_USERNAME` - Nom d'utilisateur Docker Hub
- `DOCKER_PASSWORD` - Mot de passe Docker Hub

