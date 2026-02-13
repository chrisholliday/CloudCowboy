# CloudCowboy Quick Start Guide

## 🚀 5-Minute Setup

### Windows (PowerShell)

```powershell
# 1. Navigate to project
cd c:\Users\chris\git\CloudCowboy

# 2. Refresh PATH for Hugo
$env:PATH = [System.Environment]::GetEnvironmentVariable("PATH","Machine") + ";" + [System.Environment]::GetEnvironmentVariable("PATH","User")

# 3. Start development server
hugo server --buildDrafts

# 4. Open in browser
Start-Process http://localhost:1313
```

### Mac/Linux

```bash
# 1. Navigate to project
cd ~/CloudCowboy

# 2. Start development server
hugo server --buildDrafts

# 3. Open in browser
open http://localhost:1313
```

## ✍️ Create Your First Post

While the dev server is running, create new content:

```bash
hugo new articles/hello-world.md
```

Then edit the file and watch it appear instantly on localhost!

## 📁 Key Files & Folders

```
CloudCowboy/
├── content/              # Your content (articles, notes, links)
│   ├── articles/        # Essays & long-form content
│   ├── notes/           # Quick notes & ideas
│   ├── links/           # Collections of links/videos
│   ├── gallery/         # Images & galleries
│   └── about/           # About page
├── static/              # Static files (images, CSS)
│   └── images/          # Put your images here
├── hugo.toml            # Site configuration
├── DEVELOPMENT.md       # Local dev guide
├── DEPLOYMENT.md        # How to deploy to Azure
└── README.md            # Overview
```

## 🔄 Development Workflow

1. **Start server:** `hugo server --buildDrafts`
2. **Create content:** `hugo new articles/topic.md`
3. **Edit & write:** Open files in your editor
4. **See changes instantly** in browser at <http://localhost:1313>
5. **When ready:**

   ```bash
   git add .
   git commit -m "Your message"
   git push origin main
   ```

6. **Watch deployment:** GitHub Actions automatically deploys!

## 🌐 Going Live on Azure

See **DEPLOYMENT.md** for full step-by-step instructions to:

1. Create GitHub repository
2. Deploy to Azure Static Web Apps
3. Configure cloudcowboy.org domain
4. Set up automatic deployments

## 📚 Content Tips

### Front Matter Template

Every post needs this at the top:

```yaml
---
title: "Your Post Title"
description: "Short description for previews"
date: 2026-02-13
author: "CloudCowboy"
draft: false
---
```

### Quick Markdown Reminders

```markdown
# Heading 1
## Heading 2
**bold** *italic* [link](url)
```

## 🎨 Customization

### Short-term Options

- Edit `hugo.toml` for site config, author, social links
- Edit `content/about/_index.md` to customize about page
- Place images in `static/images/`

### Long-term Options

- Change theme in `hugo.toml` (try [other themes](https://themes.gohugo.io/))
- Add custom CSS to `static/`
- Modify theme templates

## ⚡ Performance

The free Azure tier gives you:

- ✅ 100 GB bandwidth/month
- ✅ Free HTTPS
- ✅ Fast CDN
- ✅ Automatic deployments
- ✅ $0/month

Total cost: **~$1-2/month** (mostly domain name)

## 🆘 Common Commands

| Task | Command |
|------|---------|
| Start dev server | `hugo server --buildDrafts` |
| Create article | `hugo new articles/title.md` |
| Build for production | `hugo --minify` |
| Check theme exists | `ls themes/blowfish` |

## 📖 Full Guides

- **Local Development:** See [DEVELOPMENT.md](DEVELOPMENT.md)
- **Deployment:** See [DEPLOYMENT.md](DEPLOYMENT.md)
- **Hugo Help:** <https://gohugo.io/>
- **Theme Docs:** <https://blowfish.page/>

## 🎯 Next Steps

1. ✅ You have Hugo installed
2. ✅ Project structure is ready
3. ✅ Theme (Blowfish) is configured
4. 👉 **Now:** Start the dev server and write your first post!
5. 📤 **Then:** Deploy to GitHub and Azure

---

**Ready? Start with:** `hugo server --buildDrafts` 🚀
