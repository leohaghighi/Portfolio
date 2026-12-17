# Dana Haghighi — 3D & Motion Design Portfolio

A fast-loading, Behance-style portfolio built with zero monthly subscriptions, a Git-based block editor, S3-compatible media hosting, and full portability to Iranian hosting/CDNs.

---

## 1. Architecture & Tech Stack

No external databases (no PostgreSQL) and no paid CMS servers (no Strapi).

- **Framework:** Next.js (App Router, TypeScript)
- **Styling:** Tailwind CSS
- **CMS (Admin Panel):** **Keystatic** (Git-based CMS mounted at `/keystatic`)
  - Saves content directly as structured `.mdx` / `.json` files in `src/content/projects/`.
  - Loosely coupled: the frontend reads the files directly, making future CMS swaps painless.
- **Media Storage:** **Cloudflare R2** (S3-compatible, zero egress fees)
  - Stores compressed videos and high-res renders so the Git repo stays lightweight.
  - Configured via a single `NEXT_PUBLIC_MEDIA_URL` environment variable for easy migration to Iranian S3-compatible CDNs (e.g., ArvanCloud) later.
- **Versioning & Deployment:** **GitHub** + **Cloudflare Workers (with Static Assets)** using `wrangler.jsonc`.

---

## 2. Site Map

- **`/` (Home)**
  - Auto-playing, muted showreel hero with name, title (*3D Artist & Motion Designer*), and availability status.
  - Category filter pills: `All`, `Motion`, `3D`, `Simulations`, `Personal`.
  - Selected works grid with lightweight hover video previews.
  - Short bio and direct contact links.
- **`/work/[slug]` (Project Case Study)**
  - Modular Behance-style page rendered from Keystatic blocks.
  - Includes metadata/credits header (Client, Role, Year, Software) and "Next Project" navigation.
- **`/about` (About)**
  - Bio, software stack, selected clients/studios, and optional downloadable CV.
- **`/keystatic` (Admin Panel)**
  - Dashboard to create, edit, and reorder project blocks.

---

## 3. Behance-Style Content Blocks (Keystatic Schema)

Each project in `src/content/projects/` should support ordering and nesting these blocks:

1. **Hero Video / Image:** Full-bleed opening visual with optional WebP poster frame.
2. **Project Credits Bar:** Client, Role, Year, Software list (e.g., *3ds Max, V-Ray, tyFlow*).
3. **Full-Width Media:** Single image or looping muted video.
4. **2-Column Media Grid:** Side-by-side images or videos.
5. **Before / After Slider:** Interactive comparison slider (e.g., Clay/Wireframe vs. Final Render).
6. **Rich Text Block:** Supports mixed English/Persian text with an optional manual `LTR` / `RTL` direction override.

---

## 4. Key Implementation Rules

### Performance (Optimized for Iranian Internet Speeds)
- **Video Poster Frames:** Every `<video>` element must include a lightweight **WebP `poster`** so a sharp image renders immediately while video streams.
- **Video Specs:** Muted, stripped-audio H.264/WebM loops (1080p max, target 3–8 MB per loop), hosted externally on `NEXT_PUBLIC_MEDIA_URL`.
- **Lazy Loading:** Apply `loading="lazy"` to below-the-fold images and use `IntersectionObserver` or `preload="none"` for off-screen videos so heavy case studies do not download everything on initial load.

### Mixed Persian + English Typography (Without Full RTL Flip)
- **Base UI:** English (**LTR**) by default.
- **Fonts:** Load an English sans-serif (e.g., *Inter* or *Geist*) alongside **Vazirmatn** for Persian so mixed sentences share balanced weights.
- **Bidirectional Text:** Apply CSS `dir="auto"` on all headings and rich-text paragraphs (plus the optional Keystatic `LTR`/`RTL` override) so Persian sentences containing English software names (*3ds Max*, *tyFlow*) align cleanly with proper punctuation.

### Portability
- Keep all media URLs relative to `process.env.NEXT_PUBLIC_MEDIA_URL`.
- Keep project content strictly in `src/content/projects/` as plain `.json`/`.mdx` files.
- Provide a clean `wrangler.jsonc` configured for Cloudflare Workers Static Assets, while keeping static output (`out/`) easy to move to any standard host later.

---

## 5. Recommended Folder Structure

```text
├── public/                 # Favicon, small static UI assets (no heavy renders/videos)
├── src/
│   ├── app/
│   │   ├── layout.tsx      # Font loading (Inter/Geist + Vazirmatn) & global shell
│   │   ├── page.tsx        # Home (Showreel, filters, selected works grid)
│   │   ├── about/page.tsx  # About & experience
│   │   ├── work/[slug]/    # Dynamic Behance-style project pages
│   │   └── keystatic/      # Keystatic admin UI routes
│   ├── components/
│   │   ├── blocks/         # Hero, FullWidth, TwoColumn, BeforeAfterSlider, RichText
│   │   ├── MediaVideo.tsx  # Reusable video component with WebP poster & lazy loading
│   │   └── Header.tsx
│   ├── content/
│   │   └── projects/       # Git-based project data (.mdx / .json) managed by Keystatic
│   └── lib/
│       └── media.ts        # Helper prepending NEXT_PUBLIC_MEDIA_URL
├── keystatic.config.ts     # CMS schema & Behance-style block definitions
├── wrangler.jsonc          # Cloudflare Workers Static Assets config
└── .env.example            # NEXT_PUBLIC_MEDIA_URL=[https://media.yourdomain.com](https://media.yourdomain.com)
