# Deployment Guide for CloudCowboy

## Prerequisites

- Azure Subscription (Free tier or Pay-As-You-Go)
- GitHub Account
- Custom domain: `cloudcowboy.org` (already owned)

## Step 1: Prepare Your GitHub Repository

1. **Create a new GitHub repository:**
   - Go to [github.com/new](https://github.com/new)
   - Name it `cloudcowboy`
   - Make it public (recommended) or private
   - Click "Create repository"

2. **Push your local code to GitHub:**

   ```bash
   cd c:\Users\chris\git\CloudCowboy
   git add .
   git commit -m "Initial CloudCowboy site setup"
   git remote add origin https://github.com/YOUR-USERNAME/cloudcowboy.git
   git branch -M main
   git push -u origin main
   ```

   Replace `YOUR-USERNAME` with your actual GitHub username.

## Step 2: Create Azure Static Web App

1. **Login to Azure Portal:**
   - Go to [portal.azure.com](https://portal.azure.com)

2. **Create a new Static Web App:**
   - Click "+ Create a resource"
   - Search for "Static Web App"
   - Click "Create"

3. **Fill in the details:**
   - **Resource Group:** Create new or use existing (e.g., "cloudcowboy")
   - **Name:** `cloudcowboy`
   - **Plan type:** Free (perfect for your use case!)
   - **Region:** Choose closest to your location (e.g., "East US")
   - **Deployment details:**
     - Source: GitHub
     - Click "Sign in with GitHub" and authorize
     - Organization: Select your GitHub username
     - Repository: `cloudcowboy`
     - Branch: `main`
     - Build Presets: `Custom`
     - App location: `/` (root)
     - API location: Leave blank
     - Output location: `public`

4. **Create the resource**
   - Azure will create the Static Web App
   - It will automatically generate a GitHub Actions workflow
   - This may take a few minutes

## Step 3: Configure Custom Domain

1. **Get the custom domain authentication token:**
   - In the Azure Portal, open your Static Web App
   - Go to **Custom domains** in the left sidebar
   - Click **+ Add**
   - Enter: `cloudcowboy.org`

2. **Add DNS records at your domain registrar:**
   Azure will provide you with DNS records to add. For most registrars:

   - **For domain verification:**
     - Create a TXT record (provided by Azure)
     - Name: `_acm-challenge.cloudcowboy.org`
     - Value: (provided by Azure)

   - **For pointing to Azure:**
     - Create a CNAME record
     - Name: `cloudcowboy.org` (or `www`)
     - Value: (provided by Azure, usually `<random>.azurestaticapps.net`)

3. **Verify the domain:**
   - Azure will verify the DNS records
   - This can take 15-30 minutes
   - Once verified, your site is live at `cloudcowboy.org`!

## Step 4: Automatic Deployments

The GitHub Actions workflow (`.github/workflows/azure-static-web-apps-deploy.yml`) handles automatic deployments:

1. **When you push to `main`:**
   - GitHub Actions builds your Hugo site
   - Uploads to Azure
   - Your site updates automatically (within 1-2 minutes)

2. **Pull Request previews:**
   - Each PR gets a preview URL
   - Share preview links with your team
   - Test changes before merging

## Step 5: Create Content and Deploy

1. **Create new articles, notes, and links:**

   ```bash
   hugo new articles/my-awesome-article.md
   hugo new notes/my-quick-note.md
   hugo new links/great-resources.md
   ```

2. **Edit your content:**
   - Files are plain Markdown
   - Edit with any text editor
   - Live preview: `hugo server --buildDrafts`

3. **Commit and push to deploy:**

   ```bash
   git add .
   git commit -m "Add new article about awesome topic"
   git push origin main
   ```

Your changes will be automatically deployed within minutes!

## Customization Tips

### Update Author Information

Edit `hugo.toml`:

```toml
[params.author]
  name = "Your Name"
```

### Add Social Links

Edit `hugo.toml`:

```toml
[[params.socialLinks]]
  icon = "github"
  url = "https://github.com/yourprofile"
  title = "GitHub"

[[params.socialLinks]]
  icon = "twitter"
  url = "https://twitter.com/yourhandle"
  title = "Twitter"
```

### Update Navigation Menu

Edit `hugo.toml` to add/modify menu items:

```toml
[[menu.main]]
  name = "My New Section"
  pageRef = "/my-section"
  weight = 10
```

### Manage Images

1. Place images in `static/images/`
2. Reference in markdown: `![Alt text](/images/filename.png)`

### Draft vs Published

Mark content as draft to hide it:

```markdown
---
title: "Work in Progress"
draft: true  # Won't be published
---
```

## Cost Estimate

| Service | Cost |
|---------|------|
| Azure Static Web App (Free Tier) | $0/month |
| Domain (cloudcowboy.org) | ~$12/year |
| Azure Storage (if needed for images) | ~$0.02/month |
| **Total** | **~$1-2/month** |

The free tier includes:

- 100 GB bandwidth per month
- Free HTTPS/TLS certificate
- Automatic deployments
- Preview environments for PRs

## Troubleshooting

### Build fails in GitHub Actions

1. Check the Actions tab in your GitHub repository
2. View the workflow run logs
3. Common issues:
   - Submodule not updated: Add `submodules: true` (already in our workflow)
   - Hugo not building: Check `hugo.toml` syntax

### Site not updating after push

1. Check GitHub Actions: your workflow may still be running
2. Hard refresh your browser (Ctrl+Shift+R)
3. Check Azure Static Web App > Overview for latest deployment

### Domain not pointing to site

1. Verify DNS records are correctly configured
2. Wait 24-48 hours for DNS propagation
3. Use `nslookup cloudcowboy.org` to check DNS status

## Next Steps

1. ✅ Create GitHub repository
2. ✅ Deploy Azure Static Web App
3. ✅ Configure custom domain
4. 📝 Start writing content
5. 🚀 Deploy more articles and notes
6. 📊 Monitor traffic with Azure Application Insights (optional)

## Additional Resources

- [Hugo Documentation](https://gohugo.io/documentation/)
- [Blowfish Theme Docs](https://blowfish.page/)
- [Azure Static Web Apps Docs](https://docs.microsoft.com/en-us/azure/static-web-apps/)
- [GitHub Actions for Azure](https://github.com/Azure/actions)
- [Markdown Guide](https://www.markdownguide.org/)

---

Good luck with CloudCowboy! 🚀
