# Rank and Rent Website Template

Reusable starting point for independent local service websites. Each new market should be its own repository, created from this template, with its own business details.

The template includes four static pages (Home, Services, FAQ, and Contact), a shared layout, a call link, and a contact form. It is intentionally generic. Replace the placeholders before publishing a site.

## Stack

- [Astro](https://astro.build) static site generation
- [Tailwind CSS v4](https://tailwindcss.com) via `@tailwindcss/vite`
- HTML, CSS, and vanilla JavaScript
- Node.js 22.23.4 or newer

There is no Cloudflare Worker in this template. Contact inquiries are sent from the browser to [Formspree](https://formspree.io). Phone links use the number in `src/data/site.json`, which is where a CallRail tracking number goes.

## Create a new website from this template

After this repository is published on GitHub, open **Settings → General** and enable **Template repository**.

Then create a site from it:

1. On GitHub, choose **Use this template**, then **Create a new repository**. Give that repository the new market’s name.
2. Clone the new repository and open it.

With the GitHub CLI, once this template repository exists:

```sh
gh repo create my-market-site --template OWNER/REPO --private --clone
cd my-market-site
```

Replace `OWNER/REPO` with this template’s GitHub path, and `my-market-site` with the new website’s repository name.

Until the template is on GitHub, copy this project folder for each new website and continue with the steps below. Do not reuse one repository for multiple markets.

## Install dependencies

```sh
npm install
```

## Run locally

```sh
npm run dev
```

The site is served at [http://localhost:4321](http://localhost:4321).

## Configure the website

Public, market-specific details live in `src/data/site.json`. Update that file before writing page copy.

| Field | Purpose |
| --- | --- |
| `name` | Business name in the header, titles, and footer |
| `city`, `state` | Location shown on the pages and in the footer |
| `domain` | The site’s public domain, such as `example.com` |
| `phone.display` | Number visitors see |
| `phone.e164` | Same number in E.164 form, used by every `tel:` link |
| `formspreeEndpoint` | Formspree form URL for the contact form |
| `contactForm` | Form heading, button label, disclosure, and service dropdown options |

The shipped values are placeholders: **Local Service Co**, **Your City, ST**, **(555) 555-5555**, and **example.com**. The service dropdown options are generic labels (`Repair`, `Installation`, `Maintenance`, `Emergency service`, `Other`). Replace them with the market’s real services.

Page copy on Home, Services, and FAQ is still placeholder text. Those pages already read `site.json` for the business name and location.

## Branding

Colors and the font are CSS variables in `src/styles/global.css`:

```css
@theme {
  --color-brand: #1f2937;
  --color-brand-muted: #4b5563;
  --color-canvas: #f8fafc;
  --color-surface: #ffffff;
  --font-sans: ui-sans-serif, system-ui, sans-serif;
}
```

`bg-brand`, `text-brand`, `text-brand-muted`, `bg-canvas`, and `bg-surface` use those variables. Change the variables here instead of hardcoding colors in components.

## Configure contact form delivery

The contact form is `src/components/ContactForm.astro`. It is already included on the Contact page. Submissions are `POST`ed to Formspree with a JSON accept header. A honeypot field named `_gotcha` is included for Formspree spam filtering. No email password or API key is stored in this project.

1. Create a form in Formspree for this market only.
2. Copy its endpoint. It looks like `https://formspree.io/f/abc123xyz`.
3. Set `formspreeEndpoint` in `src/data/site.json` to that URL.

The template ships with `https://formspree.io/f/yourFormId`. That value is recognized as a placeholder, so the form stays disabled and the Contact page explains how to set the endpoint. The form accepts submissions only after `formspreeEndpoint` is a real Formspree URL.

Form heading, submit label, disclosure, and dropdown options are `contactForm` in the same file. A page can override them with props:

```astro
<ContactForm
  heading="Request service"
  submitLabel="Send inquiry"
  services={["Repair", "Installation"]}
  endpoint="https://formspree.io/f/abc123xyz"
/>
```

The Formspree form id is public in the built HTML. That is how Formspree’s browser forms work. Use a separate Formspree form for each website, and do not commit mailbox passwords or a Formspree API key. This template does not call the Formspree API.

## Configure CallRail

Call tracking uses a normal phone number. There is no CallRail script and no dynamic number insertion.

1. In CallRail, create a tracking number for this market and point it at the business line that should ring.
2. Put the visitor-facing format in `phone.display`, for example `(555) 555-0100`.
3. Put the same number in `phone.e164`: a leading `+`, the country code, and digits only. For the example above, that is `+15555550100`.

`src/components/CallButton.astro` reads those two fields. The header, footer, and contact page use `CallButton`, so they update together. Optional props:

```astro
<CallButton text="Call" variant="solid" />
<CallButton showNumber={false} text="Call now" />
```

`variant` is `link` (default) or `solid`. `text` is optional label copy. When `showNumber` is true (the default) and `text` is set, the label and the number are shown together.

If you later use the CallRail API, put that token in `.env` as `CALLRAIL_API_TOKEN`. Do not put it in `site.json` or in a component. The current site does not read that variable.

## Build for production

```sh
npm run build
```

Preview the built site:

```sh
npm run preview
```

Astro writes pre-rendered HTML to `dist/`. Deploy that folder to Cloudflare Pages, or any other static host. `dist/` is gitignored.

## Secrets and local files

Do not commit API keys, mailbox passwords, or `.env` files.

- `.env.example` has placeholder values only. It is safe to commit.
- Copy it to `.env` when a site needs server-side secrets. `.env`, `.env.*`, and `*.local` are gitignored. `.env.example` is the exception.
- `node_modules/`, `dist/`, `.astro/`, logs, and local caches are gitignored.
- The current build does not load environment variables. The running website is configured through `site.json` and `global.css`.

## Project structure

```text
/
├── public/
│   └── images/                 # Static images
├── src/
│   ├── components/
│   │   ├── CallButton.astro    # tel: link from site.json
│   │   ├── ContactForm.astro   # Formspree inquiry form
│   │   ├── Footer.astro
│   │   └── Header.astro
│   ├── data/site.json          # Business details, phone, form config
│   ├── layouts/BaseLayout.astro
│   ├── pages/                  # Home, Services, FAQ, Contact
│   └── styles/global.css       # Brand colors and font
├── .env.example                # Placeholder secrets, unused by the build
├── astro.config.mjs
└── package.json
```
