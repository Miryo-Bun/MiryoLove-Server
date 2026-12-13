# MiryoLove Server

[🇺🇸/🇬🇧 English](README.md) | [🇫🇷 Français](README.fr.md) | [🇷🇺 Русский язык](README.ru.md)

MiryoLove Server est le serveur backend et la base de l'API REST de l'écosystème MiryoLove. Il fournit l'inscription et la connexion aux comptes, les sessions côté serveur, les profils, les conversations, les messages, la persistance PostgreSQL, OAuth Google/Yandex facultatif et le point d'entrée IA authentifié.

Le site web est un projet séparé situé dans `../MiryoLove AI Web`. Le serveur démarre le script Python existant comme runtime local persistant lorsque la première requête IA authentifiée arrive.

## Produits et politique linguistique

Il s'agit de produits distincts :

- **MiryoLove Server** — ce backend et cette API REST.
- **MiryoLove AI Web** — l'application navigateur séparée EN/RU.
- **MiryoLove AI** — la logique Python existante et les poids du modèle prêts à l'emploi dans leurs répertoires séparés.
- **MiryoLove Training** — futur système d'entraînement de modèles, hors de ce projet.

L'anglais est la langue principale du projet et de l'interface. Le russe est la seule autre langue d'interface prise en charge actuellement. L'API ne conserve pas de locale préférée et ne localise pas les messages de réponse.

## Architecture

```text
MiryoLove AI Web
        | HTTPS / API REST avec cookie de session
        v
MiryoLove Server
        +---- Routes et contrôleurs Express
        +---- Contrats des services d'authentification, profil, chat, OAuth et IA
        +---- PostgreSQL via Prisma
        +---- Google OAuth 2.0 / Yandex ID (facultatif)
        +---- Runtime IA Python persistant (script/modèle MiryoLove AI existants)
        +---- API MiryoWiki MediaWiki et récupération Wikipedia russe/anglais
```

La couche HTTP est organisée en routes, contrôleurs, schémas Zod, middlewares, services et contrats de service. Prisma se connecte à PostgreSQL. Le runtime IA démarre paresseusement, charge le modèle une fois par processus et sérialise les requêtes de génération. Le script Python existant recherche MiryoWiki et Wikipedia dans la langue de la question uniquement pour les demandes explicites d'informations encyclopédiques ou actuelles.

## Fonctionnalités implémentées

- Inscription par e-mail/mot de passe, connexion et modification du mot de passe ; les mots de passe sont hachés avec Argon2id et le mot de passe actuel doit être vérifié avant toute rotation.
- Sessions opaques côté serveur dans PostgreSQL, représentées uniquement par un cookie `HttpOnly` `SameSite=Lax`, limité au chemin `/api` et marqué `Secure` en production.
- Lecture et mise à jour du compte courant et du profil.
- Création, liste, lecture, renommage et suppression des conversations appartenant à l'utilisateur.
- Création et consultation des messages dans une conversation possédée.
- OAuth Google et Yandex par code d'autorisation, facultatif.
- Conversation IA authentifiée utilisant le modèle Python existant et l'historique enregistré.
- Récupération MiryoWiki/Wikipedia avec liens d'articles persistés lorsque le texte source a été inclus dans le prompt.
- Références des sources dans une colonne PostgreSQL JSONB nullable.
- Endpoints de santé, validation des requêtes, erreurs JSON, journalisation, limites de débit et documentation OpenAPI/Swagger en développement.

Le point d'entrée public de création de messages n'accepte que le rôle `user`. Les messages `assistant` et `system` ne peuvent être créés que par du code serveur de confiance. Le point d'entrée IA conserve les messages utilisateur et assistant uniquement après une génération réussie.

## Notes de sécurité et données

- La vérification échoue fermée en cas de hachage malformé ou de valeur inattendue.
- Les valeurs d'état OAuth sont comparées en temps constant et sont rejetées si l'état du rappel ou du cookie est absent ou différent.
- Les sessions expirées sont rejetées ; le nettoyage supprime les enregistrements expirés sans toucher aux sessions actives.
- Le déliage d'un fournisseur OAuth respecte la propriété du compte et empêche de supprimer la dernière méthode de connexion disponible lorsqu'aucun mot de passe n'est configuré.
- Les fichiers de phrase secrète de sauvegarde ne doivent pas se trouver dans le répertoire de sauvegarde.
- Le projet ne définit pas de durée automatique de conservation des données utilisateur. Toute période dépassant la durée de stockage configurée doit être approuvée après examen humain.

## Technologies

- Node.js 20.19 ou ultérieur ; Node.js 22 LTS ou ultérieur recommandé.
- TypeScript strict et Express 5.
- PostgreSQL 17 et Prisma ORM 7.
- Zod, Argon2id, `cookie` et sessions opaques côté serveur dont les jetons sont hachés avec HMAC.
- OAuth Google 2.0 et Yandex ID facultatifs.
- Pino, Helmet, CORS avec origine exacte et vérification backend de l'origine, et limites de débit par route.
- Vitest et Supertest ; ESLint et Prettier.
- Swagger UI sur `/docs` et OpenAPI JSON sur `/openapi.json`, uniquement en développement.

## Prérequis

- Node.js 20.19+ et npm.
- PostgreSQL 17, installé localement ou démarré avec Docker Compose.
- Docker Compose est facultatif si un serveur PostgreSQL est déjà disponible.

## Installation et environnement

Depuis la racine du projet :

```sh
npm install
```

Pour un nouveau checkout, copiez le fichier d'environnement exemple uniquement si `.env` n'existe pas déjà :

```sh
cp -n .env.example .env
```

Si `.env` existe déjà, conservez ses valeurs et mettez-le à jour manuellement. Ne remplacez jamais un environnement local fonctionnel à l'aveugle. `.env` est ignoré par Git ; `.env.example` est un modèle et ne doit contenir aucun identifiant réel.

Configurez un `SESSION_SECRET` unique et à haute entropie avant le déploiement. Ne validez pas les mots de passe, URL de base contenant des identifiants, secrets OAuth, valeurs de session ou sauvegardes générées.

Définissez explicitement `DATABASE_URL`. Docker Compose exige aussi un `POSTGRES_PASSWORD` explicite ; le modifier dans `.env` ne fait pas tourner le mot de passe d'un volume PostgreSQL déjà initialisé.

| Variable | Objet |
| --- | --- |
| `NODE_ENV` | `development`, `test` ou `production` ; `development` par défaut. |
| `PORT` | Port HTTP ; `3001` par défaut. |
| `DATABASE_URL` | URL de connexion PostgreSQL. |
| `SESSION_SECRET` | Clé HMAC utilisée pour hacher les jetons de session en base. |
| `SESSION_TTL_DAYS` | Durée de session côté serveur en jours. |
| `CORS_ORIGINS` | Liste séparée par des virgules des origines navigateur autorisées. |
| `FRONTEND_URL` | Cible de redirection après OAuth réussi. |
| `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `GOOGLE_CALLBACK_URL` | Configuration Google OAuth facultative. |
| `YANDEX_CLIENT_ID`, `YANDEX_CLIENT_SECRET`, `YANDEX_CALLBACK_URL` | Configuration Yandex ID facultative. |
| `JSON_BODY_LIMIT` | Taille maximale du corps JSON. |
| `AI_RUNTIME_PYTHON` | Interpréteur Python ; `.venv` de MiryoLove AI par défaut. |
| `AI_RUNTIME_SCRIPT` | Chemin du script `miryolove_ai.py`. |
| `MIRYO_MODEL_PATH` | Répertoire du modèle prêt à l'emploi. |
| `MIRYOWIKI_API`, `MIRYOWIKI_URL` | URL de l'API MiryoWiki et des articles. |
| `AI_RUNTIME_TIMEOUT_MS` | Délai de démarrage/génération ; 20 minutes par défaut. |
| `AI_MAX_PENDING_REQUESTS` | Nombre maximal de générations actives ou en attente par processus ; 5 par défaut. |
| `AI_MAX_NEW_TOKENS` | Limite de jetons générés ; 1700 par défaut. |
| `AI_MAX_INPUT_CHARS` | Taille maximale du message courant ; 12 000 caractères par défaut. |
| `AI_MAX_HISTORY_MESSAGES` | Nombre maximal de messages récents envoyés au runtime ; 32 par défaut. |
| `AI_MAX_SOURCE_CHARS` | Taille maximale par extrait source ; 2400 caractères par défaut. |
| `AI_CONTEXT_TOKENS` | Limite optionnelle du contexte ; `0` utilise `max_position_embeddings`. |
| `AI_TEMPERATURE`, `AI_TOP_P`, `AI_DO_SAMPLE`, `AI_REPETITION_PENALTY` | Paramètres d'échantillonnage du modèle. |
| `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB`, `POSTGRES_PORT` | Paramètres PostgreSQL Compose ; `POSTGRES_PASSWORD` est obligatoire. |

`DATABASE_URL` doit se connecter à PostgreSQL. SQLite et MongoDB ne sont pas pris en charge. N'affichez jamais le contenu de `.env` dans les journaux ou la documentation.

## PostgreSQL avec Docker Compose

La configuration Compose démarre uniquement PostgreSQL et conserve les données dans le volume nommé `miryolove-postgres-data`.

```sh
docker compose up -d
docker compose ps
```

Arrêt sans suppression du volume :

```sh
docker compose down
```

Ne supprimez pas le volume ou le répertoire `postgres-data/` comme nettoyage courant. Toute opération destructive de base ou de volume exige une décision de conservation des données et une sauvegarde vérifiée.

## Prisma et migrations

Générer le client Prisma :

```sh
npm run db:generate
```

Développement local des migrations :

```sh
npm run db:migrate
```

Application de migrations examinées :

```sh
npm run db:deploy
```

Les commandes peuvent modifier le schéma sélectionné par `DATABASE_URL`. Vérifiez toujours la cible et testez les nouvelles migrations sur une base PostgreSQL jetable distincte.

Le schéma définit les utilisateurs, comptes OAuth, sessions, conversations et messages, avec références JSONB facultatives. Il utilise des identifiants UUID, des contraintes uniques, des clés étrangères en cascade, des enums PostgreSQL et des index pour les sessions expirées, les conversations et les messages.

## Exécution et compilation

Serveur de développement avec surveillance des fichiers :

```sh
npm run dev
```

Compilation puis démarrage :

```sh
npm run build
npm start
```

L'application écoute sur `PORT` (`3001` par défaut). `/health` indique l'état du service et `/health/db` vérifie PostgreSQL. Le serveur n'applique pas les migrations automatiquement au démarrage.

## Tests et qualité

```sh
npm test
npm run lint
npm run format:check
npx prisma validate
docker compose config --quiet
```

Les tests HTTP utilisent des doubles de services en mémoire pour l'authentification, la validation, la propriété, l'état OAuth et les erreurs ; le hachage des mots de passe est testé séparément. Pour les tests d'intégration PostgreSQL, utilisez une instance jetable dédiée.

## OAuth facultatif

### Google

1. Créez un client OAuth 2.0 Web et configurez son écran de consentement.
2. Enregistrez `http://localhost:3001/api/auth/google/callback`.
3. Configurez `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` et `GOOGLE_CALLBACK_URL`.
4. Démarrez le flux avec `GET /api/auth/google`.

### Yandex ID

1. Inscrivez une application OAuth dans Yandex ID.
2. Enregistrez `http://localhost:3001/api/auth/yandex/callback`.
3. Configurez `YANDEX_CLIENT_ID`, `YANDEX_CLIENT_SECRET` et `YANDEX_CALLBACK_URL`.
4. Démarrez le flux avec `GET /api/auth/yandex`.

Le serveur utilise une protection par cookie HTTP-only à état court, mais ne conserve pas les jetons d'accès des fournisseurs.

## API REST

Toutes les erreurs JSON utilisent cette forme :

```json
{ "error": { "code": "ERROR_CODE", "message": "Message lisible." } }
```

Les routes authentifiées utilisent le cookie HTTP-only `miryolove_session`. Le serveur n'émet pas de jeton bearer au frontend.

| Méthode | Chemin | Authentification | Comportement |
| --- | --- | --- | --- |
| `GET` | `/health` | Non | État du service. |
| `GET` | `/health/db` | Non | Vérification PostgreSQL. |
| `POST` | `/api/auth/register` | Non | Inscrire un utilisateur et démarrer une session. |
| `POST` | `/api/auth/login` | Non | Se connecter. |
| `POST` | `/api/auth/logout` | Oui | Révoquer la session et effacer le cookie. |
| `GET` | `/api/auth/me` | Oui | Obtenir l'utilisateur courant. |
| `GET` | `/api/users/me` | Oui | Lire le profil courant. |
| `PATCH` | `/api/users/me` | Oui | Modifier le nom affiché et/ou l'URL HTTPS de l'avatar. |
| `DELETE` | `/api/users/me` | Oui | Supprimer le compte authentifié. |
| `POST` | `/api/chats` | Oui | Créer une conversation. |
| `GET` | `/api/chats` | Oui | Lister les conversations de l'utilisateur. |
| `GET`/`PATCH`/`DELETE` | `/api/chats/:chatId` | Oui | Lire, renommer ou supprimer une conversation possédée. |
| `POST`/`GET` | `/api/chats/:chatId/messages` | Oui | Ajouter ou lister les messages d'une conversation possédée. |
| `POST` | `/api/ai/chat` | Oui | Générer une réponse locale et retourner les sources réellement utilisées. |

Corps attendus :

- Inscription : `email`, `password` (12–128 caractères) et `displayName` (1–80 caractères).
- Connexion : `email` et `password`.
- Mise à jour du profil : `displayName` et/ou `avatarUrl` utilisant HTTPS.
- Création de conversation : `title` facultatif (1–200 caractères).
- Création de message : `role: "user"` et `content` non vide jusqu'à 100 000 caractères.
- Requête IA : `chatId` possédé (UUID) et `message` jusqu'à 12 000 caractères.

Les recherches de conversations et les mutations sont limitées au propriétaire authentifié. La suppression d'une conversation supprime ses messages grâce à la relation de base configurée.

## Authentification et sécurité

- Les mots de passe sont hachés avec Argon2id. La connexion ne distingue pas un e-mail inconnu d'un mot de passe incorrect.
- Les jetons de session sont aléatoires et opaques ; PostgreSQL ne conserve que leur empreinte HMAC.
- Les cookies de session sont `HttpOnly`, `SameSite=Lax`, limités au chemin `/api` et marqués `Secure` en production.
- CORS utilise les origines configurées avec exactitude ; une origine non autorisée est rejetée.
- Helmet ajoute les en-têtes de sécurité. Les corps, paramètres de chemin, paramètres de requête et taux sont limités ou validés.
- Les erreurs ne retournent ni traces de pile ni détails de connexion à la base.
- Le port PostgreSQL Compose est lié à localhost par défaut.

Avant une mise en production, utilisez HTTPS, un secret unique à haute entropie issu d'une configuration sécurisée, des origines exactes approuvées, des identifiants PostgreSQL sécurisés et des procédures de sauvegarde/conservation examinées.

## Runtime IA MiryoLove et récupération

Le backend démarre `../MiryoLove AI/miryolove_ai.py` dans un processus Python persistant lors de la première requête IA authentifiée. Il charge le modèle depuis `/mnt/Tears/MiryoLove AI/Qwen/miryo_merged_7b` une seule fois et sérialise les générations. `AI_MAX_PENDING_REQUESTS` limite les requêtes actives et en attente par processus ; les requêtes excédentaires reçoivent `503 AI_RUNTIME_BUSY`.

Le service vérifie la propriété de la conversation avant de charger jusqu'à 32 messages antérieurs. Le prompt complet utilise la limite de contexte du modèle de 32 768 jetons ; l'historique le plus ancien est supprimé en premier, puis les extraits sources sont réduits ou retirés.

L'assistant répond aux questions générales, à la programmation, Linux, aux bases de données, aux sciences, à l'histoire, aux traductions, à l'apprentissage et aux discussions de projet. Il détecte le russe ou l'anglais à partir du message courant. La récupération de connaissances est limitée aux questions explicitement encyclopédiques ou actuelles.

Le runtime n'expose ni outils de modèle, ni SQL arbitraire, ni accès direct au système de fichiers. La réinitialisation des mots de passe et le streaming des jetons ne sont pas implémentés.

## Structure du projet

```text
src/
  config/        Configuration, journaux, client Prisma
  controllers/   Gestionnaires HTTP
  docs/          Document OpenAPI
  middleware/    Authentification, limites de débit, erreurs, journalisation
  routes/        Routes d'authentification, profils et conversations
  schemas/       Schémas Zod
  services/      Authentification, OAuth, profils, chats, frontière IA
  types/         Contrats de service et types Express
  utils/         Cookies, erreurs, validation, hachage des mots de passe
  app.ts         Composition de l'application Express
  server.ts      Cycle de vie HTTP et santé PostgreSQL
prisma/
  schema.prisma
  migrations/
tests/
docs/             Sécurité, confidentialité, sauvegarde et exploitation
scripts/backup.sh Sauvegarde PostgreSQL/source locale chiffrée
```

## Versions linguistiques de la documentation

- Anglais : [README.md](README.md)
- Français : [README.fr.md](README.fr.md)
- Russe : [README.ru.md](README.ru.md)
