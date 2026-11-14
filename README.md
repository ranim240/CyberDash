<div align="center">

# 🛡️ CyberDash

### Apprendre la cybersécurité en pratiquant — et progresser en jouant.

Une plateforme d’apprentissage gamifiée avec des cours, des défis pratiques et un suivi de progression.

[![Licence Apache 2.0](https://img.shields.io/badge/Licence-Apache--2.0-blue.svg)](LICENSE)
[![Frontend React](https://img.shields.io/badge/Frontend-React-61DAFB?logo=react&logoColor=white)](frontend/package.json)
[![Backend Express](https://img.shields.io/badge/Backend-Express-000000?logo=express&logoColor=white)](backend/package.json)
[![Base de données PostgreSQL](https://img.shields.io/badge/Base%20de%20donn%C3%A9es-PostgreSQL-4169E1?logo=postgresql&logoColor=white)](backend/package.json)

</div>

---

## À propos

CyberDash est un projet d’apprentissage en cybersécurité qui combine des contenus pédagogiques et des défis pratiques. La progression est soutenue par des éléments de gamification : expérience, badges, niveaux et classements.

L’application comprend des espaces et des fonctionnalités destinés aux apprenants, aux formateurs et aux administrateurs.

## Fonctionnalités

- **Apprentissage :** cours, contenus pédagogiques et inscriptions.
- **Pratique :** défis organisés par catégories, sessions et soumissions de réponses.
- **Progression :** suivi de l’expérience, récompenses sous forme de badges et classement.
- **Gestion de la plateforme :** fonctionnalités dédiées aux apprenants, formateurs et administrateurs.
- **Assistant IA :** aide intelligente via Mistral pour répondre aux questions et accompagner les apprenants.
- **API sécurisée :** authentification par JWT et en-têtes de sécurité.

## Technologies

| Partie | Technologies principales |
| --- | --- |
| Interface | React 19, React Router, Vite, Axios |
| API | Node.js, Express 5 |
| Données | PostgreSQL, Knex.js |
| Sécurité | JWT, bcrypt, Helmet |
| IA | Mistral AI API |

## Démarrage rapide

### Prérequis

- Node.js et npm
- PostgreSQL
- Git

### 1. Récupérer le projet

```bash
git clone https://github.com/ranim240/CyberDash.git
cd CyberDash
```

### 2. Configurer et démarrer l’API

Créez `backend/.env` avec les paramètres de votre base PostgreSQL, un secret JWT et votre clé Mistral :

```dotenv
PORT=3000
DB_HOST=localhost
DB_PORT=5432
DB_NAME=cyberdash
DB_USER=postgres
DB_PASSWORD=votre_mot_de_passe
JWT_SECRET=remplacez_par_un_secret_long_et_aleatoire
MISTRAL_API_KEY=votre_cle_mistral
```

Les variables `EMAIL_USER` et `EMAIL_PASS` sont également lues par le backend si la configuration d’envoi d’e-mails est utilisée.

Installez les dépendances, créez les tables puis lancez le serveur :

```bash
cd backend
npm install
npx knex migrate:latest --knexfile knexfile.js
npm run dev
```

L’API est disponible par défaut à l’adresse `http://localhost:3000`. Pour vérifier qu’elle répond, ouvrez `http://localhost:3000/api/health`.

> Pour charger les données prévues pour le développement, exécutez `npm run seed:all` depuis le dossier `backend` après avoir configuré la base.

### 3. Démarrer l’interface

Dans un **second terminal**, depuis la racine du dépôt :

```bash
cd frontend
npm install
npm run dev
```

Vite indique dans le terminal l’adresse locale à ouvrir dans le navigateur. Par défaut, l’interface utilise l’API `http://localhost:3000/api`. Pour la remplacer, créez `frontend/.env` :

```dotenv
VITE_API_URL=http://localhost:3000/api
```

## Commandes utiles

À exécuter depuis le dossier indiqué :

| Dossier | Commande | Utilité |
| --- | --- | --- |
| `backend` | `npm run dev` | Démarrer l’API en développement avec rechargement automatique. |
| `backend` | `npm start` | Démarrer l’API. |
| `backend` | `npm run seed:all` | Charger les données de démonstration. |
| `frontend` | `npm run dev` | Démarrer le serveur de développement. |
| `frontend` | `npm run lint` | Exécuter ESLint. |
| `frontend` | `npm run build` | Générer le build de production. |
| `frontend` | `npm run preview` | Prévisualiser le build localement. |

## Structure du dépôt

```text
CyberDash/
├── backend/
│   ├── app.js
│   ├── server.js
│   └── src/
│       ├── config/       # Configuration de l’environnement et de PostgreSQL
│       ├── migrations/   # Migrations Knex
│       ├── modules/      # Modules et routes de l’API
│       └── seeds/        # Données d’initialisation
└── frontend/
    └── src/
        ├── api/          # Communication avec l’API
        ├── components/   # Composants d’interface réutilisables
        ├── pages/        # Pages de l’application
        └── router/       # Navigation
```

## Contribution

Les contributions et suggestions sont les bienvenues. Pour proposer une amélioration, ouvrez une issue afin de décrire le changement, puis soumettez une pull request.

## Licence

CyberDash est distribué sous licence [Apache 2.0](LICENSE).
