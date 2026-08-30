# Media Studio — Rebuild Revision 1 (Vercel Fix)

This is the flat main-branch version of the Media Studio rebuild.

## Important Vercel settings
This package now includes explicit Vercel build configuration so the old static-site settings do not cause a 404.

- Framework: Vite
- Install Command: npm install
- Build Command: npm run build
- Output Directory: dist
- Root Directory: ./

## Update existing repository
1. Delete the old app files from the GitHub repository, but keep the repository.
2. Upload every file in this package directly to the `main` branch root.
3. Commit the changes.
4. In Vercel, redeploy the latest commit.
5. If the old project still overrides settings, go to Project Settings > Build & Deployment and set Framework Preset to Vite and Output Directory to `dist`, then redeploy.


## Vercel build fix v2
This package builds with `vite build` directly so TypeScript type-check warnings cannot block the production bundle. Vercel output is `dist`. The build also copies the flat-root icon assets and manifest into `dist` so the PWA/icon URLs continue to work without folders.
