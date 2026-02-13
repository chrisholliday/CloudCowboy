# CloudCowboy - Personal Brand Website

A Hugo-based personal website featuring articles, notes, shareable links, and a gallery.

## 🚀 Quick Start

### Prerequisites

- Hugo Extended (v0.100+)
- Git

### Local Development

1. **Clone the repository:**

   ```bash
   git clone <your-repo-url>
   cd CloudCowboy
   git submodule update --init --recursive
   ```

2. **Run the development server:**

   ```bash
   hugo server --buildDrafts
   ```

   Visit `http://localhost:1313` in your browser.

3. **Create new content:**

   ```bash
   # New article
   hugo new articles/my-article.md
   
   # New note
   hugo new notes/my-note.md
   
   # New link collection
   hugo new links/my-collection.md
   ```

4. **Edit content:**
   - Articles are in `content/articles/`
   - Notes are in `content/notes/`
   - Link collections are in `content/links/`
   - Gallery content in `content/gallery/`
   - Images go in `static/images/`

## 📝 Content Structure

```
content/
├── articles/       # Your essays and longer-form content
├── notes/         # Quick notes and shareable ideas
├── links/         # Collections of videos and GitHub repos
├── gallery/       # Image galleries and meme collections
└── about/         # Your about page
```

## 🔧 Configuration

Edit `hugo.toml` to customize:

- Site title and description
- Your author name
- Social links
- Menu items
- Color scheme

## 📦 Building for Production

```bash
hugo --minify
```

This creates an optimized `public/` directory ready for deployment.

## 🚀 Deployment to Azure

### Step 1: Create GitHub Repository

1. Go to [GitHub](https://github.com/new)
2. Create a new repository named `cloudcowboy`
3. Push your local repository:

   ```bash
   git remote add origin https://github.com/YOUR-USERNAME/cloudcowboy.git
   git branch -M main
   git push -u origin main
   ```

### Step 2: Create Azure Static Web App

1. Go to [Azure Portal](https://portal.azure.com)
2. Create a new **Static Web App**
3. Link it to your GitHub repository
4. Set deployment details:
   - Framework: `Custom`
   - App location: `/` (root)
   - Build output location: `public`
   - Skip API location

### Step 3: Configure Custom Domain

1. In Azure Static Web App, go to **Custom domains**
2. Add your `cloudcowboy.org` domain
3. Follow Azure's instructions to update DNS records

### Step 4: GitHub Actions

The workflow in `.github/workflows/` automatically:

- Builds your site with Hugo when you push to `main`
- Deploys to Azure Static Web Apps
- Creates preview environments for pull requests

Just push your changes and they'll deploy automatically!

## 🎨 Customization

### Add Social Links

Edit `hugo.toml` and add more social icons:

```toml
[[params.socialLinks]]
  icon = "twitter"
  url = "https://twitter.com/yourhandle"
  title = "Twitter"
```

### Change Theme Colors

Edit theme configuration in `hugo.toml` or use Blowfish theme options.

### Add Custom CSS

Create `static/custom.css` and reference it in your theme.

## 📚 Resources

- [Hugo Documentation](https://gohugo.io/documentation/)
- [Blowfish Theme Docs](https://blowfish.page/)
- [Azure Static Web Apps](https://docs.microsoft.com/azure/static-web-apps/)
- [Markdown Guide](https://www.markdownguide.org/)

## 📖 Tips

- **Front Matter**: Each content file starts with YAML metadata (between `---` markers)
- **Drafts**: Set `draft: true` to hide content until ready
- **Dates**: Use `date: 2026-02-13` format for publishing dates
- **Images**: Place in `static/images/` and reference as `/images/filename.ext`

## 🤝 Support

For issues with:

- Hugo: [Hugo Support](https://github.com/gohugoio/hugo/discussions)
- Blowfish Theme: [Blowfish Issues](https://github.com/nunocoracao/blowfish)
- Azure: [Azure Docs](https://docs.microsoft.com/azure/)

---

**Happy blogging! 🚀**
