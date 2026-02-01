## Build and Deployment

### Vite Build Pipeline

**Development:**

npm run dev

- Starts the dev server
- Enables hot module replacement
- Bundles modules on demand

**Production:**

npm run build

- Compiles TypeScript
- Transforms JSX/TSX
- Optimizes and outputs static assets

> The result is a fully static frontend bundle.

---

### GitHub Pages Deployment

Typical workflow:

1. Run `npm run build`
2. Publish the build output directory to GitHub Pages
3. GitHub Pages serves the static assets at a repository-based URL

> No backend server is required.

---