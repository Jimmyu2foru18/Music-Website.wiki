## Installation and Setup

This page explains how to set up **Music Website** for local development using the standard **React + TypeScript + Vite** toolchain.

---

### Requirements

You will need:

- A recent Node.js runtime (LTS recommended)
- A package manager: npm, yarn, or pnpm
- A modern browser (Chrome, Edge, Firefox, or Safari) for development and testing

> The project is a frontend application; no separate backend service is required to run the UI.

---

### Cloning the Repository

git clone https://github.com/Jimmyu2foru18/Music-Website.git
cd Music-Website

---

### Installing Dependencies

Install the dependencies declared in `package.json` using your preferred package manager:

# npm
npm install

# or yarn
yarn install

# or pnpm
pnpm install

> This resolves all React, TypeScript, Vite, and related tooling dependencies required to build and run the project.

---

### Running a Development Build

Vite provides a fast development server with hot module replacement (HMR). Start it via the dev script:

npm run dev

**Behavior:**

- The dev server prints a local URL (commonly http://localhost:5173) in the console
- Open this URL in your browser to access the development build
- Changes to `.tsx` and `.ts` source files are reflected nearly instantly via HMR

---

### Creating a Production Build

To build an optimized static version suitable for deployment (including GitHub Pages), run:

npm run build

This command:

- Runs the TypeScript compilation pipeline
- Produces minified, tree-shaken JavaScript and CSS bundles
- Outputs static assets into the Vite build directory (commonly `dist/`)

If a preview script is configured, you can locally serve the production build:

npm run preview

---
