# Portfolio & Blog — Pierre Tchinda

Portfolio bilingue (FR/EN) pour un développeur web et analyste sécurité : sections projets,
compétences, certifications, blog, passions, CV interactif imprimable et assistant IA.

## Stack

- **Frontend** : React 19, TypeScript, Vite 6, Tailwind CSS 4, lucide-react, motion.
- **Backend** : Express 4, SQLite (`better-sqlite3`), Nodemailer (optionnel), Google GenAI (optionnel).
- **Tests** : `node:test` via `tsx` (aucun framework supplémentaire).

> Node.js **22** est recommandé : plusieurs dépendances (`better-sqlite3`, `@google/genai`,
> `@vitejs/plugin-react`) déclarent Node ≥ 20/22.

## Démarrage

```bash
npm ci
cp .env.example .env.local   # puis renseigner les clés utiles
npm run dev                  # http://localhost:3000
```

Sans `GEMINI_API_KEY`, l'assistant répond en mode dégradé et l'interface l'indique
(`simulated: true`). Sans SMTP, les messages du formulaire sont quand même enregistrés en SQLite.

## Scripts

| Script | Description |
|---|---|
| `npm run dev` | Serveur Express + middleware Vite (HMR) |
| `npm run build` | Build frontend + bundle du serveur dans `dist/` |
| `npm run build:pages` | Build frontend seul (GitHub Pages) |
| `npm run build:server` | Bundle du serveur seul |
| `npm start` | Lance `dist/server.cjs` |
| `npm run lint` | Vérification des types (`tsc --noEmit`) |
| `npm test` | Suite de tests API (`tests/api.test.ts`) |

## Configuration

Toutes les variables sont documentées dans [`.env.example`](.env.example). Les plus importantes :

| Variable | Rôle |
|---|---|
| `GEMINI_API_KEY`, `GEMINI_MODEL` | Assistant IA (mode dégradé si absente) |
| `ADMIN_KEY` | Clé `x-admin-key` requise pour `POST /api/blog` (403/503 sinon) |
| `ALLOWED_ORIGINS` | Origines autorisées par CORS (`,`-séparées) |
| `DATA_DIR`, `DATABASE_PATH` | Emplacement du fichier SQLite (dossier `data/`, ignoré par Git) |
| `VITE_API_BASE` | URL de l'API au build quand le frontend est sur GitHub Pages |
| `SMTP_*`, `CONTACT_TO_EMAIL` | Transfert des messages du formulaire par email |
| `API_ONLY`, `PORT` | Mode backend seul et port d'écoute |

Le formulaire de contact enregistre chaque message en SQLite et ajoute un honeypot
(champ `website` invisible) en plus du rate limiting serveur.

## Déploiement

- **Frontend** : le workflow [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml)
  publie `dist/` sur GitHub Pages à chaque push sur `Site`. Définir la variable Actions
  `VITE_API_BASE` pour pointer vers l'API.
- **Backend** : déployer le serveur avec `npm run build && npm start` sur un hébergeur Node
  avec stockage persistant, puis `API_ONLY=true` si le frontend est servi ailleurs.

## Structure

```
server.ts                 API Express, AI, blog, contact
src/db.ts                 Schéma et requêtes SQLite
src/LanguageContext.tsx   Traductions FR/EN et données (projets, certifications)
src/components/           Composants React (Navbar, Hero, Projects, Certifications, CVPage…)
src/profil.jpg            Ancien portrait (hero + CV)
src/T2.0.png              Ancien logo (favicon, copié dans public/)
certif/                   Anciennes captures des certifications
proj/                     Anciennes captures du projet LocalMweet
src/certification/        Preuves et PDF des certifications Coursera
docs/cv/                  CV PDF FR/EN
tests/api.test.ts         Tests des routes publiques et admin
upDate.md                 Journal d'audit et de correctifs
```

## Sources des données

Les projets, certifications et liens sociaux sont codés dans `src/LanguageContext.tsx` et
`src/components/`. Les images affichées (`src/profil.jpg`, `src/T2.0.png`, `certif/*.png`,
`proj/localMweet-*.png`) sont celles de l'ancienne branche `master`, restaurées telles quelles.
La description de LocalMweet est indicative et peut être affinée. Les PDF de `docs/cv/` ont été
générés avant les dernières mises à jour du CV interactif : régénérez-les depuis la page CV
(impression « Enregistrer au format PDF ») si vous voulez des fichiers parfaitement à jour.
