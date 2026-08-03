# Premium Portfolio — Mahe Siddiquee Muhummad Al Mamun

A single-page, premium portfolio site built with **plain HTML, CSS, and
vanilla JavaScript only** — no frameworks, no build step. Features
glassmorphism cards, a gradient dark/light theme with toggle, a hero
typing animation, a canvas particle background, scroll-reveal animations,
animated skill bars and counters, a sticky navbar with scroll-spy, a
scroll progress bar, a custom cursor (desktop only), and a fully
responsive layout for desktop, tablet, and mobile.

## 1. Folder structure

```
premium-portfolio/
├── index.html              → all page content & structure
├── style.css                → all styling, theming, animations
├── script.js                 → all interactivity (vanilla JS)
├── README.md
└── assets/
    ├── images/
    │   └── profile.jpg      → your photo (already placed)
    ├── icons/
    │   └── favicon.svg      → site favicon (already placed)
    └── fonts/                → empty — only needed if you add local font files
```

## 2. Where to place your photo and CV

- **Photo**: already placed at `assets/images/profile.jpg` and referenced
  in the hero section. To change it, just replace that file (keep the
  same filename, or update the `src` in `index.html`).
- **CV / Resume**: the "Download CV" button in the hero section points to
  `assets/Mahe_Siddiquee_CV.pdf`. Export your resume as a PDF, name it
  exactly that, and drop it into the `assets/` folder — the download
  button will then work immediately.

## 3. Content still to personalize

Search `index.html` for these and update them:

| What | Where |
|---|---|
| Project links (`href="#"`) | `#projects` section — point to your real GitHub repos / live demos |
| GitHub / LinkedIn / Facebook URLs | Hero, contact, and footer sections (currently `yourusername` placeholders) |
| Extra projects | Duplicate a `.project-card` block inside `#projects` |
| Colors / gradient | CSS variables at the top of `style.css` (`--grad-1`, `--grad-2`, `--grad-3`) |
| Typing animation words | `roles` array inside `initTypingEffect()` in `script.js` |

The contact form is client-side only right now (it shows a confirmation
message but doesn't send real email). To make it functional:
- **Netlify Forms**: add `data-netlify="true"` and `name="contact"` to the
  `<form>` tag in `index.html` (only works once deployed on Netlify), or
- **Formspree / EmailJS**: sign up for a free plan and point the form's
  `action` (or JS submit handler) at their endpoint.

## 4. Run it locally in VS Code

Plain HTML/CSS/JS has no build step — there's nothing to compile or npm-install.

1. Open the `premium-portfolio` folder in VS Code (`File → Open Folder`).
2. Install the **Live Server** extension (Extensions panel → search "Live
   Server" by Ritwick Dey → Install).
3. Right-click `index.html` in the file explorer → **"Open with Live
   Server"**.
4. It opens at `http://127.0.0.1:5500` and auto-reloads whenever you save
   a file.

(Do **not** use VS Code's Run ▷ button or "Code Runner" — those are for
executable scripts like Python or Node, not for rendering a webpage.
Live Server is the correct tool here.)

## 5. Upload to GitHub

```bash
cd premium-portfolio
git init
git add .
git commit -m "Initial portfolio commit"
git branch -M main
git remote add origin https://github.com/<your-username>/<repo-name>.git
git push -u origin main
```

(Create the empty repo on GitHub first at github.com/new, without a
README, then run the commands above from inside the project folder.)

## 6. Deploy

### GitHub Pages
1. In your GitHub repo: **Settings → Pages → Source** → select branch
   `main` and folder `/ (root)` → **Save**.
2. Live in a minute or two at `https://<your-username>.github.io/<repo-name>/`.
   - To publish at `https://<your-username>.github.io` directly, name the
     repo exactly `<your-username>.github.io`.

### Netlify
1. Go to [netlify.com](https://netlify.com) → **Add new site**.
   - **From Git**: connect the GitHub repo, leave the build command
     empty, set publish directory to `.` → **Deploy**.
   - **Or drag-and-drop**: drag the whole `premium-portfolio` folder onto
     Netlify's "Deploy manually" area — no repo required.
2. Rename your site's subdomain anytime under **Site settings → Change
   site name**.

### Vercel
1. Go to [vercel.com](https://vercel.com) → **Add New → Project** →
   import your GitHub repo.
2. Framework preset: **Other** (static site, no build step). Leave the
   build command empty, output directory `.` → **Deploy**.

All three redeploy automatically whenever you push new commits to the
connected GitHub repo (except the Netlify drag-and-drop method, which is
a one-time upload unless you later connect it to Git).

## 7. Updating the site later

1. Edit `index.html`, `style.css`, or `script.js` directly in VS Code.
2. Preview with Live Server to confirm it looks right.
3. Commit and push:
   ```bash
   git add .
   git commit -m "Update: describe your change"
   git push
   ```
4. GitHub Pages / Netlify / Vercel will pick up the change automatically
   (usually live within 1–2 minutes).

## 8. Before you submit

- [ ] Replace project placeholder links with real repos / live demos
- [ ] Add your real GitHub / LinkedIn / Facebook URLs
- [ ] Add `assets/Mahe_Siddiquee_CV.pdf` (or remove the Download CV button)
- [ ] Test dark/light toggle, mobile menu, and contact form
- [ ] Test on a narrow browser width (or device toolbar in dev tools)
- [ ] Deploy and confirm the live link opens correctly in a private window
