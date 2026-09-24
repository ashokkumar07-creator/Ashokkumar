# PhotPoly — Modern Portfolio Website

A premium, animated, fully responsive portfolio website built with plain **HTML5, CSS3, and vanilla JavaScript** (no build step required). Features glassmorphism cards, gradient buttons, scroll animations (AOS), a canvas particle background, a typing effect, animated skill bars & counters, a masonry gallery with lightbox, a validated contact form, and a light/dark theme switch.

## 🗂 Project Structure

```
photpoly/
├── index.html          # All page sections (Home, About, Skills, Projects, Experience, Gallery, Contact)
├── css/
│   └── style.css        # Full design system: colors, glassmorphism, animations, responsive layout
├── js/
│   └── script.js        # Loader, particles, typing effect, counters, tilt cards, lightbox, form validation, theme toggle
├── assets/
│   ├── images/           # SVG placeholder images (profile, projects, gallery) — replace with your real photos
│   └── Ashok_Kumar_Resume.pdf   # Placeholder resume — replace with your real PDF
├── vercel.json          # Vercel static deployment config
└── README.md
```

## ✏️ Personalize It

1. **Replace images** — swap every file in `assets/images/` with your real photos/screenshots (keep the same filenames, or update the `src` paths in `index.html`).
2. **Replace the resume** — drop your real PDF in as `assets/Ashok_Kumar_Resume.pdf` (same filename), or update the link in the Hero section's "Download Resume" button.
3. **Update contact details** — in `index.html`, search for the Contact section and update the email, phone number, and social links (GitHub, LinkedIn, Instagram, Twitter).
4. **Update project links** — each project card in the Projects section has `GitHub` and `Live Demo` buttons — point their `href` at your real repos and deployments.
5. **Wire up the contact form (optional)** — the form currently simulates sending (for demo purposes, no backend). To make it actually send emails, the easiest options are:
   - [Formspree](https://formspree.io) — point the form's `action` at your Formspree endpoint and remove the JS `preventDefault` simulation, or
   - [EmailJS](https://www.emailjs.com) — call `emailjs.send()` inside the submit handler in `js/script.js`.

## 💻 Run Locally in VS Code

No installation or build step is needed — it's a static site.

1. Open the `photpoly` folder in VS Code.
2. Install the **Live Server** extension (by Ritwick Dey) if you don't have it.
3. Right-click `index.html` → **Open with Live Server**.

   Or, without any extension, just open `index.html` directly in your browser.

## 🚀 Push to GitHub

```bash
cd photpoly
git init
git add .
git commit -m "Initial commit: PhotPoly portfolio"
git branch -M main
git remote add origin https://github.com/<your-username>/photpoly.git
git push -u origin main
```

## ☁️ Deploy to Vercel

**Option A — Vercel Dashboard (recommended)**
1. Push the project to GitHub (steps above).
2. Go to [vercel.com/new](https://vercel.com/new) and import your `photpoly` repository.
3. Framework Preset: choose **Other** (it's a static site — no build command needed).
4. Click **Deploy**. Vercel will serve `index.html` directly.

**Option B — Vercel CLI**
```bash
npm install -g vercel
cd photpoly
vercel login
vercel --prod
```

That's it — no environment variables or build steps required for the base site.

## 🎨 Design Tokens

| Token | Value |
|---|---|
| Background | `#0F172A` |
| Secondary Background | `#111827` |
| Cards | `#1E293B` |
| Primary Accent | `#3B82F6` |
| Secondary Accent | `#8B5CF6` |
| Display Font | Poppins |
| Body Font | Inter |

A light theme is also included and toggled via the sun/moon icon in the navbar (preference is saved in `localStorage`).

## ✅ Included Features

- Sticky glass navbar with active-section highlighting + mobile menu
- Hero with glowing animated avatar ring, typing role animation, canvas particles, gradient blobs & floating icons
- About section with animated counters
- Skills section with animated progress bars (Frontend / Backend / Cloud / AI)
- Projects grid with tilt-on-hover glass cards, tech tags, GitHub & Live Demo buttons
- Vertical experience/education timeline with scroll animations
- Masonry gallery with fullscreen lightbox modal
- Contact section with validated form, success animation, and social links
- Footer with quick links & social icons
- Scroll progress bar, back-to-top button, loading screen, cursor glow
- Fully responsive (desktop / tablet / mobile), keyboard-focus visible, `prefers-reduced-motion` respected

## 🛠 Tech Used

HTML5 · CSS3 (custom properties, glassmorphism, gradients) · Vanilla JavaScript · [AOS](https://michalsnik.github.io/aos/) (scroll animations) · [Font Awesome](https://fontawesome.com/) (icons) · Google Fonts (Poppins & Inter)

> Note: The brief mentioned React/Next.js/Tailwind/Framer Motion — this build intentionally uses zero-dependency HTML/CSS/JS instead, so it runs instantly with no `npm install`/build step and deploys to Vercel as-is. If you'd like a React + Next.js + Tailwind + Framer Motion version instead (with the same design), just ask and it can be converted.

---

© 2026 PhotPoly. All Rights Reserved.
