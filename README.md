# IRTracker

IRTracker est une application web interne, destinée à un usage administratif, pour le suivi des dépôts dans Papyrus, le dépôt institutionnel de l'Université de Montréal.

Elle permet aux administrateurs de visualiser, filtrer, rechercher et exporter les soumissions, à partir des données de Papyrus (DSpace) et de SuiviTME.

- **Frontend** : Angular 18 (TypeScript, SCSS)
- **Backend** : Express.js, API REST (JSON)

## Prérequis

- Node.js 18 ou plus récent
- npm
- Angular CLI

## Installation

### Frontend

À la racine du projet :

```bash
npm install
ng serve
```

L'application est accessible sur `http://localhost:4200`.

Les variables (`apiUrl`, `urlDSpace`, `urlApiDspace`) se configurent dans :

- `src/environments/environment.ts` (développement)
- `src/environments/environment.prod.ts` (production)

```typescript
export const environment = {
  production: false,
  apiUrl: 'http://localhost:3100',
  urlDSpace: 'http://localhost:8080',
  urlApiDspace: 'http://localhost:8080/server/api/core'
};
```

Build de production :

```bash
ng build
```

### Backend

Configurez `backend/config/config.js`, puis :

```bash
cd backend
npm install
node server.js
```

Le serveur est accessible sur `http://localhost:3100` (modifiable avec la variable d'environnement `PORT`).

**Structure** :

- `routes/` : routes de l'API
- `controllers/` : contrôleurs
- `middlewares/` : middlewares (authentification, gestion des erreurs)
- `config/` : configuration
- `utils/` : fonctions utilitaires

## Crédits

Projet des **Bibliothèques de l'Université de Montréal**, sous la responsabilité de l'équipe **DRIN**.

Autrice : **Natalia Jabinschi**

## Licence

Ce projet est distribué sous la licence MIT. Voir le fichier [LICENSE](LICENSE).
