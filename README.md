# MAJUS Certification Framework (GitHub Pages)

This repository hosts a static `index.html` with a 5-column grid of tool-agnostic certifications.
You can embed it in SharePoint via an iframe once GitHub Pages is enabled.

## Quick Start
1. Create a new GitHub repository (public or private with Pages enabled).
2. Upload `index.html` to the repo root.
3. In **Settings → Pages**, set **Build and deployment** to **Deploy from a branch**, select `main` and `/ (root)`.
4. Copy the Pages URL (e.g., `https://YOURNAME.github.io/majus-certs/`).

## SharePoint Embed
Use the Embed web part with:
```html
<iframe src="https://YOURNAME.github.io/majus-certs/"
        width="100%"
        height="950"
        frameborder="0"
        allowfullscreen
        style="border-radius:12px; background:white;"></iframe>
```

If blocked, ask your SharePoint admin to allow the `github.io` domain in **HTML Field Security**.
