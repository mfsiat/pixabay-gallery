# Pixabay-Gallery 
> A React photo gallery App where you can search for photos 

## What is it? 

- [Live View](https://mfsiat.github.io/pixabay-gallery/)

- A photo gallery app where user can search and see different types of photos. 

- Made with **React**. We used **Pixabay** photo gallery **api** to _search_ and _fetch_ photos. 

- We used **Tailwind CSS** for _styling_. 

## Backbone

- The front end is in **react** and we used **react hooks** to fetch the data from the API. 

- We used **Tailwind CSS** component class for styling. 

## Preview 

- [Live view on github pages](https://mfsiat.github.io/pixabay-gallery/)

- Special Thanks to the **api** providers. [Click for API documentation](https://pixabay.com/api/docs/)

## Getting Started

```bash
git clone https://github.com/mfsiat/pixabay-gallery.git
cd pixabay-gallery
cp .env.example .env          # add your Pixabay API key inside .env
npm install
npm start
```

Get a free API key at [pixabay.com/api/docs](https://pixabay.com/api/docs/).

> **Package manager:** this project uses **npm** (`package-lock.json` is the single source of truth, and CI runs `npm ci`). Please don't commit a `yarn.lock`.

## Security Note

This is a client-side-only React app deployed to GitHub Pages. The Pixabay API key is embedded in the JavaScript bundle at build time and **is visible to anyone who inspects the page source**. This is inherent to any static SPA: a `VITE_*` env var is inlined into the bundle and shipped to the browser. There is no server in this deployment to hold the key.

**Accepted-risk decision ([#87](https://github.com/mfsiat/pixabay-gallery/issues/87)):** for this public demo we intentionally ship a Pixabay **free-tier** key. Such keys are **read-only** (image search only), **rate-limited**, and carry **no billing or account risk**, so public exposure is low-impact. We accept the exposure rather than add server infrastructure. The key is treated as disposable and rotated if abuse is observed.

If you fork this for anything higher-stakes, prefer one of:
- **Restrict the key by referrer domain** in your Pixabay account settings so it cannot be used from other origins.
- **Proxy via a backend** (e.g. a serverless function on Cloudflare/Netlify/Vercel) to keep the key server-side.
- Treat the key as **disposable** — rotate it immediately if you suspect abuse.

Never store sensitive keys (Stripe, AWS, etc.) in a client-inlined `VITE_*` env var in a public repository.

## Credits 

- [Reference](https://www.smashingmagazine.com/2020/02/tailwindcss-react-project/)
- [YouTube Tutorial](https://www.youtube.com/watch?v=FiGmAI5e91M&t=1264s)
- [API](https://pixabay.com/api/docs/)
