# CyberDash

CyberDash est une plateforme d’apprentissage de la cybersécurité qui associe des cours et des défis pratiques à des mécanismes de gamification. Les apprenants peuvent suivre leur progression, gagner de l’expérience et des badges, et se mesurer dans un classement.

## Fonctionnalités

- Gestion des comptes et des rôles (apprenant, formateur et administrateur).
- Cours, contenus pédagogiques et inscriptions.
- Défis pratiques classés par catégories, avec fichiers associés et sessions de résolution.
- Soumissions de réponses et suivi de la progression et de l’expérience (XP).
- Badges et classement des apprenants.
- Outils de gestion pour les formateurs et les administrateurs, ainsi que des signalements d’incidents.

## Technologies

- **Frontend :** React 19, React Router, Vite et Axios.
- **Backend :** Node.js, Express 5 et Knex.
- **Base de données :** PostgreSQL.
- **Authentification :** JWT.

## Prérequis

- Node.js et npm.
- Une instance PostgreSQL accessible.

## Installation et démarrage

Clonez le dépôt :

```bash
git clone https://github.com/ranim240/CyberDash.git
cd CyberDash
```

### 1. Configurer le backend

Créez un fichier `backend/.env` et renseignez les paramètres de votre base de données ainsi qu’un secret JWT :

```dotenv
PORT=3000
DB_HOST=localhost
DB_PORT=5432
DB_NAME=cyberdash
DB_USER=postgres
DB_PASSWORD=votre_mot_de_passe
JWT_SECRET=remplacez_par_un_secret_long_et_aleatoire
```

Les variables `EMAIL_USER` et `EMAIL_PASS` peuvent également être définies si votre configuration utilise les fonctionnalités d’envoi d’e-mails.

Installez les dépendances, appliquez les migrations, puis démarrez l’API :

```bash
cd backend
npm install
npx knex migrate:latest --knexfile knexfile.js
npm run dev
```

L’API écoute par défaut sur `http://localhost:3000`. Son endpoint de vérification est `http://localhost:3000/api/health`.

Pour charger les données de démonstration, le backend fournit aussi la commande suivante :

```bash
npm run seed:all
```

### 2. Configurer le frontend

Dans un autre terminal :

```bash
cd frontend
npm install
```

Par défaut, le frontend communique avec `http://localhost:3000/api`. Pour utiliser une autre URL d’API, créez `frontend/.env` et définissez :

```dotenv
VITE_API_URL=http://localhost:3000/api
```

Lancez l’application en mode développement :

```bash
npm run dev
```

Vite affiche dans le terminal l’adresse locale à ouvrir dans votre navigateur. Pour créer et vérifier le build de production :

```bash
npm run build
npm run preview
```

## Structure du dépôt

```text
CyberDash/
├── backend/
│   └── src/
│       ├── config/       # Configuration de l’environnement et de la base de données
│       ├── migrations/   # Schéma PostgreSQL
│       ├── modules/      # Routes et logique métier de l’API
│       └── seeds/        # Données d’initialisation
└── frontend/
    └── src/
        ├── api/          # Appels à l’API
        ├── components/   # Composants partagés
        ├── pages/        # Écrans de l’application
        └── router/       # Navigation
```

## Scripts utiles

| Dossier | Commande | Description |
| --- | --- | --- |
| `backend` | `npm run dev` | Démarre l’API avec rechargement automatique. |
| `backend` | `npm start` | Démarre l’API. |
| `backend` | `npm run seed:all` | Lance le script de données d’initialisation. |
| `frontend` | `npm run dev` | Démarre le serveur de développement Vite. |
| `frontend` | `npm run build` | Génère le build de production. |
| `frontend` | `npm run lint` | Vérifie le code du frontend avec ESLint. |
| `frontend` | `npm run preview` | Prévisualise le build de production. |

## Licence

Ce projet est distribué sous licence [Apache 2.0](LICENSE).
