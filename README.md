# Pranav Chougule — Portfolio

A responsive React portfolio built with Vite, Framer Motion, and Lucide icons.

## Run locally

1. Install Node.js 18 or newer.
2. From this folder, run `npm install`.
3. Run `npm run dev` and open the local URL printed by Vite.
4. Run `npm run build` to create the production site in `dist/`.

## Contact form

The form opens a visitor's default email application with the recipient, subject, and message filled in. The visitor reviews and sends the email from their own account; no backend or third-party credentials are required.

## Deploy

### Netlify

- Import this folder as a new site, or drag the generated `dist/` folder into Netlify.
- Build command: `npm run build`
- Publish directory: `dist`

### Vercel

- Import the project folder into Vercel.
- Framework preset: Vite
- Build command: `npm run build`
- Output directory: `dist`

This single-page site uses anchor navigation, so no client-side route rewrites are needed.
