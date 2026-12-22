# Vexly.lol

A mobile-friendly, dark profile platform starter with a red accent and a "Click to enter" intro.

## Included
- Responsive landing/entry screen and profile preview
- Profile editor (display name, username, bio, image URLs, accent, one social link)
- Supabase email/password authentication hooks
- Supabase profile table and row-level security SQL
- Vite + React project ready for Vercel

## Run locally
1. Install Node.js LTS on a computer, or use a cloud development environment.
2. Copy `.env.example` to `.env` and fill in your Supabase Project URL and publishable/anon key.
3. Run `npm install`, then `npm run dev`.

## Supabase setup
1. Create a Supabase project.
2. In SQL Editor, run all of `supabase/schema.sql`.
3. Copy Project URL and publishable/anon key into the environment variables.
4. Authentication email confirmation may be enabled in Supabase Auth settings.

## Deploy from a phone
1. Create a GitHub repository and upload the *contents* of this folder (not the ZIP).
2. In Vercel, import the GitHub repository.
3. Set build command `npm run build` and output directory `dist`.
4. Add `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` in Vercel project environment variables.
5. Deploy. Add `vexly.lol` under Vercel Project Settings → Domains, then follow the DNS instructions at your domain registrar.

## Important
This is a functional starter, not a finished production clone. Authentication and profile persistence require your own Supabase project and configuration. The demo profile is not a real account. Public profile routing, robust username claiming, media uploads, view-count RPC, moderation, and analytics need further implementation. Never publish a Supabase service-role key or other secrets in frontend code.
