# Kavya Sri — Portfolio Website

Personal portfolio website for V Kavya Sri, Java Developer & B.Tech IT student.

## 🚀 Live Demo

Deploy instantly with **GitHub Pages** — see setup below.

## 📁 Structure

```
portfolio/
└── index.html      # Single-file portfolio (HTML + CSS + JS all-in-one)
```

## 🛠️ Tech Used

- Pure HTML5, CSS3 (no frameworks)
- Google Fonts: DM Serif Display, DM Sans, DM Mono
- Fully responsive (mobile, tablet, desktop)
- No build step required

## 📦 How to Push to GitHub

```bash
# 1. Create a new repo on github.com (name it: portfolio or your-username.github.io)

# 2. Clone and add files
git init
git add index.html README.md
git commit -m "Initial portfolio commit"

# 3. Push to GitHub
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git
git branch -M main
git push -u origin main
```

## 🌐 Enable GitHub Pages

1. Go to your repo on GitHub
2. Click **Settings** → **Pages**
3. Under "Source", select `main` branch → `/ (root)`
4. Click **Save**

Your site will be live at:
`https://YOUR_USERNAME.github.io/YOUR_REPO/`

## ✏️ Customization

All content is in `index.html`. To update:
- **Name / Title** → search for `Kavya Sri` and replace
- **Colors** → edit CSS variables at the top inside `:root { ... }`
- **Projects** → find the `#projects` section
- **Contact links** → find the `#contact` section
