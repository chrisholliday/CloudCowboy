# CloudCowboy - Local Development Guide

## Prerequisites

- **Hugo Extended** (v0.100 or later) - [Install](https://gohugo.io/installation/)
- **Git** - [Install](https://git-scm.com/)
- **Text Editor** - VS Code, Sublime, or your favorite

## Quick Setup

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/cloudcowboy.git
cd cloudcowboy
git submodule update --init --recursive
```

### 2. Run Local Development Server

```bash
hugo server --buildDrafts
```

Open `http://localhost:1313` in your browser.

### 3. Start Writing

- Edit existing files in `content/`
- Changes automatically reload in the browser

## Content Management

### Create New Content

#### New Article

```bash
hugo new articles/my-new-article.md
```

#### New Note

```bash
hugo new notes/my-quick-note.md
```

#### New Link Collection

```bash
hugo new links/my-resources.md
```

#### New Gallery Item

```bash
hugo new gallery/my-gallery.md
```

### Content Structure

Each file has front matter (between `---` markers):

```markdown
---
title: "Article Title"
description: "Short description for previews"
date: 2026-02-13         # Publication date
author: "CloudCowboy"    # Optional: override author
draft: false             # Set to true to hide from site
---

# Your content here in Markdown
```

### Writing Tips

- **Markdown Formatting:**

  ```markdown
  # Heading 1
  ## Heading 2
  **Bold text**
  *Italic text*
  [Link text](https://example.com)
  ```

- **Code Blocks:**

  ````markdown
  ```python
  print("Hello, World!")
  ```
  ````

- **Lists:**

  ```markdown
  - Item 1
  - Item 2
    - Nested item
  ```

- **Images:**

  ```markdown
  ![Alt text](/images/my-image.png)
  ```

## Managing Images

1. **Add images to the gallery:**
   - Place image files in: `static/images/gallery/`
   - Reference in content: `![Meme](/images/gallery/my-meme.png)`

2. **Add images for articles:**
   - Place in: `static/images/articles/`
   - Reference: `![Diagram](/images/articles/diagram.png)`

3. **Add site assets (logo, etc):**
   - Place in: `static/images/`
   - Reference in config: `logo = "logo.png"`

## Organization by Content Type

### Articles (`content/articles/`)

For essays, technical write-ups, and longer-form content.

**Example structure:**

```
articles/
├── getting-started-with-hugo.md
├── best-practices-for-web-performance.md
└── my-journey-learning-go.md
```

### Notes (`content/notes/`)

For quick thoughts, tips, and team-shareable notes.

**Example structure:**

```
notes/
├── useful-git-commands.md
├── kubernetes-quick-tips.md
└── debugging-tips.md
```

### Links (`content/links/`)

Collections of resources, videos, and repositories.

**Example front matter:**

```markdown
---
title: "Machine Learning Resources"
description: "Great ML learning resources"
date: 2026-02-13
---

## YouTube Channels
- [3Blue1Brown](https://youtube.com/@3blue1brown) - Great math visualizations

## GitHub Repositories
- [TensorFlow](https://github.com/tensorflow/tensorflow) - ML Framework

## Websites
- [Papers with Code](https://paperswithcode.com) - Research + Code
```

### Gallery (`content/gallery/`)

Image collections and visual content.

## Configuration

### Customize Navigation

Edit `hugo.toml`:

```toml
[[menu.main]]
  name = "My Section"
  pageRef = "/my-section"
  weight = 10
```

### Update Author

Edit `hugo.toml`:

```toml
[params.author]
  name = "Your Name"
```

### Change Site Title

Edit `hugo.toml`:

```toml
title = "My New Title"
```

## Publishing Workflow

### 1. Write Content Locally

```bash
hugo server --buildDrafts
# Edit files, see changes live
```

### 2. Test Build

```bash
hugo --minify
# Checks for build errors
```

### 3. Commit Changes

```bash
git add .
git commit -m "Add article about awesome topic"
```

### 4. Deploy

```bash
git push origin main
# GitHub Actions will build and deploy automatically
```

## Common Commands

| Command | Purpose |
|---------|---------|
| `hugo server` | Run dev server (productions) |
| `hugo server --buildDrafts` | Include draft posts |
| `hugo --minify` | Build for production |
| `hugo new articles/hello.md` | Create new article |

## Troubleshooting

### Site won't build locally

1. Check Hugo version: `hugo version`
2. Ensure theme is loaded: `ls themes/`
3. Check `hugo.toml` for syntax errors
4. Try rebuilding: `rm -r resources && hugo`

### Changes not showing in browser

1. Check browser cache (Ctrl+Shift+R for hard refresh)
2. Stop and restart `hugo server`
3. Check console for errors

### Theme files are missing

1. Update submodules: `git submodule update --init --recursive`
2. Verify theme exists: `ls themes/blowfish/`

## Tips & Best Practices

- **Keep articles concise:** Break long content into multiple articles
- **Use clear titles:** Helps with SEO and user navigation
- **Link to related content:** Help readers discover more
- **Organize with dates:** Use consistent date format (YYYY-MM-DD)
- **Preview before publishing:** Use draft mode to review
- **Backup your content:** Git is your backup!

## What's Next?

1. 📝 Create your first article
2. 🔗 Add some useful links to collections
3. 💭 Share a quick note with your team
4. 📤 Push to GitHub and deploy
5. 🎉 Share your site with the world!

## Getting Help

- [Hugo Docs](https://gohugo.io/)
- [Blowfish Theme](https://blowfish.page/)
- [Markdown Guide](https://www.markdownguide.org/)
- GitHub Issues in your repository

---

Happy writing! 🚀
