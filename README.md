# abdomashael.github.io

Personal portfolio of **Abdelrahman Mashaal**, DevOps & SRE Manager.

Live at **https://abdomashael.github.io/**

A static, single-file site: no build step and no framework.

```
.
├── index.html                       # the whole site (HTML + CSS + JS)
├── assets/
│   └── Abdelrahman_Mashaal_CV.pdf   # downloadable CV
├── .nojekyll                        # serve files as-is (skip Jekyll)
└── README.md
```

## Publishing

GitHub Pages serves the `master` branch from `/ (root)` (Settings → Pages).
Any push to `master` goes live in about a minute:

```cmd
git add -A
git commit -m "Update portfolio"
git push origin master
```

## Update later

- **Text:** edit `index.html`. Each section is marked by an `id` (`results`, `work`, `experience`, `stack`, `background`, `contact`).
- **CV:** replace `assets/Abdelrahman_Mashaal_CV.pdf`, keeping the same file name.
- **Typed line under the name:** edit the `lines` array in the `<script>` at the bottom of `index.html`.
- **Tool logos:** inline SVG symbols at the top of `<body>` (Simple Icons, CC0). To add one, paste a `<symbol id="i-name">` there and copy one `<figure class="tool">` line in the Stack section; `--b` sets the hover color.
- **Platform diagram (hero):** edit the `<svg>` inside `<figure class="hero-map">`.
- **Colors and fonts:** change the `--page-*` variables at the top of the `<style>` block.
