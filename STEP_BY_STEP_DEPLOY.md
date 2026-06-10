# 🚀 TripPool — Ultra Detailed Deployment Guide
# Every single step, every single click explained clearly.
# Total time: ~15 minutes. Everything is FREE.

---

# WHAT YOU NEED BEFORE STARTING

✅ A computer (Windows, Mac, or Linux)
✅ Google Chrome or Firefox browser
✅ Your email address
✅ The trippool.zip file (already downloaded)

That's it. No coding knowledge needed.

---

# ACCOUNTS YOU WILL CREATE (all free)

1. GitHub   → stores your code
2. Supabase → your database
3. Vercel   → hosts your live website

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
# PART 1 — UNZIP YOUR FILES
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

1. Find the file "trippool.zip" in your Downloads folder

2. Right-click on it

3. Click "Extract All" (Windows) or "Open" (Mac)

4. A folder called "trippool" will appear
   Inside it you will see files like:
   - package.json
   - README.md
   - src/ (folder)
   - public/ (folder)
   - supabase/ (folder)
   - etc.

5. Keep this folder open — you will need it soon

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
# PART 2 — CREATE YOUR GITHUB ACCOUNT
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

GitHub is like Google Drive but for code.

1. Open your browser

2. Go to: https://github.com

3. Click the big green button "Sign up"

4. Enter your email address → click "Continue"

5. Create a password → click "Continue"

6. Choose a username (like "mahetrips" or anything you like) → click "Continue"

7. Solve the puzzle they show you (click the right images)

8. Check your email inbox → GitHub sent you a code
   Enter that code on the website

9. On the next screen asking "How many team members?" → choose "Just me"

10. On "What are you interested in?" → just scroll down and click
    "Continue for free"

11. You are now on GitHub dashboard ✅

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
# PART 3 — UPLOAD YOUR CODE TO GITHUB
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

3A — CREATE A NEW REPOSITORY
─────────────────────────────
1. You are on github.com (logged in)

2. Look at the top-right corner → click the "+" icon

3. A dropdown appears → click "New repository"

4. You see a form:
   - "Repository name" → type: trippool
   - "Description" → type: Shared trip wallet app  (optional)
   - Select "Private" (click that radio button)
   - DO NOT check "Add a README file"
   - Leave everything else as-is

5. Click the green button "Create repository"

6. You will see a page with some code instructions
   IGNORE all that code — look for the small text near the bottom that says
   "uploading an existing file" — click that link

   (If you don't see it, look for the link that says "upload files" under the
   "Quick setup" section, or go to:
   https://github.com/YOUR-USERNAME/trippool/upload/main
   Replace YOUR-USERNAME with your actual GitHub username)


3B — UPLOAD YOUR FILES
──────────────────────
1. You see an upload page with a big dotted box saying
   "Drag files here to add them to your repository"

2. Open your File Explorer / Finder

3. Open the "trippool" folder you unzipped earlier

4. Press Ctrl+A (Windows) or Cmd+A (Mac) to SELECT ALL files and folders

5. Drag and drop them ALL into that dotted box on GitHub

6. Wait for the upload — you will see a progress bar
   (This may take 1-2 minutes as there are many files)

7. When upload is done, scroll down

8. You see "Commit changes" section
   - First box (commit message): type "Initial commit"
   - Leave everything else as-is

9. Click the green button "Commit changes"

10. Wait a few seconds...

11. You now see your code files listed on GitHub ✅
    You should see files like: package.json, README.md, src/, public/, etc.

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
# PART 4 — CREATE YOUR SUPABASE DATABASE
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Supabase is your free database. This is where all trip data gets stored.

4A — CREATE SUPABASE ACCOUNT
──────────────────────────────
1. Open a new tab in your browser

2. Go to: https://supabase.com

3. Click "Start your project" (big button in the middle)

4. Click "Sign up with GitHub"
   (This saves you creating another password — it uses your GitHub account)

5. GitHub will ask "Authorize Supabase?" → click "Authorize supabase"

6. You are now on the Supabase dashboard ✅


4B — CREATE A NEW PROJECT
──────────────────────────
1. Click the green button "New project"

2. You see a form:
   - "Organization": leave as-is (it uses your GitHub username)
   - "Name": type  trippool
   - "Database Password": click "Generate a password" button
     ⚠️ IMPORTANT: Copy this password and save it somewhere (Notepad, Notes app)
     You won't need it often but save it just in case
   - "Region": choose the one closest to you
     (For India → "Southeast Asia (Singapore)" or "South Asia (Mumbai)" if available)
   - "Pricing Plan": make sure "Free" is selected

3. Click the green button "Create new project"

4. You will see a loading screen saying "Setting up project..."
   ⏳ WAIT — this takes about 1-2 minutes. Don't close the tab.

5. When done, you land on your project dashboard ✅


4C — SET UP THE DATABASE TABLES
─────────────────────────────────
Now you need to create all the database tables for TripPool.

1. Look at the LEFT SIDEBAR on Supabase
   Find and click "SQL Editor" (it looks like a >_ icon or says "SQL Editor")

2. Click "New query" button (usually top-left of the SQL editor area)

3. You see a big empty text box

4. Now open your trippool folder on your computer
   Navigate to: trippool → supabase → migrations → 001_initial_schema.sql

5. Open that file with Notepad (Windows) or TextEdit (Mac)
   (Right-click the file → "Open with" → Notepad/TextEdit)

6. Press Ctrl+A (Windows) or Cmd+A (Mac) to select ALL the text

7. Press Ctrl+C (Windows) or Cmd+C (Mac) to copy it

8. Go back to Supabase browser tab

9. Click inside the empty SQL text box

10. Press Ctrl+A to select any existing text, then delete it

11. Press Ctrl+V (Windows) or Cmd+V (Mac) to PASTE the SQL code

12. You should see a lot of green and white text appear

13. Click the green "Run" button (top right of SQL editor, or press Ctrl+Enter)

14. At the bottom of the screen you should see:
    "Success. No rows returned"
    ✅ This means it worked!

    If you see a red error → take a screenshot and message me

15. All your database tables are now created ✅


4D — COPY YOUR SUPABASE KEYS
──────────────────────────────
You need 3 special keys/values. Here's how to find them:

1. Look at the LEFT SIDEBAR
   Click "Project Settings" (gear ⚙️ icon, usually at the bottom of sidebar)

2. In the settings menu that appears, click "API"

3. You will see a page with keys. Find these 3 things and COPY THEM
   (paste them into a Notepad/Notes file for safekeeping):

   ┌─────────────────────────────────────────────────────────┐
   │ KEY 1 — Project URL                                      │
   │ Looks like: https://abcdefghijk.supabase.co             │
   │ (under "Project URL" section)                           │
   └─────────────────────────────────────────────────────────┘

   ┌─────────────────────────────────────────────────────────┐
   │ KEY 2 — anon / public key                               │
   │ A very long string starting with: eyJhbGciOiJIUzI1...  │
   │ (under "Project API Keys" section, labeled "anon public")│
   └─────────────────────────────────────────────────────────┘

   ┌─────────────────────────────────────────────────────────┐
   │ KEY 3 — service_role key                                │
   │ Another long string starting with: eyJhbGciOiJIUzI1... │
   │ (same section, labeled "service_role" — click "Reveal"  │
   │  to see it)                                             │
   │ ⚠️ Keep this secret! Don't share it.                    │
   └─────────────────────────────────────────────────────────┘

4. Save all 3 in Notepad. You'll paste them into Vercel shortly.

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
# PART 5 — DEPLOY ON VERCEL (YOUR LIVE WEBSITE)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Vercel is where your app goes live on the internet. It's free.

5A — CREATE VERCEL ACCOUNT
───────────────────────────
1. Open a new tab

2. Go to: https://vercel.com

3. Click "Sign Up"

4. Click "Continue with GitHub"
   (Again, uses your GitHub login — no new password needed)

5. GitHub asks "Authorize Vercel?" → click "Authorize vercel"

6. Vercel may ask about your team name → just leave it as-is → click Continue

7. You are on Vercel dashboard ✅


5B — IMPORT YOUR PROJECT
──────────────────────────
1. On Vercel dashboard, click "Add New..." button (top right area)

2. Click "Project"

3. You see "Import Git Repository"

4. You should see your "trippool" repository listed
   Click "Import" next to it

   (If you don't see it, click "Adjust GitHub App Permissions" and give
   Vercel access to your trippool repo)


5C — CONFIGURE ENVIRONMENT VARIABLES
──────────────────────────────────────
This is the most important step. Don't skip any variable.

1. On the "Configure Project" screen, look for "Environment Variables"
   Click to expand it

2. You will add variables ONE BY ONE.
   For each one: type the Name, type the Value, click "Add"

   ┌──────────────────────────────────────────────────────────────┐
   │ VARIABLE 1                                                   │
   │ Name:  NEXT_PUBLIC_SUPABASE_URL                              │
   │ Value: (paste your Project URL from Step 4D KEY 1)           │
   │        Example: https://abcdefghijk.supabase.co              │
   └──────────────────────────────────────────────────────────────┘
   → Click "Add"

   ┌──────────────────────────────────────────────────────────────┐
   │ VARIABLE 2                                                   │
   │ Name:  NEXT_PUBLIC_SUPABASE_ANON_KEY                         │
   │ Value: (paste your anon key from Step 4D KEY 2)              │
   │        The long eyJ... string                                │
   └──────────────────────────────────────────────────────────────┘
   → Click "Add"

   ┌──────────────────────────────────────────────────────────────┐
   │ VARIABLE 3                                                   │
   │ Name:  SUPABASE_SERVICE_ROLE_KEY                             │
   │ Value: (paste your service_role key from Step 4D KEY 3)      │
   │        The other long eyJ... string                          │
   └──────────────────────────────────────────────────────────────┘
   → Click "Add"

   ┌──────────────────────────────────────────────────────────────┐
   │ VARIABLE 4                                                   │
   │ Name:  NEXT_PUBLIC_APP_URL                                   │
   │ Value: https://trippool.vercel.app                           │
   │        (We'll update this to the real URL after deploy)      │
   └──────────────────────────────────────────────────────────────┘
   → Click "Add"

3. You should now see 4 variables listed ✅

4. Click the big "Deploy" button

5. You will see a build screen with logs scrolling
   ⏳ WAIT — This takes about 1-2 minutes

6. When it says "Congratulations!" with confetti 🎉
   Your app is LIVE!

7. There will be a URL shown — something like:
   https://trippool-abc123.vercel.app
   OR
   https://trippool.vercel.app

   ⚠️ COPY THIS URL — you need it for the next steps


5D — UPDATE YOUR APP URL
─────────────────────────
Your URL might be different from what we guessed. Let's fix it:

1. Click "Continue to Dashboard" on Vercel

2. Click "Settings" tab (top navigation)

3. Click "Environment Variables" in the left menu

4. Find the variable "NEXT_PUBLIC_APP_URL"

5. Click the three dots "..." next to it → click "Edit"

6. Change the value to YOUR ACTUAL Vercel URL
   (the one you copied above, like https://trippool-abc123.vercel.app)

7. Click "Save"

8. Now click "Deployments" tab (top navigation)

9. Click the three dots "..." on the most recent deployment

10. Click "Redeploy" → click "Redeploy" again to confirm

11. Wait ~1 minute for it to rebuild

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
# PART 6 — CONNECT SUPABASE TO YOUR LIVE URL
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

This step tells Supabase "this is my website URL, trust it."

1. Go back to Supabase tab (https://supabase.com/dashboard)

2. Click on your "trippool" project

3. In the LEFT SIDEBAR, click "Authentication"

4. Click "URL Configuration" (in the sub-menu that appears)

5. You see a field called "Site URL"
   - Clear whatever is there
   - Type your Vercel URL: https://trippool-abc123.vercel.app
     (use your actual URL)

6. Below that, find "Redirect URLs"
   - Click "Add URL"
   - Type: https://trippool-abc123.vercel.app/auth/callback
     (your actual URL + /auth/callback at the end)

7. Click "Save"

✅ Done! Your app and database are now connected.

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
# PART 7 — ADD DEMO DATA (GOA TRIP EXAMPLE)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

This creates 3 demo users and the full Goa Trip example
with ₹60,000 pool, 8 expenses, member balances, etc.

7A — CREATE THE 3 DEMO USERS
──────────────────────────────
1. Go to Supabase dashboard → click your trippool project

2. In LEFT SIDEBAR, click "Authentication"

3. Click "Users" (sub-menu item)

4. Click "Add user" button → click "Create new user"

5. Fill in:
   - Email: mahe@trippool.demo
   - Password: TripPool@2024
   - ✅ Check "Auto Confirm User" checkbox

6. Click "Create User"

7. Repeat for second user:
   - Email: mouni@trippool.demo
   - Password: TripPool@2024
   - ✅ Check "Auto Confirm User"
   - Click "Create User"

8. Repeat for third user:
   - Email: rahul@trippool.demo
   - Password: TripPool@2024
   - ✅ Check "Auto Confirm User"
   - Click "Create User"

9. You should now see 3 users listed ✅


7B — LOAD THE GOA TRIP DATA
─────────────────────────────
1. In LEFT SIDEBAR, click "SQL Editor"

2. Click "New query"

3. Open your trippool folder on your computer
   Navigate to: trippool → supabase → migrations → 002_seed_data.sql

4. Open it with Notepad/TextEdit

5. Select all text (Ctrl+A) → Copy (Ctrl+C)

6. Back in Supabase SQL Editor — paste it (Ctrl+V)

7. Click "Run"

8. You should see: "Success. No rows returned" or a success message ✅

   If you see "Demo users not found" error:
   → Make sure you completed Step 7A first
   → The users need to exist before running the seed data

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
# PART 8 — OPEN YOUR LIVE APP! 🎉
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

1. Go to your Vercel URL in the browser
   (e.g. https://trippool-abc123.vercel.app)

2. You see the TripPool landing page with a dark blue design

3. Click "✨ Try Demo (Goa Trip)"

4. You are logged in as Mahe!

5. You should see:
   ✅ "Goa Trip 24-28" listed
   ✅ ₹60,000 total pool
   ✅ ₹44,000 remaining
   ✅ Click the trip to see all expenses, member balances, reports

6. To test as other members, sign out and log in with:
   - mouni@trippool.demo / TripPool@2024
   - rahul@trippool.demo / TripPool@2024

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
# PART 9 — INSTALL ON YOUR PHONE 📱
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

iPhone:
1. Open Safari (must be Safari, not Chrome)
2. Go to your Vercel URL
3. Tap the Share button (box with arrow pointing up)
4. Scroll down → tap "Add to Home Screen"
5. Tap "Add"
6. TripPool icon appears on your home screen!

Android:
1. Open Chrome
2. Go to your Vercel URL
3. Tap the 3 dots menu (top right)
4. Tap "Add to Home Screen" or "Install App"
5. Tap "Add"
6. TripPool icon appears on your home screen!

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
# PART 10 — SHARE WITH YOUR FRIENDS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

1. Log into TripPool

2. Create a new trip (click "New Trip")

3. Fill in trip details → Create

4. Inside the trip, tap the Share icon (top right)

5. Your invite code appears
   Tap "Share via WhatsApp" → sends a link to your friends

6. Friends open the link → log in or sign up → they're in your trip!

7. Everyone sees the same pool, expenses, and settlements in real time

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
# TROUBLESHOOTING — COMMON PROBLEMS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

❌ PROBLEM: "Invalid API key" error on the website
✅ SOLUTION:
   - Go to Vercel → Settings → Environment Variables
   - Check that NEXT_PUBLIC_SUPABASE_URL and NEXT_PUBLIC_SUPABASE_ANON_KEY
     are correct (copy-paste again from Supabase)
   - Redeploy

❌ PROBLEM: White/blank screen
✅ SOLUTION:
   - Go to Vercel → Deployments → click latest deployment
   - Click "Functions" tab to see error logs
   - Usually means an environment variable is missing or wrong

❌ PROBLEM: "Auth callback error" when logging in
✅ SOLUTION:
   - Go to Supabase → Authentication → URL Configuration
   - Make sure Site URL = your exact Vercel URL
   - Make sure Redirect URL = your Vercel URL + /auth/callback
   - No trailing slash at the end

❌ PROBLEM: Seed data says "Demo users not found"
✅ SOLUTION:
   - Complete Part 7A first (create 3 users in Supabase Authentication)
   - Then run the seed SQL again

❌ PROBLEM: Can't find "uploading an existing file" link on GitHub
✅ SOLUTION:
   - After creating the repo, go to:
     https://github.com/YOUR-USERNAME/trippool
   - Click "Add file" button → "Upload files"

❌ PROBLEM: Deploy fails on Vercel with build error
✅ SOLUTION:
   - In Vercel deployment logs, look for the red error line
   - Most common cause: environment variable is missing
   - Make sure all 4 variables are added correctly

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
# QUICK REFERENCE — YOUR IMPORTANT LINKS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Save these somewhere:

📌 Your live app:    https://trippool-XXXXX.vercel.app
📌 Vercel dashboard: https://vercel.com/dashboard
📌 Supabase:         https://supabase.com/dashboard
📌 GitHub repo:      https://github.com/YOUR-USERNAME/trippool

Demo logins:
👤 mahe@trippool.demo   / TripPool@2024
👤 mouni@trippool.demo  / TripPool@2024
👤 rahul@trippool.demo  / TripPool@2024

---

✅ DONE! Your TripPool app is live. Enjoy your trips! ✈️
