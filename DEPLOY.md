# 🚀 TripPool — Deploy in 5 Minutes (No CLI Needed)

You need 3 free accounts: GitHub, Supabase, Vercel.
Everything below is done in the browser.

---

## STEP 1 — Upload Code to GitHub (2 min)

1. Go to https://github.com and sign in (or create free account)
2. Click the **+** button top-right → **New repository**
3. Name it `trippool`, set to **Private**, click **Create repository**
4. On the next page, click **uploading an existing file**
5. Unzip the `trippool.zip` you downloaded
6. Drag ALL the files/folders into the GitHub upload area
7. Click **Commit changes**

---

## STEP 2 — Set Up Supabase Database (2 min)

1. Go to https://supabase.com → **Start your project** (free)
2. Click **New project**
   - Name: `trippool`
   - Region: Choose closest to you (e.g. South Asia for India)
   - Set a database password (save it!)
3. Wait ~1 minute for project to spin up
4. Click **SQL Editor** in the left sidebar
5. Click **New query**
6. Open the file `supabase/migrations/001_initial_schema.sql` from your unzipped folder
7. Copy ALL the text → paste into the SQL editor → click **Run**
8. You should see "Success. No rows returned"

### Get Your Keys (you'll need these in Step 3)
- Click **Settings** (gear icon) → **API**
- Copy these 3 values:
  - **Project URL** (looks like `https://abcdefgh.supabase.co`)
  - **anon public** key (long string starting with `eyJ...`)
  - **service_role** key (another long string — keep this secret!)

---

## STEP 3 — Deploy on Vercel (1 min)

1. Go to https://vercel.com → **Sign up with GitHub**
2. Click **Add New Project**
3. Find your `trippool` repo → click **Import**
4. Vercel auto-detects Next.js ✓
5. Click **Environment Variables** and add these one by one:

| Name | Value |
|------|-------|
| `NEXT_PUBLIC_SUPABASE_URL` | Your Project URL from Supabase |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Your anon key from Supabase |
| `SUPABASE_SERVICE_ROLE_KEY` | Your service_role key from Supabase |
| `NEXT_PUBLIC_APP_URL` | `https://trippool.vercel.app` (your Vercel URL — you'll update this after deploy) |

6. Click **Deploy** — takes about 60 seconds
7. Vercel gives you a URL like `https://trippool-xyz.vercel.app`

### Update the App URL
- In Vercel → your project → **Settings** → **Environment Variables**
- Update `NEXT_PUBLIC_APP_URL` to your actual Vercel URL
- Go to **Deployments** → click **Redeploy**

---

## STEP 4 — Tell Supabase Your App's URL (30 sec)

1. Back in Supabase → **Authentication** → **URL Configuration**
2. Set **Site URL** to your Vercel URL (e.g. `https://trippool-xyz.vercel.app`)
3. Under **Redirect URLs**, add: `https://trippool-xyz.vercel.app/auth/callback`
4. Click **Save**

---

## STEP 5 — Create Demo Data (optional but recommended)

To see the Goa Trip example pre-loaded:

1. In Supabase → **Authentication** → **Users** → **Add user** (do this 3 times):
   - `mahe@trippool.demo` / `TripPool@2024`
   - `mouni@trippool.demo` / `TripPool@2024`
   - `rahul@trippool.demo` / `TripPool@2024`
   - Check "Auto Confirm User" for each

2. In Supabase → **SQL Editor** → paste and run `supabase/migrations/002_seed_data.sql`

---

## ✅ You're Live!

Open your Vercel URL → click **"Try Demo (Goa Trip)"** → you'll see:

- 👥 3 members: Mahe, Mouni, Rahul
- 💰 ₹60,000 total pool (₹20,000 each)
- 🧾 8 expenses including flights
- 📊 Charts, settlements, timeline

---

## 📲 Install as App on Phone

**iPhone:** Open in Safari → Share button → "Add to Home Screen"
**Android:** Open in Chrome → menu (⋮) → "Add to Home Screen"

---

## Enable Google Login (optional)

1. Go to https://console.cloud.google.com
2. New Project → APIs & Services → Credentials → Create OAuth 2.0 Client ID
3. Authorized redirect URI: `https://YOUR-PROJECT.supabase.co/auth/v1/callback`
4. Copy Client ID + Secret
5. Supabase → Authentication → Providers → Google → paste them in

---

## Need Help?

Common issues:
- **"Invalid API key"** → double-check your Supabase keys in Vercel env vars
- **"Auth callback error"** → make sure Site URL and Redirect URLs are set in Supabase
- **White screen** → check Vercel logs (Deployments → click deployment → Functions)
