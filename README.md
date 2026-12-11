# Interactive CV — Beginner Course

- **Deployed CV:** [kremstaler-digitalhilfe.github.io/astro-beginner-cv](https://kremstaler-digitalhilfe.github.io/astro-beginner-cv/)
- **Explanations:** [kremstaler-digitalhilfe.github.io/astro-beginner-cv/structure-explanation](https://kremstaler-digitalhilfe.github.io/astro-beginner-cv/structure-explanation/)
- **Setup guide** (step-by-step): [courses.kremstaler-digitalhilfe.at — Setup](https://courses.kremstaler-digitalhilfe.at/deutsch/Web-PM_Projekt_Woche/setup-guide.html)
- **Deploy guide** (GitHub Pages): [courses.kremstaler-digitalhilfe.at — Deploy](https://courses.kremstaler-digitalhilfe.at/deutsch/Web-PM_Projekt_Woche/deploy-guide.html)

## Get started

1. Open this project folder in your terminal.
2. Install dependencies (needs [Node.js](https://nodejs.org/) installed):

```sh
npm install
```

3. Start the local site:

```sh
npm run dev
```

4. Open the URL shown in the terminal (usually **http://localhost:4321/astro-beginner-cv**).

The CV is that address. A second page explains Astro and the file structure: **http://localhost:4321/astro-beginner-cv/structure-explanation**.

Other useful commands:

| Command           | Action                                      |
| :---------------- | :------------------------------------------ |
| `npm run build`   | Build the site into `./dist/`               |
| `npm run preview` | Preview the production build locally        |

---

## Commit your work (Git)

If `npm run dev` is still running in the **same** Git Bash / terminal where you want to type Git commands, **stop it first**, then commit, then start the site again.

### 1. Stop the local site

| OS | How to stop |
| :-- | :---------- |
| **macOS** | Focus the terminal, then press **`Ctrl` + `C`** |
| **Windows** (Git Bash / PowerShell / CMD) | Focus the terminal, then press **`Ctrl` + `C`** |

You should get the prompt back (`$` or `>`). The site at localhost will stop until you start it again.

### 2. Three steps to commit

```sh
git add .
git commit -m "short message about what you did"
git push
```

Example message: `user story 2` or `pdf download button`.

### 3. Start the site again

```sh
npm run dev
```

Tip: you can also keep `npm run dev` running in one terminal and open a **second** terminal for Git — then you do not need to stop/restart. Stopping is mainly useful when you only have one window open.

---

## Structure explanation

**http://localhost:4321/astro-beginner-cv/structure-explanation** — only while `npm run dev` is running.

This page is the `Explanation` component (`src/components/Explanation.astro`), shown by `src/pages/structure-explanation.astro`. German beginner guide in two parts:

1. **Was ist Astro?** — short overview (what Astro is, what it can do, including UI islands from React/Vue/etc.)
2. **Ein Astro-Bauteil** — where HTML, CSS, and JavaScript go inside one `.astro` file

An illustrated file map shows the four zones, top to bottom:

- **JavaScript between `---`** — only when the page is created (imports, props, variables); not sent as-is to the browser
- **HTML** — the visible structure; `{ }` drops in a value from the top
- **CSS in `<style>`** — applies only to this component, not the whole page
- **JavaScript in `<script>`** — ends up in the finished HTML and runs in the browser

Compare with a commented sample file (**Code anschauen**): [ExampleComponent.astro](https://github.com/kremstaler-digitalhilfe/astro-beginner-cv/blob/main/src/components/ExampleComponent.astro) — learning only, not used on the site.

Each zone also notes when something belongs in a shared/global file instead (e.g. `cv-global-styles.css`). The CV page itself is unchanged.

---

## Project structure

```text
/
├── public/
│   ├── images/me.png     ← your profile photo
│   ├── images/goal.png   ← used on the structure-explanation page
│   └── cv-pdf/           ← put your PDF here
├── src/
│   ├── data/cv-raw-data.json      ← your CV content (language, titles, aria, lists…)
│   ├── types/cv.ts       ← data shapes (usually leave alone)
│   ├── components/
│   │   ├── Explanation.astro          ← overview + was kommt wohin (DE)
│   │   ├── ExampleComponent.astro     ← learning sample (not used on the site)
│   │   ├── sections/                  ← CV page blocks
│   │   │   ├── SectionProfile.astro
│   │   │   ├── SectionExperience.astro
│   │   │   ├── SectionEducation.astro
│   │   │   ├── SectionKeyFacts.astro
│   │   │   ├── SectionWhyHireMe.astro ← Why hire me? (task to do)
│   │   │   ├── SectionCvDownload.astro
│   │   │   └── SectionFooter.astro
│   │   └── shared/                    ← reusable pieces
│   │       ├── Navbar.astro
│   │       ├── Pill.astro
│   │       ├── Card.astro
│   │       ├── ProfileContact.astro
│   │       ├── ProfileQuote.astro
│   │       ├── Skills.astro
│   │       ├── SoftSkills.astro
│   │       ├── Languages.astro
│   │       ├── GeneralInformation.astro
│   │       ├── WhyHireMe.astro        ← Why hire me? (task to do)
│   │       └── DownloadButton.astro   ← PDF button exercise
│   ├── layouts/Layout.astro
│   ├── pages/index.astro ← assembles the page from JSON
│   ├── pages/structure-explanation.astro ← lesson page at /structure-explanation
│   ├── styles/cv-global-styles.css  ← shared palette + page layout
│   └── scripts/cv-global-actions.js ← global JS (e.g. fireConfetti)
└── package.json
```

| Path | What it is |
| ---- | ---------- |
| `src/data/cv-raw-data.json` | All text and lists for the CV (`cvLanguage`, `ariaNavbarLabel`, `sectionTitles`, person, …) |
| `src/types/cv.ts` | TypeScript shapes for the JSON (do not edit) |
| `src/components/sections/` | CV sections assembled by `index.astro` |
| `src/components/shared/` | Smaller reusable pieces (nav, card, skills, …) |
| `src/pages/structure-explanation.astro` | Lesson page. Open **http://localhost:4321/astro-beginner-cv/structure-explanation** while the dev server is running |
| `src/styles/cv-global-styles.css` | Shared colors, fonts, page sheet |
| `src/components/**/*.astro` `<style>` | Styles that belong to one component only (e.g. Card border) |
| `src/scripts/cv-global-actions.js` | Global JS helpers (e.g. `fireConfetti`) |
| `public/images/` | Photo files served as `/images/...` |
| `public/cv-pdf/` | PDF files served as `/cv-pdf/...` |

---

## What you edit

- **`src/data/cv-raw-data.json`** — replace the demo person with your real info; also set `cvLanguage`, `ariaNavbarLabel`, and `sectionTitles` if you change language/labels
- **`public/images/me.png`** — your photo (keep it small, under 150 KB; write a clear `photo.alt` in JSON)
- **`src/styles/cv-global-styles.css`** — change colors/fonts in the `CUSTOMIZE` zone (`--purple` for decoration, `--purple-text` for AAA text)
- **Component `<style>` blocks** — change look of one component (example: Card border in `Card.astro`)
- **`src/components/shared/DownloadButton.astro`** — build the PDF download button (starter leaves a placeholder on purpose)
- **`public/cv-pdf/`** — place your PDF file here (e.g. `cv.pdf`)

Demo person in the starter: **Lorem Musterfrau** — replace her with you.

---

## Confetti on the nav pills

`fireConfetti` lives in `src/scripts/cv-global-actions.js` and is loaded globally by the layout. You do **not** need to import it in a component.

Library used: [js-confetti](https://github.com/loonywizard/js-confetti).

Nav pills use `Pill.astro` with a nav `link` (label + href). Optional `confetti` on the link is an **object** passed to `fireConfetti()` — set it in `cv-raw-data.json`. No `confetti` prop → no confetti.

```json
{
  "label": "About",
  "href": "#about",
  "confetti": { "emojis": ["🎉", "✨", "💥"], "confettiNumber": 80 }
}
```

```astro
<Pill link={link} />
```

**Defaults** inside `fireConfetti()` when options are empty/partial: emojis `🎉 ✨ 💥`, `confettiNumber: 100`.

### Customise confetti (in `cv-raw-data.json`)

Same knobs as [js-confetti](https://github.com/loonywizard/js-confetti):

**Emojis**

```json
"confetti": { "emojis": ["🌈", "⚡️", "💥", "✨", "💫", "🌸"] }
```

**Colors** (colored paper — omit `emojis`)

```json
"confetti": {
  "confettiColors": ["#ff0a54", "#ff477e", "#ff7096", "#ff85a1", "#fbb1bd", "#f9bec7"]
}
```

**Radius + number**

```json
"confetti": {
  "confettiColors": ["#ff0a54", "#ff477e"],
  "confettiRadius": 6,
  "confettiNumber": 500
}
```

**Combine**

```json
"confetti": { "emojis": ["🦄"], "emojiSize": 100, "confettiNumber": 30 }
```

| Option | Type | What it does |
| ------ | ---- | ------------ |
| `emojis` | `string[]` | Emoji particles |
| `emojiSize` | `number` | Size of emoji particles |
| `confettiColors` | `string[]` | Colored paper (skips default emojis if `emojis` is omitted) |
| `confettiRadius` | `number` | Size of colored paper pieces |
| `confettiNumber` | `number` | How many pieces |

---

## Do not edit (unless challenge)

- `src/layouts/Layout.astro` — page shell
- `src/types/cv.ts` — TypeScript interfaces for the CV data
- The **DO NOT EDIT** section of `cv-global-styles.css`
- Component logic (loops / props) — read it to learn; don’t rewrite it for the basic tasks

The PDF **button markup is left as a placeholder on purpose** in `DownloadButton.astro` — the download section is already wired; you add the real `<a>` / button yourself.

---

## Icons

Contact icons use **Lucide** via [`astro-icon`](https://github.com/natemoo-re/astro-icon) (inline SVG at build time, no client JS).

Browse all icons here: **[https://lucide.dev/icons/](https://lucide.dev/icons/)**

To use an icon in a component:

```astro
---
import { Icon } from 'astro-icon/components';
---
<Icon name="lucide:mail" size={18} />
```

Replace `mail` with the icon name from the Lucide site (for example `phone`, `map-pin`, `download`).

If you add a **new** Lucide icon name, also list it in `astro.config.mjs` under `integrations → icon → include → lucide`.

- Lucide: ISC license (free for personal and commercial use)
- astro-icon: MIT license

License texts are kept in [`THIRD-PARTY-NOTICES.md`](THIRD-PARTY-NOTICES.md).

---

## GitHub Project setup (trainers)

Local helpers (gitignored):

- `scripts/setup-github-project.sh` — initial board (1× each ticket)
- `scripts/add-github-project-participant-tickets.sh` — add extras for more participants
- `scripts/update-github-project-user-story-bodies.sh` — rewrite existing draft bodies (e.g. language fix) without creating tickets
- `scripts/invite-github-project-collaborators.sh` — add users to a Project board only (GitHub usernames)
- `scripts/invite-github-org-members.sh` — invite to the org by email (optional)
- `scripts/lookup-github-users-by-email.sh` — try `GET /search/users` for public emails only

**Setup** creates on an org Project: field **Gruppe** (swimlanes), **27 draft tickets** (5 US + 4 Bonuses × 3 Gruppen), bilingual EN/DE bodies, and **Size** values. Titles have no `[Gruppe N]` prefix — use the Gruppe field / colors instead.

Requires [`gh`](https://cli.github.com/) (logged in with `project` scope) and `jq`.

```sh
# Example: Project #6
./scripts/setup-github-project.sh 6
```

```sh
# Any org project number
./scripts/setup-github-project.sh <project-number>
```

**Participants** (after setup, when the board already has 1×): add `(N - 1)` extra copies of each US + Bonus **per Gruppe**. Example: `4` → +3 copies × 9 tickets × 3 Gruppen = 81 items.

```sh
./scripts/add-github-project-participant-tickets.sh 6 4
```

```sh
./scripts/add-github-project-participant-tickets.sh <project-number> <participants-per-group>
```

Afterward in the board UI: **Group by → Gruppe**.  
Do **not** re-run either script on a board that already has the expected tickets — both will create duplicates.

**Update bodies only** (no new tickets; matches by title):

```sh
./scripts/update-github-project-user-story-bodies.sh 3
```

**Invite to Project board only** (no org membership; needs GitHub **usernames**, not emails). Default role: **WRITER**.

```sh
gh auth login -h github.com -s project
./scripts/invite-github-project-collaborators.sh 3 alice bob
```

**Invite to org by email** (optional; needs `admin:org`):

```sh
gh auth login -h github.com -s admin:org,read:org,project
./scripts/invite-github-org-members.sh person@example.com
```

Both invite scripts also accept `--file path/to/list.txt` (one entry per line; keep that file local / untracked).

---

## Learn more

- Astro components (props, slots, `<style>`): https://docs.astro.build/en/basics/astro-components/
- Lucide icons: https://lucide.dev/icons/
- js-confetti: https://github.com/loonywizard/js-confetti
