# 🎬 Binged Hinge

> **Find Your Co-Star.** A cinema-first dating app where you match based on film taste.

---

## 🚀 Deploy to Vercel in 5 Steps

### Step 1 — Get a Free Database (Neon)

1. Go to **[neon.tech](https://neon.tech)** → Sign up free
2. Create a new project called `binged-hinge`
3. On the dashboard, copy the **Connection String** (looks like `postgresql://...`)
4. Save it — you'll need it as `DATABASE_URL`

> The app auto-creates all tables on first request. No SQL to run manually.

---

### Step 2 — Get a Free TMDB API Key

1. Go to **[themoviedb.org/signup](https://www.themoviedb.org/signup)** → Create free account
2. Go to **Settings → API** → Request an API key (choose "Developer")
3. Copy the **API Key (v3 auth)** string
4. Save it — you'll need it as `TMDB_API_KEY`

---

### Step 3 — Push to GitHub

```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/binged-hinge.git
git push -u origin main
```

---

### Step 4 — Deploy on Vercel

1. Go to **[vercel.com](https://vercel.com)** → Import your GitHub repo
2. Vercel will auto-detect the settings from `vercel.json`
3. Before deploying, add these **Environment Variables**:

| Variable | Value |
|---|---|
| `DATABASE_URL` | Your Neon connection string |
| `TMDB_API_KEY` | Your TMDB API key |
| `JWT_SECRET` | Any long random string (e.g. `openssl rand -hex 32`) |
| `CLIENT_URL` | Leave blank for now, add after deploy |

4. Click **Deploy**

---

### Step 5 — Done! 🎉

- Your app is live at `https://your-app.vercel.app`
- Update `CLIENT_URL` in Vercel env vars to your live URL
- Redeploy once to apply CORS fix

---

## ⚙️ Local Development

```bash
# Install all dependencies
npm run install:all

# Create local env file
cp .env.example api/.env
# Edit api/.env with your DATABASE_URL and TMDB_API_KEY

# Run frontend + backend together
npm run dev
# Frontend: http://localhost:5173
# Backend: http://localhost:3001
```

---

## 🏗️ Architecture

```
binged-hinge/
├── client/          # React + Vite + Tailwind (served by Vercel CDN)
│   └── src/
│       ├── screens/ # Landing, Auth, Onboarding, Discover, Likes, Matches, Chat, Profile
│       ├── components/ # ProfileCard, MatchModal, FilmSearch, Layout
│       ├── hooks/   # useAuth
│       └── lib/     # api.js (fetch wrapper)
│
├── api/             # Node.js + Express (Vercel Serverless Function)
│   ├── routes/      # auth, users, films, matches, chat
│   ├── lib/         # db.js, db-setup.js, auth-middleware.js, taste-score.js
│   └── index.js     # Express app entry point
│
└── vercel.json      # Routes /api/* to serverless, /* to React SPA
```

### Database (PostgreSQL via Neon)

Tables auto-created on first API call:
- `users` — profiles, genres, films, prompts, watching style
- `likes` — who liked who (passes stored as `__PASSED__`)
- `matches` — mutual likes with taste score
- `messages` — chat messages per match

### Taste Score Algorithm

```
Score (0–100) =
  Shared genres × 15     (max 45)
+ Shared films × 10      (max 30)
+ Watching style compat  (max 10)
+ Profile completeness   (max 15)
```

Only profiles scoring ≥ 40 appear in your feed.

---

## 🎨 Design System

- **Font**: Playfair Display (headings) + DM Sans (body)
- **Colors**: Deep cinema black `#0D0D0F`, gold `#C9A84C`, rose `#C4607A`
- **Animations**: Framer Motion — swipe physics, match reveal, parallax
- **Aesthetic**: Criterion Collection × old cinema ticket stub

---

## 📱 Features

- ✅ Register / Login with JWT auth
- ✅ Multi-step onboarding taste quiz
- ✅ Genre selection, film search (TMDB), watching style
- ✅ Hinge-style prompts (10 options, pick 2–3)
- ✅ Swipeable discover feed with drag physics
- ✅ Taste score matching algorithm
- ✅ Like with optional note
- ✅ Match reveal animation (cinema ticket aesthetic)
- ✅ Likes received screen
- ✅ Matches list with last message preview
- ✅ In-app chat with movie-themed conversation starters
- ✅ Profile editing
- ✅ Fully mobile responsive

---

## 🔑 Environment Variables

| Variable | Required | Description |
|---|---|---|
| `DATABASE_URL` | ✅ | Neon PostgreSQL connection string |
| `TMDB_API_KEY` | ✅ | The Movie Database API key (free) |
| `JWT_SECRET` | ✅ | Random secret for JWT signing |
| `CLIENT_URL` | Optional | Frontend URL for CORS (default: `*`) |
