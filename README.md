# Carbon Credit P2P DEX - Design Docs

UX/UI design documentation for CO2E Chain P2P Decentralized Exchange.

## 🌐 View Online

Once deployed to GitHub Pages, view at:
`https://<your-username>.github.io/<repo-name>/`

## 🚀 Deploy to GitHub Pages

### Step 1: Create GitHub Repo
```bash
# On GitHub.com, create a new repo (public or private)
# Name it something like: carbon-dex-design
```

### Step 2: Push to GitHub
```bash
cd /home/node/clawd/github-pages

git init
git add .
git commit -m "Initial commit: CO2E DEX design docs"

# Replace with your repo URL
git remote add origin https://github.com/YOUR_USERNAME/carbon-dex-design.git
git branch -M main
git push -u origin main
```

### Step 3: Enable GitHub Pages
1. Go to repo **Settings** on GitHub
2. Click **Pages** (left sidebar)
3. Under "Source", select:
   - Branch: `main`
   - Folder: `/ (root)`
4. Click **Save**

### Step 4: Wait for Deploy
- GitHub will build your site (~1-2 minutes)
- You'll get a URL like: `https://yourusername.github.io/carbon-dex-design/`
- Share this URL - no SSH needed!

## 📁 Structure

```
github-pages/
├── _config.yml          # Jekyll config
├── _layouts/
│   └── default.html     # Page template
├── assets/
│   └── css/
│       └── style.css    # Custom styles
├── index.md             # Home page
├── project.md           # Technical specs
├── flow.md              # User flow reference
├── goals.md             # Milestones & tracking
└── README.md            # This file
```

## ✏️ Update Docs

```bash
# Edit any .md file
# Then push updates:
git add .
git commit -m "Updated flow docs"
git push
```

GitHub Pages auto-deploys on every push!

## 🎨 Theme

Using Jekyll minimal theme with custom styling:
- Clean, professional look
- Mobile responsive
- Dark header with navigation
- Syntax highlighting for code

---

**Created by Yodchai for Poom** | March 2026
