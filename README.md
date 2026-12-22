# Akash Vaddapelli — Portfolio

Personal portfolio site built with Vite, React, TypeScript, Tailwind CSS and shadcn/ui.
The contact form calls a Supabase Edge Function that sends the email through Resend.

## Run locally

```sh
npm install
npm run dev
```

The app needs `VITE_SUPABASE_URL` and `VITE_SUPABASE_PUBLISHABLE_KEY` in `.env`.

## Deploy

Firebase Hosting (https://vaddapelli-akash.web.app):

```sh
npm run build
firebase deploy --only hosting
```

GitHub Pages (https://akashvaddapelli.github.io/akash-portfolio/):

```sh
npm run deploy
```

Contact email function (needs the `RESEND_API_KEY` secret set in Supabase):

```sh
supabase functions deploy send-contact-email
```
