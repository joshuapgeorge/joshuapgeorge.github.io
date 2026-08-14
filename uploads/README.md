# joshjp.dev — Portfolio Site

Static HTML and CSS implementing the portfolio at `joshjp.dev`. Two-column index page plus a reusable project page template, both styled against the shared design system (Inter + JetBrains Mono, indigo accent on a neutral charcoal scale).

## File structure

```
portfolio_site/
├── index.html              Main portfolio page (two-column layout)
├── project-template.html   Project page template (HRV worked as example)
├── styles.css              Shared design system stylesheet
└── README.md               This file
```

To add the other five project pages, copy `project-template.html`, rename it (e.g. `spatial-interface.html`), and replace the content. Layout and styling stay identical across all six projects, which is what gives the portfolio its consistency.

## Local preview

Open `index.html` directly in a browser — no build step, no dependencies, no local server required. Edit the files in any text editor (VS Code, Cursor) and refresh to see changes.

If you want a proper local server with auto-reload, the simplest options are:

```
# Python (built into macOS / Linux / WSL)
python3 -m http.server 8000

# Node.js (if installed)
npx serve

# Or just use the Live Server extension in VS Code
```

Then visit `http://localhost:8000`.

## Deployment to Cloudflare Pages

1. Push the contents of `portfolio_site/` to a public GitHub repository — name it `portfolio` or similar.
2. Log into Cloudflare and go to **Workers & Pages → Create application → Pages → Connect to Git**.
3. Authorise Cloudflare to read the GitHub repository and select it.
4. In the build configuration:
   - Framework preset: **None**
   - Build command: *(leave empty)*
   - Build output directory: `/` (root)
5. Click **Save and Deploy**. The site will be live at a temporary `*.pages.dev` URL within ~30 seconds.

Every push to `main` from this point auto-deploys. No CI configuration needed.

## Custom domain (joshjp.dev or similar)

1. Register the domain with any registrar (Namecheap, Porkbun, Cloudflare Registrar — the last is at-cost). Cost: ~£10/year.
2. In Cloudflare Pages, go to your project → **Custom domains → Set up a custom domain**.
3. Enter `joshjp.dev` (the root).
4. Cloudflare will provide DNS records to add. If the domain is already on Cloudflare DNS, it adds them automatically; if not, you set the CNAME at your registrar pointing to the `*.pages.dev` URL.
5. DNS propagation usually takes 5–30 minutes. Cloudflare automatically issues a TLS certificate.

## Subdomains for live dashboards

The three biomedical engineering dashboards each live at their own subdomain. Configure each one as a separate Cloudflare Pages project (for static dashboards) or via a CNAME pointing to the host platform:

| Subdomain | Project | Hosting platform |
|---|---|---|
| `hrv.joshjp.dev` | HRV Flask dashboard | Render or Railway |
| `emg.joshjp.dev` | Spatial Interface page + video | Cloudflare Pages |
| `cgm.joshjp.dev` | CGM Streamlit dashboard | Streamlit Community Cloud |

For Render and Streamlit Cloud, point a CNAME from your DNS at the platform's provided host. Both have one-page documentation for this.

The finance project pages (`/finance/q-capital`, `/finance/momentum-bot`, `/finance/pricer`) live as subdirectories on the main domain — no separate hosting needed since they don't have live dashboards, just written content.

## Adding a new project page

1. Copy `project-template.html` to a new filename matching the project, e.g. `cgm.html`.
2. Update the `<title>` and `<meta description>` tags at the top.
3. Update the eyebrow label (`Biomedical engineering` vs `Quantitative finance`) and change which nav link gets the `is-current` class accordingly.
4. Replace the `<h1>`, lede, and meta row content.
5. Replace the SVG inside `.project-preview` with the project's stylised preview (you can copy the corresponding one from `index.html`).
6. Update the four content sections — Overview, Architecture, Why it matters, Validation. Keep the structure; vary the content.

## Updating SVG previews to real screenshots

As each project completes during the summer sprint, the stylised SVG previews on the index page can be swapped for real screenshots of the actual dashboard or demo.

To swap a preview:

```html
<!-- Replace this: -->
<div class="project-card__preview">
  <svg viewBox="0 0 480 70">...</svg>
</div>

<!-- With this: -->
<div class="project-card__preview" style="padding: 0;">
  <img src="/assets/hrv-screenshot.png" alt="HRV dashboard" style="display: block; width: 100%;">
</div>
```

Put screenshots in an `/assets/` folder. Recommended dimensions: 960×140 px (2x the displayed size for retina). PNG or WebP both fine; WebP is smaller.

The same swap works for the larger `.project-preview` on the project page (use a taller image, ~960×280 px).

## Editing the design system

All design tokens — colours, spacing, type sizes — are defined as CSS custom properties at the top of `styles.css` under `:root`. To change the accent colour, edit `--indigo-600` and the related shades. To change the heading scale, edit the `.hero h1`, `.project-hero h1`, and `.project-section h2` rules.

The two weights loaded from Google Fonts are 400 (regular) and 500 (medium). If you need bolder text anywhere, edit the Google Fonts link in the `<head>` of each HTML file to include 600.

## Accessibility notes

- Focus rings on all interactive elements (indigo, 2px offset).
- `prefers-reduced-motion` media query disables entrance animations for users who have set that preference.
- Mobile responsive baseline kicks in below 720px — two columns collapse to one, type scales down.
- Colour contrast on indigo links against the neutral-50 background meets WCAG AA.

What's deliberately not done: full WCAG AAA contrast everywhere, screen-reader-optimised semantics beyond standard HTML, dark mode. If any of these become important later, they're additive rather than restructuring work.

## What this site is not

- A blog (no posts, no RSS, no CMS)
- A single-page app (no client-side routing, no JavaScript framework)
- A design portfolio (the visual language is restrained on purpose)

If you ever need any of those, treat them as separate projects rather than retrofitting this site.
