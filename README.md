# RIC FITNESS

A dark, installable fitness-tracking PWA with individual accounts and a Supabase backend.

## Included in this starter
- Email/password sign-up and sign-in
- Daily food log with calories, protein, carbs and fat
- Water intake entries
- Daily step count
- Body-weight history and chart
- Gym exercise logs with muscle group, sets, reps, load and notes
- Friend requests and accepted-friend list
- Responsive layout and PWA manifest/service-worker generation

## Important current limitations
This is a working starter application, not a hosted production service. You must create and configure your own Supabase project and host the built app. Food nutrition values are entered manually from food labels or a trusted nutrition source; this version does not yet include barcode scanning or a verified food database. The friend system currently supports requests and connections; the shared activity feed/leaderboard is intentionally not enabled yet. Exact weight, food and workout records remain private.

## 1. Create the database
1. Create a project at https://supabase.com.
2. Open **SQL Editor** in the Supabase dashboard.
3. Run all of `supabase/schema.sql`.
4. In Authentication settings, configure email confirmation and your allowed redirect URLs.

## 2. Configure the app
```bash
cp .env.example .env
```
Set:
- `VITE_SUPABASE_URL` to Project URL
- `VITE_SUPABASE_ANON_KEY` to the publishable/anon key

Never put a Supabase `service_role` key in frontend code.

## 3. Run locally
Requires Node.js 20 or newer.
```bash
npm install
npm run dev
```
Open the local URL printed by Vite. Register an account.

## 4. Build and deploy
```bash
npm run build
```
Deploy the `dist/` directory to a static host such as Vercel or Netlify. Add the same two environment variables in the host dashboard. Add your deployed domain to Supabase Authentication > URL Configuration > Site URL and Redirect URLs. Use HTTPS for PWA installation.

## Privacy and security
Row Level Security is enabled on user-owned data tables. Food, hydration, activity, body-weight and workout records are private to their owner. Friend requests expose account display names and friendship status only. Review the SQL policies before production use and enable appropriate email verification, rate limits and backups.

## Next development milestones
- Food database search and barcode scanner
- Friend-shared daily summaries with explicit opt-in
- Group challenges and leaderboard
- Workout templates, rest timer and personal-record charts
- Photo check-ins with private storage
- Export and delete-account workflows
