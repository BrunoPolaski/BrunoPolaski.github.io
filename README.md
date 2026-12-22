# Bruno Polaski · portfolio + Halo UI

My portfolio, live at **https://brunopolaski.github.io**, built on Halo UI: a monochrome design system for Nuxt 4 with ink-on-white components, dependency-free SVG charts, and canvas pixel effects.

Halo UI lives in the private repo [BrunoPolaski/halo-ui](https://github.com/BrunoPolaski/halo-ui) and comes in as a Nuxt layer (`extends` in `nuxt.config.ts`, pinned to a tag). Install and build need `GIGET_AUTH` set to a token that can read it: locally `export GIGET_AUTH=$(gh auth token)`, in Actions the `HALO_UI_TOKEN` secret.

- `/` is the portfolio (pt-BR first, also English and Spanish).
- `/halo` is the Halo UI docs site, served from the layer.

```bash
pnpm install
pnpm dev        # http://localhost:3000 (portfolio) and /halo (docs)
pnpm lint
pnpm typecheck
pnpm test       # contact links + locale detection (node:test)
pnpm generate   # static site in .output/public
```

## Deploy

Every push to `main` (and a daily scheduled run, to refresh the GitHub stats) builds the static site with
`pnpm generate` and publishes it to GitHub Pages via `.github/workflows/deploy.yml`.
The repo-count and language data are fetched from the GitHub API at build time.

### Contact form and WhatsApp

Set these as repository variables (Settings → Secrets and variables → Actions → Variables).
They ship inside the public page, so none of them is a secret. Each one is optional:

| Variable | Used for | Without it |
|---|---|---|
| `NUXT_PUBLIC_WHATSAPP` | "Hire me" and the form's WhatsApp option (digits with country code) | "Hire me" opens email; no WhatsApp option |
| `NUXT_PUBLIC_EMAILJS_SERVICE_ID` | EmailJS service that sends the form | the form opens the visitor's mail app |
| `NUXT_PUBLIC_EMAILJS_TEMPLATE_ID` | EmailJS template: paste `emails/contact.html` into it | 〃 |
| `NUXT_PUBLIC_EMAILJS_PUBLIC_KEY` | EmailJS public key | 〃 |

The template's settings (subject, recipient, reply-to) are listed at the top of `emails/contact.html`.
For local runs, put the same names in a `.env` file.

## Layout

```
app/
  components/folio/       portfolio sections: <FolioPatterns>, <FolioSaga>, <FolioHexagon>, <FolioWordmark>, ...
  composables/useLocale   portfolio locale
  i18n/                   portfolio copy: pt-BR.ts (the shape every locale must match), en.ts, es.ts
  pages/index.vue         the portfolio
  plugins/gsap.client.ts  GSAP for the portfolio animations
  utils/                  contact links and locale detection
server/api/               github-languages: public repos per language, for the repo count in About
emails/contact.html       HTML for the EmailJS template behind the contact form
```

Tokens, `<Ui*>`, `<Chart*>` and `<Fx*>` components, `useTheme`, `useToast`, `useWidth`, `useFrameLoop`, `useShader` and the `/halo` pages come from the Halo UI layer. Components are auto-imported by folder: the layer's `components/ui/Button.vue` becomes `<UiButton>`.

## Theming

Components only read role tokens (`--ink`, `--surface`, `--line`, ...). To rebrand, override them in the Halo UI layer's `tokens.css`, or redefine them in this app's CSS.
Dark mode follows the OS; the sidebar switch stores an override in a `theme` cookie so SSR renders the right theme.

A component on a permanently dark surface (the hero, `<UiCard tone="ink">`) redefines the ink roles locally, so every nested component inverts with no extra props.

## Principles

- Native first: `<dialog>` for modals, the popover API for menus, `<details>` for the accordion, native form controls.
- Color is reserved: charts use the validated categorical palette; status colors always come with an icon and a label; `--signal` is used only for focus rings and motion.
- Acrylic (`.acrylic`: tint + backdrop blur + grain) is the one surface material, used by the top bar, menus and dialogs.
- Motion (2D canvas and WebGL shaders) pauses off screen and holds a still frame under `prefers-reduced-motion`.
