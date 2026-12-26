# Savage Tiers V3

A responsive Minecraft PvP tier-list site with Supabase-ready authentication and role-based access.

## Included
- Purple/black responsive leaderboard for Sword, Axe, Crystal, UHC, Pot, Mace, SMP and NethOP.
- Live leaderboard reads from Supabase when configured; otherwise displays clearly-labelled fictional demo entries.
- Staff email/password sign-in using Supabase Auth.
- Roles: Owner, Admin, Moderator, Tester.
- Owner can assign Admin/Moderator/Tester roles to existing Auth users.
- Admin and Moderator can create/update players and rankings.
- Tester is intentionally not allowed to directly change rankings. (Test-report submission table and policy are included for the next tester workflow.)
- Tier-history table and ranking change notes.
- Public visitors can read rankings; public writes are blocked by Row Level Security.

## Make it a live website

### 1. Create Supabase project
Create a project at https://supabase.com. In Project Settings > API, copy the Project URL and publishable/anon key.

### 2. Create database
Open SQL Editor and run all of `supabase/schema.sql`.

### 3. Create your Owner account
In Supabase Authentication > Users, create your own account. Copy the user's UUID.
In SQL Editor, run the bootstrap INSERT at the bottom of `schema.sql`, replacing `YOUR_AUTH_USER_UUID` with your UUID. Do not share this UUID publicly.

### 4. Configure frontend
Open `config.js` and fill in:
- `supabaseUrl`
- `supabaseAnonKey`
- optionally `discordInvite`

Only use the publishable/anon key in this file. Never put the service_role key in browser code.

### 5. Test locally
Open the folder using a local static server, e.g. `python -m http.server 8000`, then visit `http://localhost:8000`. (Opening `index.html` directly may work, but a local server is recommended.)

### 6. Publish
Upload the folder contents to a static host such as Netlify or Vercel. For Vercel, import a GitHub repository containing these files; framework preset: Other, build command: leave blank, output directory: `.`. For Netlify, deploy the folder as a static site.
Then connect `savagetiers.net` in your hosting provider's domain settings and follow its DNS instructions. The domain must first be registered and available; this package does not purchase or register it.

## Role permissions
| Role | Permissions |
|---|---|
| Owner | Full staff role assignment; manage players and rankings |
| Admin | Manage players and rankings; cannot assign roles |
| Moderator | Manage players and rankings; cannot assign roles |
| Tester | Can be assigned to test and submit reports; cannot directly alter public rankings |

## Important
- No Supabase project, credentials, domain registration, or hosting account is included. Those require your own accounts and explicit setup.
- The public website is not live until Supabase is configured and the folder is deployed.
- Demo player names are fictional. Replace them after launch.
- Review and test RLS policies in your own Supabase project before opening staff invitations.
