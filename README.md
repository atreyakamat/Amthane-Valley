# Amthane Valley Farm website

Website for Amthane Valley Farm, a private farm in North Goa that people book for the day, with pools, huts, lawns and space for events.

## What's on it

- Home, about, experiences, facilities, stays and gallery pages.
- A booking page with an enquiry form. Online booking is marked as coming soon.
- A WhatsApp button for quick questions.

## Stack

Next.js 15 (App Router), React 19, TypeScript, Tailwind CSS and Framer Motion. Hosted on Netlify (`netlify.toml`).

## Run it

```bash
npm install
npm run dev      # http://localhost:3000
npm run build
npm run lint
```

## Enquiry form

`/api/contact` checks each enquiry before passing it on. Set `FORMSPREE_ENDPOINT` to forward enquiries to a Formspree form.
