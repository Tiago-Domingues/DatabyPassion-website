# DatabyPassion website

Next.js 16 site. Visual system cloned from growthprotocol.ai. Canonical URL: https://databy-passion-website.vercel.app (www.databypaixao.com later).

## Commands

```bash
npm ci
npm run dev -- -H 127.0.0.1 -p 3000
npm run build
```

## Cursor Cloud specific instructions

- Node 20+ and npm. After `npm ci`, `npm run build` must succeed.
- Do not add Growth Protocol logos, Nestlé/Unilever/etc. client logos, or Jhonny Surf Store to the public site.
- Mercer / EY-Parthenon belong on `/about` only, never the homepage.
- Form is UI-only (no email send). Cookie banner stores consent in `localStorage` key `dbp_consent`.
- English only. Language switcher stays visible showing EN.
- Routes: `/` `/studio` `/about` `/analytics` `/engineering` `/ai` `/products` `/security` `/careers` `/privacy` `/terms`.

## DatabyPassion hub

This repo is part of DatabyPassion (Tiago Domingues). Company context, every project, decisions and history live in the private GitHub repo `Tiago-Domingues/databypassion-hub`.

- **Before starting:** read the hub's `AGENTS.md`, `context/projects.md` and `projects/website.md` (use the GitHub tools, e.g. `get_file_contents` on `Tiago-Domingues/databypassion-hub`). If GitHub can't be reached, read the same files from the snapshot at `/cursor/stores/user/databypassion/hub-snapshot/`. Read other project pages when the work relates to them.
- **When a work session ends:** write a short summary to `/cursor/stores/user/databypassion/inbox/YYYY-MM-DD-website-<topic>.md` covering what changed, decisions, open TODOs and links. If that folder is not available, put the same summary at the end of your final message under the heading "Hub log".
- Never write secrets (tokens, passwords, API keys) into the hub or the inbox.
