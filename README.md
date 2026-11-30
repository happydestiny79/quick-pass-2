# Quick Pass 2.0

Quick Pass 2.0 by TDC Digital Design & Printing: pre-launch waitlist and beta sample-request site.

Static one-page site (HTML + CSS, no build step).

## Preview locally

From the repository root:

```bash
# Python 3
python3 -m http.server 8080

# or Node (if installed)
npx --yes serve -p 8080
```

Open [http://localhost:8080](http://localhost:8080) and resize the browser to check mobile (~375px) and desktop (~1280px) layouts.

## Connect Formspree

The beta form in `index.html` posts to a placeholder Formspree endpoint. To go live:

1. Create a free form at [https://formspree.io](https://formspree.io).
2. Copy your form ID from the dashboard.
3. In `index.html`, replace `YOUR_FORM_ID` in  
   `action="https://formspree.io/f/YOUR_FORM_ID"` with your ID.
4. Deploy the folder to any static host (GitHub Pages, Netlify, S3, etc.).

See the HTML comment above the `<form>` element for the same steps.

## Files

| Path | Purpose |
|------|---------|
| `index.html` | One-page content and form |
| `css/styles.css` | Layout and branding |
| `assets/quick-pass-2-promo.jpg` | Hero promotional graphic |