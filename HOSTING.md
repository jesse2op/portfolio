# 🚀 Hosting Your Portfolio Website

This guide will help you deploy your portfolio to the web. Here are the best free hosting options:

## Option 1: GitHub Pages (Recommended - Free & Easy)

Since you already have a GitHub account (`jesse2op`), this is the easiest option!

### Steps:

1. **Initialize Git repository** (if not done):
   ```bash
   git init
   git add .
   git commit -m "Initial commit: Portfolio website"
   ```

2. **Create a new repository on GitHub**:
   - Go to https://github.com/new
   - Repository name: `portfolio` (or any name you like)
   - Make it **Public** (required for free GitHub Pages)
   - Click "Create repository"

3. **Push your code to GitHub**:
   ```bash
   git remote add origin https://github.com/jesse2op/portfolio.git
   git branch -M main
   git push -u origin main
   ```

4. **Enable GitHub Pages**:
   - Go to your repository on GitHub
   - Click **Settings** tab
   - Scroll down to **Pages** in the left sidebar
   - Under "Source", select **main** branch
   - Click **Save**
   - Your site will be live at: `https://jesse2op.github.io/portfolio/`

**⏱️ Wait 1-2 minutes for the site to deploy, then visit your URL!**

---

## Option 2: Netlify (Easiest - Drag & Drop)

**Super simple - No Git needed!**

### Steps:

1. **Go to**: https://app.netlify.com/drop
2. **Drag and drop** your entire portfolio folder
3. **That's it!** You'll get a URL like: `https://random-name-123.netlify.app`
4. **Optional**: You can customize the domain name in Settings

**Advantages**: 
- Instant deployment
- Auto HTTPS
- Custom domain support
- Continuous deployment (if you connect Git later)

---

## Option 3: Vercel (Great Performance)

1. **Install Vercel CLI**:
   ```bash
   npm i -g vercel
   ```

2. **Deploy**:
   ```bash
   cd "D:\Portfolio 1.0"
   vercel
   ```

3. **Follow the prompts** - that's it!

Or use their web interface at https://vercel.com

---

## Option 4: Cloudflare Pages (Fast & Free)

1. **Go to**: https://pages.cloudflare.com
2. **Sign in** with your GitHub account
3. **Connect your repository** (after pushing to GitHub)
4. **Deploy** - Cloudflare will automatically deploy your site

---

## 🎯 Quick Recommendation

**For you**: Start with **GitHub Pages** since you already have a GitHub account!
1. It's free forever
2. Uses your existing GitHub account
3. Easy to update (just push changes)
4. Custom domain support (optional later)

---

## 📝 Custom Domain (Optional)

After hosting, you can add a custom domain like `jesudian.dev`:

- **GitHub Pages**: Settings → Pages → Custom domain
- **Netlify**: Domain settings → Add custom domain
- **Vercel**: Project Settings → Domains

---

## 🔄 Updating Your Site

After making changes:

**GitHub Pages**:
```bash
git add .
git commit -m "Update portfolio"
git push
```

**Netlify/Vercel**: Auto-deploys if connected to Git, or drag-and-drop new files.

---

## Need Help?

- GitHub Pages Docs: https://docs.github.com/pages
- Netlify Docs: https://docs.netlify.com
- Vercel Docs: https://vercel.com/docs
