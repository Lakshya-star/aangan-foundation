# Aangan Foundation — NGO website demo

A responsive, fictional NGO website for SuPav Solutions to use in client presentations. All people, programs, numbers, events, images, and reports are illustrative. The frontend does not send messages, register volunteers, or process payments.

## Run locally

Requires Node.js 22.13+ (or a compatible newer version) and pnpm.

```sh
pnpm install --frozen-lockfile
pnpm dev
```

Open the URL printed by Vite.

```sh
pnpm exec tsc --noEmit
pnpm build
pnpm preview
```

Deploy the built `dist/` directory to a static host. Navigation uses hash URLs (for example, `#/volunteer`), so direct links work without a server rewrite.

## What to review

- Navigate the home, about, story/mission, team, four program detail pages, impact, and all resources using the header or footer.
- Filter events and select “Volunteer for this event” to open the form with that event selected.
- Try the contact and volunteer forms with fictional data. Required fields are validated and confirmations are shown in the current page only.
- Try one-time vs. monthly giving, preset or custom amounts, and program allocation. The summary updates immediately. No payment details are requested.
- Open gallery photos in a keyboard-accessible dialog, read sample news articles, expand the FAQ, and download the sample reports.

## Technology and customization

- React 19 and TypeScript for views, navigation, component state, and forms.
- Vite for development and production builds; Tailwind CSS v4 for styling.
- DM Sans and Manrope via Google Fonts, with system fallbacks.
- `src/content.ts` holds the program, impact, story, event, and FAQ sample data.
- `src/App.tsx` is the router shell; pages live in `src/pages/`, reusable UI in `src/components/`, and shared theme/icons/primitives in `src/lib/`.
- `src/index.css` defines shared brand colors and typography; `public/images/` contains local WebP imagery.

For a real rollout, replace the fictional content, approve legal policies and image rights, and connect reviewed services for forms and payments in a separate phase.

## Security

- Production builds add a Content Security Policy; `public/_headers` adds hosting headers (read by Netlify and Cloudflare Pages; configure the same on other hosts).
- No secrets, trackers or backend. Forms send and store nothing.
- The site is marked `noindex` because its content is fictional. Remove that for a real launch.

## Folders

`src/components/` holds `layout/`, `sections/`, `forms/` and `three/` (3D village). Pages are in `src/pages/`, shared helpers in `src/lib/`.
