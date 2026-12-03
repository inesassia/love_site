# Alliance · Application de rencontres chrétiennes

Application de rencontre pour des relations sérieuses, pensée d'abord pour la sécurité de ses membres.
MVP complet, couvert par des tests automatisés.

## Fonctionnalités

- **Comptes** : inscription et connexion par email et mot de passe (NextAuth). Mots de passe hachés
  avec bcrypt, connexion refusée aux comptes suspendus.
- **Profils** : prénom, âge (18 ans minimum), ville, pays, bio, dénomination, fréquentation de l'église,
  vision du mariage, verset préféré. Jusqu'à 6 photos (5 Mo maximum chacune), stockées sur un service
  compatible S3 (Cloudflare R2, MinIO).
- **Découverte** : profils filtrables par ville, pays, dénomination et âge, sans les comptes suspendus ni
  les profils bloqués.
- **Likes et matchs** : un like mutuel crée un match. La messagerie ne s'ouvre qu'entre deux personnes
  qui ont matché.
- **Sécurité** : signalement et blocage d'un profil, et un espace d'administration pour traiter les
  signalements et suspendre des comptes.
- **Robustesse** : validation des données avec zod, et vérification de la configuration au démarrage
  (l'application refuse de démarrer s'il manque une variable d'environnement).

## Stack

Next.js 14 (App Router) · TypeScript · Prisma · PostgreSQL · NextAuth · zod · stockage S3 · Vitest · Docker

## Tests

17 fichiers de tests Vitest couvrent l'inscription, la connexion, les profils, l'envoi de photos, la
découverte, les likes, la messagerie, la sécurité et l'administration.

```bash
npm test
```

## Lancer en local

Prérequis : Node.js 18 et Docker.

```bash
cp .env.example .env     # puis remplacer les valeurs « change-me »
docker compose up -d     # base PostgreSQL locale
npm install
npx prisma migrate dev
npm run db:seed          # crée le compte administrateur défini dans le .env
npm run dev              # http://localhost:3000
```

## Structure

```
prisma/          schéma (User, Profile, Like, Match, Message, Report, Block), migrations, données initiales
src/app/         pages (inscription, profil, découverte, matchs, administration) et routes d'API
src/lib/         logique métier : auth, profils, découverte, likes, messages, sécurité, stockage
tests/           tests Vitest
```

## Autrice

Ines Assia HOUNKPONOU · [Portfolio](https://ines-hounkponou.vercel.app)
