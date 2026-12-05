# abdomashael.github.io

Personal portfolio of **Abdelrahman Mashaal**, DevOps & SRE Manager.

A static, single-file site: no build step and no framework.

```
.
├── index.html                       # the whole site (HTML + CSS + JS)
├── assets/
│   └── Abdelrahman_Mashaal_CV.pdf   # downloadable CV
├── .nojekyll                        # serve files as-is (skip Jekyll)
└── README.md
```

## Publish on GitHub Pages

1. Create (or reuse) a public repository named exactly **`abdomashael.github.io`**.
2. Copy these files into the repository root and push to `main`:
   ```bash
   git add .
   git commit -m "New portfolio"
   git push origin main
   ```
3. On GitHub, open **Settings → Pages**, set **Source** to *Deploy from a branch*, choose `main` and `/ (root)`, then save.
4. After about a minute the site is live at **https://abdomashael.github.io**.

## Update later

- **Text:** edit `index.html`. Each section is marked by an `id` (`results`, `work`, `experience`, `stack`, `background`, `contact`).
- **CV:** replace `assets/Abdelrahman_Mashaal_CV.pdf`, keeping the same file name.
- **Typed line under the name:** edit the `lines` array in the `<script>` at the bottom of `index.html`.
- **Tool logos:** logos are inline SVG symbols at the top of `<body>` (Simple Icons, CC0). To add one, paste a `<symbol id="i-name">` there and copy one `<figure class="tool">` line in the Stack section; `--b` sets the hover color.
- **Platform diagram (hero):** edit the `<svg>` inside `<figure class="hero-map">`.
- **Colors and fonts:** change the `--page-*` variables at the top of the `<style>` block.
