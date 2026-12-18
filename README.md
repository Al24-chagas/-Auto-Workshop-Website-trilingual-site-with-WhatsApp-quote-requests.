# Auto-Workshop-Website: trilingual site with WhatsApp quote requests

Case study from a small-business project: a website for an independent car workshop in Ireland. It is based on a real engagement, but **every business name, person, address and phone number in this repository is fictional** (Hartfield Garage, Northbridge, Co. Meath, +353 00 000 0000). The service photos are stock photos.

![Home page, dark mode](docs/screenshots/readme-hero.jpg)

**TL;DR:** An independent mechanic had no website and no inbox to check, but he already ran his business on WhatsApp. I built a fast website in English, Portuguese and Spanish that turns a quote request into a ready-to-send WhatsApp message, with no backend to run. I wrote the requirements and design first, got them approved, then shipped in small steps with the client's feedback after each one. I also prepared everything the owner needs to run the site without me.

## The problem

The owner of a small workshop speaks three languages (English, Portuguese, Spanish) and so do his customers. He wanted to be found online and to receive quote requests, but:

- he has **no email or form inbox** to check, only WhatsApp;
- a typical "contact form" would need a server, spam protection and someone to read it;
- he needed to **approve the look** before paying, and to be able to **leave me** later without losing the site.

So the question was not "how do I build a website?". It was "what is the smallest thing that gets him customers, that he will actually use every day, and that he fully owns?"

## How I thought about it

1. **Start with a real small business, not a template.** My bigger idea is to sell systems that help small businesses answer faster and lose fewer customers, not just websites. A real workshop is the best test. The website is level one; a workshop-management app (parts, purchases, vehicles, repair jobs) comes after the first step is validated.
2. **Write the spec before the code.** I asked for `requirements.md`, `design.md` and `tasks.md`, reviewed them, answered the open questions (name, hours, address, what claims the workshop may make), and only then allowed implementation. Each phase ends with a validation gate: if the website passes, the next step starts.
3. **Use the channel the customer already uses.** The owner reads WhatsApp all day. So the quote form does not store anything: it writes the message and opens WhatsApp. Nothing to host, nothing to secure, nothing to forget to check.
4. **Let the brand lead.** I used a reference screenshot only for mood. The colours, in the end, come from the workshop's own logo (silver and black). I kept the first orange idea as a second option so the owner can compare and choose.
5. **Plan the exit on day one.** Domain, hosting and repository should be in the owner's name. I wrote a handover guide before there was anything to hand over.

## What I built

| # | Feature | What it does for the user |
|---|---|---|
| 1 | Three languages (EN, PT, ES) | The visitor picks a language once and it is remembered. Demo links can force one with `?lng=pt` |
| 2 | Light and dark mode | Follows the system setting by default, remembered after the first choice |
| 3 | Five services, with an NCT check | Diagnostics, suspension, mechanical repairs, oil change and a pre-NCT inspection. The NCT text says clearly that the workshop is *not* an official test centre |
| 4 | **Quote request through WhatsApp** | Validates the form, writes the message in the visitor's language and opens WhatsApp. No server, no email |
| 5 | Brand-led design with two style options | Silver (default) or orange, switched in the demo bar or with `?palette=orange` |
| 6 | Motion that respects people | Scroll entrances, card hover effects, page transitions. All switched off for visitors who prefer reduced motion |
| 7 | Photo or video slot per service | Drop a file with the service name in a folder and it appears, with placeholder art until then |
| 8 | Handover kit | Owner guide, exit checklist, client demo guide, GitHub guide |

![Service cards](docs/screenshots/readme-services.jpg)

### How a quote request travels

```mermaid
flowchart LR
  V[Visitor on phone or laptop] -->|fills a short form| F[Form with validation]
  F -->|builds a message in the visitor's language| L["wa.me click-to-chat link"]
  L --> W[WhatsApp opens with the message ready]
  W -->|visitor presses send| O[Owner's phone]
```

### Architecture

```mermaid
flowchart TB
  subgraph Browser
    A[React single-page app]
    T[Translations: en, pt, es]
    S[Design tokens: colours, light and dark]
  end
  H[Static hosting: Netlify, Cloudflare Pages or Vercel]
  E[Environment file: phone, address, map link]
  A --- T
  A --- S
  H -->|serves static files| A
  E -.->|read at build time; real values are never committed| A
  A -->|click-to-chat link| W[WhatsApp]
  P["Next phase: private workshop app<br/>Supabase: Auth, Postgres with one workshop per tenant, Storage"] -.->|designed, not built yet| A
```

| Phone layout | Quote form (Portuguese, light mode) |
|---|---|
| ![Phone home](docs/screenshots/readme-mobile-home.jpg) | ![Phone quote form](docs/screenshots/quote-mobile-light-pt.jpg) |

## Problems I hit and how I solved them

| Problem | What I did |
|---|---|
| The company npm registry rejected my token (E401) and blocked the install | I did not touch the global setting. I asked what the public registry would cost (nothing) and what risk it had, then used a project-only `.npmrc` that points to the public registry |
| "Contact form" needs a server and someone to read it | Replaced it with a WhatsApp click-to-chat link. Validation runs synchronously on the click, so the browser does not block the new tab, and a fallback button stays on screen |
| In the real engagement, the client's phone number and address would have ended up on GitHub | Moved contact details to environment files. `.env` holds placeholders (here, fictional values), `.env.local` holds real values and is ignored by Git. Checked with `git grep` before the first commit. Documentation screenshots come from a mode that shows placeholders |
| A client animation brief with ready-made snippets | I kept the ideas and changed what would break: a parallax that moved the whole hero, images hidden until a script ran, a third-party CDN library that does not fit a single-page app. Rebuilt each effect so nothing stays hidden if JavaScript fails |
| Header overflowed on small phones | Found by a sweep of 252 combinations (language, theme, page, width from 320 px up) with real scrollbars. Fixed with compact controls |
| Netlify refused my zip | Windows wrote folder separators as backslashes. I rebuilt the archive with forward slashes |
| "Can the client take over or copy my project from the demo link?" | Worked out what a public link really exposes: the built site, not the source code, the repository or my hosting account. Decided on a written agreement, a private repository, no `.env.local` in Git, and taking the demo down after approval |
| A text edit script silently corrupted one of my documents | Noticed the garbled words while reviewing, traced it to a PowerShell array-flattening mistake, rewrote the file, and scanned every project file for the same damage |

## Engineering decisions I'm proud of

- **Claims the business can stand behind.** The reference design promised a warranty; the workshop does not offer one, so the site does not either. The NCT service says what it is and what it is not.
- **Privacy by design.** Contact details live outside the code. The site sets no cookies and has no analytics; the browser only remembers the visitor's own language and theme. A quote request goes straight from the visitor to the owner. For the next phase, sample data is fictional and every table carries a workshop id for future multi-workshop use.
- **Graceful degradation.** Without JavaScript animations the content is still visible; with reduced motion it is static; if a service has no photo, a placeholder shows; if the WhatsApp tab is blocked, a button appears.
- **One source of truth for text.** Every visible string lives in three JSON files. A test fails if a key is missing in any language, so Portuguese and Spanish can never fall behind English.
- **Design tokens.** Colours are CSS variables. Light mode, dark mode and the second style option are three small sets of values, not three stylesheets.
- **Safe rollout of the demo.** Search engines are told to stay away (`noindex`), the link goes only to the client, and the plan is to take the demo down after approval.

## Languages, tools and practices

| Area | What I used |
|---|---|
| Languages | TypeScript (strict), CSS, HTML, PowerShell |
| Frontend | React 19, Vite, React Router, i18next, React Hook Form with Zod, lucide icons, CSS custom properties |
| Quality | Vitest, Testing Library, ESLint, a scripted browser sweep, headless browser screenshots |
| Accessibility | Labelled fields, visible focus, contrast checked per theme, reduced-motion support, small-screen layouts down to 320 px |
| Delivery | Git, static hosting, environment files, a handover guide and an exit checklist |
| Planned | Supabase (Auth, Postgres with row-level security, Storage) for the private workshop app |
| Process | Spec-driven development: requirements, then design, then tasks, then code, with a review gate between phases |

**About AI:** I used an AI coding assistant (Kiro) with a spec-driven workflow. I set the business goals and constraints, answered the open questions, approved the requirements and design before any code was written, made the product decisions (languages, WhatsApp-only requests, no warranty claims, silver palette, what to keep or reject from outside snippets), reviewed every iteration on a laptop and a phone, and ran the publishing steps myself. The assistant wrote most of the code and documents under that direction.

## Results

- 5 pages, 3 languages, 2 colour modes, 2 style options and 5 services
- 29 automated tests, plus a scripted sweep of 252 language, theme, page and screen-width combinations with no overflow, missing text or broken image
- About 1,500 lines of TypeScript. Production build: about 156 KB of JavaScript and 7 KB of CSS (gzipped), plus about 1 MB of images
- A demo published for the client to open on his own phone, and a handover kit so he is never locked in

## What I learned

- Ask which tool the customer *already checks every day* before designing any form.
- A real client changes the order of the work: the logo decided the colours, and "no inbox" decided the architecture.
- Third-party snippets are ideas, not code to paste. Read them for what can break.
- Check on a small phone with real scrollbars, not only on a wide screen.
- Decide who owns the domain, hosting and code before you build, not after you are paid.
- Keep private data out of the repository from the first commit. Removing it later is much harder.
- Review generated edits, not only generated features. A silent text corruption is easy to miss.

## Run it

See the [developer guide](docs/DEVELOPER-GUIDE.md). In short: `cd web`, `npm install`, `npm run dev`.

## Project documents

[`requirements.md`](requirements.md) · [`design.md`](design.md) · [`tasks.md`](tasks.md) · [Developer guide](docs/DEVELOPER-GUIDE.md) · [Handover guide (Portuguese)](docs/HANDOVER.pt-BR.md) · [Client demo guide (Portuguese)](docs/DEMO-PARA-O-CLIENTE.pt-BR.md) · [GitHub guide (Portuguese)](docs/GITHUB-STEP-BY-STEP.pt-BR.md)

## Credits and licence

Logo: a fictional logo made for this portfolio. Stock photos: Pexels (credits in [`web/src/assets/services/CREDITS.md`](web/src/assets/services/CREDITS.md)). Code licence: to be defined by the author.
