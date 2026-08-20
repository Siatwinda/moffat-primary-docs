# Moffat Primary School – Academic Docs

VitePress documentation site for academic materials at Moffat Primary School, Milenge District.

## Quick Start

```bash
# Install dependencies
npm install

# Start local development server
npm run docs:dev
```

The site will be available at http://localhost:5173 (or the port shown in the terminal).

## Build for Production

```bash
npm run docs:build
```

The built site appears in `docs/.vitepress/dist`.

## Project Structure

```
docs/
├── .vitepress/
│   └── config.ts          # Site configuration
├── public/
│   ├── logo.svg
│   └── files/             # Place PDFs, DOCX, etc. here
├── index.md               # Home page
├── curriculum/
├── lesson-plans/
├── past-papers/
├── policies/
└── announcements/
```

## Adding Content

1. Create a new Markdown file in the appropriate section using kebab-case names.
2. Follow the page template (frontmatter + structure).
3. Place any downloadable files in `docs/public/files/`.
4. Update the sidebar in `docs/.vitepress/config.ts` if the page should appear in the navigation.

Example path for a new lesson plan:
`docs/lesson-plans/english/form-2/term-2/worksheets.md`

## Deployment

Configuration files are already included:
- `netlify.toml` — ready for Netlify
- `vercel.json` — ready for Vercel

### Deploy to Netlify (easiest)
1. Push this project to a GitHub repository.
2. Go to [netlify.com](https://www.netlify.com) → **Add new site** → **Import an existing project**.
3. Select your GitHub repo.
4. Netlify will detect the settings from `netlify.toml` automatically.
5. Click **Deploy site**.
6. Your live URL will look like `https://random-name.netlify.app`.

### Deploy to Vercel
1. Push this project to a GitHub repository.
2. Go to [vercel.com](https://vercel.com) → **Add New Project**.
3. Import the GitHub repo.
4. Vercel will use the settings from `vercel.json`.
5. Click **Deploy**.

### Local preview of production build
```bash
npm run docs:build
npm run docs:preview
```

## Licence / Notes

- This is a starter scaffold. Replace placeholder content with real school materials.
- Do not invent official policies or curriculum documents.
- Branding (logo, colours) can be customised later.
