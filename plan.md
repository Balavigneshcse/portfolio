# Portfolio plan

Last updated: 3 December 2026

## Goal

A personal portfolio website, built from an empty folder to a public URL, that impresses the person who opens it.

- I write every line of code and do every step myself. Claude only guides, explains, reviews and helps debug.
- Frontend design is the most important thing.
- The backend is small, and its logic must be correct.

## Decisions

| Topic | Decision |
|---|---|
| Frontend | Plain HTML, CSS, JavaScript (no frameworks) |
| Backend | Java 21 + Spring Boot 4.2.0, built with Maven (through the Maven wrapper) |
| Database | PostgreSQL 18 |
| Editors | VS Code for the frontend, IntelliJ IDEA for the backend |
| Themes | Light and dark mode, both fully designed, with a switch button |
| Colours | White page in light mode, charcoal in dark mode, warm grey cards. Five accents (blue, green, berry, amber, violet), one chosen per visit. The main button blends two colours. Hex codes go in `design.md` |
| Fonts | Inter for everything, loaded from Google Fonts: weight 800 for headings, 500 for buttons and small labels, 400 for normal text |
| Time | Minimum 1 hour a day, starting 4 December 2026 |
| Order | Frontend in December, backend in January |
| Frontend live by | 4 January 2027 |
| Backend done by | About 8 February 2027 |

## What the finished site is

A one-page portfolio with four sections: hero/about, skills, projects, contact. It looks good on a phone and on a laptop.

Behind it is a small API with three endpoints:

| Endpoint | What it does |
|---|---|
| `GET /api/health` | Says the API is awake |
| `GET /api/projects` | Returns my projects from PostgreSQL |
| `POST /api/contact` | Validates a message on the server and saves it |

Not included, on purpose: admin page, login, sending email, skills stored in the database.

## How it is hosted (all free)

| Part | Folder | Host | Why |
|---|---|---|---|
| Frontend | `docs/` | GitHub Pages | Never sleeps, so the design appears instantly |
| Backend | `backend/` | Render | Free, deploys from GitHub using a Dockerfile |
| Database | | Local PostgreSQL 18 while developing, Neon online | Neon's free tier does not expire |

Free backend hosts sleep after 15 idle minutes and take about a minute to wake. So the page shows its project cards immediately from a JSON file, and swaps in live data when the API answers.

Everything is in one public GitHub repository:

```
portfolio/
  docs/        frontend (opened in VS Code)
  backend/     Spring Boot project (opened in IntelliJ)
  plan.md      this file
```

## Month 1: frontend (4 December to 4 January)

One session is about 1 hour. Tick each item when its checkpoint passes.

### Dec 4–5: first page on the internet
- [x] Day 1: make the folder a git repository, write the ignore rules, write a first `docs/index.html`, first commit
- [x] Day 2: create the GitHub repository, push, turn on GitHub Pages

Done on 3 December, a day early. Live at https://balavigneshcse.github.io/portfolio/

Checkpoint: my name shows at `https://<username>.github.io/<repo>/`, and a second pushed change appears there.

### Dec 6–7: design plan
- [ ] Pick two or three portfolio sites I like and say what I like about each
- [ ] Decide the sections and their order; sketch the layout on paper for phone and laptop
- [x] Choose colours (done 4 December)
- [x] Choose fonts (done 4 December)

Checkpoint: a sketch and a short list of colours and fonts I can build from.

### Dec 8–10: HTML with real content
- [ ] Hero/about, skills, three project cards, contact form (no behaviour yet), email link
- [ ] Proper structure: header, nav, main, sections, footer; every input has a label

Checkpoint: the live page shows all four sections with no CSS, and each menu link jumps to its section.

### Dec 11–19: CSS
- [ ] Colour and font variables for both light and dark themes, typography, spacing
- [ ] Layout with flexbox and grid, written for phones first
- [ ] Navigation, project cards, form and button styles, hover and focus states

Checkpoint: at phone width there is one column and no sideways scrolling; at laptop width the projects form a grid; the live site looks the same on a real phone.

### Dec 20–22: JavaScript interactions
- [ ] Light/dark switch button that remembers the visitor's choice
- [ ] Mobile menu button
- [ ] Sections animate in on scroll
- [ ] Contact form checks its fields and shows messages (nothing is sent yet)

Checkpoint: the menu opens and closes on a phone, an empty form shows messages without reloading the page, and the browser console has no errors.

### Dec 23–26: JavaScript data
- [ ] Build the project cards from an array in JavaScript
- [ ] Move the data to `docs/data/projects.json` and load it with `fetch`
- [ ] Show a loading state and an error message

Checkpoint: adding one project to the JSON file adds one card on the live site.

The shape of this JSON file becomes the contract for the API in January: `id`, `title`, `summary`, `techStack`, `repoUrl`, `liveUrl`.

### Dec 27–Jan 2: polish
- [ ] Final text, images compressed, favicon, link preview tags
- [ ] Animations refined; contrast and keyboard focus checked
- [ ] Lighthouse accessibility score of 90 or more on mobile
- [ ] README with the live URL
- [ ] 15-minute tool check for January: set `JAVA_HOME` to JDK 21, try the PostgreSQL password

### Jan 3–4: buffer and launch
- [ ] A friend opens the URL on a phone and can read and use everything
- [ ] URL goes on my CV

## Month 2: backend (5 January to about 8 February)

| # | What I build | Sessions | Checkpoint |
|---|---|---|---|
| 1 | Spring Boot project, `GET /api/health`, then `GET /api/projects` from a list in Java | 6 | `http://localhost:8080/api/projects` returns the same JSON shape as `projects.json` |
| 2 | Dockerfile and deployment to Render | 3 | The API answers on a public HTTPS URL |
| 3 | Connect the page to the API (CORS) and handle the API waking up | 4 | The live page shows cards at once, then switches to live data |
| 4 | PostgreSQL by hand: database, user, tables, constraints | 3 | I can create a table and explain why a bad insert fails |
| 5 | Spring Boot connected to PostgreSQL, locally and then online (Neon) | 5 | The app creates its tables from my SQL files on both |
| 6 | Projects served from the database | 3 | A project added by a new SQL file appears on the live site |
| 7 | Contact form end to end | 6 | A message from the live site is validated and saved; bad input shows errors next to the fields |
| 8 | One automated test and production settings | 3 | Tests pass; errors from the live API are tidy JSON |

If I fall behind, a backend feature is cut (the contact form first). Design time and backend quality are not cut.

## How each session works

1. I say in two sentences what I did last time.
2. One goal and one checkpoint I can see.
3. At most three new ideas.
4. Before running something, I say what I expect to see.
5. Run it, compare, understand the difference.
6. Commit, push, look at the live URL.

How Claude teaches:

- **Something new:** a small example in a different topic (a `Book`, an `/api/hello`), explained line by line. I type it, then adapt it to my portfolio myself.
- **A variation on something I have seen:** only a description of what it must do and how to check it. I write it first.
- **Commands and settings:** the exact text, with one sentence on what each line does. I still type it.
- **Reviews:** I share the whole file and what I expected. Claude asks a question before giving an answer.
- **Passwords:** never typed into the chat.

## Git habits

- Small commits, each one a working change. Short messages that say what changed: "Add responsive nav".
- Before each commit: `git status`, then `git diff`, then add files by name.
- Push at the end of every session and look at the live site.
- Never commit: passwords, `local.properties`, `.env`, `target/`, `.idea/`, `.vscode/`.

## My machine (checked 3 December 2026)

| Tool | Status |
|---|---|
| Java | JDK 25 runs when I type `java`. JDK 21 is at `C:\Program Files\Java\jdk-21.0.12.1` and must be selected for this project. `JAVA_HOME` is not set. |
| Maven | Not installed. Not needed: the Spring Boot project carries its own wrapper (`.\mvnw.cmd`). |
| Git | 2.55. New repositories default to `master`, so I use `git init -b main`. |
| PostgreSQL | 18, running as a Windows service. `psql` is at `C:\Program Files\PostgreSQL\18\bin` and is not on PATH yet. |
| Editors | IntelliJ IDEA 2026.2.2, VS Code 1.141 |

## Spring Boot 4 warnings (for January)

Spring Boot 4.2.0 came out in November 2026. Most tutorials show version 3 and some of their code no longer works.

| Old tutorials say | Use now |
|---|---|
| `spring-boot-starter-web` | `spring-boot-starter-webmvc` |
| `javax.persistence`, `javax.validation` | `jakarta.persistence`, `jakarta.validation` |
| `@MockBean` | `@MockitoBean` |
| `server.error.*` properties | `spring.web.error.*` |
| `spring.jpa.hibernate.ddl-auto=update` | `validate`, with SQL migration files |

On start.spring.io the defaults are Gradle and Java 17, so Maven and Java 21 must be selected by hand.

## Still to check or decide

- [x] GitHub account exists
- [x] Repository name: `portfolio`, at https://github.com/Balavigneshcse/portfolio (the site will be at https://balavigneshcse.github.io/portfolio/)
- [x] Which email appears in public commits: my own
- [ ] Which three projects go on the page
- [ ] Do I remember the PostgreSQL password from installation
- [ ] Does the Maven wrapper run on this machine (never tried; my Windows user folder has a space in its name)
- [ ] Am I happy with a Dockerfile for deployment and Flyway for running SQL files
- [ ] Generate the Spring Boot project on start.spring.io and read every file, or type the build file by hand
- [ ] Docker image names for Java 21 (to confirm in January)
- [ ] Does the app fit in Render's 512 MB memory (to measure in January)

## Progress log

| Date | What I did |
|---|---|
| 3 Dec 2026 | Plan agreed. Created the empty GitHub repository `portfolio`. |
| 3 Dec 2026 | Made the folder a git repository, wrote `.gitignore`, wrote the first `docs/index.html`, made three commits, pushed to GitHub, turned on GitHub Pages. The first page is live. Learned: untracked → staged → committed, commit vs push, local vs remote repository, HTML typos fail silently. |
| 4 Dec 2026 | Looked at real handmade portfolio sites for reference. Chose the colours for both modes: white page, warm grey cards, near-black text, five accents and a two-colour blend for the main button. Learned: a blend only looks clean between neighbouring colours of similar brightness, dark orange looks brown, and every text colour needs a contrast of at least 4.5 to 1 against its background. |
| 4 Dec 2026 | Compared eleven font options set in my own colours and chose Inter for everything. Wrote the colours into `design.md` and committed them. |
