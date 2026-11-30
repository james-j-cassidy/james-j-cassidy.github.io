<a href="https://james-j-cassidy.github.io/">
  <img alt="james-j-cassidy.github.io: the long version of my resume. James Joseph Cassidy, Software Architect and Technical Leader. React 19, TypeScript, Vite, SCSS Modules, Zustand, GitHub Pages, WCAG AAA contrast." src=".github/social-preview.png" width="100%">
</a>

# james-j-cassidy.github.io

The source of my personal site, **[james-j-cassidy.github.io](https://james-j-cassidy.github.io/)**. The site is the long version of my resume: my career, how I design systems, my tech stack and my own project, Focus Frame. The code is part of the story: the site shows its own decision records, quality gates and live contrast checks.

I'm James Joseph Cassidy, a software architect and technical leader with 25+ years of experience, and a U.S. Air Force veteran. [LinkedIn](https://www.linkedin.com/in/jamesjosephcassidy/) · [Resume (PDF)](https://james-j-cassidy.github.io/resume.pdf) · [Hire me](https://james-j-cassidy.github.io/#contact)

## What's on the site

Seven sections, each told as a short story you scroll through:

| Section                                                                             | What it shows                                                                    |
| ----------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| [Introduction](https://james-j-cassidy.github.io/#introduction)                     | Who I am, where I started, how I work and what I'm looking for.                  |
| [Professional Journey](https://james-j-cassidy.github.io/#professional-journey)     | Eight stops, from a cloud-native platform today back to the U.S. Air Force.      |
| [Architecture Expertise](https://james-j-cassidy.github.io/#architecture-expertise) | How I design, decide, modernize and ship, with this site's own decision records. |
| [Tech Stack](https://james-j-cassidy.github.io/#tech-stack)                         | Each technology and tool, with the roles that used it, and when.                 |
| [Featured Projects](https://james-j-cassidy.github.io/#featured-projects)           | Focus Frame, the work-management app I built from the ground up.                 |
| [Leadership & Results](https://james-j-cassidy.github.io/#leadership-results)       | How I lead, and the results that stuck.                                          |
| [Contact](https://james-j-cassidy.github.io/#contact)                               | A Hire Me form that shows how likely I am to look before you send it.            |

## How it's built

A static single-page app. Vite and strict TypeScript build it, and GitHub Pages serves it: no server to patch and nothing that runs up a bill.

| Layer           | How                                                                                                                                                                                  |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Build & hosting | Vite, strict TypeScript, Oxlint and Prettier. GitHub Actions deploys to GitHub Pages on every push to `main`.                                                                        |
| Styles & tokens | SCSS and CSS Modules, one folder per component. Design tokens for color, space and motion, with 7:1 contrast in every theme. Logical properties, so right-to-left layouts mirror.    |
| State           | Small Zustand stores for navigation and preferences. Theme and motion choices are remembered in the browser. The address tracks the section, so Back and Forward work.               |
| Components      | React 19, one component per item, each in its own folder. Native elements first: buttons, dialogs and tabs with full keyboard support. Every animation has a reduced-motion version. |
| Content         | All text lives in `src/content/`, outside the components, ready for translation. A language selector with right-to-left support is built in.                                         |

Three runtime dependencies: React, React DOM and Zustand. Every animation and control is made here. The trade-offs are written down as decision records, and the site shows them in [Architecture Expertise](https://james-j-cassidy.github.io/#architecture-expertise/decisions):

- **ADR-001, Zustand for shared state.** State management is a solved problem: building my own adds risk without adding value.
- **ADR-002, a static site.** Static files on GitHub Pages. Every demo runs in the browser, with no AI or paid APIs.
- **ADR-003, platform first, few libraries.** Build on the web platform. Use a library only for a solved problem, and only once its workings are understood.

### Accessibility

The site is built to WCAG AAA where it can be:

- Every text color reaches 7:1 contrast in the light and the dark theme. The Introduction measures the colors on screen and shows the result live.
- Keyboard first: a skip link, roving focus in tab lists, and WAI-ARIA patterns on native elements.
- Every animation has a reduced-motion version, used when the device asks for less motion.
- Touch targets are at least 44 px. Paragraph lines are no wider than 80 characters, with 1.5 line spacing.

### Deep links

Every part of the site has its own address, in the form `#section/key`. For example, [`#featured-projects/focus-frame.question`](https://james-j-cassidy.github.io/#featured-projects/focus-frame.question) opens the first chapter of Focus Frame. The site search uses the same links.

## Project layout

```
src/
  content/      All text on the site, one file per section
  components/   One folder per component: .tsx and .module.scss
  hooks/        Section routing, deep links, carousels, reduced motion
  state/        Zustand stores: navigation, preferences, the Hire Me form
  search/       The site search index
  styles/       Design tokens and global styles
  i18n/         Languages and text direction
public/         Resume PDF, share image, redacted Focus Frame screenshots
tools/
  resume/       resume.html and the script that prints it to public/resume.pdf
  hire-me-sheet/  The Google Apps Script that saves Hire Me offers to a Google Sheet
```

## Run it locally

Node 22 and npm 11 (the npm that wrote `package-lock.json`).

```sh
npm ci
npm run dev           # local server with hot reload
npm run build         # type-check and build to dist/
npm run lint          # Oxlint
npm run format:check  # Prettier
npm run resume        # print tools/resume/resume.html to public/resume.pdf with headless Chrome
```

## Deploy

[`.github/workflows/deploy.yml`](.github/workflows/deploy.yml) runs on every push to `main`: install, lint, a type-checked build, then publish `dist/` to GitHub Pages. One deploy runs at a time.

## Contact

The fastest way to reach me is the [Hire Me form](https://james-j-cassidy.github.io/#contact). It goes straight to me, not to a recruiter or an agency.
