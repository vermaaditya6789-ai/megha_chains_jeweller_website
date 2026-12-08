# MEGHA CHAINS & JEWELLERS — Static Website

A complete, standalone HTML, CSS, and vanilla JavaScript website for **Megha Chains & Jewellers** (Kanpur). Runs independently in any browser, local Node.js server, or static web host (GitHub Pages, Netlify, Vercel, Cloudflare Pages) with zero framework or third-party runtime dependencies.

## Features Included

- **Interactive Hero & Draggable Lala Character**: Horizontal drag, arrow buttons, keyboard navigation, and subtle scroll parallax.
- **Categories & Curated Collections**: Rings, Jewellery Sets, Gold Chains, and Bangles with Instagram Reels showcase video controls.
- **Searchable & Filterable Catalogue**: Real-time SKU/keyword search, multi-attribute filter panel, interactive wishlist, and multi-view Product Detail Modal.
- **360° Interactive Jewellery Viewer**: Orbital drag, step arrows, range scrubber, auto-rotation toggle, and scroll-linked spin.
- **Transparent Billing Preview & FAQ**: Scroll-triggered animated bill receipt with replay control and expandable FAQs.
- **Multi-Page Navigation**: Dedicated `index.html` plus standalone subpages inside `html/`.

## Project Structure

```text
megha-chains-jewellers/
├── index.html              # Homepage
├── html/                   # Standalone subpages (collections, catalogue, 360°, about, showroom)
├── css/                    # Design tokens, animations, and component styles
├── js/                     # Catalogue data, SVG icons, interactive components, and page bootstrap
├── assets/
│   ├── images/             # Product photos, brand logo, showroom & 360° visuals
│   └── videos/             # Showroom & Instagram Reel MP4 videos
├── scripts/
│   ├── build.mjs           # Copies production static files into dist/
│   └── lint.mjs            # Validates JS syntax, HTML links, and asset references
├── server.mjs              # Lightweight Node.js static server (port 3000, MP4 range support)
├── package.json            # Project scripts (zero external npm dependencies required)
├── package-lock.json       # Lockfile
└── .gitignore              # Standard ignore rules for GitHub
```

## Prerequisites

- **VS Code** (or any code editor)
- **Node.js 18+** (recommended for running the local dev server, build, and lint scripts; or use the **Live Server** extension in VS Code)

## Getting Started Locally (VS Code)

1. **Extract the ZIP file** onto your computer into a folder (for example, `megha-chains-jewellers`).
2. **Open the folder in VS Code**:
   - Launch VS Code → **File → Open Folder...** → select the extracted folder.
3. **Open the integrated terminal in VS Code** (`Ctrl + ~` on Windows/Linux or `Cmd + ~` on macOS).
4. **Install dependencies** (creates/verifies lockfile state; this pure static project uses zero external packages):
   ```bash
   npm install
   ```
5. **Run the local server**:
   ```bash
   npm run dev
   ```
   Open [http://localhost:3000](http://localhost:3000) in your browser.
   *(Optional: Change the port by running `PORT=8080 npm start`.)*

> **Note:** Opening `index.html` directly via `file://` may limit some browser features. Serving via `npm run dev` or VS Code Live Server is recommended.

## Build & Validation Scripts

- **Validate JavaScript, HTML links, and asset paths**:
  ```bash
  npm run lint
  ```
- **Create a clean production bundle in `dist/`**:
  ```bash
  npm run build
  ```
- **Clean build output**:
  ```bash
  npm run clean
  ```

## Deploying or Pushing to GitHub

1. Initialize Git in the extracted folder:
   ```bash
   git init
   git add .
   git commit -m "Initial commit: Megha Chains & Jewellers website"
   ```
2. Create a new repository on GitHub and push your local branch:
   ```bash
   git branch -M main
   git remote add origin https://github.com/<your-username>/<your-repo>.git
   git push -u origin main
   ```
3. **Deploy Anywhere**:
   - **GitHub Pages**: Enable Pages from the `main` branch (`/ (root)` folder) in repository settings.
   - **Netlify / Vercel / Cloudflare Pages**: Connect your GitHub repository with build command `npm run build` and publish directory `dist`.
