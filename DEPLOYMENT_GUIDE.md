# Deployment Guide - INNOVERA Client Onboarding Page

This guide will walk you through deploying your onboarding page to three popular hosting platforms: **GitHub Pages** (free), **Netlify** (free tier available), and **Vercel** (free tier available).

## Table of Contents
1. [GitHub Pages (Recommended for Beginners)](#github-pages)
2. [Netlify (Recommended for Teams)](#netlify)
3. [Vercel (Recommended for Performance)](#vercel)
4. [Custom Domain Setup](#custom-domain-setup)
5. [Pre-Deployment Checklist](#pre-deployment-checklist)

---

## GitHub Pages

### Prerequisites
- GitHub account (free)
- Git installed on your computer

### Step-by-Step Instructions

#### 1. Create a New Repository

1. Go to [GitHub](https://github.com) and log in
2. Click the **+** icon (top right) → **New repository**
3. Repository name: `client-onboarding` (or your preferred name)
4. Make it **Public**
5. Do NOT initialize with README (we already have files)
6. Click **Create repository**

#### 2. Upload Your Files via GitHub Website (Easy Method)

1. On your new repository page, click **uploading an existing file**
2. Drag and drop these files:
   - `index.html`
   - Any images or assets you've added
3. Click **Commit changes**

#### 3. Enable GitHub Pages

1. Go to your repository **Settings** tab
2. Scroll down to **Pages** section (left sidebar)
3. Under **Source**, select:
   - Branch: `main`
   - Folder: `/ (root)`
4. Click **Save**
5. Wait 1-2 minutes for deployment

#### 4. Access Your Site

Your site will be available at:
```
https://your-username.github.io/client-onboarding/
```

GitHub will show you the URL in the Pages section.

### Alternative: Using Git Command Line

```bash
# Navigate to your project folder
cd path/to/faqs

# Initialize Git repository
git init

# Add all files
git add .

# Commit files
git commit -m "Initial commit: Client onboarding page"

# Connect to GitHub (replace with your repository URL)
git remote add origin https://github.com/YOUR-USERNAME/client-onboarding.git

# Push to GitHub
git branch -M main
git push -u origin main
```

Then follow steps 3-4 above to enable GitHub Pages.

### Pros and Cons of GitHub Pages

**Pros:**
- ✅ Completely free
- ✅ Easy to set up
- ✅ Good for simple static sites
- ✅ Built-in version control
- ✅ No account limits

**Cons:**
- ❌ No serverless functions
- ❌ Slower build times
- ❌ Limited customization

---

## Netlify

### Prerequisites
- GitHub, GitLab, or Bitbucket account (or drag-and-drop without Git)

### Step-by-Step Instructions

#### Method 1: Drag and Drop (Fastest)

1. Go to [netlify.com](https://www.netlify.com)
2. Click **Sign up** (or log in)
3. Scroll down to **Want to deploy a new site without connecting to Git?**
4. Drag your entire project folder (containing `index.html`) to the upload area
5. Done! Your site is live immediately

#### Method 2: Connect to Git (Recommended for Updates)

1. First, push your code to GitHub (see GitHub Pages instructions above)
2. Go to [netlify.com](https://www.netlify.com) and log in
3. Click **Add new site** → **Import an existing project**
4. Choose your Git provider (GitHub/GitLab/Bitbucket)
5. Authorize Netlify to access your repositories
6. Select your repository (`client-onboarding`)
7. Configure build settings:
   - **Build command:** (leave empty)
   - **Publish directory:** (leave empty or put `/`)
8. Click **Deploy site**

#### 3. Customize Your Site URL

1. Go to **Site settings** → **Domain management**
2. Click **Options** → **Edit site name**
3. Change from `random-name-12345.netlify.app` to `innovera-onboarding.netlify.app`
4. Click **Save**

### Netlify Features

- **Instant rollback:** Revert to any previous version
- **Branch previews:** Test changes before going live
- **Form handling:** Add forms without backend code
- **Custom domains:** Easy DNS setup
- **Free SSL certificate:** Automatic HTTPS

### Pros and Cons of Netlify

**Pros:**
- ✅ Super fast deployment
- ✅ Excellent free tier (100GB bandwidth/month)
- ✅ Instant cache invalidation
- ✅ Built-in form handling
- ✅ Automatic HTTPS
- ✅ Deploy previews for branches

**Cons:**
- ❌ Bandwidth limits on free tier
- ❌ Build minutes limited (300/month on free tier)

---

## Vercel

### Prerequisites
- GitHub, GitLab, or Bitbucket account

### Step-by-Step Instructions

#### 1. Push Code to GitHub

First, follow the GitHub instructions above to push your code to a repository.

#### 2. Import to Vercel

1. Go to [vercel.com](https://vercel.com)
2. Click **Sign up** (or log in)
3. Choose **Continue with GitHub** (or your preferred Git provider)
4. Click **Add New** → **Project**
5. Import your repository (`client-onboarding`)
6. Vercel will automatically detect it's a static site
7. Configure (usually no changes needed):
   - **Framework Preset:** Other
   - **Build Command:** (leave empty)
   - **Output Directory:** (leave empty)
8. Click **Deploy**

#### 3. Customize Your Domain

1. Go to your project **Settings** → **Domains**
2. Your default domain: `your-project.vercel.app`
3. Add a custom domain or edit the subdomain

### Vercel Features

- **Edge network:** Content served from locations closest to users
- **Analytics:** Built-in web vitals tracking
- **Preview URLs:** Every push gets a unique URL
- **Lightning fast:** Optimized for performance

### Pros and Cons of Vercel

**Pros:**
- ✅ Fastest deployment and performance
- ✅ Excellent developer experience
- ✅ Built-in analytics
- ✅ Automatic HTTPS
- ✅ Zero configuration
- ✅ Great for Next.js if you expand later

**Cons:**
- ❌ Bandwidth limits on free tier (100GB/month)
- ❌ May be overkill for simple static sites

---

## Custom Domain Setup

If you own a domain (e.g., `onboarding.yourcompany.com`), here's how to connect it:

### For GitHub Pages

1. In your repository, create a file named `CNAME`
2. Add your domain: `onboarding.yourcompany.com`
3. In your domain registrar (GoDaddy, Namecheap, etc.):
   - Add a **CNAME** record pointing to: `your-username.github.io`

### For Netlify

1. Go to **Site settings** → **Domain management**
2. Click **Add custom domain**
3. Enter your domain
4. Follow the DNS instructions provided by Netlify
5. Add the DNS records in your domain registrar

**Netlify DNS Records (example):**
```
Type: CNAME
Name: onboarding
Value: your-site.netlify.app
```

### For Vercel

1. Go to **Settings** → **Domains**
2. Click **Add**
3. Enter your domain
4. Follow the DNS instructions
5. Add the DNS records in your domain registrar

**Vercel DNS Records (example):**
```
Type: CNAME
Name: onboarding
Value: cname.vercel-dns.com
```

### DNS Propagation

- DNS changes can take 24-48 hours to fully propagate
- Use [whatsmydns.net](https://www.whatsmydns.net) to check propagation status
- Your site will work on the temporary URL immediately

---

## Pre-Deployment Checklist

Before deploying, make sure you've completed these tasks:

### Content
- [ ] Updated all YouTube video IDs
- [ ] Updated video titles and descriptions
- [ ] Updated FAQ questions and answers
- [ ] Updated support email address
- [ ] Updated copyright year

### SEO & Meta Tags
- [ ] Updated page title
- [ ] Updated meta description
- [ ] Updated keywords
- [ ] Updated Open Graph URL (put your actual domain)
- [ ] Updated Open Graph image path (if you have one)
- [ ] Added favicon.png to root directory

### Testing
- [ ] Tested all video embeds work
- [ ] Tested FAQ accordion expand/collapse
- [ ] Tested on mobile device or browser dev tools
- [ ] Checked for typos and broken links
- [ ] Tested page load speed

### Files
- [ ] Have `index.html` ready
- [ ] Have any additional assets (favicon, images) ready
- [ ] Removed any test or placeholder content

---

## Comparison Table

| Feature | GitHub Pages | Netlify | Vercel |
|---------|--------------|---------|--------|
| **Price** | Free | Free tier | Free tier |
| **Bandwidth** | Unlimited | 100GB/month | 100GB/month |
| **Deploy Speed** | Medium | Fast | Fastest |
| **Custom Domain** | Yes | Yes | Yes |
| **SSL Certificate** | Yes | Yes (auto) | Yes (auto) |
| **Build Time** | Slow | Fast | Fast |
| **Best For** | Simple sites | Teams & forms | Performance |
| **Ease of Use** | Easy | Very Easy | Very Easy |

---

## Recommended Choice

### Choose GitHub Pages if:
- You want 100% free with no limits
- You're comfortable with Git
- You don't need advanced features
- Simple static site is all you need

### Choose Netlify if:
- You want drag-and-drop deployment
- You need form handling
- You want deploy previews
- You're working with a team

### Choose Vercel if:
- You want the best performance
- You need analytics
- You may expand to Next.js later
- You want the fastest edge network

---

## After Deployment

### Monitor Your Site

1. **Test thoroughly:**
   - Visit your live URL
   - Test on mobile devices
   - Test all videos and FAQs
   - Check loading speed

2. **Share with stakeholders:**
   - Send the URL to your team
   - Gather feedback
   - Make updates as needed

3. **Set up analytics (optional):**
   - Add Google Analytics
   - Add Hotjar for user behavior
   - Monitor page performance

### Making Updates

#### GitHub Pages
```bash
# Make changes to index.html
git add .
git commit -m "Updated contact information"
git push
# Wait 1-2 minutes for changes to deploy
```

#### Netlify
- If using Git: Just push to your repository, auto-deploys
- If using drag-and-drop: Drag updated files to Netlify dashboard

#### Vercel
- Just push to your Git repository, auto-deploys instantly

---

## Troubleshooting

### Videos Not Loading
- Check YouTube video IDs are correct
- Ensure videos are set to "Public" or "Unlisted" on YouTube
- Clear browser cache and reload

### Page Not Found (404)
- GitHub Pages: Make sure file is named `index.html` (lowercase)
- Check that GitHub Pages is enabled in repository settings
- Wait a few minutes for deployment to complete

### Styles Not Showing
- Ensure all CSS is embedded in `index.html` (it is in our case)
- Clear browser cache
- Check browser console for errors (F12 → Console)

### DNS Not Working
- Wait 24-48 hours for DNS propagation
- Check DNS records are correct using [whatsmydns.net](https://www.whatsmydns.net)
- Ensure CNAME record points to the correct hosting provider

---

## Need More Help?

- **GitHub Pages:** [docs.github.com/pages](https://docs.github.com/pages)
- **Netlify:** [docs.netlify.com](https://docs.netlify.com)
- **Vercel:** [vercel.com/docs](https://vercel.com/docs)

## Security Best Practices

1. **Always use HTTPS** (automatic with all three platforms)
2. **Don't commit sensitive data** (API keys, passwords) to Git
3. **Keep your Git account secure** with 2FA enabled
4. **Review permissions** when connecting to Git providers

---

Good luck with your deployment! 🚀

