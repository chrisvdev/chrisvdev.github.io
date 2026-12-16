# ChrisVDev GitHub Pages site

This Astro landing page links to the ChrisVDev GitHub profile and is published
on GitHub Pages. It uses the shared stylesheet and fonts from
`https://cdn.chrisvdev.ar/assets/shared/`, maintained in `aws-cloud-cdn`.
Its inline baseline keeps the content usable if the CDN is unavailable.

## 🚀 Scripts

Run the following commands from the repository root:

```bash
pnpm install
pnpm dev
pnpm build
pnpm preview
```

## 🏗️ Build and deployment

The site is built as a static output in the dist folder and deployed automatically with GitHub Actions on every push to the main branch.

The deployment workflow is defined in [.github/workflows/deploy.yml](.github/workflows/deploy.yml).

## 📁 Project structure

```text
/
├── public/
├── src/
│   └── pages/
│       └── index.astro
├── .github/workflows/
└── package.json
```

## 🌐 GitHub Pages

Once the repository is pushed to GitHub, enable Pages in the repository settings and select the GitHub Actions source.
The custom domain is `github.chrisvdev.ar`. GitHub must issue its Pages
certificate before HTTPS can be enforced; verify its status in Pages settings.
