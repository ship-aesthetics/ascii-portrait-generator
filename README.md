# ascii-portrait-generator

Drop any photo → get instant ASCII art. Six character sets, six color modes, PNG download. Zero dependencies, pure vanilla JS.

**Live:** [Deploy link]

## Features

- Drag & drop or browse any image
- 6 character sets: Standard, Blocks, Dense, Minimal, Matrix (binary), Braille
- 6 color modes: Classic, Terminal green, Amber, Neon red, Cyan, Full photo color
- Adjustable columns (40–180), contrast, brightness
- Download as PNG
- Click output to copy raw text
- Enter key = generate

## Deploy to Vercel

```bash
npm i -g vercel
vercel --prod
```

## Deploy to GitHub Pages

```bash
git init
git add .
git commit -m "init: ascii portrait generator"
git remote add origin https://github.com/YOUR_USERNAME/ascii-portrait-generator.git
git push -u origin main
```

Enable Pages → branch: `main` → folder: `/root`.

## Stack

- Vanilla HTML / CSS / JS
- Canvas API (image pixel sampling)
- Google Fonts: Share Tech Mono + Bebas Neue
- No build step, no framework, no dependencies
