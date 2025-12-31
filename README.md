# Guicopac LLC — Hi‑Fi Landing Page (Next.js)

## Local setup
```bash
npm install
cp .env.example .env.local
npm run dev
```
Open http://localhost:3000

## Email (Resend)
1. Create an account at Resend and get your API key.
2. Put it in `.env.local` as `RESEND_API_KEY=`
3. For production, add env vars in Vercel/Netlify dashboard.

## Deploy (Vercel)
1. Push this folder to GitHub.
2. Vercel → New Project → Import repo.
3. Add env vars (Settings → Environment Variables):
   - SITE_URL (your domain, e.g. https://guicopac.com)
   - RESEND_API_KEY
   - RESEND_FROM_EMAIL
   - QUOTE_TO_EMAIL
4. Deploy.

## Deploy (Netlify)
Netlify supports Next.js.
- Build command: `npm run build`
- Publish directory: `.next`
- Add the same env vars in Site settings → Environment variables.
