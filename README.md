# Builder8 docs

User documentation for [Builder8](https://builder8.aiaid.nl) — the AI website
generator. Hosted by Mintlify on the free Hobby tier and served at
**docs.builder8.aiaid.nl**.

Plan and rationale: see `plans/2026-05-06-user-docs-implementation-plan.md`
in the main Builder8 repo.

## Local development

The Mintlify CLI is published as `mint` (renamed from `mintlify`).

```bash
# Install once
npm i -g mint

# From the repo root (where docs.json lives)
mint dev          # http://localhost:3000
mint broken-links # validate internal links
```

If `mint dev` errors on first run, try `mint update` to refresh the CLI.

## Repo layout

```
builder8-docs/
├─ docs.json                 # navigation, theme, brand, deployment
├─ index.mdx                 # homepage (Welkom)
├─ aan-de-slag/              # IA section: Getting Started
├─ prompten/                 # IA section: Prompting & iterating
├─ werkblad/                 # IA section: The /chat workspace
├─ preview/                  # IA section: Preview & exporting
├─ credits/                  # IA section: Credits & subscriptions
├─ probleemoplossing/        # IA section: Troubleshooting
├─ referentie/               # IA section: Reference & support
├─ logo/                     # placeholder Mintlify logos
├─ favicon.svg               # placeholder favicon
├─ .mintignore               # files excluded from the deployed site
└─ <starter content kept on disk, mintignored>
```

## Conventions

- **Language**: Dutch first. English mirror is a post-launch stretch goal.
- **Tone**: informal `je`, matching the product UI.
- **One source of truth for facts that change**: link to live pages on
  `builder8.aiaid.nl` rather than duplicating, where possible.
- **Don't promise features that don't ship.** If a feature isn't live in
  production, it doesn't get a docs page.

## Publishing

Mintlify auto-deploys on push to `main` once the GitHub app is connected.
See the Mintlify dashboard at https://dashboard.mintlify.com.

DNS: `docs.builder8.aiaid.nl` is a CNAME pointing at the host shown in the
Mintlify dashboard's Domains tab.

## Resources

- [Mintlify docs](https://mintlify.com/docs)
- [Mintlify component reference](https://mintlify.com/docs/components)
- [docs.json schema](https://mintlify.com/docs.json)
