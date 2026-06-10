# ✈️ TripPool — Shared Trip Wallet

> Manage shared trip money with friends. Pool contributions, track expenses in real time, and settle up automatically.

![TripPool](https://img.shields.io/badge/Next.js-14-black?logo=next.js) ![Supabase](https://img.shields.io/badge/Supabase-PostgreSQL-green?logo=supabase) ![Vercel](https://img.shields.io/badge/Deployed-Vercel-black?logo=vercel) ![PWA](https://img.shields.io/badge/PWA-Installable-blue)

---

## 📱 Features

| Feature | Description |
|---|---|
| 🔐 **Auth** | Google + Email login, persistent sessions |
| 💰 **Trip Wallet** | Shared pool, contributions, live balance |
| 🧾 **Expense Tracking** | 7 categories, paid-by, date, notes, bill upload |
| 🤝 **Auto-Settle** | Min-cash-flow algorithm for settlement suggestions |
| 📊 **Reports** | Category pie, daily bar, member contribution charts |
| 📤 **Export** | PDF, Excel, CSV export |
| ⚡ **Realtime** | Supabase realtime sync — all members see changes instantly |
| 🔔 **Push Notifications** | Web Push for new expenses, low budget, member joins |
| 📲 **PWA** | Installable on iPhone, Android, Desktop |
| 🌙 **Dark Mode** | Full dark-first design |
| 🔗 **Invite Links** | WhatsApp-shareable invite codes |

---

## 🗂️ Folder Structure

```
trippool/
├── public/
│   ├── manifest.json          # PWA manifest
│   ├── sw-push.js             # Service worker (push notifications)
│   └── icons/                 # App icons (generate with scripts/generate-icons.js)
│
├── src/
│   ├── app/                   # Next.js App Router
│   │   ├── page.tsx           # Landing / root redirect
│   │   ├── layout.tsx         # Root layout (fonts, PWA, providers)
│   │   ├── dashboard/         # Home dashboard
│   │   ├── trips/             # All trips list
│   │   ├── trip/[id]/         # Trip detail (tabs: overview, expenses, pool, settle, timeline, reports)
│   │   ├── join/[code]/       # Invite link handler
│   │   ├── profile/           # User profile + notification prefs
│   │   ├── notifications/     # Activity notifications
│   │   └── api/               # API routes
│   │       ├── trips/
│   │       ├── expenses/
│   │       ├── contributions/
│   │       ├── settlements/
│   │       ├── members/
│   │       └── push/
│   │
│   ├── components/
│   │   ├── auth/              # LandingPage (sign up / sign in)
│   │   ├── layout/            # AppShell (header + bottom nav)
│   │   ├── providers/         # SupabaseProvider (auth context)
│   │   └── trip/              # All trip components
│   │       ├── TripCard.tsx
│   │       ├── TripOverview.tsx
│   │       ├── ExpensesList.tsx
│   │       ├── ContributionsList.tsx
│   │       ├── SettlementView.tsx
│   │       ├── TimelineView.tsx
│   │       ├── ReportsView.tsx
│   │       ├── InviteSheet.tsx
│   │       ├── CreateTripModal.tsx
│   │       ├── AddExpenseModal.tsx
│   │       └── AddContributionModal.tsx
│   │
│   ├── lib/
│   │   ├── supabase.ts        # Supabase client factory
│   │   ├── utils.ts           # Formatters, calculators, category config
│   │   └── export.ts          # PDF, Excel, CSV export
│   │
│   ├── types/
│   │   └── index.ts           # All TypeScript types
│   │
│   └── styles/
│       └── globals.css        # Tailwind + custom CSS
│
├── supabase/
│   └── migrations/
│       ├── 001_initial_schema.sql   # Full DB schema + RLS + triggers
│       └── 002_seed_data.sql        # SQL seed (alternative to npm run db:seed)
│
├── scripts/
│   ├── seed.js                # Node seed script (creates demo users + Goa trip)
│   └── generate-icons.js      # PWA icon generator
│
├── next.config.js             # Next.js + PWA config
├── tailwind.config.js         # Tailwind + custom design tokens
├── vercel.json                # Vercel deployment config
└── .env.local.example         # Environment variables template
```

---

## 🚀 Setup Guide

### Prerequisites
- Node.js 18+
- A [Supabase](https://supabase.com) account (free tier works)
- A [Vercel](https://vercel.com) account (free tier works)

---

### Step 1 — Clone & Install

```bash
git clone https://github.com/yourname/trippool.git
cd trippool
npm install
```

---

### Step 2 — Create Supabase Project

1. Go to [supabase.com](https://supabase.com) → New Project
2. Name it `trippool`, choose a region close to your users (e.g. `ap-south-1` for India)
3. Set a strong database password and save it

---

### Step 3 — Run Database Migrations

1. In your Supabase dashboard, go to **SQL Editor**
2. Paste and run `supabase/migrations/001_initial_schema.sql`
3. This creates all tables, RLS policies, triggers, and realtime subscriptions

---

### Step 4 — Enable Google OAuth (optional)

1. Supabase Dashboard → Authentication → Providers → Google → Enable
2. Go to [console.cloud.google.com](https://console.cloud.google.com)
3. Create a project → Credentials → OAuth 2.0 Client ID
4. Add your domain to Authorized redirect URIs:
   - `https://your-project.supabase.co/auth/v1/callback`
   - `http://localhost:3000/auth/callback` (for dev)
5. Paste Client ID + Secret into Supabase Google provider settings

---

### Step 5 — Set Environment Variables

```bash
cp .env.local.example .env.local
```

Fill in `.env.local`:

```env
# From Supabase → Settings → API
NEXT_PUBLIC_SUPABASE_URL=https://xxxxx.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
SUPABASE_SERVICE_ROLE_KEY=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...

# Your app URL
NEXT_PUBLIC_APP_URL=http://localhost:3000

# Generate VAPID keys for push notifications:
# npx web-push generate-vapid-keys
NEXT_PUBLIC_VAPID_PUBLIC_KEY=BExxx...
VAPID_PRIVATE_KEY=xxx...
VAPID_EMAIL=mailto:you@example.com
```

---

### Step 6 — Generate App Icons

```bash
npm install canvas   # one-time dev dep
node scripts/generate-icons.js
```

Or use [realfavicongenerator.net](https://realfavicongenerator.net) and place icons in `public/icons/`.

---

### Step 7 — Seed Demo Data

```bash
npm run db:seed
```

This creates 3 demo users and the full Goa Trip example:

| Email | Password |
|-------|----------|
| mahe@trippool.demo | TripPool@2024 |
| mouni@trippool.demo | TripPool@2024 |
| rahul@trippool.demo | TripPool@2024 |

---

### Step 8 — Run Locally

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000)

---

## 📦 Deployment — Vercel

### Option A — Vercel CLI

```bash
npm install -g vercel
vercel login
vercel --prod
```

### Option B — GitHub Integration

1. Push your code to GitHub
2. Go to [vercel.com](https://vercel.com) → New Project → Import your repo
3. Set the framework to **Next.js** (auto-detected)
4. Add all environment variables from `.env.local` in the Vercel dashboard
5. Deploy!

### After Deployment

Update these values:
- `NEXT_PUBLIC_APP_URL` → your Vercel domain (e.g. `https://trippool.vercel.app`)
- Supabase Authentication → URL Configuration → Site URL → your Vercel domain
- Supabase Authentication → Redirect URLs → add `https://your-domain/auth/callback`
- Google OAuth → Authorized redirect URIs → add `https://your-project.supabase.co/auth/v1/callback`

---

## 🗄️ Database Schema

```
profiles          — user profiles (extends auth.users)
trips             — trip records with invite codes
trip_members      — user ↔ trip membership (owner/member roles)
contributions     — money added to pool
expenses          — expenses charged against pool
expense_splits    — per-member split of each expense
settlements       — recorded/paid settlement transactions
activities        — activity feed / timeline
push_subscriptions — Web Push subscription endpoints
```

### Key Design Decisions

- **RLS everywhere** — all tables secured at DB level; users only see data for trips they're members of
- **Auto-triggers** — owner auto-added as member on trip creation; profile auto-created on signup
- **Realtime** — contributions, expenses, settlements, activities tables all published to Supabase Realtime channel
- **Invite codes** — 6-byte random hex, unique per trip, URL-safe

---

## 🧮 Settlement Algorithm

TripPool uses a **minimum-cash-flow** algorithm:

1. Calculate each member's **net balance** = contributed − fair share of total expenses
2. Separate members into creditors (balance > 0) and debtors (balance < 0)
3. Use a greedy two-pointer approach to match debtors to creditors with minimum transactions
4. Display as: `"Rahul pays Mahe ₹X"`

This always produces the fewest possible transactions to settle all debts.

---

## 📊 Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | Next.js 14 (App Router) + TypeScript |
| Styling | Tailwind CSS + custom design tokens |
| Backend | Next.js API Routes (serverless) |
| Database | Supabase PostgreSQL |
| Auth | Supabase Auth (Google + Email) |
| Realtime | Supabase Realtime (WebSocket) |
| Charts | Recharts |
| Export | jsPDF + jsPDF-AutoTable + SheetJS (xlsx) |
| Push | Web Push + VAPID |
| PWA | next-pwa (Workbox) |
| Deployment | Vercel |

---

## 📲 PWA Installation

### iPhone (Safari)
1. Open the app in Safari
2. Tap the Share button → **Add to Home Screen**
3. Name it "TripPool" → Add

### Android (Chrome)
1. Open the app in Chrome
2. Tap the menu (⋮) → **Add to Home Screen** / **Install App**
3. Tap Install

### Desktop (Chrome/Edge)
1. Look for the install icon in the address bar
2. Click → Install

---

## 🔔 Push Notifications Setup

Push notifications require VAPID keys:

```bash
npx web-push generate-vapid-keys
```

Copy the output into `.env.local`. Users will be asked to grant notification permission in the Notifications tab.

---

## 🎨 Design System

| Token | Value | Usage |
|-------|-------|-------|
| `brand-500` | `#18aea5` | Primary actions, links, active states |
| `bg-app` | `#0a1628` | Page background |
| `bg-card` | `#0f2040` | Card background |
| `bg-card-hover` | `#162d58` | Hovered cards |
| `text-primary` | `#f0f4ff` | Headings, important text |
| `text-secondary` | `#94a3c8` | Body text |
| `text-muted` | `#64748b` | Labels, captions |
| `sand-400` | `#fbbf24` | Rupee badge, warnings |

Typography: **Plus Jakarta Sans** (display + body) + **JetBrains Mono** (currency amounts)

---

## 🤝 Contributing

1. Fork the repo
2. Create a feature branch: `git checkout -b feature/my-feature`
3. Commit: `git commit -m 'Add my feature'`
4. Push: `git push origin feature/my-feature`
5. Open a Pull Request

---

## 📄 License

MIT — use freely for personal and commercial projects.

---

*Built with ❤️ for the squad that splits everything equally.*
