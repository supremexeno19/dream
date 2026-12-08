# Handa Fit Pro: Online leaderboard setup (Supabase)

Takes about 10 minutes. Free tier is enough to start.

## 1. Create the project
1. Go to https://supabase.com, sign in, click **New project**.
2. Name it `handa-fit-pro`, choose a strong database password (save it), pick the region closest to the Philippines (Southeast Asia, Singapore).

## 2. Create the tables and security rules
1. Open **SQL Editor** > **New query**.
2. Paste the whole contents of `supabase/schema.sql` and click **Run**. It is safe to run again.

## 3. Authentication settings
Go to **Authentication > Providers > Email**:
- Keep **Enable Email provider** ON.
- **Confirm email**: ON is more secure (users must click a link). OFF is easier for testing.
- Go to **Authentication > URL Configuration**: set **Site URL** to `https://supremexeno19.github.io/dream/` so email links return to your app.
- Optional but recommended: Authentication > Rate Limits, keep defaults to slow down abuse.

## 4. Connect the app
1. Go to **Project Settings > API**.
2. Copy **Project URL** and the **anon public** key.
3. Open `supabase-config.js` and paste them in. Commit it to GitHub with `index.html` and `sw.js`.
4. **Never** paste the `service_role` key anywhere in the app. The anon key is safe to be public because the Row Level Security rules in the SQL protect the data.

## 5. Test
Open the site > More > Tools > Step Showdown > **Online**. Create an account, choose a username, add steps on the Today tab, and see yourself on the board. Use a second phone or a private window to create another account and try a duel.

## How the data is protected
- Every table has Row Level Security. Users can only write their own steps and profile.
- Other people see only aggregated totals through the `leaderboard` function (username, region, avatar, total). Emails and daily rows are never exposed.
- Steps can only be written for the last 7 days and at most 100,000 per day.
- Duels are visible only to the two players. Users can delete their account and all data in the app.
- Steps entered by hand can still be exaggerated. A check mark on the board marks players whose every day came from phone health data (native app build).

## Limits and honest notes
- The board refreshes every 20 seconds while the Online tab is open (polling). It is not an instant push.
- The app works offline. Steps sync when internet returns.
- You are the operator of a service that stores personal data of Filipino users (email, username, region, step counts). Add a short privacy notice to your site and follow the Philippine Data Privacy Act (RA 10173). If you grow big or collect data of minors, consult a lawyer.
- Free Supabase projects pause after a week of inactivity. Open the dashboard to resume, or upgrade for production.
