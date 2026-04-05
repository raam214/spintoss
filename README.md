# SpinToss — raam214.me

Free decision tools: Coin Flip, Spin Wheel, Dice Roller, Number Picker, Yes/No Oracle.

## Files
- `index.html` — Homepage
- `flip.html` — Coin Flip
- `spin.html` — Spin Wheel
- `dice.html` — Dice Roller
- `number.html` — Number Picker
- `oracle.html` — Yes/No Oracle
- `style.css` — Shared styles
- `sitemap.xml` — SEO sitemap
- `CNAME` — Custom domain config

## Launch Steps

### Step 1 — Create GitHub Repo
1. Go to github.com → New Repository
2. Name it exactly: `raam214` (or `raam214.github.io`)
3. Set to Public
4. Don't add README (you have one)

### Step 2 — Push Files
```bash
git init
git add .
git commit -m "first commit - SpinToss launch"
git remote add origin https://github.com/YOURUSERNAME/raam214.git
git push -u origin main
```

### Step 3 — Enable GitHub Pages
1. Go to repo → Settings → Pages
2. Source: Deploy from branch → main → / (root)
3. Save. Wait 2-3 mins.
4. Your site is live at: https://YOURUSERNAME.github.io/raam214

### Step 4 — Connect raam214.me Domain
In your domain registrar DNS settings, add:
```
Type: CNAME
Name: www
Value: YOURUSERNAME.github.io

Type: A
Name: @
Value: 185.199.108.153
Value: 185.199.109.153
Value: 185.199.110.153
Value: 185.199.111.153
```

### Step 5 — Google Analytics
Paste this before `</head>` in ALL html files (replace GA_ID):
```html
<script async src="https://www.googletagmanager.com/gtag/js?id=GA_ID"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'GA_ID');
</script>
```

### Step 6 — Google Search Console
1. Go to search.google.com/search-console
2. Add property → URL prefix → https://raam214.me
3. Verify via HTML tag method
4. Submit sitemap: https://raam214.me/sitemap.xml

### Step 7 — Google AdSense (after 2-4 weeks of traffic)
1. Apply at adsense.google.com
2. Once approved, paste their script before `</head>` in all pages
3. Add ad units between content sections

## Tech Stack (for Resume)
- HTML5 + CSS3 + Vanilla JavaScript
- Canvas API (spin wheel)
- CSS 3D transforms (coin flip)
- GitHub Pages (hosting + CI/CD)
- Custom domain via DNS CNAME
- Google Analytics 4
- Google Search Console + SEO
- Google AdSense monetization
