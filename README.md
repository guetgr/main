Memorizz Duo — MVP (Next.js + Tailwind)

Memorizz Duo est une mini-app mobile-first qui combine la mécanique de révision par cartes façon Memory Box (SRS) avec une boucle ludique inspirée de Duolingo (XP, série quotidienne, cœurs).

UI moderne : Tailwind CSS.

Architecture moderne : Next.js App Router (14), TypeScript, composants isolés.

Déploiement ultra simple : pensé pour Vercel.

Persistance locale : localStorage (XP, série, cœurs, états SRS).

🚀 Démarrage rapide
# 1) Installer
npm i

# 2) Lancer en dev
npm run dev

# 3) Build de prod (optionnel)
npm run build && npm start


Pré-requis : Node.js ≥ 18.

🧱 Stack & Principes

Framework : Next.js 14 (App Router)

Langage : TypeScript strict

UI : Tailwind CSS (mobile-first)

Persistance : localStorage (MVP)

PWA minimal : public/manifest.json + icône (ajout d’un service worker possible)

🗂️ Arborescence
memorizz-duo/
├─ app/
│  ├─ learn/page.tsx       # Écran d’entraînement (cartes)
│  ├─ layout.tsx           # Shell, header, PWA, styles globaux
│  ├─ page.tsx             # Accueil (parcours + unités)
│  └─ globals.css          # Tailwind + utilitaires
├─ components/
│  ├─ Header.tsx           # XP / Série / Cœurs
│  ├─ LearnCard.tsx        # Carte d’apprentissage + grading
│  ├─ ProgressBar.tsx      # Barre de progression
│  └─ UnitGrid.tsx         # Grille d’unités (parcours)
├─ lib/
│  ├─ data.ts              # Jeux de cartes (contenu) + unités
│  ├─ srs.ts               # Moteur SRS simplifié (SM-2 light)
│  └─ useLocalStorage.ts   # Hook générique (si besoin)
├─ public/
│  └─ manifest.json        # PWA (icône, couleurs, standalone)
├─ next.config.mjs
├─ package.json
├─ postcss.config.js
├─ tailwind.config.ts
└─ tsconfig.json

🧠 Mécanique SRS (simplifiée)

Chaque carte possède un intervalle (jours) et un ease.

Les actions Encore / Bien / Facile ajustent l’intervalle et le “due”.

Encore décrémente un cœur, Bien/Facile donnent des XP.

Une série (streak) est incrémentée quand tu travailles un nouveau jour.

Objectif du MVP : comportement prévisible et modifiable facilement. Le moteur peut être remplacé par un SRS plus avancé plus tard.

✍️ Modifier le contenu (cartes/units)

Tout se passe dans lib/data.ts.

export const cards = [
  { id: 'u1c1', unitId: '1', front: 'Bonjour', back: 'Hello', hint: 'salutation' },
  // ...
]


unitId regroupe les cartes par unité.

Ajoute/modifie unitTitles pour nommer les unités.

progress() se base sur l’intervalle stocké en local.

📦 Déploiement sur Vercel

Créer un repo GitHub et y pousser le projet :

git init
git add -A
git commit -m "feat: MVP Memorizz Duo"
git branch -M main
git remote add origin git@github.com:<USERNAME>/<REPO>.git
git push -u origin main


Importer le projet sur Vercel : New Project → sélectionner le repo → Deploy.

Aucune variable d’environnement n’est requise pour ce MVP.

🛠️ Scripts NPM

dev – Next en mode développement

build – Build de production

start – Serveur de prod

lint – (slot dispo si tu ajoutes ESLint)

🧼 Réinitialiser les données (tests)

Dans la console du navigateur :

localStorage.clear();
localStorage.length; // doit renvoyer 0


Ou ajoute un bouton Reset dans l’app (optionnel) qui :

vide localStorage,

supprime les caches PWA,

désenregistre les Service Workers,

recharge la page.

(Je peux te commiter le composant prêt à l’emploi sur demande.)

🔮 Roadmap (suggestions)

Auth + Sync Cloud (Supabase/Prisma) pour multi-devices.

Éditeur de cartes (création, import CSV/Anki).

Types de cartes : QCM, cloze, image→réponse, audio→réponse.

Game feel : ligues, quêtes quotidiennes, boutiques de cœurs, bonus de série.

A/B testing : barèmes XP, pénalités, réglages SRS.

i18n, thèmes clair/sombre, accessibilité renforcée.

🤝 Contribuer

Fork → branche (feat/...).

Commits clairs (Conventional Commits bienvenus).

PR avec description concise + capture si UI.

📄 Licence

MIT — ajoute un fichier LICENSE si tu veux la publier publiquement.
(Dis-moi si tu préfères une autre licence, je l’ajoute.)

📬 Support

Problème, bug, idée ? Issues sur GitHub.

Tu veux une intégration Supabase et un éditeur de cartes ? Je te mets la PR clé en main.