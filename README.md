# Our Trip — Shared Expense Tracker

A responsive React website for a private two-person trip room. It supports email/password sign-in, invite-code joining, shared expenses, 50/50 settlement calculations, NZD/FJD conversion, and CSV export.

## Before you start

You need:
- A free GitHub account
- A free Supabase account
- A free Vercel account

## 1. Create the Supabase database

1. Create a project at https://supabase.com.
2. In the project, open **SQL Editor**.
3. Open `supabase/schema.sql` from this repository, copy all of it into a new SQL query, and click **Run**.
4. Open **Project Settings → API** (or **Data API / API Keys**, depending on the dashboard layout).
5. Copy the **Project URL** and the **anon/public key**. Do not use the service-role key in the website.

For email confirmation, Supabase may require the user to confirm their email before signing in. You can configure this under **Authentication → Providers → Email**.

## 2. Add the environment variables

Create a file named `.env` in the project root (same level as `package.json`) with:

```env
VITE_SUPABASE_URL=https://YOUR_PROJECT_ID.supabase.co
VITE_SUPABASE_ANON_KEY=YOUR_SUPABASE_ANON_PUBLIC_KEY
```

Replace the placeholders with your own values. Never commit `.env` to GitHub. `.gitignore` already excludes it.

## 3. Run it on your computer (optional)

Install Node.js from https://nodejs.org, then in this folder run:

```bash
npm install
npm run dev
```

Open the local URL Vite prints.

## 4. Upload to GitHub

1. Create a new empty repository at https://github.com/new.
2. Give it a name such as `our-trip-expenses`.
3. Upload the project files (including `src`, `supabase`, `index.html`, `package.json`, `vite.config.js`, `.gitignore`, and `.env.example`).
4. Do **not** upload `.env`.

You can also use GitHub Desktop if you prefer.

## 5. Deploy on Vercel

1. Sign in at https://vercel.com using GitHub.
2. Click **Add New → Project**, then import your GitHub repository.
3. Vercel should detect Vite. Use:
   - Build command: `npm run build`
   - Output directory: `dist`
4. In **Environment Variables**, add:
   - `VITE_SUPABASE_URL` = your Supabase Project URL
   - `VITE_SUPABASE_ANON_KEY` = your Supabase anon/public key
5. Click **Deploy**.

Your website will receive a public URL. Anyone can load the site, but they cannot see the private trip data unless they sign in and are a member of that trip room.

## 6. Create and join your trip

1. Open the deployed website.
2. Create an account with your email and password.
3. Sign in, enter your display name and create a room named **Our Trip**.
4. Copy the 8-character invite code.
5. Send the website link and invite code to your travel partner.
6. They create their own account, choose **Join with code**, enter their display name and the invite code.

The database limits each room to two members.

## Currency note

The default exchange rate in `src/App.jsx` is `1 NZD = 1.25 FJD`. This is only a starting value, not a live quote. Change it in the Overview currency conversion field to the rate you both agree to use. Each new expense saves the rate used at the time, so later rate changes do not rewrite older expenses.

## Important security notes

- The frontend uses only the Supabase anon/public key. Never put the Supabase service-role key in frontend code or GitHub.
- Row Level Security is enabled on the trip, membership, and expense tables. The SQL policies restrict trip data to signed-in room members.
- The invite code is a private sharing credential. Only send it to the person you want to join.
- This starter is designed for one two-person trip room per account. If you need multiple trips per account, recurring trips, settlement payments, or more advanced admin features, extend the database and UI before using those features.

## Troubleshooting

- **“Invalid API key”**: check the Vercel environment variable names and values, then redeploy.
- **Email confirmation**: check your inbox and spam folder. Confirm the email before signing in if confirmation is enabled.
- **Room does not appear**: sign out and sign back in, then refresh.
- **After changing environment variables**: trigger a new Vercel deployment.
