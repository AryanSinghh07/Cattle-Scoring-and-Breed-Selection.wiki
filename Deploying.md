# Deploying

All parts run on free plans (**₹0**, no card).

| Part | Where | How |
|---|---|---|
| Website | **Netlify** | Connected to GitHub. `netlify.toml` builds `web/` with the Next.js plugin. Pull requests get a deploy preview. |
| API | **Modal** | GitHub Actions builds the Docker image and pushes it to GitHub Container Registry ([api-image.yml](https://github.com/AryanSinghh07/Cattle-Scoring-and-Breed-Selection/blob/main/.github/workflows/api-image.yml)). Then run `modal deploy api/modal_app.py`, with `ALLOWED_ORIGINS` set to the website addresses. |
| Database, sign-in, photos | **Supabase** | Migrations are in `supabase/migrations`; see [supabase/README.md](https://github.com/AryanSinghh07/Cattle-Scoring-and-Breed-Selection/blob/main/supabase/README.md). |
| Phone notifications | Supabase Edge Function `send-push` + Cron every 5 minutes | [docs/push-setup.md](https://github.com/AryanSinghh07/Cattle-Scoring-and-Breed-Selection/blob/main/docs/push-setup.md) |
| Deleting accounts after 30 days | Supabase Edge Function `purge-accounts` + Cron once a day | [docs/account-deletion.md](https://github.com/AryanSinghh07/Cattle-Scoring-and-Breed-Selection/blob/main/docs/account-deletion.md) |

## Website environment variables (Netlify)
- `NEXT_PUBLIC_SUPABASE_URL`
- `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` (the publishable key only)
- `NEXT_PUBLIC_API_URL`
- `NEXT_PUBLIC_VAPID_PUBLIC_KEY`

In Supabase → Authentication → URL configuration, add the site address and the deploy preview addresses as redirect URLs. Password-reset and email-change links use them, see [supabase/README.md](https://github.com/AryanSinghh07/Cattle-Scoring-and-Breed-Selection/blob/main/supabase/README.md). Supabase's built-in mail sender only sends a few emails an hour; set up custom SMTP before many people sign up.

## Database changes
Each change is a file in `supabase/migrations`. Run new ones **in order** in the SQL Editor **before** merging the pull request that uses them. Then run `supabase/tests/rls_check.sql`: it must end with "All security checks passed".

## Keys: what goes where
- The **service-role key** never leaves Supabase.
- The VAPID private key and the cron secret are kept only in Supabase secrets / Vault.
- `.env` files are git-ignored.

Launch checklist: [#39](https://github.com/AryanSinghh07/Cattle-Scoring-and-Breed-Selection/issues/39).
