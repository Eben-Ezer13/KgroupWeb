# KGROUP SALES PERFORMANCE PLATFORM

A premium, responsive sales-team management dashboard for **KGROUP PARFUMERY** —
frontend in **pure HTML5, CSS3 and Vanilla JavaScript** (no frameworks, no bundler),
backed by a small **Express API on Neon PostgreSQL**.

> Design language: Stripe × Notion × Linear × Apple — white + emerald `#0B7A4B`,
> glassmorphism, soft shadows, smooth animations.

## ▶️ Run it

**Preview the UI** — open `login.html` in a browser. With no API reachable the app
runs on the sample data in `data.js`, exactly as before.

**Run it for real** — needs Node 18+ and a Neon database:

```bash
npm install
cp .env.example .env      # add DATABASE_URL + JWT_SECRET
npm run db:migrate        # create the schema on Neon
npm start                 # http://localhost:3000/login.html
```

Full runbook: [`MIGRATION-NEON.md`](MIGRATION-NEON.md).

```
kgroup-platform/
├── index.html          # entry → redirects to login
├── login.html          # split-screen auth (brand hero + form)
├── register.html       # invite acceptance (salespersons)
├── reset-password.html # set a new password from an emailed link
├── dashboard.html      # Administrator dashboard
├── salesperson.html    # Salesperson (gamified) dashboard
├── salespersons.html   # Team management table
├── sales.html          # New preorder form
├── orders.html         # Commandes: sales history per salesperson + pre-orders
├── ranking.html        # Rankings + animated podium
├── challenges.html     # Challenges + rewards + leaderboard
├── formation.html      # Sales training: lessons, quizzes, badges
├── training-content.js # Training material (Jour 1 & Jour 2)
├── training.css        # Styles for the training section
├── clients.html        # CRM: portefeuille client + anniversaires
├── remuneration.html   # Admin: commissions, bonus, cloture mensuelle
├── crm.css             # Styles CRM + remuneration
├── reports.html        # Analytics, charts, exports, print
├── guide-commandes.html# In-app visual guide: sales, pre-orders, exports
├── guide.css           # Styles for the visual guide (annotated screen mock-ups)
├── style.css           # Full design system (tokens, glass, dark mode, responsive)
├── data.js             # Sample data (window.KG) — used when no API is reachable
├── api.js              # Browser client: KGAuth, KGDB, KGPreorders, KGData.hydrate()
├── exports.js          # PDF / XLSX / CSV files built in the browser, no library
├── dashboard.js        # App engine: layout, charts, counters, modals, toasts, tables
├── server/             # Express API — the only holder of DATABASE_URL
│   ├── app.js          #   routes, CORS, static allow-list, error handling
│   ├── db.js           #   Neon connection pool (pg)
│   ├── auth.js         #   bcrypt + JWT sessions (replaces Supabase Auth)
│   ├── policies.js     #   the RLS rules, enforced server-side
│   ├── crm.js          #   phone / birthdays / WhatsApp / compensation
│   ├── sales.js        #   rep attribution, client resolution, apply_sale() mirror
│   └── routes/         #   auth, data, training, clients, payroll, reminders, preorders
├── db/schema*.sql      # Neon schema: base, CRM, pre-orders (applied in that order)
├── scripts/            # migrate, check, smoke-test, import, lint, build
├── tests/              # 118 tests — run with `npm test`
├── api/index.js        # the same Express app, as a Vercel serverless function
├── legacy/             # retired Supabase files, kept for reference only
└── assets/{images,icons}
```

## ✨ Features

- **Reusable shell** — the sidebar + topbar are injected from `dashboard.js`
  onto any page marked `<body data-app data-page="…">`. Zero markup duplication.
- **Canvas charts** — animated line, bar, donut & sparkline charts drawn from
  scratch (no chart library).
- **Gamification** — levels, XP bars, badges, circular target rings, podium.
- **Dark mode** — persisted, palette-aware (charts redraw on toggle).
- **Bilingual (EN / FR)** — language switch in the top bar (`data-i18n`), persisted;
  covers the nav, top bar, and page headers. Extend `DICT` in `dashboard.js` to add
  languages or strings.
- **Live, real data** — when the API is configured, the sales-performance charts,
  KPIs, Top 10 and monthly-target are all derived from actual admin-entered sales
  (12-month + weekly series built in `hydrate()`), with empty states when there's
  nothing yet. No prebuilt numbers.
- **Interactivity** — animated counters, sortable/filterable/paginated tables,
  live search, modals, toasts, notification dropdown, collapsible sidebar.
- **Fully responsive** — desktop → tablet → mobile with an off-canvas sidebar.
- **Installable PWA** — install KGROUP from a supported mobile browser and
  launch it from the phone's home screen. The offline shell never caches API
  responses or links containing invitation/reset tokens.
- **CRM clients** — chaque vente rattache automatiquement un client par son
  numero de telephone (normalise, unique par equipe : aucun doublon). Fiche
  client avec historique d'achats, total depense et commercial responsable;
  langue, consentement WhatsApp et alertes modifiables depuis la fiche.
- **Anniversaires** — detection J-1 et jour J en heure **Africa/Casablanca**
  (29 fevrier gere), rappels automatiques horaires et **idempotents**, et un
  bouton **WhatsApp** qui pre-remplit un message personnalise sans jamais
  l'envoyer.
- **Remuneration** — salaire fixe + commissions (Art. 3) + bonus mensuel
  (Art. 4), calcule depuis les ventes reelles et remis a jour a chaque vente.
  Vue commerciale, vue administrateur, historique, et cloture mensuelle qui
  **fige** les montants avec les parametres en vigueur.
- **Suivi des ventes** — historique complet des ventes, filtrable par commercial, par
  période et par recherche, avec une synthèse par commercial (ventes, unités,
  CA, commission, précommandes en attente). Une vente saisie depuis le compte
  d'un commercial mais créditée à un autre est signalée, et l'administrateur
  la réattribue en un clic — statistiques comprises. Le serveur crédite
  toujours un commercial de ses propres ventes.
- **Précommandes** — acompte et date de livraison prévue, puis progression
  `pending → delivered → paid → validated`. La vente est créée uniquement
  après confirmation de la remise au client et du paiement complet. La
  commission est calculée côté serveur et figée à la validation; un journal
  d'audit est consultable par les administrateurs. Les ventes directes par
  `POST /api/sales` sont désactivées.
- **Exports PDF / Excel / CSV** — sur Suivi des ventes, Rémunération (dont un relevé
  par commercial), Rapports et le tableau de bord. Fichiers produits dans le
  navigateur par `exports.js` : PDF en polices standard, XLSX Office Open XML
  (nombres et dates typés, totaux en formules), CSV UTF-8 « ; » pour Excel.
- **Formation commerciale** — the two Kgroup training days (univers olfactif,
  stratégie de vente) as readable lessons, each closed by a quiz. Quizzes are
  **graded server-side**, so the browser never sees the answer key and a score
  cannot be forged. Passing awards a badge (👃 Expert Olfactif, 💼 Vendeur
  Confirmé, 🏅 Diplômé Kgroup) and notifies the team's administrators, who get a
  per-member progress table on the same page.
- **Messagerie d'équipe** — salon de groupe et conversations privées séparées,
  mentions, réponses contextuelles et notifications ciblées; les échanges restent
  isolés par équipe. Les messages sont textuels (sans pièces jointes ni partage
  de liens, annonces ou échéances).
- **Clôture de paie** — transitions monotones `CLOTURE → VALIDEE → PAYEE`;
  les paramètres et montants restent figés, et chaque étape publie au plus une
  annonce persistante par équipe et par mois.

## 🔐 Two modes

**Demo mode** — works instantly for local previews. Open the HTML directly or
run locally without a database: any credentials log in and data comes from
`data.js`. Hosted deployments never authenticate with demo credentials or show
sample accounts when the API is unavailable.

**Real accounts (Neon)** — genuine authentication and a cloud database with
three roles:

- **Admins** self-register on `login.html` and own a team.
- **Salespersons** can self-register through the reusable **team access link** an
  admin copies from the Salespersons page (`register.html?join=SIGNED_CODE`). The
  account and salesperson record are linked to the shared company team automatically.
  Existing accounts can sign in through the same link to reconnect. Personal,
  single-use invitations remain available when an admin adds an individual row.
- **Client-relations staff** (`relation_client`) see the team's client portfolio
  without access to payroll or administration.

Role-based routing, navigation, and page guards are enforced in the browser, and
the same rules are enforced again server-side in
[`server/policies.js`](server/policies.js) — which is where the old Row Level
Security policies now live. Every registered sale rolls up **live** via a database
trigger (`apply_sale()`): the rep's units, revenue, XP, level and badges update,
and because rankings derive from revenue, the leaderboards move too.

## 🔌 Data architecture

```
Frontend (HTML/CSS/JS)
      |  fetch('/api/...') + httpOnly session cookie
      v
Express API (server/)        <-- the only holder of DATABASE_URL
      |  parameterised SQL (pg)
      v
Neon PostgreSQL
```

- `data.js` → `window.KG` holds the sample data and app config.
- `api.js` → auth (`KGAuth`), database API (`KGDB`), and `KGData.hydrate()` which
  overlays live DB rows onto `window.KG` before each page renders — so the page
  code never changed, it just reads live data when the API is reachable.
- `server/` → the API. It holds the connection string; the browser never sees it.

Why an API layer at all: a Supabase anon key is meant to be public, with the
database enforcing access through RLS. A Neon `DATABASE_URL` is a database
password, so it can only live on a server. See
[`MIGRATION-NEON.md`](MIGRATION-NEON.md) §1.

## 🧪 Checks

```bash
npm run lint      # syntax, secret scan, no stale Supabase wiring
npm run build     # page wiring, asset resolution, server modules load
npm test          # tests: routes, auth, permissions, quiz, CRM, remuneration, orders, exports
npm run e2e:crm   # parcours CRM complet contre Neon (serveur demarre)
npm run db:check  # schema + row counts on Neon
npm run db:smoke  # CRUD, constraints, transactions, triggers on Neon
npm run team:join -- <new-admin-email> <existing-admin-email> --apply  # share one team between admins
```

## 🚀 Deploy

**Vercel** (current setup) — `vercel.json` builds `dist/`, publishes it on the
CDN and routes `/api/*` to the Express app through `api/index.js`. Set
`DATABASE_URL`, `JWT_SECRET`, `APP_URL` and `NODE_ENV=production` in
**Settings → Environment Variables**. Step-by-step guide: [`DEPLOY.md`](DEPLOY.md).

The app reads its database from `DATABASE_URL` **only** — do not add a hosting
provider's database integration, it would provision a second, empty database.

**Any Node host** (Render, Railway, Fly, a VPS) — `npm start` serves the API and
the pages on one origin. Same variables, plus `NODE_ENV=production`.

Deployment details, including hosting the API separately from the pages, are in
[`MIGRATION-NEON.md`](MIGRATION-NEON.md) §8.

### Install on a phone

The PWA requires HTTPS (localhost is supported for development). On Android,
open KGROUP in Chrome and use the **Install** prompt or the browser menu. On
iPhone/iPad, open the site in Safari, tap **Share**, then **Add to Home Screen**.
The installed app shell can open offline, but sign-in and live data still need
an internet connection.

