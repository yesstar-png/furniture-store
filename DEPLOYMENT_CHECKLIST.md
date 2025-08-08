Deployment checklist (quick):
- Set environment variables (DATABASE_URL, NEXTAUTH_SECRET, SUPABASE_*, STRIPE_*)
- If using Vercel: add envs in project settings
- Configure Stripe webhook URL: https://<your-domain>/api/stripe-webhook
- Set NEXT_PUBLIC_SITE_URL to your domain
- Run migrations on the production DB
- Seed admin user then change password
