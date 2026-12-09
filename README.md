# akashnaren.github.io

Source for [akashnaren.github.io](https://akashnaren.github.io/), Akash Premkumar's personal site. Built with Vite and TypeScript and hosted on GitHub Pages.

## Local Development

```bash
npm install
npm run dev
```

| Command | Description |
| --- | --- |
| `npm run dev` | Writes the Vite entry to `index.html` and starts the local development server. |
| `npm run build` | Typechecks the project, builds the site into `dist/`, and copies the output to the repository root. |
| `npm test` | Checks the built HTML in `dist/` against the expected content and root files. |

`npm run dev` and `npm run build` rewrite the root `index.html`. Run `npm run build` before committing to restore the published output.

## Structure

| Path | Description |
| --- | --- |
| `src/content.ts` | Site copy: Work, Research, Projects, Profiles, and Mail. |
| `src/render.ts` | Renders the page HTML from the content. |
| `src/style.css` | Site styles. |
| `src/main.ts` | Client-side entry point. |
| `public/` | Static assets, including the favicon, marks, robots.txt, and sitemap.xml. |
| `scripts/` | Build, publish, and check scripts. |
| `.github/workflows/deploy.yml` | GitHub Actions workflow for builds and deployment. |

## Deployment

Pushes to `main` run the GitHub Actions workflow, which builds the site, checks the output, and deploys `dist/` to GitHub Pages. Pull requests run the build and checks without deploying.
