# Marvin Silverio — Portfolio

A personal portfolio built with React and TypeScript to present my work across workflow automation, AI-assisted systems, and frontend development. The site pairs a minimal, responsive interface with detailed project case studies and a browsable project archive.

[![Visit Live Site](https://img.shields.io/badge/Visit_Live_Site-marvinsilverio.vercel.app-2ea44f?style=for-the-badge&logo=vercel&logoColor=white)](https://marvinsilverio.vercel.app)

## What’s inside

- A focused homepage with a featured build, selected projects, capabilities, education, and contact links
- A paginated project archive and reusable case-study pages at `/projects/:slug`
- Data-driven project details, including architecture, screenshots, implementation notes, and takeaways
- Light and dark themes, keyboard-accessible controls, and reduced-motion support
- A portfolio assistant interface that can stream responses from a separately hosted API
- Vercel configuration for client-side route fallback and response headers

## Built with

React 19 · TypeScript · Vite · Tailwind CSS 4 · Motion · Lenis

## Run locally

**Requirements:** Node.js `>=22.12.0 <23` and npm.

```bash
git clone https://github.com/emjayyy02/marvinsilverio.git
cd marvinsilverio
npm install
npm run dev
```

Vite prints the local development URL in the terminal. To create and serve a production build:

```bash
npm run build
npm run preview
```

### Portfolio assistant

The chat interface sends requests to the URL in `VITE_PORTFOLIO_ASSISTANT_API_URL`. The frontend can build without it, but assistant replies require a compatible API endpoint. Add the variable to a local `.env.local` file or configure it in your deployment environment. The API service itself is maintained separately from this repository.

## Routes

| Path | Page |
| --- | --- |
| `/` | Portfolio homepage |
| `/projects` | Project archive |
| `/projects?page=N` | Paginated archive |
| `/projects/:slug` | Project case study |
| `/skills` | Skills and capabilities |

## Project structure

```text
src/
├── components/   Shared interface components
├── contexts/     Theme state and provider
├── data/         Portfolio content, skills, and project catalog
├── lib/          Routing, motion preferences, and assistant client
└── pages/        Homepage, archive, skills, and case-study routes
public/
├── images/       Project and profile imagery
├── icons/        Locally stored technology icons
└── media/        Featured project video and poster
```

### Updating the portfolio

- Edit identity, education, certifications, contact links, and footer copy in [`src/data/content.ts`](src/data/content.ts).
- Edit capability groups in [`src/data/skills.ts`](src/data/skills.ts).
- Add or update project records, case studies, and evidence in [`src/data/projectCatalog.ts`](src/data/projectCatalog.ts).
- Add matching image assets under `public/images/` and reference them from the relevant project record.

The homepage, archive, and case-study routes share the same project catalog, so a project’s details stay in one place.

## Useful commands

| Command | Purpose |
| --- | --- |
| `npm run dev` | Start the local Vite server |
| `npm run typecheck` | Run TypeScript checks |
| `npm run lint` | Run Oxlint |
| `npm run build` | Typecheck and build for production |
| `npm run preview` | Preview the production build locally |

## Deployment

The app is a static Vite site. Build with `npm run build` and publish the generated `dist/` directory. The included [`vercel.json`](vercel.json) rewrites application routes to `index.html` for the client-side router and configures response headers. If deploying elsewhere, configure an equivalent SPA fallback so direct visits to project and skills routes work.

## License

This project is available under the [MIT License](LICENSE).

## Contact

[LinkedIn](https://www.linkedin.com/in/silveriomarvin1emj) · [Email](mailto:marvinsilverio.dev@gmail.com) · [GitHub](https://github.com/emjayyy02)
